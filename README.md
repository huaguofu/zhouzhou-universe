# 粥粥的宇宙探险队 · 网站 v2

适合放到 GitHub Pages 的三页静态网站，无须构建命令、服务器或 npm 安装。

## 必须上传的 3 个 HTML 文件

```text
zhouzhou-universe/       ← GitHub 已有仓库的根目录
├── index.html           ← 新主页，替换原 index.html
├── solar-system.html    ← 原来的三维太阳系页面（升级了导航）
└── earth-moon.html      ← 新的地球、太阳、月亮实验室
```

请**解压本压缩包后，将上面 3 个 HTML 文件上传到 GitHub 仓库根目录**；不要只上传整个 zip 文件，否则 GitHub Pages 无法把它当成站点自动解压。

## 更新已有 GitHub Pages

1. 登录 GitHub，进入之前已经部署成功的仓库，切换到 `main` 分支的 `Code` 页面。
2. 点击 `Add file` → `Upload files`。
3. 将 `solar-system.html`、`earth-moon.html` 上传并 `Commit changes`。
4. 上传新版本 `index.html`，覆盖旧的主页并 `Commit changes`。如网页提示同名冲突，可先在 GitHub 上将旧的 `index.html` 删除并提交，再上传新的主页。
5. 不需要新建仓库，也不需要修改你之前设好的 `Settings` → `Pages`（保持 `Deploy from a branch`、`main`、`/(root)`）。
6. 发布后依次打开：
   - `https://用户名.github.io/仓库名/`（主页）
   - `https://用户名.github.io/仓库名/solar-system.html`（太阳系）
   - `https://用户名.github.io/仓库名/earth-moon.html`（地日月实验）

如果旧版本仍显示，稍后刷新网页，或使用 Safari 新建私密标签页重新打开。

## 使用说明

- 主页：选择相应小实验。
- 地球实验：点击月份，旋转表盘调整北京时间，使用上午/下午按钮区分 12 小时。
- 点击“看一天怎样过去”自动展示一天明暗变化；可以暂停。
- 左侧场景可拖动观察、双指缩放，按“跟着佛山”可以让佛山始终朝向镜头，方便看当地昼夜。
- 地轴指向在年度公转中近似不变，四季与太阳直射纬度变化有关。

**注意：** 三维页面从 CDN 加载 Three.js，第一次打开需要联网。太阳系大小、轨道距离、地表纹理和月球位置是适合儿童观察的近似示意；不能据此进行真实天象预报。

## 后续增加页面

可新增 `moon-craters.html` 等文件，再在主页 `index.html` 新增一张链接到 `./moon-craters.html` 的实验卡片。仍然部署在同一个仓库即可。
