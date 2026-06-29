# TripIndex Pages

TripIndex 的公开支持页面和隐私政策页面。

这个仓库只包含 App Store Connect 需要访问的静态网页，不包含 TripIndex App 源码、后端代码、配置文件或密钥。

## 页面

- `support.html`
- `privacy.html`

## GitHub Pages 发布

推荐创建一个新的公开 GitHub 仓库，例如 `tripindex-pages`，然后把这个目录推送到该仓库。

进入 GitHub 仓库页面后：

1. 打开 `Settings`。
2. 进入 `Pages`。
3. 在 `Build and deployment` 里选择 `Deploy from a branch`。
4. `Branch` 选择 `main`，目录选择 `/root`。
5. 保存并等待部署完成。

如果 GitHub 用户名是 `<github-user>`，仓库名是 `tripindex-pages`，最终 URL 通常是：

```text
https://<github-user>.github.io/tripindex-pages/support.html
https://<github-user>.github.io/tripindex-pages/privacy.html
```

这两个 URL 可以分别填写到 App Store Connect 的 Support URL 和 Privacy Policy URL。

## 本地预览

```sh
python3 -m http.server 8765
```

然后打开：

```text
http://127.0.0.1:8765/support.html
http://127.0.0.1:8765/privacy.html
```
