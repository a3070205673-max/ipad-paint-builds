# iPad 绘画应用构建

这个仓库在 GitHub 的 macOS 运行器上生成两个未签名的 iPad 安装包。

| 应用 | 源码 | 本次构建的内容 |
| --- | --- | --- |
| LibrePaint | [v1.0.3](https://github.com/serika12345/librepaint/tree/4292db0e6fb0a1311d5f3e0caf33b03f451dc4c5) | 在原版 Qt 6.11.1 中应用 [Qt 官方 iOS 修复](https://github.com/qt/qtbase/commit/0142eda401bd63b641d992dd404ed472166eb2fd)，并将项目自带的简体中文词库打包 |
| ProCraft | [中文翻译贡献版本](https://github.com/bearcraft-studios/procraft/pull/487) | 从固定的贡献分支提交构建，包含简繁中文及大幅面、小图案图层的 PSD 导入改动 |

## 从 Windows 发起构建

1. 把本仓库的文件按原目录结构放在 GitHub 仓库的默认分支上。
2. 打开 **Actions → Build iPad painting apps → Run workflow**。选择一个应用，或选择 **both**。
3. 打开该次运行，构建成功后从 **Artifacts** 下载相应的 ZIP。在 Windows 上解压，可以看到里面的 IPA。
4. 用数据线连接 iPad，在 Sideloadly 中选中这个 IPA 和自己的 iPad，用原签名账户安装。已有画稿时先在应用中导出一份。
5. 打开应用并新建空白画布，试画一笔，保存，再重新打开。ProCraft 中文测试版会读取 iPad 的首选语言。

## 修改后重建

LibrePaint 的三个源码改动在 `librepaint-ipad.diff` 中。Qt 的补丁在构建时从 Qt 项目的固定提交取得并校验。要调整翻译，可在工作流的构建步骤前修改源码内的 `po/zh_CN/krita.po`。

ProCraft 的源码提交记录在 `.github/workflows/ipad.yml` 的 `procraft` 作业中。要持续改界面和翻译，可以 fork 对应源码，保留翻译提交，将工作流中的 `repository` 和 `ref` 改为自己的仓库和提交号，再运行一次。

`procraft-sparse-psd.diff` 在启用 GPU 图层缓存时，根据 PSD 记录的绘制范围估算超出常规层数的画稿。估算为当前操作、缓存、预览和蒙版留出空间，全尺寸高占用文件仍可能被拒绝。编辑时，新建和复制图层采用当前画布上已移出 GPU 的图层实际节省的空间重新估算。导入测试逐层核对 32 个小图案的像素，并测试铺满画布的 27 层对照稿。编辑测试使用软件 Vulkan 运行导入、复制、新建、填色、保存和重新打开的流程。

当图层超过显存预算时，ProCraft 会把可穿透的普通分组按成员分批合成。这一步只调度渲染工作，应用内的图层树保留导入时的分组和剪贴关系。图层面板从上到下分批显示缩略图。GPU 测试将分批合成的像素与完整渲染对照，并检查选中剪贴图层、切换组可见性和修改组透明度后的画面。

### 与桌面 Photoshop 交替编辑

新版 ProCraft 会在导入 PSD 时保留原文件。重新导入后，在原有普通像素图层上绘画，打开「操作 → 分享 → PSD（保留原稿结构）」并另存一份。这个入口使用原稿的记录和图层顺序，只替换改过的像素通道。适用范围是 8 位 RGB PSD。改动分组、图层属性、画布或不支持的特殊层时，导出会提示具体原因。iPad 上的合成预览仍受导入器支持范围限制。请在桌面 Photoshop 里核对图层样式的显示。

工作流从固定程序生成 7087 × 7087 的测试稿，包含 320 个像素层、21 个组、160 对剪贴层。另外一份在被修改和未修改的图层上各含一个可编辑的颜色叠加效果。自动化在已有剪贴层上反相，保存、重新打开和导出，再独立比较原始图层记录与像素。普通 PSD 导出使用上游编码器。

主稿需要保留 Photoshop 图层结构时，请用 Photoshop 保存主稿。ProCraft 的上述渲染改动针对应用内已经导入的图层树。其 [PSD 导入器](https://github.com/lashmanRB/procraft/blob/9e49109786df5f56dc42aac869bf48be984460ed/crates/engine/src/psd.rs#L1-L15) 会略过部分 Photoshop 属性，其中包括图层效果、调整和填充不透明度。LibrePaint v1.0.3 的 [PSD 写入器](https://github.com/serika12345/librepaint/blob/4292db0e6fb0a1311d5f3e0caf33b03f451dc4c5/libs/psd/psd_layer_section.cpp#L695-L704) 将剪贴标志写为零。评估 PSD 往返时，请用副本在桌面 Photoshop 检查分组、剪贴关系、蒙版和可编辑属性。

公开仓库可使用 GitHub 的标准 macOS 运行器。LibrePaint 初次编译会构建 Qt、KDE 组件和绘图程序，受运行器可用空间和单次执行时长限制。构建会校验安装包和中文资源，画笔与中文界面仍需在 iPad 上实际打开验证。
