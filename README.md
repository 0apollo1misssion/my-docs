# my-docs

开源软件课程实验二：用 MkDocs 写文档，通过 GitHub Actions 构建并发布到 GitHub Pages。

- 网站：https://0apollo1misssion.github.io/my-docs/
- 实验报告：[report/README.md](report/README.md)

## 本地预览

```bash
python -m venv .venv
source .venv/Scripts/activate            # Windows Git Bash
# PowerShell 用：.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m mkdocs serve                   # http://127.0.0.1:8000/
```

构建时建议带 `--strict`，与工作流里的命令保持一致：

```bash
python -m mkdocs build --strict
```

## 目录说明

| 路径 | 说明 |
| --- | --- |
| `docs/` | 文档源码，四页 Markdown |
| `mkdocs.yml` | 站点名、地址、主题与导航配置 |
| `.github/workflows/deploy.yml` | 构建 + 部署的 GitHub Actions 工作流 |
| `report/` | 实验报告与过程截图 |
| `site/` | 构建产物，已加入 `.gitignore`，不提交 |

## 发布方式

推送到 `main` 且改动落在 `docs/`、`mkdocs.yml`、`requirements.txt` 或工作流文件时触发；也可以在 Actions 页面手动运行（`workflow_dispatch`）。发布源设为 GitHub Actions，产物由 workflow 直接上传，没有 `gh-pages` 分支。
