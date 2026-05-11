# 个人 GitHub Pages 网站

这是一个无需构建工具的静态个人网站模板，适合直接部署到 `username.github.io` 仓库。

## 页面

- `index.html`：介绍页
- `projects.html`：项目 / 作品页
- `blog.html`：博文列表页
- `cv.html`：简历页
- `posts/first-post.html`：示例博文
- `assets/css/styles.css`：全站样式
- `assets/js/main.js`：移动端导航
- `assets/img/avatar.svg`：占位头像，建议替换成你的个人照片

## 修改内容

1. 把所有 `你的姓名` 替换成你的真实姓名或昵称。
2. 把 `your.email@example.com`、GitHub、LinkedIn、Google Scholar 链接替换成你的真实链接。
3. 用个人照片替换 `assets/img/avatar.svg`，也可以新放一张 `avatar.jpg`，然后把页面里的图片路径改成 `assets/img/avatar.jpg`。
4. 在 `cv.html` 里维护你的简历内容。如果你更想用 PDF，可以把 PDF 放到 `assets/cv.pdf`，再把导航里的 `cv.html` 改成 `assets/cv.pdf`。
5. 在 `projects.html` 中替换示例项目。
6. 在 `blog.html` 和 `posts/` 里维护你的文章。

## 部署到 GitHub Pages

1. 在 GitHub 创建一个仓库，仓库名必须是 `你的GitHub用户名.github.io`。
2. 把这些文件上传到仓库根目录。
3. 进入仓库的 `Settings` → `Pages`。
4. 在 `Build and deployment` 中选择 `Deploy from a branch`。
5. Branch 选择 `main`，目录选择 `/root`，保存。
6. 等待 1-3 分钟后，访问 `https://你的GitHub用户名.github.io`。
