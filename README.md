# 下一站是哪 · 旅行抽卡

撕开旅行卡包，抽取 18 个目的地的风景卡片，集齐你的旅行图鉴。

**在线体验**：部署后访问 https://ckxkx.github.io/next-trip/

> 基于 [Lone3m-tech/prism-holo-pack](https://github.com/Lone3m-tech/prism-holo-pack) 改造，原项目为 MIT 许可的原生 Web 撕包抽卡实验。

---

## 功能

- **撕开卡包**：按住封口横向拖动撕开，或直接点击拆包；松手可弹性回弹。
- **摇包验包**：拆封前摇一摇，封口会透出本包最高稀有度的光晕。
- **翻牌揭晓**：5 张卡牌扇形展开，可单点翻开、横扫连翻或一键翻开；高稀有度卡牌会触发冲击波与光效。
- **旅行图鉴**：18 个目的地，记录收集进度，已收录的卡牌可以放大检视，数据保存在浏览器本地。
- **保底机制**：每 3 包必出超稀有以上卡牌；“全闪测试”可强制下一包为全闪包。
- **双光效舞台**：暗房聚光 / 白昼展台，右上角切换。
- **零依赖**：纯 HTML、CSS、JavaScript，音效由 Web Audio API 实时合成，不需要安装任何包。

## 目的地一览

| 稀有度 | 目的地 | 地区 |
| --- | --- | --- |
| ◆ 普通 | 洱海 | 云南 |
| ◆ 普通 | 漓江 | 广西 |
| ◆ 普通 | 阳朔 | 广西 |
| ◆ 普通 | 丽江 | 云南 |
| ◆ 普通 | 西湖 | 浙江 |
| ◆ 普通 | 鼓浪屿 | 福建 |
| ◆◆ 稀有 | 虎跳峡 | 云南 |
| ◆◆ 稀有 | 张家界 | 湖南 |
| ◆◆ 稀有 | 张掖丹霞 | 甘肃 |
| ◆◆ 稀有 | 三亚 | 海南 |
| ◆◆◆ 全息 | 青海湖 | 青海 |
| ◆◆◆ 全息 | 九寨沟 | 四川 |
| ◆◆◆ 全息 | 长城 | 北京 |
| ★★★ 超稀有 | 喀纳斯 | 新疆 |
| ★★★ 超稀有 | 布达拉宫 | 西藏 |
| ★★★ 超稀有 | 莫高窟 | 甘肃 |
| ✦✦✦ 秘藏 | 黄山 | 安徽 |
| ✦✦✦ 秘藏 | 桂林 | 广西 |

## 快速运行

需要 Node.js 18 或以上（也可以用任意静态服务器）：

```bash
node server.mjs
# 或
npm start
```

然后在浏览器打开 `http://127.0.0.1:4180`。不能直接双击 `index.html`，浏览器的 `file://` 协议不支持 ES Module。

## 玩法

1. **验包**：左右晃动鼠标，或点击底部 `摇包验包`。
2. **拆包**：按住顶部 `◀ TEAR SEAL ⟶` 横向拖动，或直接点击卡包。
3. **翻牌**：点击卡背单翻，或按住横扫连翻；翻开后点击卡牌可放大检视。
4. **图鉴**：点击左下角 `典藏册` 查看进度，点击已收录的卡牌重温。

## 项目结构

```text
.
├── index.html                  # 页面结构：顶栏、三维舞台、底部控制台与图鉴弹窗
├── package.json                # 项目信息与启动脚本
├── server.mjs                  # 零依赖本地静态服务
├── LICENSE                     # MIT 许可与品牌资产说明
├── .github/workflows/pages.yml # GitHub Pages 自动部署
├── assets/
│   ├── brand/                  # 舞台光学玻璃背景（暗房 / 白昼两套）
│   ├── characters/             # 吉祥物与立体角色透明 PNG
│   └── destinations/           # 18 个目的地的风景照片
├── scripts/
│   └── generate-assets.mjs     # 数学 SDF 光线步进渲染角色素材（可选）
└── src/
    ├── cards-config.js         # 唯一数据入口：目的地卡池、稀有度与包装主题
    ├── main.js                 # 撕裂几何、粒子、抽卡状态机与界面联动
    ├── sound.js                # Web Audio API 实时音效
    └── styles.css              # 舞台光影、铝箔材质、卡牌与全息样式
```

## 自定义卡池

所有卡片数据都在 `src/cards-config.js` 的 `CARD_POOL` 中：

- **换照片**：把卡牌的 `photo` 改成你的横图路径（建议 1280px 宽的 JPG），会被裁切填满画窗。
- **整张卡面**：添加 `fullArtImage: 'assets/your-card.png'`，即可直接使用完整设计的卡面。
- **增减目的地**：增加或删除卡牌对象，并同步更新 `serial`（如 `019/019`）。稀有度分布决定开包概率，见 `src/main.js` 的 `generatePackRoll`。

## 部署到 GitHub Pages

本项目是纯静态网站，无需构建。`.github/workflows/pages.yml` 会在每次推送到 `main` 分支时自动部署：

1. 在仓库的 **Settings → Pages** 中，把 **Source** 设为 **GitHub Actions**（工作流会尝试自动启用）。
2. 推送到 `main`，在 **Actions** 页面等待 `Deploy to GitHub Pages` 完成。
3. 访问 `https://<用户名>.github.io/<仓库名>/`。

## 图片、版权与许可

- **目的地照片**来自 [Wikimedia Commons](https://commons.wikimedia.org/)，版权归各照片的原作者所有，多为知识共享（CC）授权。在公开发布前，请逐张核对授权条款并标注署名。
- **舞台背景**（`assets/brand/stage-optical-*.webp`）来自原项目，LICENSE 中注明为 SimpleMkt 的品牌资产。正式用于自己的网站前，请替换为你自己的背景图。
- **代码**基于原项目的 MIT 许可，详见 [`LICENSE`](LICENSE)。
