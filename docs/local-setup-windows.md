# Windows 本地部署记录（2026-12-29）

按 `README.md`「本地运行」在本机（Windows + Git Bash + Docker Desktop）部署 DOVideo-AI 的实操记录。密钥只写在本地 `.env`，不要提交。

## 环境准备

README 要求 JDK 21、Node.js 22.12+、Docker Compose v2、FFmpeg/ffprobe、Tesseract（chi_sim + eng），yt-dlp 可选。本机补齐了缺失项：

| 组件 | 处理方式 | 本机位置 |
| --- | --- | --- |
| JDK 21 | 从 Adoptium 下载 Temurin 21 zip 解压（系统默认是 JDK 17，仅本次启动时切换 `JAVA_HOME`） | `D:/dev/Tools/jdk21/jdk-21.0.13.1+2` |
| FFmpeg / ffprobe | `winget install Gyan.FFmpeg` | `C:/Users/31625/AppData/Local/Microsoft/WinGet/Packages/Gyan.FFmpeg_Microsoft.Winget.Source_8wekyb3d8bbwe/ffmpeg-9.1-full_build/bin` |
| Tesseract | `winget install UB-Mannheim.TesseractOCR` | `C:/Program Files/Tesseract-OCR/tesseract.exe` |
| chi_sim 语言包 | 系统自带只有 eng/osd；从 `tessdata_fast` 下载 `chi_sim.traineddata` 到可写目录，通过 `TESSDATA_PREFIX` 指定（`Program Files` 不可直接写） | `D:/dev/Tools/tessdata`（同时拷贝了 eng/osd） |
| yt-dlp | 未安装，仅影响在线链接导入 | — |

`.env` 中对应配置：

```ini
FFMPEG_DIR=C:/Users/31625/AppData/Local/Microsoft/WinGet/Packages/Gyan.FFmpeg_Microsoft.Winget.Source_8wekyb3d8bbwe/ffmpeg-9.1-full_build/bin
OCR_COMMAND="C:/Program Files/Tesseract-OCR/tesseract.exe"
TESSDATA_PREFIX=D:/dev/Tools/tessdata
```

注意：`OCR_COMMAND` 含空格，`.env` 里必须加引号，否则 `source .env` 会报错。

## 启动步骤

```bash
cd D:/dev/doVideo/DOVideo-AI
cp .env.example .env
# 生成随机密码，填入 DB_PASSWORD、MYSQL_ROOT_PASSWORD、REDIS_PASSWORD、
# MINIO_SECRET_KEY、QDRANT_API_KEY；填入真实的 SILICONFLOW_API_KEY。

# 1) 启动中间件（QDRANT_ENABLED=true 时需要 vector profile）
set -a; source .env; set +a
export COMPOSE_PROFILES=vector
# 首次启动先修正 RocketMQ 命名卷属主（项目 scripts/dev-up.sh 中的同一段逻辑）
docker compose --env-file .env run --rm --no-deps --user root --entrypoint sh rmqbroker -c \
  'for dir in /home/rocketmq/store /home/rocketmq/logs; do mkdir -p "$dir"; if [ "$(stat -c %u:%g "$dir")" != 3000:3000 ]; then chown -R 3000:3000 "$dir"; fi; done'
docker compose --env-file .env up -d --build --wait --wait-timeout 600

# 2) 创建 RocketMQ 主题（消费者订阅不存在的主题拿不到路由）
for topic in video-analysis-topic video-analysis-dead-topic; do
  docker compose --env-file .env exec -T rmqbroker sh -c \
    "\$ROCKETMQ_HOME/bin/mqadmin updateTopic -n rmqnamesrv:9876 -c DefaultCluster -t $topic"
done

# 3) 启动后端（需要 JDK 21，不能直接 ./mvnw，见下方说明）
export JAVA_HOME="D:/dev/Tools/jdk21/jdk-21.0.13.1+2"
export PATH="$JAVA_HOME/bin:$PATH"
cd server && mvn spring-boot:run

# 4) 另开终端启动前端
cd client && npm ci && npm run dev
```

验证：

```bash
curl http://localhost:9090/health   # {"code":0,"message":"success","data":"UP"}
curl http://localhost:5173/health   # Vite 代理到后端，同样返回 UP
```

浏览器打开 `http://localhost:5173`，或 `http://localhost:5173/?demo` 免登录体验内置示例。

## 端口

MySQL `127.0.0.1:3307`、Redis `6379`、MinIO `9000/9001`、Qdrant `6333`、RocketMQ `9876/10909/10911`、后端 `9090`、前端 `5173`。

## 本次踩坑

- **JDK 版本**：系统默认 JDK 17，项目要求 21，启动前必须切换 `JAVA_HOME` / `PATH`。
- **`./mvnw` 超时**：wrapper 需要下载 Maven 3.9.12，本机网络下卡住；改用本机已安装的 `mvn`（3.9.9）正常运行。
- **Git 连接 GitHub 超时**：本机 DNS 对 github.com 解析不稳定，git 走本地 Clash 代理 `http://127.0.0.1:7897` 后可正常 fetch/push（`export http_proxy=... https_proxy=...`）。
- **Tesseract 中文包**：安装包只带 eng/osd，需要手动补 `chi_sim.traineddata` 并配置 `TESSDATA_PREFIX`。
- **OCR 路径含空格**：`.env` 中 `OCR_COMMAND` 必须加引号。
- **`SILICONFLOW_API_KEY`**：本次为占位值，AI 分析 / Embedding / ASR 需要替换为真实 Key 并重启后端；不影响中间件启动和前端 `?demo` 体验。
- **git credential**：本机通过 `gh auth setup-git` 让 git 复用 GitHub CLI 的凭据；如推送时提示登录，先执行 `gh auth login`。
