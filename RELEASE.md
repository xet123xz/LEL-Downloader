# 发布说明文案（直接复制到 Release 页）

## Tag

```
v1.0.0
```

## Title

```
LEL-Downloader v1.0.0 完整包
```

## 描述

```
LEL 课程下载器 Windows 完整包（PyInstaller onedir，Python 3.7 + PyQt5）。

包含：
- LEL-Downloader_clean.zip（382.9 MB，解压后 834.8 MB / 3392 个文件）——完整可运行，解压后双击 LEL-downloader.exe
- LEL-Downloader_core.zip（45.2 MB）——只留分析用的核心：主程序 exe、Source/core、renewal 授权组件、Electron 登录器的 app.asar

说明：
- 原包 1.80 GB，其中 1.53 GB 是使用者自己下载的课程视频（Download/ 目录），已剔除，与本程序无关。
- GitHub 仓库单文件限 100 MB，所以完整包只能放 Release 资产，不进 git 历史。

运行：Windows 10/11，解压后双击 LEL-downloader.exe（需要同目录的 python37.dll 等运行时文件，不要单拉 exe）。
```

## 上传方式（手动，约 5–15 分钟）

1. 打开 https://github.com/xet123xz/LEL-Downloader/releases/new
2. Tag 填 `v1.0.0`，标题填 `LEL-Downloader v1.0.0 完整包`
3. 描述框粘上面那段
4. 把 `LEL-Downloader_clean.zip` 和 `LEL-Downloader_core.zip` 拖到 “Attach binaries by dropping them here” 区域
5. 等两个文件都显示 100%，点 `Publish release`

传完后 GPT 拿这个链接就能直接下：

```
https://github.com/xet123xz/LEL-Downloader/releases/latest
```
