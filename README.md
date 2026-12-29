# LayerLab · 3D 打印工作台

**在模型上标出要改的位置，比较不同方案要用多少料，再把试印结果留给下一次修改。**

[下载 Windows x64 便携版](https://github.com/HangMine/3d-print/releases/download/v2.46.0/LayerLab-Windows-x64-2.46.0.zip) · [首次使用](https://layerlab.ki-ki.app/zh-cn/download/) · [46 秒演示](https://layerlab.ki-ki.app/try/zh-wide.mp4) · [在线改洞洞板](https://layerlab.ki-ki.app/zh-cn/edit/) · [English](#english)

Windows x64 · v2.46.0 · 72.1 MiB · 简体中文界面 · 未签名

## 先试一个常见问题

洞洞板太宽，直接缩放又会改变挂钩孔距。打开[洞洞板生成器](https://layerlab.ki-ki.app/zh-cn/edit/#160x160)，改成需要的宽高，保持同排 40 mm 孔距，免费下载 STL。只想改尺寸，浏览器里就能完成。

想改右上角的圆角？把 STL 拖进 LayerLab，点选那个位置，选择「标注」，写下“右上角改成 R12，保留孔位”。连接 AI 后发送改动单，预览结果并核对尺寸。原件单独保留。单个网格内部的其他表面无法自动锁定。

![在洞洞板右上角添加修改要求，准备发给 AI](screenshots/annotate.png)

## 这卷余料够不够？

例如只剩 70 g，工作台里的螺旋笔筒原设计预计要用 78.86 g。用本机 Bambu Studio 对原件和三个候选方案切片后，均衡版预计用 **65.40 g**，少用 **13.46 g**，外部尺寸不变。按每公斤 48 元计算，单件材料费从 3.79 元降到 3.14 元。

![螺旋笔筒实机切片，三个方案分别显示耗材、时长与材料费](screenshots/savings.png)

这次使用 X2D、0.4 mm 喷嘴和 PETG。以上为切片估算，未做实物强度测试。壁薄可能影响强度，用料最少的开窗版还可能漏出小物件。不同模型支持的方案有所不同，打印前请按自己的设备重新切片。

## 打印后，记下哪个孔最合适

打开内置「三孔配合试片」，从「准备打印」下载试印包。先读[间隙试印指南](https://layerlab.ki-ki.app/zh-cn/guides/fit-clearance/)，再把实测直径、贴床面和顶面的松紧分别记在这个版本里。下次改件时就有实物依据。

![三孔配合试片的记录页，三个孔可以分别记录测量值与配合手感](screenshots/trial.png)

[查看全部指南](https://layerlab.ki-ki.app/zh-cn/guides/) · [估算余料和成本](https://layerlab.ki-ki.app/zh-cn/filament/) · [查看洞洞板省料案例](https://layerlab.ki-ki.app/zh-cn/try/)

## 开始使用

1. 从 [GitHub Release](https://github.com/HangMine/3d-print/releases/tag/v2.46.0) 下载 **`LayerLab-Windows-x64-2.46.0.zip`**。核对[官网提供的 SHA-256](https://layerlab.ki-ki.app/zh-cn/download/#checksum)。当前便携版未做 Windows 代码签名，校验不一致请勿运行。
2. 用「全部解压」保留完整文件夹，双击 `LayerLab.exe`。本机工作台会在默认浏览器中打开，无需另装 Node.js。
3. 拖入 STL、3MF、OBJ 或 GLB，或者先点「三孔配合试片」。查看模型、标注和试印记录可在未连接 AI 时使用。

**使用条件**　AI 改件需要自行连接 AI 服务。发起请求时，会向所选服务发送相关指令和模型上下文。实际切片对比需要本机安装 Bambu Studio 和对应的打印配置。示例无需连接打印机。材料成本可手动填入单价，便携包不附带实时选品报价服务。

**作品保存**　默认保存在 `%LOCALAPPDATA%\LayerLab\workspace`。升级前请备份作品。关闭浏览器标签页不会自动停止本机服务。网页示例链接注册和旧工作区关联都是可选操作，见包内 `START.txt`。

## English

LayerLab is a Windows x64 workbench for 3D printing. Mark a change on a model, preview AI-assisted edits, compare sliced filament estimates and record how a test print fits. The desktop interface is in Simplified Chinese.

[Windows download and setup](https://layerlab.ki-ki.app/en/download/) · [Watch the demo](https://layerlab.ki-ki.app/try/en-wide.mp4) · [Try the pegboard generator](https://layerlab.ki-ki.app/en/edit/) · [See the slicing example](https://layerlab.ki-ki.app/en/try/)

Extract the entire ZIP and open `LayerLab.exe`. No separate Node.js installation is needed. Viewing and marking up models works without AI. AI edits send relevant instructions and model context to your chosen provider. Slice comparisons require Bambu Studio with matching local profiles. The portable build is unsigned. Check the SHA-256 before running it.

---

本仓库用于产品介绍和版本下载，工作台源码暂未公开。GitHub 自动生成的 Source code 压缩包仅包含本仓库的公开资料。请下载以 `LayerLab-Windows-x64-` 开头的 ZIP。第三方组件和示例的许可见发行包内的说明。
