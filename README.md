# 薯薯改装室 · Susu Build Lab

免费的 3D 改车、露营车设计工具，由 **薯薯带你看车 · Susu Auto Hub** 制作。
网址：https://susuautohub.github.io/susu-build-lab/

## 上线（GitHub Pages）
1. 在 GitHub 建一个 **Public** 仓库，名字用 `susu-build-lab`（用别的名字的话，要改下面第 2 步的 `site`）。
2. 把这个文件夹里的所有文件上传到仓库根目录（包括 `.nojekyll` 和 `vendor/`）。
3. 仓库 **Settings → Pages → Build and deployment**：Source 选 *Deploy from a branch*，Branch 选 `main`、文件夹 `/ (root)`，按 Save。
4. 等一两分钟，打开 https://susuautohub.github.io/susu-build-lab/ 就能用。

## 填你的主页链接、视频和赞助
打开 `index.html`，搜索 `Susu Auto Hub settings`，在 `SUSU` 里填：
- `site`：网站网址（分享图上的二维码和网址会用它）
- `links`：每行最后一个 `''` 里填对应平台的主页链接，空着的不会显示
- `latest`：最新视频的标题和链接（显示在推广卡片上）
- `whatsapp`：合作咨询用的号码，例如 `60123456789`（空着就不显示）
- `donate.qr`：DuitNow 二维码图片的文件名，例如 `donate.png`（把图片也上传到仓库）
- `donate.kofi`：Ko-fi / Buy Me a Coffee / PayPal.me 链接

改好后在 GitHub 网页上直接编辑保存（Commit），一两分钟后网站会自动更新。

## 文件
- `index.html`：整个 App
- `og.jpg`：链接分享到 WhatsApp / Facebook 时显示的预览图
- `favicon.svg`：网页图标
- `vendor/three.min.js`：3D 引擎（Three.js r128，MIT 许可），CDN 打不开时的备用
