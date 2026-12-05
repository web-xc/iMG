# iMG

博客图床，由 Vercel 托管，对外域名为 `cdn.webxc.eu.org`。
图片通过 [PicX](https://github.com/XPoet/picx) 上传，仓库里只有图片，没有构建步骤。

## 目录

| 目录 | 内容 |
| --- | --- |
| `posts/` | 文章配图（带序号后缀） |
| `postss/` | 早期文章配图（中文名） |
| `iMG/` | 更早的杂图 |
| 根目录 | PicX 直接上传、未分目录的图片 |

## 缓存策略（`vercel.json`）

Vercel 对静态文件的默认响应头是 `Cache-Control: public, max-age=0, must-revalidate`，
等于每次打开页面都要为每张图回源做一次协商缓存。国内一次 RTT 500ms 量级，
一篇文章十几张图就会把首屏拖到秒级甚至十几秒。

现在按「文件名是否会被复用」分两档：

| 路径 | Cache-Control | 含义 |
| --- | --- | --- |
| `/posts/`、`/postss/`、`/iMG/` | `public, max-age=31536000, immutable` | 一年，不校验。文件名基本一次写入不再变 |
| 根目录下的图片（按扩展名匹配） | `public, max-age=604800, stale-while-revalidate=86400` | 7 天，过期后先给旧图、后台再更新 |

根目录单独放宽，是因为 `404.jpg`、`siteshot.jpg` 这类“站点门面”图可能被同名替换，
一年 immutable 会把人锁死在旧图上。`stale-while-revalidate` 保证过期瞬间也不卡。

## 换图之后怎么让访客看到新的

`immutable` 的资源浏览器一年内不会再发请求，同名覆盖等于白改。三种处理方式：

1. **换个文件名**（推荐）。PicX 重名上传时本来就会自动加 `(1)`、`(2)`，直接让它加。
2. 在链接后面加版本参数，如 `?v=2`，URL 变了就是新缓存。
3. 确有必须同名覆盖的，改完在 Vercel 控制台 Deployments 里 Redeploy，
   并提醒访客强刷（Ctrl/Cmd + Shift + R）。

## 注意

- 仓库是 blobless 浅克隆也行，反正只有图片，本地不需要全量历史。
- 新增顶层目录时记得在 `vercel.json` 里补一条 `source`，否则那个目录会退回默认的 `max-age=0`。
