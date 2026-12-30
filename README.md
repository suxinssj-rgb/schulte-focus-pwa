# 专注力训练营 PWA

## 文件说明
- `index.html`：舒尔特方格训练应用
- `manifest.webmanifest`：PWA 应用信息
- `service-worker.js`：离线缓存与更新
- `icons/`：应用图标

## 部署要求
PWA 必须通过 HTTPS 域名访问（或在 localhost 测试），不能仅通过 `file://` 双击 HTML 完成安装。

## 最简单的部署方式：GitHub Pages
1. 登录 GitHub，新建一个公开仓库，例如 `schulte-focus-pwa`。
2. 上传本压缩包内的所有文件和 `icons` 文件夹（注意：上传文件本身，不要只上传 ZIP）。
3. 打开仓库 Settings → Pages。
4. 在 Build and deployment 中选择 Deploy from a branch。
5. Branch 选择 `main`，目录选择 `/ (root)`，保存。
6. 等待 GitHub Pages 发布，打开页面提供的 HTTPS 地址。

## iPhone 安装
1. 用 iPhone 的 Safari 打开部署后的 HTTPS 地址。
2. 点击 Safari 的分享按钮。
3. 选择“添加到主屏幕”。
4. 确认名称并添加。之后从主屏幕图标启动。

## Android 安装
用 Chrome 打开 HTTPS 地址，选择“安装应用”或“添加到主屏幕”。

## 离线说明
首次联网打开时，Service Worker 会缓存应用外壳。首次缓存完成后，再次打开可离线使用。
成绩保存在当前设备浏览器的 localStorage 中，不会自动同步到其他设备。
