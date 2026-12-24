# BPFaceStudio · 中文面捕工作台

BPFaceStudio 是基于 [NinePendoragon / BP-Character-Studio](https://github.com/NinePendoragon/BP-Character-Studio) **一键导出的 VRChat 角色 Unity 包**开发的第三方面捕插件。它利用角色自带的脸部形态键和眼球骨骼配置 VRChat SDK 原生面部追踪，在 Unity 内生成独立的测试场景、脸部网格和配置。

**推荐版本为 v0.2.2（BPFT 09 Studio）。** 这个版本保留了斜弧形露齿笑。Clean 包只整理菜单，面捕规则与 v0.2.2 一致。

## 选一个包下载

| 使用场景 | 下载 |
| --- | --- |
| 装过多个工作台，想只显示 v0.2.2 | [v0.2.2 Clean · 菜单清理版](https://github.com/XIAOYAO7412/BPFaceStudio/raw/refs/heads/main/BPFaceStudio-v0.2.2-clean.unitypackage) |
| 新工程，直接安装稳定版 | [v0.2.2 · 单脚本版](https://github.com/XIAOYAO7412/BPFaceStudio/raw/refs/heads/main/BPFaceStudio-v0.2.2.unitypackage) |

Clean 包包含五个编辑器脚本。导入时请勾选覆盖四个旧脚本，让 v0.1、v0.2-test、v0.2.1-test 和 v0.2.3-test 的工作台菜单停止注册。原脚本仍在，历史场景和模型会保留。如果你改过这些脚本，请先备份。重新导入旧版会恢复对应入口。

## 使用方法

1. 在 VCC 中打开已配置 VRChat Avatars SDK 的工程，导入 BP-Character-Studio 导出的角色包。开发环境为 Unity 2022.3.22f1 和 VRChat Avatars SDK 3.10.7。
2. 从 Unity 的「资源 → 导入包 → 自定义包」导入上面选好的文件，等脚本编译完成。
3. 打开角色场景，在层级中选中角色根节点。进入 **BP Face → 中文面捕工作台 v0.2.2**，确认角色栏指向要处理的角色。
4. 点击「检查角色与绑定」，通过后点击「生成独立测试场景」。默认输出到 `Assets/BPFaceStudio/`，新角色名以 `BPFT 09 Studio` 开头。
5. 在 VRChat SDK 中选中新场景里的角色，先用 **Build & Test** 做本地测试。确认表情后可用该角色自行上传。

## 面捕与兼容性

- 支持视线、眨眼、Wink、左右半眯眼、单侧挑嘴角、嘴唇侧移、鼓腮、抿嘴和从小三角到圆形的 O 嘴。闭嘴咧笑与露齿笑可分别调整。
- 需要可读的脸部网格、正确的眼骨绑定，以及匹配的 BP 形态键和脸部布局。先使用原始导出角色或原生面捕版。若工作台报告缺少形态键或网格不匹配，请勿强行套用。
- 追踪信号来自你使用的头显、摄像头或面捕软件。具体效果取决于设备提供的通道。插件不包含追踪驱动、角色模型、贴图或 VRChat SDK。
- Clean 包已做脚本内容、路径及 GUID 核对，尚未单独完成 Unity 导入实测。

## 旧版与实验版

按需选用，常规安装无需逐个导入。点击文件后可用 GitHub 的 **Download raw file** 下载。

| 版本 | 用途 |
| --- | --- |
| [v0.2.3-test](BPFaceStudio-v0.2.3-test.unitypackage) | 圆弧露齿笑实验版，可与稳定版对照 |
| [v0.2.1-test](BPFaceStudio-v0.2.1-test.unitypackage) | 小三角嘴与圆 O 过渡 |
| [v0.2-test](BPFaceStudio-v0.2-test.unitypackage) | 半眯眼、单侧嘴角与抿嘴 |
| [v0.1](BPFaceStudio-v0.1.unitypackage) | 初版中文工作台 |

早期独立工具仅供旧工程回溯，可能需要当时的插件依赖，不在 Clean 的菜单清理范围内。

[早期面捕设置](BPFaceStudio.unitypackage) · [嘴型与 Wink](BPFaceWink.unitypackage) · [微笑与露齿](BPFaceSmile.unitypackage)

部分早期包已统一 Unity 导入所需的内部归档名，脚本及元数据未改动。可用 [SHA-256 清单](SHA256SUMS.txt) 核对下载文件。

感谢 BP-Character-Studio 提供一键导出工作流。本项目独立开发，与上游项目及 VRChat 官方无隶属关系。
