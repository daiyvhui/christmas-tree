# Grand Luxury Tree v17.6.5

基于 **Three.js + MediaPipe Hands** 的手势交互 3D 粒子圣诞树：由金属球、正方体、糖果棍和照片云构成，支持聚合 / 散开 / 照片放大三种状态，手部动作控制形态与视角。

## 功能

- **三种状态**
  - 聚合态（初始）：所有元素收拢为圣诞树圆锥体。
  - 散开态：元素在空间中无序漂浮。
  - 照片放大态：背景保持散开，单张照片被放大到前景。
- **手势识别**（MediaPipe HandLandmarker，单只手）
  - 握拳（手指收拢）→ 回到聚合态
  - 张开五指 → 进入散开态
  - 散开态下移动手掌 → 调整相机/场景旋转角度
  - 捏合（抓）→ 按照片顺序依次循环抓取一张并放大，抓完最后一张回到第一张
- **场景与资源**
  - 哑光绿 + 金属金 + 圣诞红主色调，UnrealBloom 电影感辉光
  - 可上传照片（存入浏览器 IndexedDB，刷新不丢失）、上传背景音乐；支持 MP3、M4A/AAC、WAV、OGG、FLAC、OPUS，推荐 MP3/M4A
  - 粒子密度、雪花数量/大小/速度、祝福语文字、字体、颜色可调
  - 「导出独立 HTML」按钮：把当前照片、背景音乐和文字配置内嵌进一个可下载的 HTML 文件，离线分享时不再依赖本浏览器的 IndexedDB
  - 键盘备用：`Space` 聚合、`Z` 散开、`X` 抓照片、方向键旋转、`H` 隐藏界面

## 运行环境要求

- 浏览器：Chrome / Edge 最新版，支持 WebGL2 和 ES Module。
- 摄像头权限：手势识别需要调用摄像头；页面必须运行在 `localhost` 或 **HTTPS** 环境（GitHub Pages 满足）。
- 网络：Three.js、MediaPipe 运行时与手部模型通过 jsDelivr / Google Storage CDN 加载，首次打开需联网。
- 照片与音乐数据保存在当前浏览器的 IndexedDB 中，不同浏览器/设备不同步。
- 浏览器会限制音频自动播放：上传后若没有声音，点击界面上的 ⏯ 按钮即可播放；音频格式不被浏览器解码时会弹出提示。

## 本地预览

```powershell
# 在本目录启动静态服务器（不要直接双击 file:// 打开，摄像头与模块在 file:// 下可能受限）
python -m http.server 8080
# 浏览器访问 http://localhost:8080
```

## 目录结构

```
christmas-tree/
├── index.html   # 全部 HTML / CSS / JS 与场景逻辑，单文件自包含
├── README.md
└── .nojekyll    # 通知 GitHub Pages 跳过 Jekyll 处理
```

## 部署到 GitHub Pages

### 1. 安装并登录 GitHub CLI（本机已安装 Git 2.56 与 gh 2.106）

```powershell
gh auth login
# 选择 GitHub.com → HTTPS → 浏览器登录
```

### 2. 初始化、提交并创建远程仓库

在本目录（`index.html` 所在目录）执行：

```powershell
git init -b main
git add .
git commit -m "Grand Luxury Tree v17.6.5: Three.js + MediaPipe gesture Christmas tree"

# 用 gh 新建公开仓库并直接推送（替换 <仓库名>，建议 christmas-tree）
gh repo create <仓库名> --public --source=. --push
```

### 3. 开启 Pages

进入仓库 **Settings → Pages**：

- Source：`Deploy from a branch`
- Branch：`main`，目录：`/ (root)`
- Save，等待约 1 分钟。

访问：

```
https://<你的GitHub用户名>.github.io/<仓库名>/
```

> 如果希望仓库私有但 Pages 可访问，需要 GitHub Pro；公开仓库的 Pages 任何人可访问。

## 已知说明

- 手势阈值在 `processGestures()` 中：捏合距离 `pd < 0.05` 抓取，张开程度 `od > 0.4` 散开、`od < 0.2` 聚合；识别不准时可调整这两个阈值。
- 抓取照片取的是投影到屏幕中心最近的一张；没有照片时抓取会退回散开态。
- MediaPipe 模型来自 Google Storage，若网络不通，手势控制会降级失效，但界面与 3D 场景仍可用鼠标/键盘操作。
