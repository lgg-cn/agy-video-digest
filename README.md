# 📺 agy-video-digest（视频情报台）

专为 **Antigravity** 打造的 **B站 + YouTube 高信噪比视频情报插件**。
零第三方 Python 依赖（纯标准库），内置可视化 **MCP App 交互面板（📺 视频情报台）**、**24 个预设 + 任意自定义兴趣标签**、**B站 UP主直接订阅**、**干货密度打分防标题党过滤**、**隔天娱乐冷却防沉迷**、**每条 ~100 字速览与按需深化（含热评）**，并可选联动口语练习。

---

## 为什么做这个插件？

平时刷视频信息密度太低，光看热门榜容易刷到标题党、培训班引流和重复内容；而真正值得看的 AI 教程、系统架构讲解、趣味硬核科普和优质外语内容又散落在 B站和 YouTube 各个角落。

`agy-video-digest` 把「刷视频」变成每天一份克制、高密度的情报简报：

- **双平台广撒网**：30 个实测可用的 YouTube 中/英/日 RSS 频道 + B站 14 条 AI 搜索词 + 7 条高质感娱乐搜索词 + 6 个默认优质 UP主 + 9 大娱乐分区 + 热门前 50 与实时热搜词。
- **拒绝纯按播放量排序**：综合 **收藏率 / 投币率 / 点赞率**、**黄金时长**、**时效性** 进行干货密度打分，并在高分窗口里加权抽样探索。
- **自动去噪与防标题党**：屏蔽 Adobe Illustrator 平面设计误命中、培训班引流 / 破解安装包 SEO 垃圾标题与超 1 年老旧复读内容。
- **自定义兴趣标签系统**：内置 **24 个预设标签**（AI与技术 / 学习与视野 / 娱乐与兴趣），可一键开关、设 **⭐ 重点加权**、添加任意自定义标签，或点 **🎯** 按单个标签专刷一轮。
- **B站 UP主直订**：输入 UP主昵称即可订阅其最新投稿，无需登录 Cookie 或配置复杂签名。
- **克制防沉迷配额**：默认每天 `AI学习 4 条` + `热门 2 条`，`娱乐 2 条` 自动按 `Asia/Shanghai` 自然日**每 2 天推一次**（支持随时说「补推娱乐」手动突破）。
- **100 字速览 + 按需深化**：每条总结控制在 100 字左右并编号；想深挖哪条就点「深化拆解」或回复 `深化第X条`，自动抓取完整简介、分P章节与 B站热评。
- **可视化交互面板 `📺 视频情报台`**：基于 Antigravity MCP Apps 原生渲染，适配深浅色主题，支持在侧边栏直接点选标签、浏览卡片、打开视频、增删 UP主与调整设置。
- **可选口语素材联动**：自动把每期简报存入本地 `tutor_topics` 对话素材库；提供 `auto` / `detailed` / `off` 三档 `tutor_mode`，没装语音口语插件的用户也能开箱即用或一键关闭。

---

## 一键安装

