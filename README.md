# pixiv

博客用 Pixiv 图片图床（GitHub + jsDelivr）。

- 图片：1000 张精选，统一压缩为宽 1280 的 WebP（q75），总计约 146MB
- 索引：`index.json`，字段 `file / title / author / width / height / bytes`
- 原图仍保留在本地 `C:\Users\logie\Downloads\pixiv`，本仓库只存压缩后的展示版本

## 直接引用

```text
https://cdn.jsdelivr.net/gh/logier/pixiv@main/img/<file>
```

示例：

```html
<img src="https://cdn.jsdelivr.net/gh/logier/pixiv@main/img/85417387_p0.webp" alt="">
```

CSS 背景同理：

```css
background-image: url("https://cdn.jsdelivr.net/gh/logier/pixiv@main/img/85417387_p0.webp");
```

## 说明

- 仓库必须是 public，jsDelivr 才能读取；默认走 `main` 分支。
- jsDelivr 会缓存文件；更新图片后如未生效，可访问 `https://purge.jsdelivr.net/gh/logier/pixiv@main/<路径>` 刷新缓存。
- 图片命名优先取原文件名里的 `作品ID_p页码`，重名时追加短哈希。
- 本仓库仅用于个人博客展示，图片版权归原作者所有。
