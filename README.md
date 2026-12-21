# Public

个人页面合集，通过 GitHub Pages 发布。

## 目录结构

```
formyself/
├── index.html          # 首页导航，列出所有页面
├── weight/
│   └── index.html      # 体重记录（12.15–12.21）
└── README.md
```

每个网页独立放在各自的子目录里，互不影响。

## 如何新增一个网页

1. 新建子目录，例如 `my-page/`，把页面入口命名为 `index.html` 放进去；
2. 打开根目录的 `index.html`，复制一份 `<a class="card">...</a>` 卡片块，修改 `href="my-page/"` 和标题、描述；
3. 提交并推送，Pages 会自动更新，访问 `https://<用户名>.github.io/formyself/my-page/` 即可。
