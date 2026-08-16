# ⚡ Star Shooting

一款单人竞技场生存射击游戏，纯前端、单文件、打开浏览器就能玩。8 个角色，每个都有自己的枪械、移动速度和大招。

游戏本体就是 `index.html` 一个文件 —— 没有构建步骤、没有依赖安装、没有后端。

## 玩法

- **移动**：`WASD` / 方向键 / 屏幕按钮
- **射击**：鼠标瞄准，**按住**左键开火（手机：在竞技场上按住并拖动）
- **大招**：能量条满后按 `空格` 或点 ULT 按钮
- **补给**：🩹 医疗包回血 · 💣 炸弹清屏 · ⭐ 星星临时双倍伤害
- 敌人会随时间变强。冲锋兵（charger）冲刺前会亮红圈预警 —— 看到就闪开

成绩（最高分 + 每个角色的排行）存在浏览器本地 localStorage 里，不上传任何地方。

## 部署

任意静态托管都可以，把仓库根目录发布出去即可。

**GitHub Pages**：仓库 Settings → Pages → Source 选 `Deploy from a branch` → 分支 `main`、目录 `/ (root)` → Save。几十秒后就能通过 `https://<用户名>.github.io/vb-xil/` 访问。

**Netlify / Vercel / Cloudflare Pages**：直接连这个仓库，build command 留空，publish directory 填 `/`。

**itch.io**（上架浏览器游戏最常见的渠道）：把 `index.html` 打包成 zip 上传，Kind of project 选 `HTML`，勾选 "This file will be played in the browser"。itch 会自动认 `index.html` 作为入口。注意 itch 的默认 iframe 尺寸建议设成 **1000 × 800** 左右，并勾选 fullscreen button。

本地预览（`file://` 直接双击打开也能玩）：

```bash
python3 -m http.server 4321
```

## 上架用的简介（可直接复制）

> **Star Shooting** — An arena survival shooter you can play in your browser. Pick one of 8 pilots, each with their own blaster, speed, and ultimate, and hold out as the waves get meaner. Grab supplies, dodge everything, chase the high score. No install, no account.

标签建议：`shooter` `survival` `arcade` `singleplayer` `html5` `top-down`

## 技术说明

- 单个 `index.html`，约 1200 行：内联 CSS + 内联 JS，无打包工具
- 所有美术都是 Canvas 2D 手绘矢量（角色、敌人、场景全部代码画出来的），没有图片资源
- 音效和背景音乐用 Web Audio API 实时合成，没有音频文件
- 除 Google Fonts 外没有任何外部依赖，断网也能玩
- 字体用 Google Fonts（Baloo 2 / Nunito），加载失败会回退到系统字体
