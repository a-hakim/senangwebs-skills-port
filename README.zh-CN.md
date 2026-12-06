---
name: senangwebs
description: Entry-point skill for the SenangWebs family of 26 vanilla JavaScript UI libraries (senangwebs-animations through senangwebs-zero, globals SWA–SWZ, data-swa-* through data-swz-* attributes). Use it whenever you build with, debug, or change any senangwebs-* package. It tells you which library fits a task and links to that library's own SKILLS.md.
---

# SenangWebs Skills

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> 本译文由机器辅助翻译。[英文 README](README.md) 是权威参考。代码示例和 API 标识符保持原样。

这就是所有SenangWebs图书馆的主要技能. 它不重复API细节. 它帮助你选择合适的图书馆,然后将你送到该图书馆自己的`SKILLS.md`,这是权威的参考.

<a id="how-to-use-this-skill"></a>
## 如何使用这种技能

1. **找一个图书馆.** 使用包装名称 (`senangwebs-*`),全球 (`SWM`, `SWN`, ...),属性前 (`data-swm-*`),或CSS前 (`swm-`). 如果您从一个任务开始,请参阅 [根据任务选择](#choose-by-task).
2. **打开它 `SKILLS.md`** 在 [标签](#library-catalog). 只需要你需要的技能.
3. **追随你的技能.** 在不同于 [共同会议](#shared-conventions) 在下面,图书馆的 `SKILLS.md` 他赢了.

<a id="naming-scheme"></a>
## 命名方案

每个字母都有一个图书馆,每个前是`sw`加上图书馆名称的第一字母:

| 零件 | 模式 | 例子 (模型) |
|---|---|---|
| 包装/回复 | `senangwebs-<name>` | `senangwebs-modals` |
| 简称/全球 | `SW` +第一字母 | `SWM` |
| HTML属性 | `data-sw<letter>-*` | `data-swm-btn` |
| CSS类 | `sw<letter>-*` | `.swm-overlay` |
| DOM事件 | `sw<letter>:<event>` | `swn:open`, `swe:tick`, `swf:change` |
| 区分文件 | `dist/sw<letter>.js`, `.min.js`, `.css` | `dist/swm.js` |

在下列列例外: [已知奇怪](#known-quirks).

<a id="library-catalog"></a>
## 图书馆目录

每一个 **技能** 连接到该图书馆的电话 `SKILLS.md` 在GitHub上.

| 关键 | 库 | 进入 / 全球 | 用它来 | 技能 |
|---|---|---|---|---|
| A | 动画 | `SWA.init()` | 使用数据属性来动画元素随着它们滚动到视图 | [技能.md](https://github.com/a-hakim/senangwebs-animations/blob/main/SKILLS.md) |
| B | 购买 | `SWB.refresh()` | 一家WhatsApp商店:产品目录,货车,过,多家商店,收银 | [技能.md](https://github.com/a-hakim/senangwebs-buy/blob/main/SKILLS.md) |
| C | 聊天机器 | `new SWC.SenangWebsChatbot()` | 通过OpenRouter兼容的人工智能,或两者都回答的网站聊天机 | [技能.md](https://github.com/a-hakim/senangwebs-chatbot/blob/main/SKILLS.md) |
| D | 甲板 | `new SWD()` | 从HTML,Markdown或JSON的幻灯片演示,含有主题,过渡和出口 | [技能.md](https://github.com/a-hakim/senangwebs-deck/blob/master/SKILLS.md) |
| E | 时代 | `new SWE()` | 倒计到日期,持续时间和现场时钟 | [技能.md](https://github.com/a-hakim/senangwebs-epoch/blob/main/SKILLS.md) |
| F | 框架 | `new SWF()` | 一个容易触摸的 carousel/slider 有自动播放和断分点 | [技能.md](https://github.com/a-hakim/senangwebs-frame/blob/main/SKILLS.md) |
| G | 画廊 | `new SWG()` | 一个可访问的图像灯盒, keyboard/swipe 航行 | [技能.md](https://github.com/a-hakim/senangwebs-gallery/blob/main/SKILLS.md) |
| H | 羊群 | `new SWH()` | 一个按需加载 iframes 页面并记住开放的 tabb 管理器 | [技能.md](https://github.com/a-hakim/senangwebs-herd/blob/master/SKILLS.md) |
| I | 指数 | `new SWI()` | 从JSON构建的可搜索,页面化HTML列表 | [技能.md](https://github.com/a-hakim/senangwebs-index/blob/master/SKILLS.md) |
| J | 子 | `SWJ.init()` | 按键复制 copied/failed 的反 | [技能.md](https://github.com/a-hakim/senangwebs-jot/blob/main/SKILLS.md) |
| K | 炉 | `new SWK()` | 基于3d.js (形状,转换,出口到 GLTF/GLB/STL) | [技能.md](https://github.com/a-hakim/senangwebs-kiln/blob/master/SKILLS.md) |
| L | 装载 | 只有自动启动 | 全页装载屏幕 (旋转器,脉冲或图像) | [技能.md](https://github.com/a-hakim/senangwebs_loading/blob/main/SKILLS.md) |
| M | 机型 | `SWM.createModal()` | 模态对话,包含自己的内容,定义在标记或JS中 | [技能.md](https://github.com/a-hakim/senangwebs-modals/blob/main/SKILLS.md) |
| N | 通知 | `new SWN()` | 基于承诺的警报,确认和提示对话,喝酒和排队 | [技能.md](https://github.com/a-hakim/senangwebs-notices/blob/main/SKILLS.md) |
| O | 一个 | `new SWO()` | 一个可以嵌入的直播 HTML/CSS/JS 有沙盒预览和控制台的编辑器 | [技能.md](https://github.com/a-hakim/senangwebs-one/blob/master/SKILLS.md) |
| P | 图书馆 | `new SWP()` | 一个浏览器图像编辑器,有层次,混合模式,工具和过器 | [技能.md](https://github.com/a-hakim/senangwebs-photobooth/blob/master/SKILLS.md) |
| Q | 问卷 | `SWQ.init()` | 5个问题类型,3种反模式和计时器的问卷试题 | [技能.md](https://github.com/a-hakim/senangwebs-quiz/blob/main/SKILLS.md) |
| R | 滚动 | `new SWR()` | media子或短式垂直可滑动的传媒输 | [技能.md](https://github.com/a-hakim/senangwebs-roll/blob/master/SKILLS.md) |
| S | 故事 | `new SWS()` | 视觉小说:场景,角色和打字机对话 | [技能.md](https://github.com/a-hakim/senangwebs-story/blob/master/SKILLS.md) |
| T | 旅游 | `new SWT.Tour()` | 360°虚拟游览 (A-Frame),加上视觉无代码编辑器 | [技能.md](https://github.com/a-hakim/senangwebs-tour/blob/master/SKILLS.md) |
| U | 展开 | `new SWU()` | 一个与原始文本保持同步的JSON流程图查看器和编辑器 | [技能.md](https://github.com/a-hakim/senangwebs-unfold/blob/master/SKILLS.md) |
| V | 经文 | `data-swv-player` (A框架组件) | 第三人玩家控制在 A-Frame/WebXR 场景 | [技能.md](https://github.com/a-hakim/senangwebs-verse/blob/main/SKILLS.md) |
| W | 白板 | `SWW.init()` | 数字向量绘图白板,含层和出口 | [技能.md](https://github.com/a-hakim/senangwebs-whiteboard/blob/master/SKILLS.md) |
| X | 经验 | `new SWX()` | 基于网格的游戏,教程和Sokoban风格的题 | [技能.md](https://github.com/a-hakim/senangwebs-xperience/blob/master/SKILLS.md) |
| Y | 产量 | `SWY.initBarChart()` … | 没有依赖的条,饼和线图 | [技能.md](https://github.com/a-hakim/senangwebs-yield/blob/main/SKILLS.md) |
| Z | 零 | `new SWZ()` | 步骤一步突出页面部分的登录通行 | [技能.md](https://github.com/a-hakim/senangwebs-zero/blob/master/SKILLS.md) |

<a id="extra-skill-files"></a>
### 额外的技能文件

参观也提供了更详细的经纪人指南:

- [建筑概况](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/architecture.md)观众如何 (`SWT.Tour`) 和编辑器合适
- [ 游览创建和配置](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/tour_creation.md):游览的JSON格式
- [编辑器开发](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/editor_development.md):如何更改或扩展视觉编辑器

<a id="choose-by-task"></a>
## 根据任务选择

| 你需要... | 使用 |
|---|---|
| 显示自己的标记或内容的对话框 | **机型** (M) |
| `alert` / `confirm` / `prompt` 取代,喝酒或预期的结果 | **通知** (N) |
| 一个完整页面加载器,直到页面加 load | **装载** (L) |
| 随着滚动的元素 | **动画** (A) |
| 一个复制到剪贴板的按 | **子** (J) |
| 一个步骤通过自己的UI | **零** (Z). 这不是巡回演出. |
| 一个地方的360度全景游览 | **旅游** (T). 这不是零. |
| 一个水平的幻灯片轮 | **框架** (F) |
| 一个点击到放大图像灯盒 | **画廊** (G) |
| 全屏垂直滑动输送 | **滚动** (R) |
| 一个幻灯片展示 | **甲板** (D) |
| 一个互动的故事与分支对话 | **故事** (S) |
| 从JSON中可搜索的页面列表 | **指数** (I) |
| 图表 | **产量** (Y) |
| 视图或编辑JSON结构的方法 | **展开** (U) |
| 倒计,计时器或钟表 | **时代** (E) |
| 一家通过WhatsApp查看的商店 | **购买** (B) |
| 编写或支持人工智能的聊天工具 | **聊天机器** (C) |
| 问卷或评估 | **问卷** (Q) |
| 在一个页面内有几个页面 | **羊群** (H) |
| 一个现场代码游戏场 | **一个** (O) |
| 图像编辑 | **图书馆** (P) |
| 自由手绘,图表或白板 | **白板** (W) |
| 3D建模 | **炉** (K) |
| 一个可行 3D/WebXR 亚瓦达 | **经文** (V) |
| A 2D tile/grid 游戏或拼图 | **经验** (X) |

<a id="shared-conventions"></a>
## 分享会议

这些规则适用于每一个图书馆,除非其 `SKILLS.md` 另行规定.

<a id="workflow"></a>
### 工作流程

- 每个图书馆都有自己的Git存储库 (`github.com/a-hakim/senangwebs-<name>`). 工作,运行命令和承诺在存储库里,一个存储库一次.
- 在编辑之前,请阅读`README.md`,`package.json`和您将触摸的源文件. 与现有的风格相匹配. 图书馆没有框架. 大多数是用尼拉JS写的;零和一是用TypeScript写的.
- 默认分支不同:一些存储库使用`main`,其他使用`master`. 在右边的目录点中, GitHub 链接.

<a id="compatibility"></a>
### 兼容性

- 保持记录的API后向兼容:HTML属性,方法签名,出口名称,事件名称,CSS类和dist文件名称.
- 当公共API或行为发生变化时,更新`README.md`和该图书馆的`SKILLS.md`,并将示例复制粘贴.

<a id="build-and-release"></a>
### 构建和释放

- 已公布的文物是`dist/`. 运行`npm run build`后任何源或CSS变更.
- 一些图书馆还设有包装检查,如 `check:package`, `verify:package`, `test:package` 或 `npm pack --dry-run`. 当你触及入口点或 `package.json`.
- 永远不要自动发布到 npm.

<a id="testing"></a>
### 测试

- **在运行单元测试之前问** 在任何图书馆中,除非用户已经在此次会议中允许. 这包括调用测试的脚本,例如 `prepublishOnly`, `check` 或 `release`. 每一个 `SKILLS.md` 这一规则结束了.
- 运行命令在 **验证** 图书馆的部分 `SKILLS.md`.
- 通过浏览器检查 libr染图库,因为传递的构建不证明它们绘制任何东西:
  - 炉 (WebGL帆布)
  - 图书馆和白板 (2D帆布)
  - 巡回演出和节目 (A-框架场景)
  - 一个 (iframe预览和控制台)
  - 滚动 (视频播放和触摸)

<a id="security"></a>
### 安全

- 使用`createElement` / `textContent`构建动态DOM,并使用委托听器而不是直线处理器.
- 接受HTML的选项 (`html: true`, `data-swm-content-mode="html"`, `data-swz-tour`, Jot状态属性等等) 只采用可信的内容. 简体文本是安全默认的.
- 通过DOMPurify来清除HTML. 保持在位置.
- 只允许使用者数据成为链接的`http`/`https`URL (参见buy's `isSafeUrl()`).
- 在服务器 (聊天机器) 上保存真正的API密钥.

<a id="lifecycle"></a>
### 生命周期

- 大多数图书馆自动启动 `data-sw*` 容器在DOM准备. 在后添加的内容中,使用 `refresh()` / `init()` / `autoInit()` 为了重新扫描页面.
- `destroy()`必须删除创建的每个听器,计时器,观察者,动画框和WebGL资源实例. 在图书馆记录它时,`destroy()`是无效的,之后可以重新初始化元素.

<a id="shared-dependency"></a>
### 分享的依赖性

- 图标来自`@bookklik/senangstart-icons`. 购买和画廊将他们使用的几个图标复制到自己的源头, 在添加图标时保留属性.

<a id="known-quirks"></a>
## 已知奇怪

不要把这些拿走. 它们是记录的行为,有些只存在以至于旧代码继续运行.

- **经验** 读取其格子和定位属性为 `data-swx-cols`, `data-swx-rows`, `data-swx-unit`, `data-swx-position` 和 `data-swx-size` 从1.0.4 年龄较大的 `data-swc-*` 文字拼写 (Chatbot的前) 仍然被读取用于后退兼容性. 写一下 `data-swx-*` 在新的标记中,阅读文本之前 `data-swc-*` 属性属于Chatbot.
- **白板** 始于 `SWW.init()`. 全球的小字母 `sww` 是一个名字 `SWW` 对于旧的代码来说,
- **零** 定义了全球 `SWZ` (制造商) 从0.9.4起,以及出口 `SWZ` 作为一个别名的 `SenangWebsZero`. 旧的名字空间全球 `swz` (`new swz.SenangWebsZero()`) 仍然有效. 它的最后档案是 `swz.umd.js`.
- **购买** 创建一个共享实例自动. 从1.4.1开始,通过 `SWB` 全球 (`SWB.refresh()`, `SWB.addToCart()`, ...),并将实例本身与 `SWB.getInstance()`. 案例也被阐述为 `window.swb`这么年长 `window.swb.refresh()` 代码仍然有效.
- **经文** 注册A-Frame组件 `data-swv-player`设置A-Frame属性语法,而不是单独的数据属性.
- **旅游** 和 **聊天机器** 使用名称空间的构建器: `SWT.Tour` 和 `SWC.SenangWebsChatbot`.

<a id="skillsmd-format"></a>
## 技能.md格式

每个图书馆的`SKILLS.md`都遵循相同的布局,

1. **前面材料** 在 `name` (`senangwebs-<name>`), `description` (一个句子), `version` (必须等于 `package.json`) 和 `package`.
2. 标签:**Title**: `# SenangWebs <Name> (SW<Letter>)`
3. **`## Quick Reference`**那些子弹 `Purpose`, `Entry` (来源 → 已发表的文件), `Global`, `Types` (只有出货声明时), `Dependencies` (运行时间) `Scripts` (每一个脚本都在 `package.json`按顺序进行. 选择性 `Node.js (development)` 弹是最后的.
4. **`## Workflow`**:以"从存储库根开始工作. "它命名了CSS前,并用粗字体进行图书馆所需的任何视觉检查. 它永远不会包含本地文件路径.
5. **`## HTML Data Attributes`**:只有当图书馆阅读 `data-sw<letter>-*` 它们的属性.
6. **`## JavaScript API`**在 `###` 例如方法,事件,选项或生命周期等子部分.
7. 选项图书馆特定的部分,如控制或数据模型,放置在这里.
8. **`## Focus Areas`**然后, **`## Implementation Guidance`**.
9. **`## Validation`** 最后:a `bash` 命令区块,执行单元测试的脚本的注释以及结尾行:
   > 在运行任何单元测试,包括运行它们的脚本之前问用户,除非他们在此次会议中已经允许了.

<a id="maintaining-this-index"></a>
## 保持这一指数

当您添加,更名或退休图书馆时:

1. 添加或更新其行 [标签](#library-catalog)在 GitHub 的正确分支中, [根据任务选择](#choose-by-task).
2. 确保图书馆有 `SKILLS.md` 在它的根源, [技能.md格式](#skillsmd-format).
3. 保存版本号码在每个图书馆的 `SKILLS.md`,而不是在这里,所以这个指数不会过时.
