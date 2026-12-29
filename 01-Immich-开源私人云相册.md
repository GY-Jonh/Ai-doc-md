# 01 · Immich — 开源私人云相册（自托管照片/视频管理）

## 📌 一句话定位

**性能接近 Apple Photos / Google Photos 的自托管相册系统**：装在自己的 NAS 或旧电脑上，手机自动备份、原画无损、本地 AI 搜图，用一次硬件投入替代每年几百元的云空间月租。

## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| GitHub | https://github.com/immich-app/immich |
| 官网 | https://immich.app |
| 在线 Demo | https://demo.immich.app （账号 `demo@immich.app` / 密码 `demo`，移动端服务器地址填 `https://demo.immich.app`） |
| 文档 | https://immich.app/docs |
| 安装页 | https://immich.app/docs/install/docker-compose （另有 Docker Compose Builder 可视化生成配置） |
| 发布说明 | https://immich.app/blog |
| 客户端 | iOS App Store / Android Google Play / Android APK（GitHub Releases） |

## ⭐ 热度与许可（核实于 2026-12-24）

- **Star**：123,760（约 12.4 万，原文「12 万星」准确）｜**Fork**：8,060
- **License**：**AGPL-3.0**（网络服务开源协议：二次分发/托管修改版需开源）
- **最新版本**：**v4.0.1**（2026-12-21）；大版本 **v4.0.0** 发布于 2026-12-17
- **v4.0.0 主要新增**：Passkeys（通行密钥登录）、Apprise 通知、FUTO Backups 备份方案、HDR 预览；底层数据库升级到 **PostgreSQL 19**（升级前务必读 `v4-migration` 迁移文档）
- **v3.x 阶段新增**：移动端非破坏性编辑、Workflows（工作流，预览）、后台备份改进、OCR 文字识别、Search v2（搜索重构）、人物共享、生日回忆、JPEG XL 支持、移动端标签
- **技术栈**：TypeScript（NestJS + SvelteKit）、Flutter（移动端）、PostgreSQL + pgvecto.rs（向量检索）、Redis、机器学习容器（CLIP / 人脸 / OCR）

## 🛠 核心功能与亮点

**备份与格式**
- 手机端**打开 App 即自动备份**、后台备份、可选择相册备份、去重
- **原画无损**，完整保留 **Live Photo / Motion Photo**、**RAW**（DNG/CR2/ARW/NEF…）、360° 全景图
- 支持 HEIC/HEIF、JPEG XL、AVIF 等；EXIF 元数据与地图足迹查看
- 反向能力：手机端可「释放本机空间」、离线查看、只读图库

**整理**
- 时间轴、可拖拽滚动条、堆叠照片（Stack）、文件夹视图、归档、收藏、动态/回忆（Memories，含生日回忆）
- **多用户**、相册与共享相册、**Partner Sharing（伴侣共享）**、人物共享、公开分享链接（含密码/过期）
- **全局地图**、标签（Web）

**本地 AI（核心卖点）**
- **人脸识别与聚类**（自动把同一个人聚在一起）
- **CLIP 语义搜索**：直接打「海边日落 狗」这类自然语言描述找图，无需打标签
- **OCR 文字搜索**（v3 起）：截图里的文字也能搜
- 按元数据/物体/人脸/CLIP 联合搜索
- 模型全部本地运行，**照片不上传到任何第三方**

**其他**
- OAuth / OIDC（含角色同步）、API Keys、管理后台（Web）
- 支持 iOS/Android/Web/PWA；已有第三方工具生态（如 `immich-go` 批量导入 Google Takeout）

## 📋 安装与使用步骤

### 方案 A：Docker Compose（官方推荐，NAS / 旧电脑 / Mac / Linux / Windows 均可）

前置：已安装 Docker 与 Docker Compose v2。

```bash
# 1. 建目录并进入
mkdir -p ~/immich-app && cd ~/immich-app

# 2. 下载官方 compose 文件与 env 模板（拉 latest release 的文件）
curl -O https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml
curl -O https://github.com/immich-app/immich/releases/latest/download/example.env
mv example.env .env

# 3. 编辑 .env，至少改这几项
#   UPLOAD_LOCATION=/path/to/你的照片库目录     （照片最终存放位置，别放容器里）
#   DB_PASSWORD=一个足够强的密码
#   DB_DATA_LOCATION=./postgres                 （数据库目录）
#   TZ=Asia/Shanghai

# 4. 启动（首次会拉取 immich-server / machine-learning / postgres / redis / proxy 镜像）
docker compose up -d

# 5. 查看状态与日志
docker compose ps
docker compose logs -f immich-server
```

访问 `http://<服务器IP>:2283` → 注册第一个账号（即为管理员）→ App 里「设置 → 备份 → 选择相册 → 开始备份」。

> 不想手写 `.env`：可用官方的 **Docker Compose Builder**（immich.app 博客有介绍），按图形界面选择功能后直接生成 compose 文件。

### 方案 B：NAS 套件 / 社区打包
- 群晖 Synology、威联通 QNAP、TrueNAS、Unraid 都有社区教程/模板（本质仍是 Docker Compose）
- 注意 v4 起数据库是 **PostgreSQL 19**，老 NAS 上从 v3 升级需要按 `v4-migration` 修改 compose 中的镜像版本，不能直接覆盖升级

### 方案 C：批量导入存量照片

