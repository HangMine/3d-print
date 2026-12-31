# LayerLab · 3D 打印在线工作台

**[打开网页工作台](https://layerlab.ki-ki.app/studio/?utm_source=github&utm_medium=referral&utm_campaign=layerlab_studio_web&utm_content=readme_zh)**　·　[试改洞洞板](https://layerlab.ki-ki.app/studio/?utm_source=github&utm_medium=referral&utm_campaign=layerlab_studio_web&utm_content=readme_demo#160x160)　·　[查看 46 秒演示](https://layerlab.ki-ki.app/try/zh-wide.mp4)　·　[English](#english)

把模型拖进浏览器，点选要改的位置，用一句话预览修改。再比较切片用料，保存版本，记下试印结果。**免费打开，无需安装或登录。** 网页版使用本机 AI，模型留在当前设备。

## 只改右上角，挂钩还能对得上吗？

打开[这块 160 × 160 mm 的洞洞板](https://layerlab.ki-ki.app/studio/?utm_source=github&utm_medium=referral&utm_campaign=layerlab_studio_web&utm_content=readme_demo#160x160)，试试输入 **“右上角改成 R12，孔距不变”**。点「预览修改」，对照原版，确认同排孔距仍为 40 mm，再保存为新版本。

[![LayerLab 网页工作台预览右上角 R12 圆角，改前改后均为 160 × 160 × 5 mm，同排孔距 40 mm](https://layerlab.ki-ki.app/workbench/studio-zh.png)](https://layerlab.ki-ki.app/studio/?utm_source=github&utm_medium=referral&utm_campaign=layerlab_studio_web&utm_content=readme_demo#160x160)

只需改变整块板的宽高，也可以直接用[洞洞板生成器](https://layerlab.ki-ki.app/zh-cn/edit/)下载 STL。

## 如果手里只剩 60 克料

在刚才保存的版本里，点「省料 → 一键省料」。这次保留 3 道壁，把填充率从 20% 调到 10%，估算用料从 **63.2 g 降到 53.9 g**，少约 **14.7%**。按 PLA 每公斤 48 元计算，材料费估算从 3.03 元降到 2.59 元。

![同一块板上对比原方案、保守、均衡和轻量四种切片估算](https://layerlab.ki-ki.app/workbench/savings-zh.png)

**这时还不能确定 60 g 够用。** 网页通用 FDM 估算未计支撑、换料和废料。把同一模型交给 Bambu Studio，换用 X2D、0.4 mm 喷嘴、PLA 和纹理 PEI 板的默认配置，本次估算为 68.49 g。两次切片参数不同。打印前请用自己的机型和目标参数重新切片，预留余量，承重件还要试印。

## 换成自己的模型

1. 导入 STL、3MF、OBJ 或 GLB。先选位置，再试「这里打直径 6 深 2 的盲孔」。本机 AI 每次处理一种支持的几何操作。
2. 对照改动，保存版本。按需比较切片、导出模型。在「试印」里把松紧和实测值留给这个版本。
3. 作品保存在当前浏览器。换设备或清理数据前请导出 `.layerlab` 备份。使用统计默认关闭，可在工作台的帮助里随时调整。

[间隙试印指南](https://layerlab.ki-ki.app/zh-cn/guides/fit-clearance/)　·　[打印指南](https://layerlab.ki-ki.app/zh-cn/guides/)　·　[估算耗材成本](https://layerlab.ki-ki.app/zh-cn/filament/)

<details>
<summary>需要连接 Bambu Studio 或自己的 AI 服务？查看 Windows x64 便携版 v2.46.0</summary>

**简体中文界面 · 72.1 MiB · 未签名**

1. 从 [GitHub Release](https://github.com/HangMine/3d-print/releases/tag/v2.46.0) 下载 **`LayerLab-Windows-x64-2.46.0.zip`**。核对[官网提供的 SHA-256](https://layerlab.ki-ki.app/zh-cn/download/#checksum)。当前便携版未做 Windows 代码签名，校验不一致请勿运行。
2. 用「全部解压」保留完整文件夹，双击 `LayerLab.exe`。本机工作台会在默认浏览器中打开，无需另装 Node.js。
3. 拖入 STL、3MF、OBJ 或 GLB，或者先点「三孔配合试片」。查看模型、标注和试印记录可在未连接 AI 时使用。

**使用条件**　AI 改件需要自行连接 AI 服务。发起请求时，会向所选服务发送相关指令和模型上下文。实际切片对比需要本机安装 Bambu Studio 和对应的打印配置。示例无需连接打印机。材料成本可手动填入单价，便携包不附带实时选品报价服务。

**作品保存**　默认保存在 `%LOCALAPPDATA%\LayerLab\workspace`。升级前请备份作品。关闭浏览器标签页不会自动停止本机服务。网页示例链接注册和旧工作区关联都是可选操作，见包内 `START.txt`。

</details>

## English

**[Open LayerLab Studio in your browser](https://layerlab.ki-ki.app/studio/?lang=en&utm_source=github&utm_medium=referral&utm_campaign=layerlab_studio_web&utm_content=readme_en)** · [Watch the demo](https://layerlab.ki-ki.app/try/en-wide.mp4) · [Size a pegboard](https://layerlab.ki-ki.app/en/edit/)

Mark a spot, preview an edit with on-device AI, compare filament estimates and record test prints. No installation or sign-in required. Import STL, 3MF, OBJ or GLB. Models stay on your device. Back up your work as a `.layerlab` file before switching browsers.

Try **“Round the top right to R12”** on the 160 × 160 mm pegboard. Check the 40 mm slot pitch and save the revision. In **Save → Compare savings**, the same board at three walls went from an estimated **63.2 g to 53.9 g** when infill dropped from 20% to 10%. These generic FDM estimates exclude supports, material changes and waste. Re-slice for your printer and check strength with a test print.

[![Previewing a corner edit in LayerLab Studio](https://layerlab.ki-ki.app/workbench/studio-en.png)](https://layerlab.ki-ki.app/studio/?lang=en&utm_source=github&utm_medium=referral&utm_campaign=layerlab_studio_web&utm_content=readme_en)

[Compare the four estimates](https://layerlab.ki-ki.app/workbench/savings-en.png) · [Windows v2.46.0 and Bambu Studio setup](https://layerlab.ki-ki.app/en/download/)

The optional Windows release has a Simplified Chinese interface and is unsigned. Verify the SHA-256 before opening it. Desktop AI requests send the relevant instructions and model context to the provider you connect.

---

此仓库用于产品介绍和已发布版本下载，工作台源码暂未公开。GitHub 自动生成的 Source code 压缩包仅含公开资料。需要 Windows 版时，请下载以 `LayerLab-Windows-x64-` 开头的 ZIP。第三方组件和示例的许可见发行包内的说明。
