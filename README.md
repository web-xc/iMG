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

现在全站一条规则：

```
Cache-Control: public, max-age=31536000, immutable
```

一年有效、不校验。这个仓库只有图片，没有 HTML/JS，全站长缓存不会误伤入口文件。
效果是**回头客第二次进同一篇文章，图片一个字节都不用重新请求**。

## 换图之后怎么让访客看到新的

`immutable` 的资源浏览器一年内不会再发请求，同名覆盖等于白改。两种正确做法：

1. **换个文件名**（推荐）。PicX 重名上传时本来就会自动加 `(1)`、`(2)`，让它加就行。
2. 在链接后面加版本参数，如 `?v=2`，URL 变了就是新缓存。

确有必须同名覆盖的，改完在 Vercel 控制台 Redeploy，并提醒访客强刷（Ctrl/Cmd + Shift + R）。

## Node.js 版本（`package.json`）

项目设置里的 Node.js Version 停在 18.x，而 Vercel 已禁用该版本，导致构建在克隆仓库后
立刻报错：

```
Found invalid or discontinued Node.js Version: "18.x"
```

`package.json` 里的 `engines.node` 优先级高于项目设置，所以把版本钉在仓库里：

```json
{ "engines": { "node": "26.x" } }
```

只写 `engines`，不要加 `scripts.build` —— 这个仓库没有构建产物，
一旦声明 build 脚本，Vercel 会去找 Output Directory，反而多一层出错点。

## 注意

- 本地克隆用 `git clone --filter=blob:none --depth=1` 就够，图片 blob 有几百 MB，
  日常只改配置的话没必要全量拉。
- 新增顶层目录不用改 `vercel.json`，单条 `/(.*)` 已覆盖全站。