```bash
# 方式一：Immich 官方 CLI（Node）
npm install -g @immich/cli
immich login http://<服务器IP>:2283
immich upload --recursive /path/to/photos --album "老照片" --skip-hash

# 方式二：Go 版第三方工具 immich-go（更适合 Google Takeout / iCloud 导出包）
# 从其 GitHub Releases 下载后：
immich-go upload from-folder --server=http://<服务器IP>:2283 --api-key=<KEY> /path/to/photos
```

### 手机端
1. 安装 Immich App → 填入服务器地址（局域网 IP 或 DDNS 域名）→ 登录
2. 开启「备份」→ 勾选要备份的相册 → 允许相册访问权限
3. 远程访问建议：Tailscale / WireGuard 组网，或反代 + HTTPS；iOS 后台备份需授予「后台 App 刷新」

## 💻 系统与环境要求

| 项 | 建议 |
|---|---|
| 主机 | 家用 NAS、迷你主机（N100 等）、旧笔记本、树莓派 5（勉强）、Mac mini 都可 |
| 内存 | **最低 4 GB，推荐 6–8 GB 起**（机器学习容器吃内存；人脸聚类会短时冲高） |
| CPU | 4 核以上；x86_64 或 ARM64（Apple Silicon 支持） |
| 磁盘 | 按照片量 + 20% 余量；另需给数据库、缩略图留空间 |
| GPU 加速 | 可选。NVIDIA（CUDA）、AMD（ROCm）、Intel（OpenVINO）或 ARM（ARMNN）可显著加速人脸/CLIP/转码；不装也能用，只是慢 |
| 软件 | Docker + Docker Compose v2；浏览器任意最新版 |
| 网络 | 上行带宽足够上传即可；外网访问建议 HTTPS |

## 🎯 适用场景与目标用户

- 手机相册常年爆满、每年付费买 iCloud/Google 空间的家庭用户
- 有 NAS / 闲置电脑、在意隐私、想集中管理全家照片的人
- 需要 **Live Photo / RAW 原图保留** 的 iPhone + 相机双持用户
- 极客/自托管爱好者：想用 API、OAuth、多用户、地图足迹做二次玩法
- 适合家庭多人共享（多用户 + 共享相册 + 伴侣共享）

## ⚠️ 注意事项与限制

1. **Immich 不是备份，是相册服务**：官方反复强调遵循 **3-2-1 备份原则**（3 份副本、2 种介质、1 份异地）。RAID 不是备份，建议定时 rsync / borg / restic / PBS 把 `UPLOAD_LOCATION` 再备份一份。
2. **大版本升级有破坏性变更**：v2→v3、v3→v4 都是一次性迁移（含 PostgreSQL 19 升级），升级前必须：**停服 → 备份数据库与 `.env` → 读 migration 文档 → 再升级镜像**。
3. **照片库目录只读使用**：不要在 Docker 运行时手动改名/移动 `UPLOAD_LOCATION` 里的原图目录结构，否则数据库记录与文件脱节；需要改结构请用 App/API。
4. **AI 模型需要额外下载**：首次启动会下载 CLIP/人脸/OCR 模型（数百 MB），离线环境需提前准备缓存。
5. **公网暴露风险**：直接端口映射到公网 + 弱密码是常见事故；建议走反代 HTTPS + 强密码 + 开启 2FA/Passkey，或只用 Tailscale/WireGuard 内网穿透。
6. **AGPL-3.0**：自己用没有影响；如果你改代码并对外提供服务，需要开源修改部分。
7. **不能直接挂载 iCloud Photos 云库**：iCloud 需要先导出（或用第三方工具导出到本地），再交给 Immich 备份。
8. 移动端「后台备份」在 iOS 上受系统调度限制，偶尔会延迟，属正常现象。

## 📖 学习建议与进阶方向

1. **第一天**：Docker Compose 跑起来 → 网页上传 20 张照片 → 验证人脸聚类与语义搜索（搜「car」「dog」）。
2. **第一周**：手机全量备份 → 配好 3-2-1 备份脚本 → 用 `immich-go` 导入历史相册/iCloud 导出包。
3. **进阶**：
   - 给机器学习容器加 GPU（`docker-compose.yml` 里的 machine-learning 服务段注释 CUDA 配置即可）
   - 反向代理（Caddy/Nginx Proxy Manager）+ 自动证书，配好 SSO（Authentik/Keycloak + OIDC）
   - 了解 **CLIP 向量检索**原理（pgvecto.rs）、人脸聚类算法，便于调阈值
   - 关注 **Workflows（v3 引入）**：用规则自动打标签/触发动作
4. **对比同类**：PhotoPrism（AI 搜索强、UI 偏老）、LibrePhotos、Ente Photos（端到端加密、偏云服务）、Synology Photos（生态绑定 NAS）。Immich 的优势是「移动端体验 + 活跃度」，代价是更新快、升级需跟进。

## 📚 与原文的核对

- 原文「GitHub 12 万星」✅（现 12.4 万）；「iOS/安卓原生 App」✅；「人脸聚类 + 文字描述搜图」✅（CLIP）；「保留 Live Photo 与 RAW」✅；「Docker 一键部署」✅。
- 原文未提及：**AGPL-3.0**、**当前版本 v4.0.1 / PostgreSQL 19**、**OCR 搜索**、**Passkeys**、**3-2-1 备份警告**——这些是上手前最该知道的。
