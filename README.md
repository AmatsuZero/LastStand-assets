# LastStand-assets

本仓库是 LastStand 博客**对外发布专用图床**，只存放 syndicate 发布管线自动生成的图片，
不参与博客本站构建，也不出现在 LastStand 的任何页面里。

## 用途

掘金为防 XSS 会过滤 `<style>` 和内联样式，导致文章里靠 CSS 着色的手写 HTML 架构图
（`arch-diagram` / `pc-helper-diagram`）只剩裸文本节点、层级和箭头全丢。发布管线会在产物层
把这些 HTML 块用 Chrome headless 渲染成 PNG，上传到这里，再把 HTML 块替换成图片引用。

图片只服务掘金外发，不进 LastStand 仓库、不进博客页面、不碰 `content/posts/**` 源文件。

## 图片引用格式

通过 jsDelivr CDN 引用，匿名可访问：

```
https://cdn.jsdelivr.net/gh/AmatsuZero/LastStand-assets@main/<sha>.png
```

## 文件命名

`<sha>.png`，其中 `sha = sha256(HTML 块内容)`。内容不变则文件名不变、URL 稳定，
重复发布不会堆积新图片。

## 重要：不要删除任何 PNG

已发布文章正文引用了这些 URL。删除仓库里的 PNG 会导致掘金文章里的图片裂开（404）。
这些文件由发布管线自动管理，不需要也不应该手动增删。

## 生成机制

代码在 LastStand 主仓库 `scripts/syndicate/`：

- `src/htmlBlockToImage.js`：识别可配置 class（`DEFAULT_HTML_BLOCK_CLASSES`）、Chrome CDP 渲染 PNG
- `src/githubCdnUploader.js`：上传适配器，把 PNG 推到本仓库、返回 jsDelivr URL

掘金发布默认开启图片化；`SYNDICATE_HTML_TO_IMAGE=0` 可临时关闭（调试/回退）。
新文章只要用约定 class 包裹 HTML 块即可自动图片化，无需改代码。换图床只需替换 uploader 适配器。

## 为什么不放在本站 static/ 或用掘金图床

- 掘金 CLI 图床返回 `p0-xtjj-private.juejin.cn` 的 private URL，匿名访问 403，未登录读者看不到图。
- 免费图床（imgur / SM.MS 等）要么大陆不可达，要么无免费方案或随时死链，不适合长期复用。
- 本站 `static/` 会让图片进 LastStand 仓库，与「图片只服务掘金外发」的边界冲突。

GitHub 公开仓库 + jsDelivr 稳定、免费、匿名可访问、国内可达，且图片完全独立于博客仓库。
