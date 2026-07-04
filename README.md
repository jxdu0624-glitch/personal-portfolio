# 杜嘉鑫 — AI 产品经理作品集

> 在线访问：**[jxdu0624-glitch.github.io/personal-portfolio](https://jxdu0624-glitch.github.io/personal-portfolio/)**

AI 产品经理个人作品集网站，聚焦 AI 硬件、B 端 PaaS 平台、数据产品与商家经营产品案例。

## 技术栈

纯原生 HTML + CSS + JavaScript，零依赖（仅 particles.js CDN），单文件部署。

## 功能特点

- 暗色主题，渐变光效背景
- 侧边目录导航，滚动自动高亮
- 打字机效果代码风格个人签名
- 时间线滚动动画（经历区）
- 项目画廊 + 灯箱预览
- 矩阵雨 + 扫描线 + 粒子特效
- 鼠标轨迹拖尾 + 光晕跟随
- 全响应式，移动端适配

## 本地预览

直接双击 `index.html` 在浏览器中打开即可。如果遇到跨域限制，使用本地服务：

```bash
python3 -m http.server 4173
# 访问 http://127.0.0.1:4173/
```

## 目录结构

```
personal-portfolio/
├── index.html          # 主页面（单文件）
├── images/             # 图片素材
│   ├── photo-hero-*.svg
│   ├── photo-about.svg
│   ├── logo-*.svg
│   ├── project*-cover.svg
│   ├── project*-detail-*.svg
│   └── metric-project*.svg
└── README.md
```

## 部署

通过 GitHub Pages 自动部署，推送 `main` 分支即自动更新线上站点。
