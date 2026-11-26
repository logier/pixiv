# pixiv

博客用 Pixiv 图床（GitHub + jsDelivr）。

- 1000 张精选图，统一压缩为宽 1280 WebP（q75），约 146MB
- 因 jsDelivr 对单个仓库有 **50MB** 限制，图片分片存放在 4 个仓库：
  - `logier/pixiv-1`（250 张，31.4MB）
  - `logier/pixiv-2`（250 张，36.4MB）
  - `logier/pixiv-3`（250 张，37.5MB）
  - `logier/pixiv-4`（250 张，40.9MB）
- 本仓库保存完整索引 `index.json`（含每张图的 `repo` 与 `url`）
- 原图仍保留在本地 `C:\Users\logie\Downloads\pixiv`，仓库只存压缩后的展示版本

## 索引

```text
https://cdn.jsdelivr.net/gh/logier/pixiv@main/index.json
```

每条记录字段：`file`、`title`、`author`、`width`、`height`、`bytes`、`repo`、`url`。

## 引用方式

直接用索引里的 `url`，或按分片拼：

```text
https://cdn.jsdelivr.net/gh/logier/pixiv-1@main/img/<file>
https://cdn.jsdelivr.net/gh/logier/pixiv-2@main/img/<file>
https://cdn.jsdelivr.net/gh/logier/pixiv-3@main/img/<file>
https://cdn.jsdelivr.net/gh/logier/pixiv-4@main/img/<file>
```

示例：

```html
<img src="https://cdn.jsdelivr.net/gh/logier/pixiv-1@main/img/114141067_p0.webp" alt="">
```

```css
background-image: url("https://cdn.jsdelivr.net/gh/logier/pixiv-3@main/img/107601706_p0.webp");
```

## 说明

- 4 个分片仓库都在 50MB 以下，可以直接用 `@main`；更新图片后 jsDelivr 会缓存，刷新缓存可访问 `https://purge.jsdelivr.net/gh/logier/<repo>@main/<path>`。
- 本仓库自身超过 50MB，图片不通过 jsDelivr 分支路径提供（仅 `index.json` 正常），图片请用分片地址。
- 图片版权归原作者所有，仅个人博客展示使用。
