# Strand-Legal（公开 GitHub Pages）

主工程 `Han-Logic-Lee/Strand` 为 **Private**；本目录单独发布到 **Public** 仓库，供 App Store 隐私政策 URL 使用。

## 上线后的 URL

| 页面 | URL |
|------|-----|
| 隐私政策 | https://han-logic-lee.github.io/Strand-Legal/privacy.html |
| 用户协议 | https://han-logic-lee.github.io/Strand-Legal/terms.html |
| 首页 | https://han-logic-lee.github.io/Strand-Legal/ |

`LegalConfig.swift` 与 `AppStore/metadata/*/privacy_url.txt` 已指向上述地址。

## 一次性发布步骤

### 1. 在 GitHub 新建 **Public** 仓库

- 名称：`Strand-Legal`
- **不要**勾选 README / .gitignore（保持空仓库）

### 2. 推送本目录

```bash
cd ~/Downloads/Samhna-Products/Strand/legal-pages
git init
git add .
git commit -m "Strand legal pages for App Store"
git branch -M main
git remote add origin https://github.com/Han-Logic-Lee/Strand-Legal.git
git push -u origin main
```

### 3. 开启 GitHub Pages

https://github.com/Han-Logic-Lee/Strand-Legal/settings/pages

- **Branch**：`main`
- **Folder**：`/ (root)`
- **Save**

等 1～3 分钟，浏览器打开 privacy URL 验证（应返回 200，非 404）。

## 更新法律文档

修改本目录 HTML 后：

```bash
git add .
git commit -m "Update privacy policy"
git push
```

App 内正文以 `Strand/Models/LegalTexts.swift` 为准；改 HTML 时请同步 Swift 内嵌全文。
