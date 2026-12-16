# TouchProof · 双屏校对

按内容对齐增删页，平板核对改稿，另一屏看原稿。圈出改动、写意见并导出 PDF 校对单。

![双屏校对界面](docs/preview.png)

## 在 Mac 上安装

1. 打开支持在线安装此插件的 [Mipad DP Touch](https://github.com/InYvn/mipad-dp-touch) 2.5.0 或更高版本。
2. 进入「扩展」→「全部」，找到「双屏校对」，点「安装」。核对来源为 `InYvn/TouchProof`，确认「下载并安装」。
3. 点「打开」。以后从同一张卡片点「更新」，也能从菜单栏的「插件」打开或收起。

插件在宿主内运行，独立发布版本。安装和更新由宿主完成，无需手动下载文件或更换平板模块。

## 试一试

打开内置练习稿，点「差异」定位变动。使用「双屏对照」让平板显示改稿，另一屏显示原稿。校对意见可保存为草稿或导出校对单。

双屏对照需要扩展桌面，两屏可用区均至少 670 × 450 点。平板作主屏时请只连接另一块屏。

## 数据与权限

只读打开所选的 PDF、图片和校对草稿。确认后双屏显示。未存意见可在本次运行中恢复。仅按需保存草稿或含两版局部画面的 PDF，不截图，不修改原稿。

## 开发与发布

使用 Python 3.10 或更高版本。构建和基础测试只依赖标准库，运行界面需要宿主提供的 macOS 环境和插件 API。

```sh
python3 -m unittest discover -s tests
python3 tools/make_plugin_zip.py
```

本仓库已包含所需模块和资源。更改版本时，同步修改 [plugin.json](plugin/plugin.json) 和 [入口模块](plugin/touchproof_plugin/__init__.py) 中的 `VERSION`，更新[版本记录](CHANGELOG.md)，再运行上述命令。

为对应提交创建 `vX.Y.Z` 的正式 GitHub Release，上传 `dist/touchproof-plugin-X.Y.Z.zip`，将构建命令输出的文件名及 SHA-256 整行写入发布说明。宿主按仓库、版本、文件名和摘要核对安装包。

代码最初来自 [Mipad DP Touch](https://github.com/InYvn/mipad-dp-touch/tree/8424a6f7c47de86c1cc4d7847a5414c9ad98bd0c/plugins/touchproof)，按 [MIT 许可证](LICENSE) 开源。
