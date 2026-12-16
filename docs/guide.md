# 使用指南

## 自动部署流程

1. 使用 Markdown 编写文档内容。
2. 将代码推送到 GitHub 的 `main` 分支。
3. GitHub Actions 自动安装 MkDocs 并构建静态文件。
4. 构建结果自动部署到 `gh-pages` 分支。
5. 通过 GitHub Pages 访问部署后的网站。

## 本地预览

在项目根目录执行以下命令：

```bash
python -m pip install mkdocs-material
mkdocs serve
```

然后访问终端输出的本地地址，即可预览网站。

## 触发条件

工作流仅在 `main` 分支中的 `docs/**` 或 `mkdocs.yml` 发生变化时触发。修改文档后执行 `git push` 即可自动更新网站。

## 个人信息

- 班级：2024级计算机科学与技术4班
- 姓名：郭裕赐
- 学号：202403050433
