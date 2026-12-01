# 我的个人博客

一个使用纯 HTML/CSS 编写的静态个人博客，托管于 GitHub Pages。

## 本地预览

直接用浏览器打开 `index.html` 即可，无需任何构建步骤。

## 目录结构

```
my-blog/
├── index.html          # 首页（文章列表）
├── about.html          # 关于页
├── posts/
│   └── hello-world.html  # 第一篇文章
└── css/
    └── style.css       # 全站样式
```

## 如何添加新文章

1. 在 `posts/` 目录下新建一个 HTML 文件（可复制 `hello-world.html` 作为模板）。
2. 在 `index.html` 中添加一条 `post-item`，链接到新文章。
3. 提交并推送到 GitHub，Pages 会自动更新。
