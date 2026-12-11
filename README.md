# Project1 · 简单网站（复刻版）

一个只有 HTML + CSS 的单页小网站，从 MDN 官方教学示例复刻而来，用来练手或当作静态站模板。

## 来源与许可

| 项 | 内容 |
|---|---|
| 原仓库 | [mdn/beginner-html-site-styled](https://github.com/mdn/beginner-html-site-styled) |
| 许可证 | **CC0 1.0 Universal**（公共领域，可自由使用、修改、商用，无需署名） |
| 复刻日期 | 2026-12-11 |

原项目的 `LICENSE`、`CODE_OF_CONDUCT.md`、`CONTRIBUTING.md`、`SECURITY.md` 一并保留，未做改动。

## 目录结构

```
Project1/
├── index.html          # 唯一页面
├── styles/style.css    # 全部样式
├── images/             # 图片资源
└── LICENSE             # CC0 许可证
```

## 怎么跑

直接双击 `index.html` 用浏览器打开即可，不需要安装任何依赖。

想用本地服务器（推荐，避免某些浏览器的 file:// 限制）：

```bash
npx serve .          # 需要 Node.js
# 或
python -m http.server 8000
```

然后访问 http://localhost:8000 。

## 可以改什么

- `index.html` 里的 `<h1>`、正文和 `<img>` —— 换成你自己的标题、介绍和头像
- `styles/style.css` 里的颜色、字体、布局 —— 改 `body` 的背景、`h1` 的字号等
- `images/` 里替换成自己的图片

改完提交推送到 GitHub：

```bash
git add -A
git commit -m "更新页面内容"
git push
```
