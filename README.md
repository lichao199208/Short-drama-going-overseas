# 短剧出海（Reels Studio）— Facebook 短剧矩阵全自动运营桌面软件

> **当前最新版本：`V1.3.14`**（Windows x64 桌面安装包，内置在线自动更新）  
> 本仓库仅提供**最新安装程序与使用说明文档**，不含项目源码。

---




https://github.com/user-attachments/assets/62aa2bfb-b93f-4a75-8754-7dec48938e2e



## 快速下载安装

- **直接下载安装包**：[短剧出海_1.3.14_x64-setup.exe](./短剧出海_1.3.14_x64-setup.exe)
- **GitHub Releases 历史版本**：[查看全部 Releases](https://github.com/lichao199208/Short-drama-going-overseas/releases)
- **系统要求**：Windows 10 / 11（64 位），推荐配备 NVIDIA 显卡（自动启用 NVENC 硬件加速剪辑）

> [!TIP]
> 已安装旧版本的用户无需手动重装，打开软件后在左侧栏进入 **「设置 → 检查更新」** 即可一键自动升级到最新 `V1.3.14`。

---

## 核心能力一览

1. **双源实时选剧与直连高速采集（剧转转 + BigSpy）**
   - 实时对接剧转转 9 万+ 海外短剧库，支持按 **榜单、上线时间（近 7 天 / 近 30 天 / 近 90 天新剧）、剧场、语言、制作类型** 精准筛选与全库关键词检索。
   - 支持 **BigSpy 热门爆款素材匹采**，自动关联剧转转推广口令与链接。
   - 素材与 HLS 剧集下载自动绕过系统代理直连国内 CDN，开启科学上网时依然满速下载。
2. **AI 多集拆剪与两段式流水线加速**
   - 内置 **Whisper 语音转写 + 大模型智能剪辑规划 + FFmpeg（NVENC/CPU）多版本并发渲染**。
   - 支持混合模式、悬念预告、高能爽点、反转解说及自定义剪辑提示词，支持钩子花字、烧录字幕与一键预览成片。
   - **两段式流水线并行**：第 1 部剧进入 FFmpeg 渲染的同时，第 2 部剧立即并行执行语音识别与大模型出方案，渲染通道空出即无缝接上。
3. **AliasMode 指纹浏览器矩阵管理、一键批量登录与纯协议自动建主页**
   - 支持 **本机接口** 与 **远程 MCP** 双模式连接 AliasMode，支持批量导入账号/Cookie、自动分配代理、补齐已有环境登录凭据（保留原指纹与代理）。
   - **矩阵一键批量登录**：支持勾选批量或一键登录全部待获取/失效账号，填表前严格校验用户名与密码 100% 完整一致，自动完成实时 RFC 6238 2FA 算码填入，并自动处理多语言「疑似自动化行为（Dismiss / Ignorer）」警告、Cookie 同意、信任设备、GDPR 等拦截弹窗，自动回写正常 CK 与同步主页。
   - **纯协议自动建公共主页**：AI 自动生成英文主页名、欧美 ins 风 1:1 头像与 16:9 封面及简介，兼容 Facebook 新/旧两版建页接口自动切换分类 ID，支持单号上限、每日上限与失败冷却控制。
4. **Facebook Reels 全自动排期发布与成片自动清理**
   - 支持设置 **并发路数（1~20 路不同账号并行发布）**、每日每页上限、冷却与随机抖动、定时发布时段与单条成片最大复用次数。
   - 全程走账号绑定专属代理（SOCKS5/HTTP）纯协议分片上传，发布前支持按 **「文案改写提示词」** 自动用大模型改写发布文案。
   - 支持发布后成片自动 **删除 / 归档（支持跨盘符）/ 保留**，发完自动延迟同步播放量、粉丝与视频数据。
5. **全局 AI 助手、数据报表与内置图文帮助中心**
   - 侧边栏随时唤出 **AI 助手**，用自然语言查今日数据、改参数、优化提示词、同步矩阵、批量补齐凭据或下发任务。
   - 软件内点击 **「帮助」** 即可查看完整图文教程、全版本更新日志，以及一键带截图/日志提交 Bug 反馈。

---

## 软件界面预览

<img width="1280" height="760" alt="d99e9a0f-315d-4644-9e80-f798cd4c1fde" src="https://github.com/user-attachments/assets/1bd5e510-6484-4256-aaad-10e0d20340ab" />
<img width="1280" height="760" alt="c1c41bf2-6b6b-4fce-92d2-9dc5109c0e34" src="https://github.com/user-attachments/assets/d9182d9c-a0be-47cc-b5c4-246881cd2f48" />
<img width="1280" height="760" alt="b75c2315-40d6-4f28-afaf-3aa60ffef732" src="https://github.com/user-attachments/assets/7e56cf9a-0a62-4018-a623-dffbb4a24cb7" />
<img width="1280" height="760" alt="a6a5b778-f6af-4592-b4b7-bb94daca4a92" src="https://github.com/user-attachments/assets/d4009c29-6854-4015-a2c6-0ff002e5a14c" />
<img width="1280" height="760" alt="909093ca-3291-4d58-aa3e-e068a92f75fd" src="https://github.com/user-attachments/assets/bcdb65da-bd5d-452b-a833-86276f0cf7b0" />
<img width="1280" height="760" alt="674801b7-be2c-41da-b078-8d78d4a9385a" src="https://github.com/user-attachments/assets/e3433b6d-cc24-4ff3-98cf-e501ab7e1b94" />
<img width="1280" height="760" alt="67328e13-410c-4434-a5f2-0e2f5e4454c9" src="https://github.com/user-attachments/assets/b15410dd-53d3-4ed8-b0e7-34e74908accc" />
<img width="1280" height="760" alt="678c6c4d-7a5c-407e-9f5e-a306b25ab33d" src="https://github.com/user-attachments/assets/fc22e494-f879-470d-8fd9-a2d5d093b2b3" />
<img width="1280" height="760" alt="671b5ac0-0e97-4e68-bf6a-8ede5d52cec0" src="https://github.com/user-attachments/assets/5fcb92bb-e6cd-4ac6-bb4c-773bc584e4a9" />
<img width="1280" height="1024" alt="48f5631a1e8c744743b2590e1e8fef35" src="https://github.com/user-attachments/assets/029f30cf-db66-4c16-84d8-0453c639c17d" />
<img width="1280" height="760" alt="44d00324-116b-404b-9e3e-27d0a6823e5f" src="https://github.com/user-attachments/assets/e5a86e26-da50-4033-ba3b-0c8c75e862ac" />
<img width="1280" height="760" alt="9a3d8cae-051a-461f-a233-f8e6ea75ebc4" src="https://github.com/user-attachments/assets/1a1ff6d5-8175-4918-8956-4f98b45a5098" />
<img width="1280" height="760" alt="8aaf617c-331d-486f-aa62-f3a79b704bc0" src="https://github.com/user-attachments/assets/4f3f8d8f-19e9-4e22-96e7-49021a4a4d47" />
<img width="1280" height="760" alt="7f72374e-2065-415d-9dae-401d7074e2c8" src="https://github.com/user-attachments/assets/ba50059f-f84d-4ce4-a406-3ac5f1243fc8" />
<img width="1280" height="760" alt="ee1b474c-adff-4cf6-a10f-a33383155fca" src="https://github.com/user-attachments/assets/50be5c83-51c0-4062-be08-0e02cc2a249e" />
<img width="1280" height="760" alt="db7e68d9-5fd2-4d92-9457-2a29bf17d1dd" src="https://github.com/user-attachments/assets/d7f2dcb8-d83d-4309-a5fe-887bef0ee85b" />




## 快速上手流程

1. **登录激活**：启动软件后使用账号密码登录（支持新用户免费试用及登录页自助「换绑本机」）。
2. **完成基础设置**：在 **设置** 中配置工作区目录、文字/生图大模型接口、AliasMode 连接方式（本机或远程 MCP）并点「测试连接」。
3. **导入代理与账号**：进入 **矩阵** 页面，先在「代理池」导入代理，再点击「导入账号」粘贴账号/Cookie；点击顶部 **「批量登录」** 自动登录获取正常 CK 并同步主页。
4. **选剧与剪辑**：进入 **剧库** 扫码登录剧转转，按「上线时间（近 7 天 / 近 30 天新剧）」或关键词筛选并「采集选中」；在 **剪辑** 页面一键批量剪辑生成多个防重版本。
5. **开启自动运营**：在 **设置 → 发布** 中按需配置并发路数、每页上限、发布后成片处理（删除/归档/保留）并打开「自动创建主页」与「自动发布」，即可无人值守持续运行。

---

## 版本更新日志（V0.0.1 → V1.3.14）

### V1.3.14（当前版本）
- **本地视频素材导入**：在「剧库 → 已入库」支持多选本地 MP4/MOV/MKV/WEBM 视频一键入库，填剧名与推广文案后直接进入剪辑与自动发布。
- **语音转文字（Whisper）支持切换在线 API**：在「设置 → 模型接口」可切换本地 Whisper 或 OpenAI 兼容在线转写 API（Groq / 硅基流动 / OpenAI / 中转站）。
- **修复数据报表基线计算**：老号首次同步入库不把历史播放/粉丝算进今天增量，修正发布完成状态统计。
- **建主页防风控加固**：新增可自定义「全局建页间隔（默认 5 分钟）」，建页成功后随机延迟 8~18 秒分步上传头像与封面。

### V1.3.14
- **剪辑页清晰区分「全新未剪剧」与「已剪过 / 已发过剧」**：发完自动清理成片后明确标注「已剪过 · 已发 N 次（成片已清理）」并区分展示「再剪一批」。
- **Facebook 降风控专项升级（设置 → 发布 → 风控保护可自定义）**：支持自定义开关与数值的「新主页阶梯养号」、开关「定时同步跳过无代理」、后台定时同步拉长至 6 小时、建页频控自动 12 小时退避。

### V1.3.14
- **精准识别多语言邮箱验证码页（Consultez vos e-mails / Check your email）**：优先尝试切回身份验证器，强制邮箱验证时不再误填 2FA 码导致锁定，手动收码后自动回写正常 CK。

### V1.3.14
- **远程 MCP 登录新增自动切换 2FA 验证方式**：遇到「Check your notifications on another device」时自动点击「Try another way」→ 精准勾选「Authentication app」→「Continue」，无缝切回 6 位验证码自动登录并回写正常 CK。

### V1.3.14
- **登录填表严格完整度校验 + 双凭据容错**：用户名与密码必须 100% 校验一致后才点击登录（杜绝页面未渲染完漏字提前提交），自动兼容 UID / 邮箱切换登录，并同步将 AliasMode 环境的「用户名」字段统一优先写入邮箱。
- **修复浏览器回退建页占位主页误排期**：`created_*` 占位 ID 不再参与发布排期，浏览器建页完成后自动同步回写真实 `page_id` 与 `business_asset_id`。
- **剧转转剧库升级**：新增 **「上线时间」** 筛选（全部时间 / 近 7 天新剧 / 近 30 天新剧 / 近 90 天）、可视化搜索按钮与「刷新」按钮；修复在榜单下搜不到全库新剧的问题，有关键词或时间筛选时自动直查 9 万+ 全量剧库。

### V1.3.14
- **账号矩阵顶部新增「批量登录」按钮**：支持勾选批量或一键登录全部待获取/失效账号，自动过 2FA 及多语言「疑似自动化行为（Dismiss / Ignorer）」警告、Cookie 同意、信任设备、GDPR 等拦截弹窗并回写正常 CK。
- **剪辑两段式流水线并行加速**：前一部剧渲染的同时下一部剧提前跑 Whisper 转写与大模型规划，大幅缩短批量剪辑总耗时。
- **协议建页兼容 Facebook 新/旧两版建页接口**：补齐 `av` 参数并内置双分类 ID（`2347428775505624` / `2700`），遇 `field_exception` 在协议内自动切换兼容分类重试。
- **全量补齐后台设置项生效逻辑**：打通「发布 → 并发路数（1~20 路）」、「模型接口 → 文案改写提示词」、「浏览器 → MCP 程序路径」读取与无头缺失自动降级有头启动，清理废弃的「采集专用环境」项。

### V1.3.14
- **帮助中心全面升级**：内置 6 步图文操作教程（支持大图预览）、`V0.0.1 ~ V1.3.14` 完整更新日志与 Bug 反馈提交。
- **打通「发布后成片处理（删除 / 归档 / 保留）」**：成片达最大复用次数且无待发排期后自动删除或跨盘符归档，并实时刷新剪辑库。
- **优化左侧导航栏与登录页布局**：恢复原图标与字号，将「AI助手」调整至「日志」上方；精简登录/注册页选项卡，仅在登录表单下方保留换绑入口。

### V1.3.14
- **实测抓包修复协议建页 `field_exception`（1675030）**，更新为新版 Digital creator 分类 ID 与建页入参。
- **远程 MCP 重登录兼容新版 React 2FA 验证页**，在浏览器内实时计算 RFC 6238 验证码自动填入并自动通过「信任此设备」。
- **矩阵编辑抽屉新增按需 2FA 实时验证码生成器**（RFC 6238 倒计时刷新 + 一键复制）。

### V1.3.14
- 新增登录页自助换绑本机、管理后台注册试用天数与换绑扣时配置、左侧栏 Bug 反馈（支持粘贴截图与日志）。
- AI 助手新增「补齐已有指纹浏览器账号凭据（保留原指纹与代理）」动作并默认开启安全操作自动执行。
- 剧集下载与 FFmpeg 拉流强制直连跳过系统代理；加固 Facebook Reels 发布 `start` 阶段错误识别与瞬时重试；新增全局 Release 崩溃日志记录。

### V0.0.1 → V1.3.14
- 完成 Tauri v2 + Vue 3 + Rust 全链路闭环：剧转转/BigSpy 采剧、Whisper + LLM + FFmpeg 批量拆剪、AliasMode 本地/远程 MCP 矩阵管理与自动建主页、Facebook Reels 纯协议自动排期发布、数据报表、AI 助手与在线自动更新体系。
