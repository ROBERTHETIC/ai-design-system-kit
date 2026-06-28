# GitHub 发布与读取说明

## 推荐仓库

- 仓库名：`ai-design-system-kit`
- 可见性：建议先用 private
- 默认分支：`main`

## 上传后给 Codex 的入口

把 `{owner}` 替换为你的 GitHub 用户名或组织名：

```text
https://raw.githubusercontent.com/{owner}/ai-design-system-kit/main/manifest.json
```

后续任务只需要先给 Codex 这个 raw manifest URL。Codex 必须先读取 `manifest.json`，再按任务类型读取对应文档。

## private 仓库注意

如果仓库是 private，后续 Codex 需要通过 GitHub 连接器读取；如果连接器没有权限，请先授权仓库访问。

## 本地目录

当前发布包目录：

```text
github_publish/ai-design-system-kit
```

## 命令行发布方式

如果本机安装并登录了 GitHub CLI，可以在该目录运行：

```bash
gh repo create ai-design-system-kit --private --source . --remote origin --push
```

如果你先在 GitHub 网页创建了空仓库，可以在该目录运行：

```bash
git remote add origin https://github.com/{owner}/ai-design-system-kit.git
git push -u origin main
```

