# 短剧出海（Reels Studio）— Facebook 短剧矩阵全自动运营桌面软件

> **当前最新版本：`V1.3.19`**（Windows x64 桌面安装包，内置在线自动更新）  
> 本仓库仅提供**最新安装程序与使用说明文档**，不含项目源码。

---




https://github.com/user-attachments/assets/62aa2bfb-b93f-4a75-8754-7dec48938e2e



## 快速下载安装

- **直接下载安装包**：[短剧出海_1.3.19_x64-setup.exe](./短剧出海_1.3.19_x64-setup.exe)
- **GitHub Releases 历史版本**：[查看全部 Releases](https://github.com/lichao199208/Short-drama-going-overseas/releases)
- **系统要求**：Windows 10 / 11（64 位），推荐配备 NVIDIA 显卡（自动启用 NVENC 硬件加速剪辑）

> [!TIP]
> 已安装旧版本的用户无需手动重装，打开软件后在左侧栏进入 **「设置 → 检查更新」** 即可一键自动升级到最新 `V1.3.19`。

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

## 版本更新日志（V0.0.1 → V1.3.19）

### V1.3.19（当前版本）
- **优化 AI 助手思考状态显示**：提问后实时展示动态思考气泡、分阶段提示与思考耗时，标题栏同步显示思考状态。
- **修复 AI 改写文案偶发丢失推广链接的问题**：改写前自动锁定保护所有推广链接，改写后原样还原。
- **全新升级内置操作视频教程**：覆盖前置中转、Muse/API、浏览环境、剧转转采剧剪辑、AI 助手导代理导号、新号 120 分钟冷却建页与排期发布全流程，支持 8 章节快速跳转。

### V1.3.18
- **Muse.ai 纯 Rust Noise_XX 协议直连 + 按业务独立分窗口**：零无头浏览器、秒级响应 + 内置隔离 WebView2 登录窗；AI 智能助手 / 发布文案改写 / 建主页名字简介 / 剪辑规划各自使用独立聊天窗口，彻底不串上下文。
- **无头浏览器强制静音**：后台无头养号、体检与无头发布全程静音，不再发出视频声音。
- **运行日志与发布管理点击一键复制**：运行日志新增「窗口 / 账号」列支持检索与点击复制；发布管理「主页 / 环境」列支持分别悬停点击复制主页名与环境名。
- **修复 ixBrowser 体检偶发 code 1004**：移除不兼容启动参数，遇到 1004 自动清理残留窗口并重试。
- **一键托管新增「按条件自动选剧采集」**：免手填剧单，支持按容易出单榜 / 高收益爆款榜 / 全库条件（上架天数、制作类型、语种、剧场、关键词）自动采剧入库。
- **系统设置与全局弹窗 UI 规范化**：优化设置页 Muse / 生图 / Whisper / MCP 卡片布局，统一全局 Modal 与 Drawer 视觉规范。

### V1.3.17
- **修复 ixBrowser 新号登录「Sign in as」原生遮罩弹窗**：启动参数与新环境默认禁用 Credential Management / Passkey 弹窗，并在登录页自动拦截与关闭。
- **彻底修复内置前置中转把静态 IP 替换为 127.0.0.1 未还原的问题**：未纳入本地代理池的 ixBrowser 原生 proxy_id 环境不再覆写；启动失败、关窗或关闭中转开关时无条件还原真实静态代理。
- **新增 Muse.ai 账号免 API Key 接入（设置 → 模型接口）**：一键弹窗登录保存登录态，支持一键设为文字大模型（AI 助手/剪辑/文案）与图片模型（建主页头像/封面），并支持一键打开 Muse 实时语音通话。
- **升级 AI 助手语音通话与听写体验**：修复回复后不续听、新增离线 Whisper 自动静音检测（VAD）、开启持续听写不截断、提速播报（1.24x）且含 `#`/特殊符号直接文字回复。
- **补全软件内帮助中心 V1.3.9 ~ V1.3.17 完整更新日志**。

### V1.3.16
- **矩阵实时浏览器运行状态**：自动区分「无头启动」与「浏览器启动」，并同步识别在 ixBrowser 客户端中手动打开的浏览器窗口。
- **AI 助手批量导代理 / 导账号 + TXT 文档识别**：支持直接粘贴或拖放/上传 TXT 文档，导账号前自动确认「一个 IP 绑几个环境」再执行。
- **AI 助手语音转文字与免提语音通话**：支持实时语音输入与本地 Whisper 离线降级，语音通话自动聆听、自动发送并语音播报回复。
- **AI 助手直控指纹浏览器 + 外部 MCP 服务器接入**：支持直接打开/关闭环境、批量测代理、打开本机目录，并在设置 → AI 页接入外部 HTTP JSON-RPC MCP 服务。

### V1.3.15
- **优化新号自动登录恢复与多点多看深度真人养号**：首次登录根路径异常自动重开 facebook.com 干净重登触发 2FA；登录后依次首页、Reels 5 条、Watch、通知/好友/主页/小组互动养号。
- **ixBrowser 免开浏览器直读 Cookie 与真实指纹同步**；矩阵页点击环境名/ID 一键复制。

### V1.3.14
- **修复手动打开 ixBrowser 登录代理还原时机**：延迟至窗口关闭后再还原真实静态代理；创建环境后显式持久化 Cookie；非 AliasMode 跳过本地 MCP 路径校验。

### V1.3.13
- **内置前置中转自动还原真实静态代理**：ixBrowser 启动/关闭环境后自动写回真实住宅代理，避免残留 127.0.0.1；默认站点 site_id 调整为 1（facebook.com）。

### V1.3.12
- **发布提速与稳定性加固**：AI 文案改写与 Facebook 视频分片上传改为并行执行；SOCKS5 握手重试升级为 5 次指数退避。

### V1.3.11
- **ixBrowser 置顶为默认指纹浏览器**，修复未保存草稿状态下刷新分组/标签列表并透出真实错误提示。

### V1.3.10
- **完整接入 ixBrowser 指纹浏览器适配器**（分组/标签筛选同步、自动建环境、代理与 Cookie 同步），首次引导页默认支持 ixBrowser。

### V1.3.9
- **批量定时发布支持协议 / 无头 / 有头三模式切换**，剧库支持批量导入本地文件夹，AI 助手升级为全量设置可控 + 运行诊断助手。

### V1.3.8
- **矩阵编辑抽屉新增只读邮箱展示**，剪辑工坊列表增加分页，帮助中心补全完整历史更新日志。

### V0.0.1 → V1.3.7
- 完成 Tauri v2 + Vue 3 + Rust 全链路闭环：剧转转/BigSpy 采剧、Whisper + LLM + FFmpeg 批量拆剪、多指纹浏览器矩阵管理与自动建主页、Facebook Reels 纯协议自动排期发布、数据报表、AI 助手与在线自动更新体系。
