# JOBTI 发布说明

这个项目当前是一个纯静态网页，只有 `index.html`，不依赖后端服务。

这意味着：

- 可以直接部署成公开 HTTPS 链接。
- 手机、微信内置浏览器、PC 浏览器都可以访问。
- 访问者看到的是托管平台的地址，不会直接连接到你的个人电脑。
- 当前版本不会采集答题记录到后台，只负责本地计算结果和分享链接。

## 我建议的发布方式

### 方案 A：腾讯云 EdgeOne Pages

适合你现在这个单文件网页，也更符合你“不暴露个人机器”的要求。

官方文档：

- [腾讯云 EdgeOne Pages 快速部署网站](https://www.tencentcloud.com/document/product/1145/70404?lang=en)

操作思路：

1. 登录 EdgeOne Pages 控制台。
2. 选择“通过上传文件创建”或“直接上传”。
3. 上传当前目录里的文件，确保 `index.html` 在根目录。
4. 部署成功后，平台会给你一个预览链接。
5. 你确认没问题后，可以继续绑定自己的自定义域名。

提醒：

- 腾讯云官方文档提到，创建项目时可以直接上传文件。
- 官方文档也提到，加速区域会影响自定义域名是否需要备案，正式上线前记得看控制台提示。

### 方案 B：Cloudflare Pages

如果你想最快拿到一个公开测试链接，这个也很省事。

官方文档：

- [Cloudflare Pages Direct Upload](https://developers.cloudflare.com/pages/get-started/direct-upload/)

操作思路：

1. 打开 Cloudflare Pages。
2. 选择 `Direct Upload`。
3. 直接拖拽整个项目文件夹，或者拖拽 zip 包。
4. 部署后会得到一个 `*.pages.dev` 链接。

适合先做测试分享，不需要你的电脑持续开机。

### 方案 C：GitHub Pages

如果你习惯用 Git/GitHub 管理版本，可以走这个方案。

官方文档：

- [Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)

操作思路：

1. 新建一个 GitHub 仓库。
2. 把当前目录文件上传到仓库根目录。
3. 在仓库里开启 GitHub Pages。
4. 平台会发布成一个 `https://<你的账号>.github.io/<仓库名>/` 的链接。

这个目录里我已经加了 `.nojekyll`，用于避免 GitHub Pages 对纯静态文件做不必要的 Jekyll 处理。

## 当前页面我已经做的发布适配

- 分享结果时会附带可点击链接，不再只是纯文本。
- 新增 `?result=类型` 和 `?match=类型` 的落地页逻辑，别人点开链接后能直接进入对应分享场景。
- 增加了手机端和微信复制失败时的手动复制弹层。
- 补了适合分享预览的基础元信息。
- 调整了安全区和触控细节，手机端更稳一些。

## 你真正要发给别人的是什么

不是把 `index.html` 发给别人，而是把部署后得到的 HTTPS 链接发给别人。

例如：

- 主页链接：`https://你的域名/`
- 结果分享链接：`https://你的域名/?result=SOLO`
- 邀请匹配链接：`https://你的域名/?match=SOLO`

## 上线前检查

- `index.html` 是否在上传目录根部。
- 打开的是否是 `https://` 链接。
- 手机微信里点击是否能正常进入页面。
- 分享按钮复制出来的链接是否还是线上域名而不是本地文件路径。
- 如果用了自定义域名，检查证书和域名解析是否已经生效。
