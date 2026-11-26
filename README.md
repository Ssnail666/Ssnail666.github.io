# Ssnail666 的博客

个人博客，托管在 GitHub Pages：https://Ssnail666.github.io

纯 HTML/CSS 零依赖，无构建步骤。支持深色/浅色模式切换、响应式、中文排版优化。

## 日常更新流程

写新文章只需三步：

1. 复制 `posts/` 里任意一篇作模板，改标题、日期和内容
2. 在 `index.html` 的文章列表最上面加一个 `post` 块
3. 提交推送：

```bash
git add . && git commit -m "post: 文章标题" && git push
```

## 目录结构

```
blog/
├── index.html                       # 首页（文章列表 + 个人介绍）
├── about.html                       # 关于我
├── 404.html                         # 404 页面
├── css/style.css                    # 全站样式（含深色模式变量）
└── posts/                           # 文章目录
    ├── hello-world.html
    └── github-pages-deploy.html
```

## 后续可扩展

- RSS 订阅（feed.xml）
- giscus 评论系统（基于 GitHub Discussions）
- 脚本自动生成文章列表
- 自定义域名 + HTTPS
