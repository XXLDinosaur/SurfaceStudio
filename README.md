<p align="center"><img src="public/app-icon.png" width="128" alt="Surface Studio"></p>

# Surface Studio

**Windows 本地材质与 HDR 环境管理器，连接 Blender 和 SketchUp。无需账号，不上传你的素材。**

[下载 SS 1.8.2 Windows 安装器](https://github.com/XXLDinosaur/SurfaceStudio/releases/download/v1.8.2/SurfaceStudio-Setup.exe) · [1.8.2 发布说明与插件](https://github.com/XXLDinosaur/SurfaceStudio/releases/tag/v1.8.2)

## Agent 自动配材质 · Blender 实测

一张桌子有五个独立网格。如果要求桌面用浅橡木、四条腿用黑色涂层，Agent 能从本地 SS 图库挑出合适的材质，并赋给对应部件吗？下面是用 **Blender 4.2.4 LTS、SS 本地 HTTP 接口和 MCP 测试客户端**跑出的结果。**SS 1.8.2 安装包提供本地 HTTP 接口，MCP 工具目前处于原型验证阶段。**

| 空材质槽对照 | 自动配材质后 |
| :---: | :---: |
| ![同一张桌子的空材质槽对照，桌面和四条腿均为默认灰白色](docs/images/agent-materials/table-unassigned.png) | ![Cycles 实际渲染，浅橡木纹理覆盖桌面，黑色涂层覆盖四条桌腿](docs/images/agent-materials/table-assigned.png) |

两张图使用同一模型、相机和灯光。左图在独立场景中清空五个部件的材质槽后渲染；右图来自赋材质后保存并重新打开的 `.blend` 工程。

1. **读部件。** 测试脚本从 Blender 读取选中网格的尺寸和材质槽。客户端按长宽高区分出一块 155 × 81 × 4.8 cm 的桌面和四根 73.2 cm 高的支撑件。这个规则针对已拆分的桌子模型。
2. **从图库挑材质。** 客户端在“木材”和“金属”分类中查找候选，检查颜色、法线和粗糙度贴图，再按预设色调比较颜色图。其中两份候选都叫 `Oak Veneer`，客户端按颜色图选定具体素材，并保留它的 ID。最终选中橡木饰面 `Oak Veneer` 和黑色涂层 `Ceramic Coating - Black`。
3. **分两次赋予。** 原型先选桌面，再选四条腿。每次提交前核对 Blender 会话、目标对象和当前选择，测试中一次使用过期选择的请求被拒绝。两次有效请求都由 Blender 插件执行并返回成功。

在保存的工程里逐件核对，五个部件均引用预期的颜色图，法线和粗糙度也已接入着色器。两次撤销依次恢复了桌腿和桌面的原状态。此次测试使用预设的材质要求和尺寸规则；自由文字理解、任意模型识别及 SketchUp 自动配材质仍待验证。

<details>
<summary>在自己的电脑上试试：让 Agent 从 SS 查找橡木材质</summary>

打开 SS，配置并扫描本地材质库。让具有本机终端权限的 Agent 在 **SS 安装目录**运行下面的 PowerShell。它会从当前 SS 实例查找名称含 `oak` 或“橡木”的素材，并列出前五个候选的名称、分类和 ID。

```powershell
$service = Get-Content -LiteralPath '.\data\service.json' -Raw -Encoding UTF8 | ConvertFrom-Json
$base = 'http://127.0.0.1:' + $service.port
$health = Invoke-RestMethod "$base/api/health" -TimeoutSec 5
if ($health.app -ne 'Surface Studio' -or !$health.ready -or $health.instance -cne $service.instance) {
    throw '请打开 SS，并在当前安装目录重新运行。'
}
$library = Invoke-RestMethod "$base/api/library" -TimeoutSec 60
$library.assets | Where-Object { $_.name -match 'oak|橡木' } |
    Select-Object -First 5 name, categoryZh, id
```

结果取决于自己的图库。此示例只读取索引。开发 Agent 接入时，可用候选的 `id` 和 `preview` 请求 `GET /api/image` 查看缩略图，再由已连接的 Blender 插件给当前选区赋材质。

</details>

## 1.8.1 · 内置导入检查、预览纠正与自动分类

[下载 Windows 安装器](https://github.com/XXLDinosaur/SurfaceStudio/releases/download/v1.8.1/SurfaceStudio-Setup.exe) · [软件、插件与校验文件](https://github.com/XXLDinosaur/SurfaceStudio/releases/tag/v1.8.1)

SS **1.8.1**，Blender 插件 **1.4.0**，SketchUp 插件 **0.2.1**。本版完善普通材质入库：正确选择预览、补齐自动分类，并将检查结果放进软件。**植物拼版全部收录，不再自动排除。**

### ① 安装或更新，保留原有图库

运行安装器，选择原 SS 目录。更新前退出 SS；若勾选更新 Blender / SketchUp 插件，请先保存并关闭对应软件。安装器保留 `data` 中的配置、收藏和手动分类，并备份旧程序与插件。两款插件版本未变化，无需为了本版功能反复更新接收端。首次升级会展示 1.8.1 更新说明。

### ② 新素材放入图库，再扫描

把素材文件夹放进已配置的普通材质库，点击顶部刷新；也可打开左下角 **材质库设置**，确认目录后点击 **保存并重新扫描**。不需要额外审查脚本或联网翻译。新增文件仍需触发扫描，软件不实时监视文件夹。

![SS 1.8.1 实际页面：自制演示纹理自动进入木材、草地、碎石、植物、塑料等分类](docs/images/v1.8.1/library.png)

本节两张图来自 **1.8.1 代码运行的真实网页界面**，使用临时配置、自制演示纹理和独立浏览器配置，通过无界面浏览器脚本采集；没有读取或上传用户私人图库，也不是 Blender 或 SketchUp 手势测试。图中 8 个示例只用于展示操作，临时目录不是默认图库路径。

### ③ 到材质库设置查看检查结果

打开 **材质库设置 → 导入自动检查**，可查看最近检查时间、检查目录数、植物拼版收录数、采用颜色图预览的数量，以及当前已分类、待确认和手动分类数量。

![SS 1.8.1 材质库设置：内置导入检查与植物拼版全部收录](docs/images/v1.8.1/import-review.png)

| 检查内容 | 软件行为 |
| --- | --- |
| 素材预览 | 优先保留自带 Preview；没有 Preview 时，从识别出的 Albedo / BaseColor / Diffuse 选颜色图，避免误用接近纯白的 AO 图。 |
| 自动分类 | 补齐 turf、gravel、veneer、wooden 等常见名称，并结合素材类别、目录和标签识别。草坪归草地、碎石地面归碎石、木皮归木材；塑料、橡胶、泡沫等有独立中文分类。 |
| 植物拼版 | 叶片、枯枝、植物碎屑等全部正常入库。此前隐藏的拼版在升级后的自动扫描中恢复，源文件始终不删除。 |
| 用户整理 | 手动分类优先；不能确认的素材留在未分类。Blender 原生导出材质仍先进入未分类。 |
| 检查记录 | 旧索引缺少记录或检查规则变化时，启动后后台检查一次；之后正常重启直接复用索引。 |

“采用颜色图预览”表示本次扫描选用了颜色图，不代表这些源文件损坏，也不是刚修复的数量。已分类与待确认统计当前全部入库素材，检查目录数只对应普通材质库。完整说明见 [导入自动检查](docs/import-review.md)。

### 验证与使用边界

1.8.1 通过 **95 项 Python 后端测试**，覆盖植物拼版完整收录、颜色预览选择、后续新增素材再次检查、旧记录升级、分类及原有后端回归；另验证了 1920×1080 隔离页面、设置内结果显示和无页面脚本错误。软件和安装器已构建，更新文件使用签名与 SHA-256 校验。

接收端插件未改动。Blender 4.2–5.3 的八版本验证沿用 [1.8.0 测试记录](docs/blender-1.8.0-validation.md)，**本轮未重新执行八版本矩阵或真实鼠标跨窗口拖放测试**。HDR 仅支持 Blender；D5 直连接入仍在研究，本版没有 D5 支持。

## 1.8.0 · HDR 环境、场景分组与预览缓存

[下载 Windows 安装器](https://github.com/XXLDinosaur/SurfaceStudio/releases/download/v1.8.0/SurfaceStudio-Setup.exe) · [软件、插件及校验文件](https://github.com/XXLDinosaur/SurfaceStudio/releases/tag/v1.8.0)

SS **1.8.0**，Blender 插件 **1.4.0**，SketchUp 插件 **0.2.1**。本版新增 HDR 环境、自动分组和缓存功能。

### ① 安装软件和连接插件

下载并运行 `SurfaceStudio-Setup.exe`，选择原 SS 安装目录，勾选需要连接的 Blender / SketchUp 版本，点击安装。更新前保存并关闭接收软件，退出 SS 后台；安装器保留 `data` 并备份旧程序、插件和 Blender 偏好设置。安装完成后重新打开软件。

安装器内含软件和两款连接插件，不需要另装 Python。也可单独下载 `surface_studio_bridge.zip`，通过 Blender 偏好设置安装并启用，在插件设置中指定 `Surface Studio.exe`；SU 使用 `SurfaceStudio-SketchUp.rbz`。完整步骤见 [安装说明](INSTALLER.md)。

### ② 指定 HDR 所在的文件夹

打开左下角 **材质库设置 → HDR 环境图库**，填写 `.hdr` / `.exr` 全景图目录，点击 **保存并重新扫描**。包含子目录；每个文件独立入库，同一环境的不同格式和分辨率不会自动合并。原图不搬动、不转换覆盖。

![SS 的 HDR 图库设置；截图来自隔离配置下的真实页面](docs/images/v1.8.0/hdr-settings.png)

截图中的本机目录仅作演示，软件不会把这个位置设为所有用户的默认路径。HDR 图库须与普通材质、贴图、法线和贴花目录分开，避免将 EXR 颜色/法线通道误当作环境。

### ③ 在 HDR 分类预览、搜索和选择

点击侧栏 **HDR**，从全景缩略图挑选环境。展开 HDR 后，可按名称自动归入天空、室内、摄影棚、街道与城市、森林与公园、海边与水域、山地与岩石等分组。手动分类优先保留；只有地点名或无法识别的名称进入“其他环境”。后续新增文件并重新扫描时，同一套本地中英文规则继续生效。

![HDR 卡片的真实测试页面；这张早期 1.8.0 截图展示全景预览，最新版本另有可展开场景分组](docs/images/v1.8.0/hdr-grid.png)

图中 3988 是隔离测试目录包含多个格式/分辨率的文件数，不是固定数量要求。缩略图经过亮度映射，用于挑选；Blender 使用原始高动态范围图片。

### ④ 拖入 Blender，直接作为渲染环境

按住 **HDR 卡片预览图**，拖进 Blender **3D 视口**后松开，模型上或空白处都能接收，无需选中模型。也可以单击卡片进入详情，从大预览图拖出。

![HDR 详情的真实测试页面，说明环境图应用位置和文件信息](docs/images/v1.8.0/hdr-detail.png)

插件为当前场景建立独立 World：环境纹理连接背景，再连接世界输出，默认强度 1。落点视口启用场景世界；正式 Cycles / Eevee 渲染也使用此 HDR。按 **Ctrl+Z** 撤销，Ctrl+Shift+Z 重做。原 World 节点、模型材质和共享旧 World 的其他场景保留。

下面是**真实 Blender 5.2 Cycles 渲染输出**，均为独立测试立方体，已移除局部灯光。左图环境强度为 0，后两图应用不同 HDR；这些是渲染图，不是伪造的 Blender 界面截图。

| 环境关闭 | 纯天空 HDR | 室外环境 EXR |
| --- | --- | --- |
| ![环境强度0，模型无环境照明](docs/images/v1.8.0/environment-off.png) | ![天空 HDR 照亮模型](docs/images/v1.8.0/environment-sky.png) | ![室外 EXR 作为世界环境](docs/images/v1.8.0/environment-outdoor.png) |

HDR 仅支持 Blender，拖到 SketchUp 会提示不支持。软件不更换渲染引擎、相机或透明背景设置；Workbench 不提供这种世界环境照明。环境文件不自动打包进 blend，移动工程前请在 Blender 打包外部资源或同时保留原图路径。详见 [HDR 使用指南](docs/hdr.md)。

### ⑤ 预览缓存与后续入库

启动和扫描后，软件在后台逐步准备 HDR 卡片缓存，前台查看优先。常用尺寸共享底图，同一原图的并发请求合并。缓存写入 `data/thumbnails`，切分类与重启后继续复用；原图修改时间或大小变化时更新缓存。新文件及首次放大的大尺寸预览仍需准备。

本机 997 张 HDR 卡片预缓存完成，HDR 缓存约 99.6 MB；三张抽测图片的首次缓存 HTTP 请求约 3–4 ms。数据来自该机器及该次测试，不代表其他硬盘、素材尺寸或机器的固定性能。

### Blender 兼容验证

本轮覆盖 Blender **4.2–5.3** 八个主次版本。安装/自动启用/独立重启、修复、回滚、PBR、原生材质、拖放接收、贴花曲面与边缘回归，以及 HDR/EXR 的 World、撤销/重做和 Cycles/Eevee 渲染逐版本验证。具体补丁版本与结果见 [1.8.0 测试记录](docs/blender-1.8.0-validation.md)。

测试采用工厂场景、临时配置和脚本/API，没有修改用户工程。**本轮未逐版本执行真实鼠标跨窗口拖放手势**；文件接收测试和渲染测试不等同于完整手势验收，也不保证所有复杂贴花曲面均无问题。

其他功能：普通 PBR、单张贴图、纯法线、原生 Blender 材质、独立贴花、收藏、中文分类、批量整理与备份。历史图文指南保留如下。

## 1.7.2 · 支持 SketchUp 2023 / 2024

[下载 Windows 安装器（含 Blender 与 SketchUp 插件）](https://github.com/XXLDinosaur/SurfaceStudio/releases/download/v1.7.2/SurfaceStudio-Setup.exe) · [独立插件与校验文件](https://github.com/XXLDinosaur/SurfaceStudio/releases/tag/v1.7.2)

SS **1.7.2**，SketchUp 插件 **0.2.1**，Blender 插件保持 **1.3.1**。安装器现在识别实际安装的 SketchUp **2023、2024、2025、2026**，可分别勾选；不会为未安装的版本创建插件目录。更新前保存并关闭接收软件，安装后重新打开。

| SketchUp 版本 | 单张贴图 / 颜色贴图 | PBR 附加通道 | 验证范围 |
| --- | --- | --- | --- |
| 2023 / 2024 | 支持，拖到面、组或组件 | 自动跳过法线、粗糙度、金属度、AO；纯法线素材提示不支持 | 模拟安装、版本隔离及旧版 API 行为测试；尚无这两个版本的真机拖放验证 |
| 2025 / 2026 | 支持 | 使用软件支持的 PBR 接口 | 2025 既有真实模型接收测试；2026 模拟安装测试 |

旧版 SU 本身没有原生 PBR 材质接口，因此带多张贴图的材质在 2023 / 2024 中使用颜色图，不能呈现 2025 的全部 PBR 效果。仅含法线的素材不会创建空白材质，也不会覆盖原材质。导出材质回 SS 时同样跳过旧版不存在的接口。[SketchUp 官方材质 API](https://ruby.sketchup.com/Sketchup/Material.html)

### 安装与拖放

1. 运行新版安装器，勾选检测到的 SU 版本；已有插件先备份再更新。也可从发布页下载 RBZ，在各版本的扩展程序管理器中手动安装。
2. 打开 SS，在「材质库设置 → 贴图库」填入单张图片目录，保存并重新扫描。每张图片独立入库，不要求 PBR 命名。
3. 打开 SU 模型，按住 SS 素材卡片的预览图，拖到模型表面松开；在 SU 按 Ctrl+Z 可撤销。多个建模软件同时打开时，拖入哪个窗口就由哪个接收。

![SS 贴图分类与八张独立图片预览；截图沿用 1.7.1，操作方式一致](docs/images/v1.7.1/texture-library.jpg)

![独立贴图库设置，填写图片所在目录并重新扫描](docs/images/v1.7.1/texture-setting.png)

下面为此前 **SketchUp 2025 真机截图**，用于说明拖放后的贴图效果，不是 2023 / 2024 的实测截图。

![SketchUp 2025 模型上的材质效果](docs/images/v1.7.0/sketchup-2025-result.jpg)

本轮通过 68 项后端测试，以及 Ruby 旧版材质接口模拟测试（颜色图赋予、纯法线无副作用拒绝、PBR 通道回归）。模拟测试不等同于旧版本实际窗口中的完整鼠标拖放验证。更新保留素材、收藏和配置。

## 1.7.1 · 单张贴图材质库

[下载 Windows 安装器（内含两款插件）](https://github.com/XXLDinosaur/SurfaceStudio/releases/download/v1.7.1/SurfaceStudio-Setup.exe) · [全部下载与校验文件](https://github.com/XXLDinosaur/SurfaceStudio/releases/tag/v1.7.1)

### ① 设置贴图所在的文件夹

打开左下角 **材质库设置**，找到 **贴图库（每张图单独入库）**，填入存放普通颜色图片的目录，点击 **保存并重新扫描**。原有 PBR 材质库可以继续使用。独立贴图库会递归读取子目录，每张图片都是一个素材，无需先建八个文件夹或给文件名加上 Albedo。

![SS 设置中的独立贴图库路径输入框，示例路径为 D 盘素材库下的单张贴图](docs/images/v1.7.1/texture-setting.png)

### ② 打开左侧「贴图」，直接拖到模型

下图是 SS 1.7.1 的实际界面，使用八张自制示例纹理。点左侧 **贴图**，每张图片分别显示名称和预览。按住卡片里的预览图，拖到 SketchUp 模型表面或 Blender 对象模式下的网格上松开。单张图片作为材质的颜色贴图使用，不需要配齐法线、粗糙度或金属度贴图。想撤销时，到接收软件按 **Ctrl+Z**。

![SS 贴图分类中分别列出的八张单图材质卡片](docs/images/v1.7.1/texture-library.jpg)

如果「贴图」显示 0，先检查设置中的**贴图库路径**是否指向图片实际所在目录，再保存并扫描。纯法线图应放在「法线贴图库」，需要遮罩的贴花应放在「贴花图库」。详情栏已移除旧的 Blender Live Link 面板，直接从卡片或详情预览图拖出即可。

**验证范围**：使用真实 SS 拖放任务，在 SketchUp 2025 和 Blender 4.2 的独立测试模型中分别验证八张图片，逐张确认模型材质引用正确原图，包括中文文件名和同名不同扩展名。本轮验证覆盖插件接收与赋材质，未重测完整的跨窗口鼠标手势。

## 1.7.0 · 从 SS 拖到 SketchUp 或 Blender

[下载 Windows 安装器](https://github.com/XXLDinosaur/SurfaceStudio/releases/download/v1.7.0/SurfaceStudio-Setup.exe) · [单独下载 SketchUp 插件](https://github.com/XXLDinosaur/SurfaceStudio/releases/download/v1.7.0/SurfaceStudio-SketchUp.rbz) · [单独下载 Blender 插件](https://github.com/XXLDinosaur/SurfaceStudio/releases/download/v1.7.0/surface_studio_bridge.zip)

### 从材质库拖到模型

1. **摆好窗口。** 打开 SS 桌面客户端和 SketchUp 模型，让两个窗口各露出一部分，确保能同时看到材质卡片和准备赋材质的模型表面。
2. **在 SS 挑材质。** 可以先在左侧按分类筛选，再用顶部搜索框查名称。下图以 **Decorative Stones** 为例，卡片下方显示「地表 · 5 贴图」。金框标出了拖动起点。
3. **在模型上松手。** 按住金框里的预览图，保持左键按下，移入 SketchUp 的建模视口，指向可见的面、组或组件后松开。可以直接用鼠标落点指定对象，无需预选。若 Blender 也在运行，同一次拖动只交给松手时所在的软件窗口。

![SS 实际素材库，金框标出 Decorative Stones 卡片上的拖动起点](docs/images/v1.7.0/desktop-drag.jpg)

### 在 SketchUp 里看赋材质效果

下图是 **SketchUp 2025 的实际窗口**。深灰底和黄褐色碎片纹理已经铺在模型表面。赋材质后，可以在 SU 中缩放视图检查纹理大小和重复效果，或旋转视角查看其他面。想换材质，回到 SS 把另一张预览图拖到同一位置；想恢复上一次操作前的外观，在 **SketchUp 窗口**按 **Ctrl+Z**。

![SketchUp 2025 实际效果，模型表面显示深灰与黄褐色的石材纹理，右侧是 SU 材质面板](docs/images/v1.7.0/sketchup-2025-result.jpg)

**如果松手后表面没有变化**，先看 SS 的拖放结果提示。提示未连接时，保存模型并重新启动安装了插件的 SketchUp 版本；提示落点无对象时，把预览图拖到模型表面再试一次。SU 接收普通 PBR 和纯法线素材，贴花和 Blender 原生节点材质使用 Blender 工作流。

### 在详情里检查平铺效果

单击同一张卡片打开详情。下图中预览图底部的 **材质球、表面、平铺检视** 可以切换查看方式。选好后，也可以直接从详情中的大预览图开始拖动。

<img src="docs/images/v1.7.0/material-detail.jpg" width="320" alt="Decorative Stones 材质详情截图，预览图下方显示三种查看方式">

### 安装 SketchUp 连接插件

第一次使用时，在安装器中勾选需要连接的版本，点击「安装并连接」，完成后重新打开 SketchUp。安装器仅列出实际安装的受支持版本（2023—2026）；之后安装其他版本，再运行安装器即可补装。

![安装器界面示意，两个版本分别勾选，本例选择 SketchUp 2026](docs/images/v1.7.0/setup.png)

安装器截图使用模拟双版本记录。SU 2025 已在本机检测到并返回过赋材质成功回执。SU 2026 已通过模拟安装、版本隔离和备份测试，模型拖放仍待真机验证。

如需从 SU 导回贴图，选中带材质的面，打开「扩展程序 → Surface Studio · 添加材质到 SS」，然后在 SS 中重新扫描。

## 1.6.0 图文更新：贴花、素材分类与界面适配

**历史版本：SS 1.6.0 / Blender 插件 1.3.0 · 2026-10-29**

[下载安装包](https://github.com/XXLDinosaur/SurfaceStudio/releases/tag/v1.6.0) · [完整更新说明与验证边界](releases/v1.6.0.md)

### 素材分类：未分类、材质、法线、贴花

左侧“材质分类”更名为“素材分类”，一级菜单统一为 **未分类、材质、法线、贴花**。二级分类支持展开收起，根据素材名称自动归类并显示中文，例如 `Wall Crack → 裂缝`、`Drain Cover → 井盖`。

从 Blender“添加到 SS”的材质先进入一级“未分类”，手动归类后移入对应分类。手动分类优先保留；英文识别使用本地词库，无法识别的名称保留已有分类或进入未分类。取消重复的纯法线入口及“Blender 自制材质”筛选／分类选项，原生材质功能保留。

![SS 1.6.0：素材分类与贴花图库](docs/images/v1.6.0/library.png)

### 贴花拖到模型表面，保留原材质

在材质库设置中添加贴花图库，再把预览图拖到 Blender 对象模式下的模型表面，创建独立贴花对象，**不替换原模型材质、不修改原模型 UV**。

选中贴花按 **G**，或点击“沿表面移动贴花”，沿鼠标指向的表面滑动；左键／Enter 确认，右键／Esc 取消。N 侧栏 → Surface Studio → 贴花调整，可修改尺寸、局部旋转、不透明度和表面偏移。旧贴花可点击“修复贴合 / 启用移动贴合”升级曲面贴合。

![独立测试场景：左侧原材质，右侧叠加裂缝贴花](docs/images/decals/comparison.png)

一份贴花一个文件夹，需要颜色图和 Opacity/Mask 遮罩。单张 PNG 的 Alpha 暂不自动识别，图集暂不拆分；复杂凹面、尖角、过大的贴花或渲染位移仍需检查并调整。详见 [贴花使用说明](docs/decals.md)。

### 首次启动更新说明与设置底部版本号

首次使用或升级后的首次启动会展示本版本详细更新说明，同一版本关闭后不重复弹出。**材质库设置最底部显示当前版本号**，并提供“本版本更新说明”入口，随时可以重新查看。

![SS 1.6.0 首次启动更新说明](docs/images/v1.6.0/release-notes.png)

### 1080p 与 Windows 缩放适配

启动窗口按所在屏幕的可用区域和 DPI 自动限制大小，最小窗口尺寸同步调整，避免高缩放时撑出屏幕。保留原有字体、青灰色玻璃界面和窗口圆角，并修复分类下拉框中文字裁切。

已模拟检查 1080p 下 100%、125%、150% 缩放及标准／大字号界面，并在当前显示器验证原生窗口尺寸；真实 1080p 显示器仍待进一步实测。高缩放配合大字号时布局会更紧凑，长设置与说明可滚动查看。

## 1.5.0：Blender 材质反向入库与软件更新

SS 1.5.0 / 插件 1.2.2 新增“添加到 SS”：直接保存到 SS 设置的位置（默认跟随当前材质库），自动进入“未分类”。保留静态节点、节点组及内嵌贴图，无需手动导出再导入，重装后重新添加目录即可使用。使用步骤、迁移方法与支持范围见 [Blender 自制材质保存指南](docs/blender-material-export.md)。

## 下载与启动

### 玻璃材质图文演示

使用玻璃材质示例，逐步说明 Blender 活动材质选择、添加到 SS、保存位置、未分类和再次赋予模型。查看 **[SS + Blender 操作图解](docs/glass-workflow.md)**。

![Blender 中的玻璃示例与 SS 插件](docs/images/v1.5.0/blender-glass-scene.png)

![SS 中识别的 Blender 玻璃材质](docs/images/v1.5.0/ss-glass-library.png)

1.5.0 加入了 GitHub 正式版本检查：在「材质库设置 → 软件更新」查看更新说明、下载校验后的安装包并确认安装。支持关闭自动检查；使用方式和发布签名流程见 [软件更新说明](docs/auto-update.md)。1.4.0 及更早版本需要先手动安装本版，以后才能在软件内更新。发现新版时，左下角材质库设置旁会显示“更新”。

从 **[Releases](https://github.com/XXLDinosaur/SurfaceStudio/releases/latest)** 下载 **SurfaceStudio-Setup.exe**。GitHub 的 Download ZIP 是源码，不是安装包。

合集包含 **SS 1.8.0 自动安装器、Blender 连接插件 1.4.0、中文安装说明与更新说明**。无需单独安装 Python；材质贴图由使用者自行准备。

1. 完整解压合集，运行 `SurfaceStudio-Setup.exe`。
2. 选择 SS 安装目录，勾选检测到的 Blender 版本。安装器会安装并启用配套插件、配置 SS 路径。
3. 打开 SS，在 **材质库设置** 中选择包含材质子文件夹的根目录并扫描。导入前请阅读 **[目录层级与格式说明](docs/import-materials.md)**，避免选错目录后扫描为 0。

要求 Windows 10 / 11 x64 和 Microsoft Edge WebView2 Runtime。自动安装支持已验证的 Blender **4.2、4.3、4.4、4.5 LTS、5.0、5.1、5.2、5.3 正式版系列**；自定义或便携安装可手动选择 `blender.exe`。其他版本暂不自动安装。WebView2 可从 [Microsoft 官方页面](https://developer.microsoft.com/microsoft-edge/webview2/) 获取。

**已有用户更新**：先关闭 Blender，并退出旧 SS 后台进程，再运行安装器，选择原 SS 目录。保留 `data` 文件夹；安装器会保留数据并备份旧程序和插件设置。详见 [安装说明](INSTALLER.md)。

**单实例**：重复双击只唤起现有窗口。点击右上角关闭按钮会隐藏窗口并保留后台 Blender 连接，再次启动恢复同一个窗口。

## v1.4.0 更新图解

新增独立纯法线贴图库，并补全导入层级与支持格式说明。先看 **[素材导入指南](docs/import-materials.md)**，完整更新见 **[v1.4.0 图文说明](releases/v1.4.0.md)**。

![两种图库的目录层级](docs/images/v1.4.0/import-structure.png)

![纯法线图库：每张图独立整理](docs/images/v1.4.0/normals.png)

## v1.4.0：纯法线贴图库与导入指南

为收集水波、涟漪等零散法线图，**材质库设置** 新增可选的 **法线贴图库（每张图单独入库）**。指定目录后递归扫描，一张图片作为一个独立法线资产，文件名不必包含 `Normal`。可使用独立目录或普通材质库的专用子目录；不要选普通库本身或其上级，也不要混入颜色图、粗糙度图和封面图。

点击侧栏或顶部筛选中的 **纯法线贴图**，可以查看法线原图、平铺检视，并沿用收藏、集合、分类、批量整理和备份。已有 PBR 材质中仅含 Normal 通道的条目也会进入该筛选。EXR 可索引并将原文件发送给 Blender，SS 界面显示预览占位提示。

配套 Blender 插件仍为 **1.1.0**：赋予时生成连接法线图的基础新材质，不自动生成透明水材质，也不会给已有水材质叠加法线。具体目录示例、支持格式、EXR 限制和使用步骤见 **[素材导入指南](docs/import-materials.md)**。v1.3.0 没有独立法线图库入口；普通材质库的一层目录限制在 v1.4.0 中保持不变。

## v1.3.0 更新回顾

相比 v1.2.2，新增批量整理、整理记录备份与合并恢复，并统一了下拉菜单样式。完整对比和操作图见 **[v1.3.0 更新图解](releases/v1.3.0.md)**。

![批量整理：多选后统一改分类、收藏或加入集合](docs/images/v1.3.0/bulk.png)

![整理记录备份与恢复](docs/images/v1.3.0/backup.png)

## v1.2.2：分类管理与柔和日间模式

侧栏“材质分类”旁的 **+** 可创建分类。右键材质 → **修改分类**，或在详情中点击 **修改分类**，可以改归到已有分类，也可新建分类并归入；支持恢复自动分类。记录按素材库路径隔离，重扫及重启后保留，原始文件不移动。右键左侧分类名称可重命名，默认分类和自建分类均支持。

侧栏分组标题加大加重；日间模式采用较低亮度的灰青玻璃与中性灰预览背景，让浅色材质更容易辨认。


## v1.3.0：批量整理与备份

点击顶部“批量整理”，点选材质；Ctrl/Cmd 可直接进入多选，Shift 连选。“全选筛选结果”包含当前筛选下尚未滚动加载的材质。切换筛选后，不在结果内的选择会清除。支持批量改分类（含恢复自动分类）、收藏、取消收藏和加入已有集合；处理前会确认数量。批量模式不启动 Blender 拖拽。

侧栏底部“整理备份与恢复”→ 创建备份。JSON 保存在软件目录 `data/organization-backups`，可点击打开文件夹后复制到其他盘或云盘。它包含当前素材库的分类、改名、收藏、集合和最近浏览，不含原始贴图、预览缓存、外观偏好或 Blender 设置。

换电脑时先导入素材库，再选择 JSON 备份；普通材质按子文件夹名称匹配。v1.4.0 的独立法线资产按相对于法线图库根目录的文件路径（含文件名）匹配，与普通材质区分；盘符可改变，但相对路径或名称改变后无法匹配。恢复前显示匹配和跳过数量。当前版本采用合并恢复：保留当前已有的手动归类和分类改名，补充收藏与集合，不删除当前整理结果；这不是覆盖还原到历史快照。未匹配的材质记录不导入，可保留备份文件等素材补齐后再次恢复。

批量操作与恢复前自动创建备份。请定期将备份复制到软件目录以外；它不能代替原始贴图备份。

## 功能

**保留的 Blender 与桌面功能**：自动检测并安装 Blender 插件；拖动材质球到 Blender 模型上赋材质；拖到其他程序时取消；重复启动只唤起已有窗口。完整记录见 [更新日志](CHANGELOG.md)。

| 功能 | 说明 |
| --- | --- |
| 本地索引 | 材质子目录、Quixel / Megascans 元信息、PBR 贴图与预览 |
| 纯法线图库 | v1.4.0：专用目录递归读取、一图一资产、原图 / 平铺检视、纯法线筛选 |
| 搜索筛选 | 名称、标签、中英文关键词；分类、分辨率、通道和平铺筛选 |
| 浏览 | 紧凑、标准、大图、列表；固定搜索栏；滚动到底部自动加载 |
| 整理 | 手动归类、新建及重命名分类、恢复自动分类、收藏、最近浏览、自建集合 |
| 预览对比 | 已有材质球图、颜色贴图、平铺预览、放大、双材质对比 |
| 桌面交互 | 自定义右键菜单、打开目录、复制路径、窗口拖动与缩放 |
| 外观 | 浅色 / 深色，标准 / 舒适 / 大字字号 |
| Blender | Principled PBR 节点、对象或选中面赋材质、自动 UV、可选凹凸 |

顶部空白处拖动窗口，双击最大化或还原；右上角控制最小化、最大化和关闭。`Ctrl+K` 聚焦搜索，`Esc` 关闭详情或弹层。非输入状态下按 `F` 收藏当前材质。卡片大小和阅读字号独立设置。

## 素材目录

```text
我的材质库/
  Rock_4K/
    Rock_Preview.png
    Rock_4K_Albedo.jpg
    Rock_4K_Normal.jpg
    Rock_4K_Roughness.jpg
    Rock_4K_Displacement.jpg
    metadata.json            # 可选
  Concrete_4K/
    ...
```

选择包含各个材质子文件夹的目录，每个材质的图片直接放在子文件夹内。**普通材质库当前不递归扫描：不要直接选择只放贴图的目录，也不要在根目录和材质文件夹之间再套一层分类。** 支持中文路径；JSON 可选，但并非所有第三方 JSON 都兼容。新增或删除素材后重新扫描。

支持索引 **JPG / JPEG、PNG、TIF / TIFF、EXR**；EXR 预览受限。当前不导入 WebP、BMP、TGA、DDS、HDR，不解析 `.blend`、`.sbsar`，也不自动解压 ZIP / RAR。

目录示例、各格式预览能力、命名规则和扫描排查步骤见 **[素材导入指南](docs/import-materials.md)**。

原材质只读访问，不搬动、不重命名。材质球使用资源库已有预览图，**不是实时 PBR 渲染器**。普通材质的 EXR 预览依赖可用代理图；独立 EXR 法线资产显示占位提示。法线原图与平铺检视不等于水面材质的渲染效果。

## Blender 联动

### 拖拽赋材质（SS 1.1.4 + 插件 1.1.0）

Windows 桌面客户端和配套 Blender 插件都需要更新。启用插件并配置 SS 程序路径，在 Blender 对象模式下，按住 SS 的材质球，拖到视口中的网格表面松开。仅给落点模型赋材质，无需预先选中；空白处、锁定选择的对象和不可直接编辑的实例不会应用。支持 Ctrl+Z 撤销。

网页浏览器模式不支持此原生跨应用拖出。编辑模式选中面赋材质仍使用原有“赋予到 Blender”按钮。拖拽沿用当前平铺、AO、法线和自动 UV 选项。插件路径必须指向正在使用的 SS；可以运行新版自动安装器进行配置。

目标赋予、撤销及视口射线检测有自动化测试；完整的跨窗口鼠标手势已通过 Blender 4.2.4 LTS 用户手动验收，详见 [拖拽验证记录](DRAG-DROP.md)。GitHub 旧版便携包不会自动升级。

安装与插件功能已在 Blender 4.2.4、4.2.9、4.3.0、4.4.3、4.5.15 LTS、5.0.1、5.1.2、5.2.0、5.3.0 验证（本轮范围见上方测试记录）。完整跨窗口拖放由用户在 4.2.4 LTS 手动验收；其他版本尚未逐一手测完整鼠标操作。以下为不使用自动安装器时的手动安装方法。

1. 从 Release 下载 `surface_studio_bridge.zip`。
2. Blender → 编辑 → 偏好设置 → 插件 → 从磁盘安装，选择 ZIP 并启用。
3. 在插件偏好设置中指定实际的 `Surface Studio.exe` 路径。
4. 3D 视图按 `N` → Surface Studio，选中网格模型，点击“打开材质库”。
5. 在 SS 中选择材质、检查目标模型，点击“赋予到 Blender”。

对象模式赋予选中模型，编辑模式只作用于选中的面。支持颜色空间、AO、平铺、可选高度凹凸及 DirectX 法线翻转。原材质槽保留，赋予操作可以 `Ctrl+Z` 撤销。

贴图按本地路径引用，不自动打包进 `.blend`。移动工程时保持贴图可访问，或在 Blender 中打包外部资源。详见 [插件说明](blender_addon/surface_studio_bridge/README.md)。

## 源码运行

建议 Windows x64 + Python 3.12：

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe desktop.py
```

首次使用项目旁的 `materials` 目录，可在设置中更换。已有 `data/config.json` 优先于默认值。

只开发网页界面时运行 `python server.py`，浏览器访问 `http://127.0.0.1:47831`。浏览器模式不显示原生窗口按钮，无边框功能由 `desktop.py` 提供。

## 打包

后续每次发布须同时提供 SS 与对应 Blender 插件的合集、独立插件安装包及校验文件；合集内附中文启动、插件安装、连接和更新说明，并标明两者版本与 Blender 兼容范围。分发包不得包含个人素材或 `data`。

### 自动安装 Blender 连接

新增 `SurfaceStudio-Setup.exe` 安装器，检测 Blender 后可一次安装 SS、启用连接插件并配置程序路径。常规安装无需单独在 Blender 中安装插件；便携版可手动指定 `blender.exe`。详情与限制见 [安装说明](INSTALLER.md)。安装器内置 SS v1.4.0 与插件 v1.1.0，包含视口拖拽赋材质。

先构建 SS EXE，再执行 `./build_installer.ps1 -Python ./.venv/Scripts/python.exe`。输出 `dist/SurfaceStudio-Setup.exe`。安装器只包含显式列出的软件、插件和说明文件，不复制个人数据。

安装测试：`python -m unittest test_installer`；真实 Blender 隔离配置测试：`python test_installer_blender.py "路径/blender.exe"`。后者验证安装、重启启用、更新路径、偏好保留、失败回退与 PBR 功能，不写入真实 Blender 用户配置。

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
.\build.ps1 -Python .\.venv\Scripts\python.exe
.\.venv\Scripts\python.exe package_addon.py
```

EXE 输出到 `dist/Surface Studio.exe`，插件输出为 `surface_studio_bridge.zip`。PyInstaller 需要在 Windows 上构建。分发时不要包含个人 `data`、浏览器配置或素材文件。

## 测试

```powershell
.\.venv\Scripts\python.exe -m unittest test_normal_library test_server test_bridge test_installer test_drag test_material_drag test_single_instance
& '你的Blender安装目录\blender.exe' --background --factory-startup --python-exit-code 1 --python test_blender.py
```

服务和消息邮箱测试使用临时目录。Blender 测试使用工厂启动配置，不操作自己的模型或偏好设置。开发期间还检查过搜索、列表、筛选、右键、字号和真实原生窗口控制；这些界面检查依赖本机环境，尚未配置跨平台 CI。

## 数据与隐私

| 位置 | 内容 |
| --- | --- |
| `data/config.json` | 素材库路径 |
| `data/categories.json` | 手动分类与自定义分类，按素材库路径隔离；建议备份 |
| `data/state.json` | 收藏、集合、最近浏览；建议备份 |
| `data/index.json` | 可通过扫描重建的索引 |
| `data/thumbnails/` | 可重建的缩略图缓存 |
| `data/webview-profile/` | 主题与字号等浏览器状态 |
| `data/blender/` | Blender 本地连接和请求文件 |

服务只监听本机 `127.0.0.1:47831`，不要直接暴露到公网。仓库不包含真实素材库、收藏、浏览记录或本机配置。软件运行不要求云服务，安装依赖和下载版本需要网络。

## 常见问题

- **无法启动**：检查 WebView2 Runtime、目录写权限，以及 47831 端口是否被占用。
- **更新后还是旧界面**：退出旧 SS 后台进程再启动新版。
- **Blender 未连接**：检查插件启用状态和 EXE 路径，从 Blender 侧栏打开材质库。
- **没有缩略图**：检查预览图是否存在；EXR 需要可用代理图。
- **扫描为 0 / 缺少材质**：先检查 [目录层级、支持格式与 JSON 说明](docs/import-materials.md)。普通材质库当前只读取根目录下一层材质文件夹中的图片。
- **主题或字号重置**：从旧 Edge 独立窗口迁移到 WebView2 需重新选择一次，收藏不受影响。

## 项目结构

```text
desktop.py             # WebView2 桌面宿主
server.py              # 本地服务、索引、图片预览
blender_bridge.py      # Blender 消息邮箱
public/                # 界面与图标
blender_addon/         # Blender 插件
build.ps1              # EXE 打包
package_addon.py       # 插件打包
```

当前面向 Windows 和 Blender，没有 Revit 或 SketchUp 直接赋材质插件，不提供云同步、素材下载或材质授权。使用者需自行准备有权使用的资源。

## 许可与说明

Copyright (C) 2026 XXLDinosaur。项目原创代码（包括 SS 客户端和配套 Blender 插件）采用 **[GNU GPL v3.0](LICENSE)**，许可证标识为 `GPL-3.0-only`。

- 允许个人使用、商业使用、修改和收费分发。
- 分发原版或修改版时，须遵守 GPLv3，保留版权、许可及无担保声明；修改版须注明修改情况，并按 GPLv3 向接收者提供完整对应源码（包括必要的构建、安装脚本）。不能只提供 EXE 而不履行源码提供义务。
- 仅私下使用、不分发的修改，无须公开。使用本软件制作的模型和作品不会仅因使用本软件而被要求开源。
- 软件按现状提供，不作担保。上述为便于理解的摘要，以 LICENSE 完整条款为准。

第三方依赖保留各自的版权和许可证，本项目许可不替代它们的条款。用户自己的材质、贴图和项目文件不属于本项目的许可范围。图标基于设计参考经 AI 辅助制作；软件名称和标识不代表对修改版的官方认可。本项目与 Quixel / Epic Games / Blender Foundation 无隶属关系。

新增版本的测试范围与限制见 [Blender 兼容性补测](docs/blender-compatibility.md)。
