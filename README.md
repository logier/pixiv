# Pixiv 图床（全量 9099 张）

个人博客用的图片仓库：Pixiv 图片统一压缩为 **640px 宽 WebP**，共 **9099 张 / 432 MB**，分布在 9 个子仓库中。

## 两种访问方式

| 方式 | 地址 | 说明 |
| --- | --- | --- |
| GitHub Pages（国内推荐） | `https://logier.github.io/<repo>/img/<file>` | 直连可访问，已验证 |
| jsDelivr（海外） | `https://cdn.jsdelivr.net/gh/logier/<repo>@main/img/<file>` | 国内访问会被 301 到 raw.githubusercontent.com，可能打不开 |

`<repo>` 为 `pixiv-a1` ~ `pixiv-a5`、`pixiv-1` ~ `pixiv-4`，具体归属见 `index.json` 的 `repo` 字段。

## 示例

```html
<img src="https://logier.github.io/pixiv-a1/img/100011517_p0.webp" alt="" loading="lazy">
```

```yaml
# Hexo front matter
top_img: https://logier.github.io/pixiv-a1/img/100011517_p0.webp
cover: https://logier.github.io/pixiv-a1/img/100011517_p0.webp
cover_type: img
```

## 索引

`index.json`：9099 条，字段 `file / title / author / width / height / bytes / repo / url / pages`。

- Pages 索引：`https://logier.github.io/pixiv/index.json`
- jsDelivr 索引：`https://cdn.jsdelivr.net/gh/logier/pixiv@main/index.json`

## 说明

- 图片由原图批量压缩（640px、WebP q58），适合网页展示，不适合印刷/大图需求。
- 移除重复图片 5 张、跳过过小图片；个别非 UTF-8 目录名文件未能读取。
- jsDelivr 对单个仓库有 50 MB 的包体积限制，所以拆分为 9 个仓库；每个仓库都已开启 GitHub Pages。
- 图片版权归原作者所有，仅用于个人博客展示，请勿商用。
