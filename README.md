# 粥粥的科学游乐园 V5

专为幼儿设计的单屏科学互动小游戏。支持 iPad Safari、电脑浏览器，适合 iPad 横屏使用。

## 文件

- `index.html` — 游戏主页（始终保持这个文件名）
- `solar-system.html` — 找星球（3D 漫游；需联网加载 Three.js）
- `earth-moon.html` — 地球白天黑夜与整点钟表小游戏
- `moon-craters.html` — 陨石撞月球与月球能挡住吗
- `pulley-lab.html` — 拉绳吊箱子
- `flight-lab.html` — 起飞与降落
- `kids.css` — 所有儿童页通用样式，**不能漏传**
- `kids.js` — 音效、语音与奖励，**不能漏传**
- `*-advanced.html` — 上一版较详细的科学实验，供大人查看

## 部署到已有 GitHub Pages

1. 解压 ZIP。**不要上传 ZIP 文件本身。**
2. 打开已发布网站对应的 GitHub 仓库，在 `main` 分支、根目录选择 `Add file` → `Upload files`。
3. 把解压后的文件上传到仓库根目录（不是额外新建 `zhouzhou-universe-v5` 文件夹）；如提示已有同名文件，可按 GitHub 页面操作覆盖更新。
4. `Commit changes`。Pages 仍保持 `Deploy from a branch`、`main`、`/(root)`，无需重新设置。
5. 部署完成后，用 Safari 打开 `https://你的用户名.github.io/zhouzhou-universe/`，尝试刷新页面；如仍显示旧版可清除该站点缓存。

### iPad 操作小贴士

- 优先横屏。点击主页卡片进入小游戏；按“🏠 回主页”返回。
- 手指可拖动绳子、钟表；长按飞机油门。
- 交互采用 `touch-action: manipulation` 或 `touch-action: none`、触控指针处理与防重复双击来减轻 Safari 的双击放大问题。没有全站禁止无障碍手势。
- iPad 第一次发出声音要有点击操作。可用右上角的 `🔊` 控制声音。

## 教学和模拟限制

- 季节、昼夜、月相、陨石尺寸和飞机运动是儿童教学示意；不是真实天文历算、撞击物理或飞行操纵模型。
- “月球挡住陨石”展示的是某些几何轨道可能相撞，不代表月球能替地球阻挡大多数陨石。
- 保留旧版详细页面和 Three.js 太阳系，需联网加载第三方 CDN。
