# 粥粥的小小科学实验室 V4

静态多页面互动网站，适合 GitHub Pages 和 iPad Safari 使用。无需安装软件或运行构建命令。首页固定 `index.html`。

## 六个必须上传的 HTML 文件

```text
zhouzhou-universe/
├── index.html           # V4 主页（更新）
├── solar-system.html    # 太阳系3D漫游（原 V3，保留）
├── earth-moon.html      # 地球、月亮与时钟（原 V3，保留）
├── moon-craters.html    # 月球陨石撞击（原 V3，保留）
├── pulley-lab.html      # 新增：定滑轮、动滑轮、组合滑轮
└── flight-lab.html      # 新增：飞机起飞、降落、风向实验
```

`README.md` 可以选传，它不是网站必须文件。不要直接把 ZIP 上传作为网站，须先解压并把 HTML 文件放到仓库 **main 分支根目录**。

## 如何在现有 GitHub Pages 仓库更新

如果原来 V3 已正常发布，**推荐只变更以下 3 个文件**：

1. 在仓库的 Code 页切换到 `main`，选择 **Add file → Upload files**，先上传新文件 `pulley-lab.html` 和 `flight-lab.html`，点击 **Commit changes**。
2. 更新旧的 `index.html`：打开仓库里的旧 `index.html`，使用右上角编辑铅笔，将内容替换为新版 `index.html` 的代码并 **Commit changes**；或先删除旧文件提交，再上传新的 `index.html`。
3. 不用重复设置 Settings → Pages，稍等 GitHub Pages 发布完成，用 Safari 刷新网站。如果看见缓存的旧首页，可用无痕窗口验证。

也可一次上传整个解压文件夹里的 6 个 HTML（同名覆盖上传方式可能受 GitHub 网页限制）。

假设 GitHub 用户名 `yourname`、仓库名 `zhouzhou-universe`：
- 主页：`https://yourname.github.io/zhouzhou-universe/`
- 滑轮：`https://yourname.github.io/zhouzhou-universe/pulley-lab.html`
- 飞机：`https://yourname.github.io/zhouzhou-universe/flight-lab.html`

注意：一定要放在 **仓库根目录**，不要把解压出来的 `zhouzhou-universe-v4` 文件夹整体放进去，否则主页中的相对链接会找不到。

## 新增实验玩法

### 滑轮起重机
- 先选定滑轮、动滑轮、组合滑轮；再选择 8/20/40 公斤的模拟箱子。
- **手指拖动图中的黄色把手向下**，也可以点击「拉一把」，比较吊升高度、拉绳距离和理想拉力。
- 固定滑轮需拉的绳子约等于箱子升高距离、理想拉力约为重物重量；动滑轮是 2 段绳子托住重物，组合滑轮是 4 段。演示忽略摩擦/绳重。

### 飞机起飞与降落
- 切换起飞/降落，调节推力、机头、襟翼、起落架及迎面/顺风。
- 选择好设置点「开始飞行」，动态观察空速、地速、离地高度。可以暂停、重来或使用提示预设。
- **这是教学性的玩具模型，不是真实飞行/机场操作程序或训练工具。** 数值仅用于比较物理趋势。
- 两个新增页面均为纯 HTML/CSS/JavaScript，不需要联网加载第三方库；原有 3D 页面仍可能依赖在线 Three.js 库。

## 知识依据
- UCSC Pulley Mechanical Advantage: https://ucscphysicsdemo.sites.ucsc.edu/physics-5a6a/pulley-mechanical-advantage/
- TeachEngineering Powerful Pulleys: https://www.teachengineering.org/lessons/cub_simple_lesson05
- NASA Glenn Factors That Affect Lift: https://www1.grc.nasa.gov/beginners-guide-to-aeronautics/factors-that-affect-lift/
- NASA Glenn Forces in a Climb: https://www1.grc.nasa.gov/beginners-guide-to-aeronautics/forces-in-a-climb/