**[点此直接下载 video-digest-2.0.0.zip](https://github.com/lgg-cn/agy-video-digest/releases/download/v2.0.0/video-digest-2.0.0.zip)**

**前置要求**：Python 3.8+、Antigravity 桌面端（插件通过内置 Node 启动 `scripts/start.mjs`，无需额外安装 npm 或 pip 包）。

1. 下载最新 Release 的 `video-digest-2.0.0.zip` 并解压。
2. 运行安装脚本：
   - **Windows**：双击 `install.bat`
   - **macOS / Linux**：在解压目录终端执行 `sh install.sh`
3. 安装位置为 `~/.gemini/config/plugins/video-digest`。
4. 在 Antigravity 的「Customizations → Installed」确认启用 **Video Digest**（必要时刷新 MCP Servers 或重启客户端）。

> 卸载时运行 `uninstall.bat` / `sh uninstall.sh`，本地数据 `~/.gemini/video-digest-data` 会保留。

---

## 怎么用？

### 方式一：打开可视化面板 `📺 视频情报台`
- 在对话中说：**「打开视频情报台」**，或在侧边栏 `+` 菜单 / 左侧全局入口点击 **`📺 视频情报台`**。
- 四个标签页：
  - **🏷️ 兴趣标签**：开关预设标签、添加自定义标签、点 `★` 重点加权、点 `🎯` 按该标签专刷。
  - **📺 最新简报**：按期数查看视频卡片，一键打开原视频、深化拆解、练英语/日语或补推娱乐。
  - **📡 订阅源库**：筛选、搜索、新增或移除 **B站 UP主（昵称）**、**YouTube 频道（`UC...` ID）** 与 **B站搜索词**。
  - **⚙️ 配额与设置**：调整各板块条数、娱乐冷却天数、摘要字数、去重窗口和 `tutor_mode`（`auto` / `detailed` / `off`）。

### 方式二：直接聊天触发
- `帮我刷一轮今日视频简报`
- `按标签「猫咪 & 萌宠治愈」专刷一轮视频`
- `补推 2 条轻松娱乐视频`
- `深化第 2 条视频`
- `新增一个 B站 UP主 影视飓风`
- `把娱乐推送改成每 3 天一次`
- `把口语联动模式改成 off`
- `用第 1 条视频素材练英语口语` / `从素材库挑一条练日语`

---

## 内置精选 YouTube 频道（30 个 · 已实测 RSS 可用）

- **AI / CS / 学习（EN）**：Two Minute Papers、Fireship、AI Explained、Matt Wolfe、Matthew Berman、NetworkChuck、Tina Huang、3Blue1Brown、Veritasium、Ali Abdaal、Computerphile、ByteByteGo、Branch Education、Welch Labs、Google DeepMind、TED-Ed
- **AI / 学习（JA）**：PIVOT 公式チャンネル、中田敦彦のYouTube大学、マコなり社長、ゆる言語学ラジオ
- **高质感娱乐 & 趣味工程**：Kurzgesagt、Game Maker's Toolkit、Stuff Made Here、Technology Connections、CGP Grey、Mark Rober、LEMMiNO、QuizKnock（JA）
- **热门科技视野**：Marques Brownlee、Cleo Abram

*(默认还内置了 6 位 B站高质感 UP主：程序员鱼皮、秋芝2046、硬件茶谈、芳斯塔芙、毕导、影视飓风，可在面板随时增删。)*

---

## 本地数据与隐私

所有数据均保存在用户本机，不上传任何第三方服务器：

```text
~/.gemini/video-digest-data/
├── video_digest.db          # 标签、订阅源、偏好设置、30天去重与口语素材库
└── digests/
    └── YYYY-MM-DD_run1.md   # 每期简报自动生成的 Markdown 存档
```

可通过环境变量 `VIDEO_DIGEST_DATA_DIR` 自定义数据目录。

---

## MCP 工具清单

| 工具名 | 说明 |
| --- | --- |
| `open_dashboard` | 打开交互式 MCP App 面板 `📺 视频情报台` |
| `fetch_digest_batch` | 抓取、过滤、标签加权、去重并保存一轮视频候选 |
| `save_digest_summary` | 保存约 100 字摘要、口语引子并生成 Markdown 存档 |
| `deep_dive_video` | 深化展开指定视频（完整简介、分P章节、B站热评与关联视频） |
| `manage_tags` | 增删、开关、星标加权或重置自定义/预设兴趣标签 |
| `manage_sources` | 管理 B站 UP主、YouTube 频道与 B站搜索词 |
| `get_or_update_preferences` | 读写配额、娱乐冷却间隔、字数目标与 `tutor_mode` |
| `get_tutor_topics` | 查询口语对话素材库 |
| `get_digest_history` | 查看历史简报期数与存档路径 |

---

## 致谢与许可

- 感谢社区插件 [agy-meme](https://github.com/Aster-Sirius-gemigemi/agy-meme) 提供跨平台 `start.mjs` 启动器与一键安装脚本参考。
- 本项目采用 [MIT License](./LICENSE) 开源。
