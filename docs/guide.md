# 使用指南

这里记的是我自己实际走的流程，环境是 Windows + Git Bash + Python 3.12。

## 从改文档到线上生效

1. 改 `docs/` 下对应的 Markdown 文件；要加新页面，同时把它写进 `mkdocs.yml` 的 `nav`。
2. 本地跑一次 `python -m mkdocs build --strict`，把警告当错误处理。
3. `python -m mkdocs serve` 起本地服务，逐页点一遍，重点看导航、表格、代码块和页内链接。
4. 提交并推送到 `main`，只提交源码。
5. 到仓库的 Actions 页面看 `build` 和 `deploy` 两个 job，绿了再打开公网地址核对内容。

第 2 步和第 3 步不能省。`serve` 的热更新只是预览效果，它默认不会因为一条断链就把你拦下来；`build --strict` 会。

## 常用命令

| 目的 | 命令 |
| --- | --- |
| 建虚拟环境 | `python -m venv .venv` |
| 激活（Git Bash） | `source .venv/Scripts/activate` |
| 激活（PowerShell） | `.\.venv\Scripts\Activate.ps1` |
| 装依赖 | `python -m pip install -r requirements.txt` |
| 严格构建 | `python -m mkdocs build --strict` |
| 本地预览 | `python -m mkdocs serve` |
| 清理后重建 | `python -m mkdocs build --clean` |

## 提交时只提交该提交的

```bash
git status
git add docs mkdocs.yml requirements.txt .gitignore .github/workflows/deploy.yml README.md
git diff --staged
git commit -m "docs: 补充使用指南"
git push origin main
```

用 `git add <路径>` 而不是 `git add .`，原因是这样滴：`.gitignore` 一旦漏了一项，`git add .` 会把 `.venv` 里几千个文件全塞进暂存区，`git reset` 回来还得重新挑一遍。先 `git status` 看清有没有意外文件，再 `git diff --staged` 确认改动的内容

## 站内链接怎么写

页内链接用相对路径加 `.md` 后缀，MkDocs 构建时会自动转成最终的页面地址：

```markdown
[关于本项目](about.md)
```

