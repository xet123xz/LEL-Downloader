# LEL-Downloader

LEL 课程下载器 Windows 成品包（PyInstaller onedir 打包，Python 3.7 + PyQt5），用于课程视频下载的逆向分析与研究记录。

## 运行

Windows 10/11，解压后双击 `LEL-Downloader/LEL-downloader.exe`。运行时依赖同目录下的 Python 运行时与 DLL，不要单独把 exe 拖走。

## 包结构（解压后 834.8 MB / 3392 个文件）

```
LEL-Downloader/
├─ LEL-downloader.exe      主程序，35.2 MB（PyInstaller）
├─ python37.dll / *.pyd    Python 3.7 运行时
├─ Qt5*.dll                PyQt5 界面库
├─ cv2/ fitz/ numpy/ ...   第三方依赖
└─ Source/                 外部工具与数据（558.8 MB）
   ├─ core                 主逻辑数据，11.6 MB
   ├─ renewal.exe          授权校验，7.2 MB
   ├─ renewal.trust.json   更新签名清单
   ├─ ffmpeg.exe           53.3 MB
   ├─ node.exe             23.4 MB
   ├─ wkhtmltopdf.exe      43.2 MB
   ├─ annie.exe            20.6 MB
   ├─ BBDown.exe           17.1 MB
   ├─ aria2c.exe           5.8 MB
   ├─ Login-Mooc/          Electron 登录器，182.4 MB
   ├─ ffmpeg/              87.4 MB
   ├─ Youtube/             85.8 MB
   ├─ player/              12.4 MB
   └─ Proxy/               7.6 MB
```

## 关于本仓库里的内容

原压缩包 1.80 GB，其中 `Download/` 下有 1.53 GB 是使用者自己下载的课程视频（`【通用下载】 M3U8/m3u8_*.mp4`），与本程序无关，已在上传前剔除。

剔除后完整包 834.8 MB。GitHub 仓库单文件上限 100 MB，因此完整包需通过 Releases 页签上传为发布资产，不放在 git 历史里。

## 分析入口建议

1. `LEL-downloader.exe` 先验壳：`pyinstxtractor-ng` 解包，看是否 PyArmor / 加壳。
2. `Source/core` 与 `Source/renewal.exe` 是授权与主流程的关键二进制，优先看。
3. `Source/Login-Mooc/resources/app.asar` 是 Electron 登录器前端，可用 `asar extract` 解。

## 免责

仅用于备份本人已购买课程的合法用途与安全研究，请勿传播、转售或用于绕过付费。
