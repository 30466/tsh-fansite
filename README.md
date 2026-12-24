# SNH48 谭思慧应援存档站

<p align="center">
  <a href="https://tsh.abm48.com/">
    <img src="https://img.shields.io/badge/Live-访问网站-ff6b81?style=for-the-badge&logo=safari" alt="访问网站">
  </a>
  <a href="https://tools.abm48.com/">
    <img src="https://img.shields.io/badge/Tools-工具箱-409EFF?style=for-the-badge" alt="工具箱">
  </a>
</p>

这是为 **SNH48 成员谭思慧** 建立的个人应援存档站，集中整理直播唱歌切片、非唱歌类视频切片、口袋48录播、B站、微博、抖音与小红书安利内容以及成员资料。

网站同时支持 PWA，可通过兼容浏览器安装到手机主屏幕或电脑桌面。

## 页面预览

### 唱歌切片与口袋48

| 唱歌切片列表 | 口袋48录播回放 |
| :---: | :---: |
| <img src="screenshots/home.jpg" width="560" alt="唱歌切片列表" /> | <img src="screenshots/replay.jpg" width="560" alt="口袋48录播回放日历" /> |

| 视频切片记录 | 切片本与视频切片上传 |
| :---: | :---: |
| <img src="screenshots/video-clips.jpg" width="560" alt="视频切片记录" /> | <img src="screenshots/upload.jpg" width="560" alt="切片本与视频切片上传" /> |

### 安利

| B站安利 | 微博安利 |
| :---: | :---: |
| <img src="screenshots/recommend-bilibili.jpg" width="560" alt="B站安利" /> | <img src="screenshots/recommend-weibo.jpg" width="560" alt="微博安利" /> |

### 资料与说明

| 成员简介 | 关于本站 |
| :---: | :---: |
| <img src="screenshots/profile.jpg" width="560" alt="谭思慧成员简介" /> | <img src="screenshots/about.jpg" width="560" alt="关于本站" /> |

## 页面与功能

### 唱歌切片记录 `/`

- 从唱歌切片本生成可检索的歌曲归档，支持按歌名或日期搜索。
- 提供切片列表、日期卡片和日历三种浏览方式；README 仅展示主要的切片列表界面。
- 支持查看或下载原始切片本，并将当前筛选结果批量打包为 ZIP。
- “听歌”会搜索 [小偶像音乐网站](https://abm48.com/) 中的歌曲，并通过全局迷你播放器播放。
- “一键剪切”可按记录的起止时间从对应口袋48录播中生成视频或音频，支持选择输出格式、下载并发和弹幕压制。

### 口袋48录播回放 `/replay`

- 从口袋48接口读取谭思慧的录播记录，并按北京时间自然日归档。
- 小台历默认列出最近一天的录播，注意事项可展开，支持切换年月、跳转到最早或最新日期和加载全部录播。
- 选择录播后进入播放器与信息面板的分栏界面，使用 ArtPlayer 和 hls.js 播放 HLS 视频。
- 支持口袋48 LRC 弹幕叠加、弹幕时间轴跟随、点击弹幕跳转播放位置。
- 右侧面板可查看录播详情、下载封面或弹幕，并导入切片本批量剪切。

### 视频切片记录 `/videoclip`

- 记录重大发表、有趣片段等非唱歌类视频切片。
- 支持按标题或日期检索，并根据录播时间和片段起止点一键剪切。
- 与唱歌切片共用 FFmpeg WebAssembly、TS 分片下载及可选弹幕压制能力。

### 安利 `/recommend`

页面默认显示 B站，可在顶部切换至微博、抖音和小红书。四个平台保持独立页面和业务逻辑，顶部同时显示当前平台合并数据的更新时间。

#### B站

- 从固定UP主列表中展示与谭思慧相关的视频。
- “谭思慧在此”单独位于第一行并保留全部视频，其他UP主从第二行开始。
- 支持账号筛选、精确/模糊检索、热门词、发布时间及播放互动数据排序。
- 搜索范围包括标题、简介和分P标题；命中分P时可直接跳转到对应分P。

#### 微博

- 展示谭思慧本人、官方账号以及粉丝产出和资料账号的微博。
- `DongganCR`、`CGT48-谭思慧` 单独位于第一行并全量保留（包括转发），其他账号仅保留正文含“谭思慧超话”的原创微博，并排除转发帖。
- 支持正文和用户搜索，以及发布时间、点赞、评论和转发排序。
- 热门检索侧重返图、直拍、focus、搬运、抖音、小红书和口袋等微博常见内容。

#### 抖音

- 「maozimao」（原名「帽子小孩」）和「谭思慧在这」的作品全量保留。CGT48、BEJ48、CKG48、GNZ48 和 SNH48 仅保留标题、描述、标签或 @ 提及中含有「谭思慧」的作品。
- 支持账号筛选、标题/描述/标签的精确或模糊检索，以及发布时间、点赞、收藏、评论和分享的升降序排列。
- 卡片展示完整发布时间、作品正文、标签和互动数据，不依赖封面图片。

#### 小红书

- 按小红书号 `819540154` 收录谭思慧账号发布的全部公开作品，不做关键词筛选，也不依赖额外的账号 TXT 映射。
- 支持标题、描述、标签和账号的精确或模糊检索，以及发布时间、点赞、收藏、评论和分享的升降序排列。
- 数据来自 `rednote-core` 导出的账号 JSON，卡片展示媒体类型、完整发布时间和互动数据。

### 成员简介 `/profile`

- 通过 [abm48.com](https://abm48.com/) 的公开接口加载成员资料。
- 展示头像、团体与队伍、期数、Catch Phrase、详细资料、经历和总选排名。
- 支持全身照、历史队服照和公式照预览，并提供成员档案网站与 APP 入口。

### 上传后台 `/upload`

- 管理员可批量上传唱歌切片本，由服务端校验并更新数据。
- 支持填写名称、起止时间并选择口袋48录播，提交非唱歌类视频切片记录。
- 上传接口为 `/upload.php`，本地开发时默认代理到 `http://localhost:8080`。

### 关于 `/about`

- 说明网站用途，以及 B站、微博、抖音和小红书安利数据的收录与筛选方式。
- 提供维护者联系方式、个人主页以及同类应援站定制说明。

## 全局能力

- **迷你音乐播放器**：单例播放状态，支持上一首、下一首、暂停、列表循环、单曲循环和随机播放。
- **浏览器端剪切**：按目标时间范围下载 HLS TS 分片，在浏览器内通过 FFmpeg WASM 剪切，无需先下载完整录播。
- **弹幕压制**：视频剪切时可将口袋48弹幕渲染进画面，支持显示时长、最大数量和编码预设。
- **总选业务与 APP 入口**：所有页面提供浮动入口，展示直播公告、业务图片及 PWA 安装说明。
- **响应式布局**：导航、日历、播放器、筛选栏和卡片列表均适配移动端。

## 技术栈

- Vue 3 Composition API
- Vue Router 4
- Vite 7
- Element Plus
- ArtPlayer、hls.js、artplayer-plugin-danmuku
- `@ffmpeg/ffmpeg`、`@ffmpeg/util`
- JSZip
- vite-plugin-pwa

## 项目结构

```text
src/
├── api/                    # 口袋48请求与代理地址处理
├── components/             # 播放器、录播日历、弹幕、剪切和全局浮层
├── composables/            # 音乐播放、录播数据、FFmpeg、弹幕压制逻辑
├── utils/                  # LRC弹幕解析等工具
├── views/
│   ├── Home.vue            # 唱歌切片记录
│   ├── Replay.vue          # 录播日历与播放器
│   ├── VideoClip.vue       # 非唱歌类视频切片
│   ├── Recommend.vue       # 安利平台切换
│   ├── Bilibili.vue        # 独立B站安利业务
│   ├── Weibo.vue           # 独立微博安利业务
│   ├── Douyin.vue          # 独立抖音安利业务
│   ├── Rednote.vue         # 独立小红书安利业务
│   ├── Profile.vue         # 成员简介
│   ├── Upload.vue          # 上传后台
│   └── About.vue           # 关于本站
├── App.vue                 # 全局导航、播放器和浮动入口
└── router/index.js         # 页面路由

scripts/
├── gen-data.js             # 根据本地切片源数据生成前端 JSON
├── merge-bilibili.js       # 合并 bili-core 抓取的 B 站数据
├── merge-weibo.js          # 合并 weibo-core 抓取的微博数据
├── merge-douyin.js         # 合并 douyin-downloader 抓取的抖音数据
├── merge-rednote.js        # 按小红书号合并 rednote-core 导出的 JSON
├── generate-icons.py       # 根据背景图生成 PWA 图标
└── txt_source/             # 唱歌切片源数据（本地维护）
```

## 数据

前端使用的主要数据文件位于 `public/data/`：

| 文件 | 用途 |
|---|---|
| `songs.json` | 唱歌切片记录 |
| `videoclips.json` | 非唱歌类视频切片记录 |
| `bilibili-merged.json` | 合并并筛选后的B站视频 |
| `weibo-merged.json` | 合并并筛选后的微博 |
| `douyin-merged.json` | 合并并按账号规则筛选后的抖音作品 |
| `rednote-merged.json` | 按小红书号合并后的账号作品 |

抓取原始数据和生成后的 JSON 不提交到 Git；`scripts/merge-bilibili.js`、`scripts/merge-weibo.js`、`scripts/merge-douyin.js` 和 `scripts/merge-rednote.js` 已纳入 Git，分别从本地爬虫项目读取结果并生成前端 JSON。脚本中的 `bili-core`、`weibo-core`、`douyin-downloader` 和 `rednote-core` 路径是维护者本机路径，其他使用者需要按自己的目录结构修改。

### 时间契约

- 微博 `createdAt` 是带时区的 UTC ISO 绝对时刻，B站 `created` 和抖音 `create_time` 是 Unix 秒时间戳，口袋48 `ctime` 是 Unix 毫秒时间戳；小红书 `published_at` 是 `rednote-core` 导出的北京时间文本。
- 页面把各平台的绝对时间统一转换为 `Asia/Shanghai`；小红书已经导出为北京时间文本，直接显示。`generatedAt`、`generated_at`、`createdAt` 等生成或创建时刻继续使用 UTC ISO，不参与日期归档。
- `songs.json` 的 `date`、`videoclips.json` 的 `replayDate` 和录播日历分组都使用北京时间自然日，以北京时间 `00:00` 为日期边界。
- 切片文件名中的日期时间被视为北京时间文字；`songs.json` 保持原有字段结构，由文件名前缀直接生成 `date` 和 `broadcastTime`。
- 视频切片继续由上传表单直接写入 `videoclips.json`，保持原有 `broadcastTime`、`replayDate` 和 `liveId` 等字段，不要求额外的绝对时间字段。

### 数据来源与开源协议

- [bili-core](https://github.com/30466/bili-core)：负责 B 站视频列表、视频详情、分 P 和合集元数据的抓取与导出。
- [weibo-core](https://github.com/30466/weibo-core)：负责微博账号帖子、正文详情和媒体元数据的抓取与导出。
- [douyin-downloader](https://github.com/30466/douyin-downloader)：负责抖音账号作品、标签和互动数据的抓取与导出。
- [rednote-core](https://github.com/30466/rednote-core)：负责小红书账号作品、正文、标签、发布时间和互动数据的抓取与导出。

`bili-core` 与 `weibo-core` 使用 **AGPL-3.0-or-later**，`douyin-downloader` 使用 **MIT License**，`rednote-core` 使用 **GPL-3.0**。使用、修改或分发时应分别遵循对应仓库的 `LICENSE`，保留必要的版权、许可证和来源说明，并在适用时提供相应源码。

其他动态数据来自：

- 口袋48 API：录播列表、录播详情、播放流、封面和弹幕。
- abm48.com API：成员资料、总选排名、歌曲搜索、歌曲详情和音频流。
- `/upload.php`：唱歌切片本与视频切片记录上传。

## 本地开发

```bash
npm install
npm run dev
```

生产构建：

```bash
npm run build
npm run preview
```

生成或同步本地数据：

```bash
npm run gen
npm run sync-bili
npm run sync-weibo
npm run sync-douyin
npm run sync-rednote
```

`public/data/` 已被 Git 忽略。重新生成的 `songs.json` 需要单独上传；视频切片仍沿用原有 JSON 结构，不需要迁移。

时间测试与只读日期审计：

```bash
npm test
npm run audit:dates
```

> 四个 `sync-*` 命令使用仓库中的合并脚本，并依赖本地 `bili-core`、`weibo-core`、`douyin-downloader` 和 `rednote-core` 数据目录；首次使用前请按上文说明修改脚本中的本机路径。生成的 `public/data/` 仍属于本地运行数据，不提交到 Git。

开发服务器代理：

| 前端路径 | 目标 | 用途 |
|---|---|---|
| `/pocketapi/*` | `pocketapi.48.cn` | 口袋48录播接口 |
| `/cdn/*` | `idol-vod.48.cn` | M3U8与TS视频分片 |
| `/source48/*` | `source.48.cn` | 封面与弹幕文件 |
| `/api/*` | `abm48.com` | 成员资料与音乐接口 |
| `/upload.php` | `localhost:8080` | 本地上传服务 |

## 剪切流程

```text
切片记录或用户导入的切片本
  → 查找对应口袋48录播
  → 获取并解析 M3U8
  → 计算覆盖目标时间的 TS 分片
  → 并发下载并在内存中拼接
  → FFmpeg WASM 无损流拷贝或回退重编码
  → 可选弹幕压制
  → 浏览器下载结果
```

录播列表、详情、播放清单或媒体分片首次确认 `HTTP 478` 时立即弹窗，点击“知道了”后关闭。播放器会停止加载出错的媒体。源文件可能已损坏或移除。

## 核心实现逻辑

### 一键剪切与批量剪切

三个剪切入口共用同一底层流程：首页和视频切片页先根据记录定位对应录播，录播页则直接使用当前播放地址；批量剪切只是一次处理多组起止时间。

```text
定位录播并获取 M3U8
  → 解析并选择目标时间附近的 TS 分片
  → Worker Pool 并发下载并按原顺序拼接
  → FFmpeg WASM 精确剪切
  → 浏览器下载结果
```

每个 TS 分片最多重试 5 次。前两次使用 CDN 直连，后续通过 `Promise.any` 让直连与代理竞速。FFmpeg 优先尝试 `-c copy` 无损流拷贝，失败时视频回退到 `libx264 + AAC`，音频按目标格式重新编码；实例失效后会自动重建。

剪切时可以选择弹幕压制。系统解析口袋48 LRC 弹幕、缓存中文字体、按时间和轨道生成 `drawtext` 滤镜，再用 `libx264` 重编码；片段没有弹幕或弹幕处理失败时仍会继续普通剪切。

### 录播播放器

`ReplayPlayer.vue` 使用 ArtPlayer 和 hls.js。播放器先通过 `/cdn` 代理获取 M3U8 文本，再把其中的 TS 地址改写为 `idol-vod.48.cn` 直连地址并生成 Blob URL：

```text
代理获取 M3U8 → 重写 TS 地址 → hls.js 加载 Blob URL → CDN 直连播放分片
```

这样既能取得受来源限制的 M3U8，又不会让全部视频分片经过代理。播放器支持网络与媒体错误恢复、桌面/移动端不同控制项、滚动弹幕和弹幕时间轴跳转。选择录播后，右侧面板提供录播信息、批量剪切和弹幕三个功能区。

台历按成员核对在播状态。蓝色表示录播，红色表示视频直播，绿色表示电台。点击在播标记或开播日下方的场次即可观看直播或收听电台。游客直播暂无实时弹幕。在播状态与录播条目分开计算。

在「弹幕」标签中，可以按用户名或内容搜索。手动滚动或搜索后，列表保持自由浏览。点击某条弹幕可跳到对应时间并保留播放或暂停状态。点击准星「回到当前」会清空筛选，恢复跟随播放。

### 录播数据与音乐播放器

录播列表首次只加载一页，需要时再翻页加载全部记录；`liveId` 用于去重。系统把 `ctime` 显式转换为北京时间，并直接使用转换后的自然日期进行日历分组，不依赖浏览器本地时区。`getLiveOne` 补充播放流、封面、弹幕和主播信息等完整字段，关键请求均带重试。

全局音乐播放器由模块级唯一 `Audio` 实例管理，搜索结果、底部播放条和详情面板共享播放列表与进度，支持列表循环、单曲循环、随机播放和错误自动跳过。

## 相关项目

- [本项目源代码](https://github.com/30466/tsh-fansite)
- [Bilibili 抓取与导出工具 bili-core](https://github.com/30466/bili-core)
- [微博抓取与导出工具 weibo-core](https://github.com/30466/weibo-core)
- [抖音抓取与导出工具 douyin-downloader](https://github.com/30466/douyin-downloader)
- [小红书抓取与导出工具 rednote-core](https://github.com/30466/rednote-core)
- [谭思慧应援存档站](https://tsh.abm48.com/)
- [小偶像音乐网站](https://abm48.com/)
- [个人工具站](https://tools.abm48.com/)
- [口袋48历史记录搜索](https://msg48.org/)

## 致谢

感谢谭思慧每天带来的动听歌声，也感谢持续整理录播、切片、返图和安利内容的各位老师。


合并 B站、微博、抖音、小红书数据时，每个账号只读取保存时间最新的一份 JSON 快照，避免重复计数或混入旧统计。同毫秒重名文件按追加序号比较；兼容无时间后缀的旧文件（优先内部导出时间，缺失时使用修改时间）。源数据和历史快照保持不变。运行 `npm run test:snapshots` 可验证选择规则。

### 谭思慧站内播放与工具箱后端

访客在谭思慧站的 /replay 台历点击「观看」或「收听」后，直接在本站播放器观看。页面不会跳转到工具箱，也不嵌入工具箱页面。点击「返回日历」仍回到本站台历。录播回放、批量剪切和 PHP 上传保持原有流程。

1. 本站 src/components/LivePreview.vue 向同域 `POST /p48-live/{liveId}/start` 发起请求，只传场次 ID。
2. 工具箱 tools-site/server/live.js 核验公开在播场次，启动或复用 FFmpeg，返回相对路径 `source`。本站播放器读取该路径的 HLS 清单和后续分片。直播和电台共用这条链路，游客暂无实时弹幕。
3. 只在工具箱维护转流代码和安装系统 FFmpeg。本站不需要运行第二套 Node 后端。若台历显示在播但无法播放，先检查启动请求以及后续清单和分片是否都到达工具箱。返回 HTML 通常表示请求落入了前端页面回退规则。

直播与电台共用工具箱的 5 个 FFmpeg 转流进程，每场最多 10 个播放页面，两站合并计数。同场只用一个进程，进程满时还可加入有空位的已有场次。新场次超限返回 503（ROOMS_FULL），本场满员返回 429（VIEWERS_FULL）。两站均弹窗提示，关闭后可手动重试。录播不占名额。

每个播放页通过同域启动接口取得独立的 source 和 leave 路径。代理须保留路径、Cookie、Set-Cookie 和错误 JSON，不要缓存清单或分片。离开播放器时 POST 到 leave 释放名额；异常断线后 30 秒无清单或分片请求，名额自动失效。空闲转流约 65～70 秒后回收。请同步更新两站前端和工具箱后端，只运行一个工具箱 Node 实例。

#### 本地与生产配置

本地启动工具箱 server 目录的 Node 服务一次即可。两站的 Vite 都把 /p48-live/ 转到 127.0.0.1:3099。谭思慧站无需另装后端，保留 PHP 上传接口。生产环境两站与工具箱服务在同一主机时，在两个域名各自的 Nginx server 块中加入以下配置（不要把 proxy_pass 改为带尾斜杠的地址）。

```nginx
location ^~ /p48-live/ {
    proxy_pass http://127.0.0.1:3099;
    proxy_read_timeout 75s;
    proxy_buffering off;
}
```

只运行一个工具箱 Node 实例，同一 liveId 的启动、清单和分片均须到达该实例。不同机器部署时将回环地址替换为同一受保护的内网服务地址。开播后两站同时打开同一场次，检查只有一个对应的 FFmpeg 进程，退出一站后另一站仍能播放。只有上传静态文件无法提供转流。上线前核实整机并发控制和出口带宽。
