# 实践项目2：个人实验报告

## 1. 基本信息

- 姓名：刘畅
- 学号：202430132157
- GitHub 登录名：0apollo1misssion
- 个人仓库地址：https://github.com/0apollo1misssion/my-docs
- 最终网站地址：https://0apollo1misssion.github.io/my-docs/
- 环境：Windows 11 + Git Bash + Python 3.12，编辑器 VS Code

## 2. 实践过程与关键截图

### 2.1 仓库创建


![个人公开仓库首页，可见 owner、仓库名和 Public 标识](images/01-repository.png)

### 2.2 项目结构与 MkDocs 配置

目录按"源码 / 产物 / 报告"三类分开：

```text
my-docs/
├── .github/workflows/deploy.yml
├── docs/{index,about,guide,api}.md
├── report/{README.md,images/}
├── mkdocs.yml
├── requirements.txt
├── .gitignore
└── README.md
```

![编辑器中的目录结构与 mkdocs.yml](images/02-structure.png)

`mkdocs.yml` 里几个值和地址是强绑定的，写错了页面能打开但链接会错：

| 配置项 | 值 | 说明 |
| --- | --- | --- |
| `site_url` | `https://0apollo1misssion.github.io/my-docs/` | 项目站点必须带仓库路径，且结尾要有 `/` |
| `repo_url` | `https://github.com/0apollo1misssion/my-docs` | 右上角仓库图标跳转用 |
| `theme` | `material` + `language: zh` | 中文界面与中文字体 |
| `nav` | 四个页面 | 路径相对 `docs/`，不能写 `docs/index.md` |

`docs/` 存放我写的 Markdown 源码，是唯一需要人工维护的内容目录；`nav` 决定侧边栏顺序和页面标题，没被 `nav` 收录的页面会被构建出来但不进导航；`site/` 是 `mkdocs build` 每次整目录重新生成的 HTML/CSS/JS 产物，已写进 `.gitignore`，既不提交也不手工修改。

### 2.3 本地构建与预览

在独立虚拟环境里装依赖，避免和机器上其他项目的包版本互相影响：

```bash
python -m venv .venv
source .venv/Scripts/activate
python -m pip install -r requirements.txt
python -m mkdocs build --strict
python -m mkdocs serve
```

![本地 build --strict 成功与 serve 启动](images/03-local-build.png)

`--strict` 的作用是把警告升级为错误。本地预览时我看的是四页的导航是否都能点、`about.md` 的表格边框、`api.md` 里 json 代码块的高亮、以及首页三个页内链接的跳转；`serve` 的热更新只反映渲染效果，断链这类问题它不会拦，只有 `--strict` 会。

### 2.4 Pages 设置

在仓库 `Settings` → `Pages` → `Build and deployment`，把 `Source` 从默认的 `Deploy from a branch` 改成 **GitHub Actions**。

![Pages 发布来源选择 GitHub Actions](images/04-pages-source.png)

这一步必须在第一次 push 之前做。`deploy` job 里调用的 `actions/deploy-pages` 会去查询仓库的 Pages 站点，如果发布源还是分支模式，它拿不到可用站点，会直接失败。

仓库的 `Settings` → `Actions` → `General` 保持默认。工作流里已经用 `permissions` 单独给 `deploy` job 授了 `pages: write` 和 `id-token: write`，因此不需要把默认令牌权限改成读写，也不需要打开"允许 Actions 创建和批准 PR"。

### 2.5 Actions 首次构建和部署

工作流分两个 job：`build` 在 `ubuntu-latest` 上检出源码、装 Python 3.12、装依赖、`mkdocs build --strict`，把 `site/` 打成 artifact；`deploy` 通过 `needs: build` 等它成功后，再把这个 artifact 交给 Pages 发布，并写入 `github-pages` 环境。

![首次运行的 build 与 deploy 均成功](images/05-actions-first.png)

从日志看，构建耗时主要在 `Install dependencies`（装 Material 及其依赖），真正 `mkdocs build` 只用了两三秒——静态站点构建本身很轻，成本几乎都在准备环境上。

### 2.5.1 工作流关键配置的逐项理解


| 配置 | 作用 | 我的理解 |
| --- | --- | --- |
| `push` + `paths` | 触发条件 | `branches: [main]` 限定只有主分支算数；`paths` 是白名单，只认 `docs/**`、`mkdocs.yml`、`requirements.txt` 和工作流文件。所以改报告、改 `README.md` 都不会触发部署，因为这两个东西不参与站点构建。 |
| `workflow_dispatch` | 手动触发 | 在 Actions 页面点 `Run workflow` 就能跑一次，不用凑一个空 commit。排错时很有用：改完设置可以直接重跑，不必再推一版代码。 |
| `build` | 生产产物 | 在 GitHub 提供的 `ubuntu-latest` 上依次做：检出源码 → 装 Python 3.12 → 装 `requirements.txt` 里的依赖 → `mkdocs build --strict` → 把 `site/` 上传成 artifact。整个过程只读仓库，不碰线上。 |
| `needs: build` | 任务依赖 | `deploy` 必须等 `build` 成功才开始。没有这一行两个 job 会并行跑，部署时可能根本拿不到产物。 |
| `pages: write`、`id-token: write` | 部署权限 | 前者允许写 Pages，后者用于换取 OIDC 短期令牌来证明"我是这个仓库的工作流"。有了这两个权限，就不需要自己申请 PAT 再塞进 Secrets——这也是文档里说"无需填写访问令牌"的原因。 |
| `environment: github-pages` | 部署环境 | GitHub 用这个环境名归档每次发布：记录部署地址、历史版本，仓库首页那条 `View deployment` 就是它。环境名在 `deploy` job 里局部声明，不给 `build`，符合最小权限。 |

另外两个配置虽然不在必答列表里，但值得记一下：顶层的 `permissions: contents: read` 把整个工作流的默认权限压到只读，`deploy` 再单独提权，比把仓库默认权限改成读写安全得多；`concurrency.group: pages` 让重复触发排队而不是并发部署，避免两次推送互相覆盖，`cancel-in-progress: false` 则保证已经开始的那次不被中途掐断。

### 2.6 网站访问与四页导航检查

部署完成后地址是 `https://0apollo1misssion.github.io/my-docs/`，必须带 `/my-docs/`；访问根域名 `https://0apollo1misssion.github.io/` 会 404，这不是配置错误。

![公开网站首页，地址栏可见完整路径](images/06-site.png)

四页逐一点开确认：Material 主题样式加载正常，侧边栏四项与 `nav` 顺序一致，`about.md` 的表格有边框，`api.md` 的 json 代码块高亮正常，首页三个页内链接分别跳到对应页面且不 404，站内搜索能搜到"使用指南"。

### 2.7 第二次推送与自动更新验证

在 `docs/index.md` 末尾加了一句带日期的话，提交推送，**没有点手动运行**，观察 `push` 是否自动触发：

```bash
git add docs/index.md
git commit -m "docs: 验证修改后自动更新"
git push origin main
```

![第二次 push 自动触发的成功运行](images/07-second-push.png)

运行记录里的触发方式是 `push` 而不是 `workflow_dispatch`，说明 `on.push` 生效。发布完成后刷新公网地址，新增的那句话出现。第一次刷新时还是旧内容，用 `Ctrl+F5` 强刷之后才更新，判断是浏览器或 CDN 缓存。

- 对应提交链接：（部署成功后从 commit 页复制）
- 对应 Actions 运行链接：（从 Actions 运行详情页地址栏复制）

## 3. 问题与解决

### 3.1 `--strict` 把一条断链变成了构建失败

现象：本地 `python -m mkdocs build --strict` 非零退出，末尾两行是：

```text
WARNING -  Doc file 'index.md' contains a link 'about.md', but the target is not found among documentation files.
Aborted with 1 warnings in strict mode!
```

先确认了这条链接对应文件确实存在，问题出在**文件名大小写**：我把 `about.md` 写成了 `About.md` 再去改链接，实际文件仍是小写。这类错误在 Windows 上很难自己暴露——NTFS 不区分大小写，`mkdocs serve` 预览点进去完全正常；但工作流跑在 `ubuntu-latest` 上，ext4 区分大小写，同一份源码到云端就是断链。

处理：把链接改成与实际文件名逐字一致，本地 `--strict` 通过后再 push。之后我把 `--strict` 当成提交前的固定动作，因为它拦住的是 `serve` 拦不住的东西。

顺带记一个容易误判的点：`--strict` 只把 `WARNING` 升级为错误，`INFO`（比如"某个文件没写进 `nav`"）不会让构建失败。所以看到构建"通过"不等于配置没问题，还是得翻一遍日志。

### 3.2 差点踩的坑：Pages 发布源的顺序

第一次 push 之前，我先去 `Settings` → `Pages` 把发布源改成了 GitHub Actions，所以没有实际报错。但顺序反过来的后果是可以预期的：`deploy` job 里的 `deploy-pages` 会先查询仓库的 Pages 站点，如果发布源还是默认的 `Deploy from a branch`，它拿不到以 Actions 为源的站点，会直接失败，日志形如：

```text
Error: Get Pages site failed. Please verify that the repository has Pages enabled and configured to build using GitHub Actions
```

这种情况说明工作流本身没写错，是仓库设置没跟上。处理方式是改完发布源后回到失败的运行记录点 `Re-run all jobs`，不需要为此额外提交一个空 commit。

### 3.3 其余核对项

- 逐个展开 7 个 step，确认 `Install dependencies`、`Build documentation` 等步骤的退出码都是 0，没有 `exit code 1` 或意外跳过。
- `concurrency.group: pages` 存在，两次快速连续推送时后一次会排队而不是并发部署，避免站点被覆盖成半成品。
- `paths` 白名单里没有 `report/**`，所以在 2.7 之后只改报告不会触发新的运行，这是设计如此而非失效。
- `git status` 确认 `.venv/` 和 `site/` 没有被暂存；`.gitignore` 的两行在第一次提交前就加好了。

## 4. 原理理解

**1. `docs/` 和 `site/` 各保存什么？为什么不用手工修改 `site/`？**

`docs/` 是人写的 Markdown 源码，进版本库、可 diff、可回滚；`site/` 是 `mkdocs build` 依据源码、`mkdocs.yml` 和主题模板生成的完整静态站点，每次构建都会整目录重建。手工改 `site/` 里的 HTML，下一次构建就被覆盖，改动等于没做；而且把它提交进仓库会让每次构建都产生成百上千个文件的 diff，把真正的源码改动淹没。所以 `site/` 用 `.gitignore` 排除，只在 CI 里现场生成。

**2. 本次工作流在什么情况下自动运行？**

`push` 到 `main` 且改动落在 `paths` 白名单内：`docs/**`、`mkdocs.yml`、`requirements.txt`、工作流文件自身。改 `README.md` 或 `report/` 不会触发。另外配置了 `workflow_dispatch`，可以在 Actions 页面手动点运行，主要用于首次重试和排错。

**3. `build` 与 `deploy` 两个任务有什么区别？**

`build` 只做"生产"：检出源码、准备 Python、装依赖、构建、把 `site/` 上传为 artifact，全程不碰线上。`deploy` 只做"发布"：靠 `needs: build` 等待产物就绪，再用 `pages: write` 和 `id-token: write` 把 artifact 推给 Pages，并更新 `github-pages` 环境。拆开的好处是构建失败时线上的旧版本仍然可用，不会出现半成品站点；而且构建可以随便重跑，不会影响已发布的内容。

**4. 只修改 `report/README.md` 会触发部署吗？为什么？**

不会。`on.push.paths` 是白名单，只匹配 `docs/**`、`mkdocs.yml`、`requirements.txt` 和工作流文件，`report/README.md` 不在其中，GitHub 不会为这次 push 调度工作流。这是有意的：报告不参与站点构建，没必要为它重跑一次部署。反过来说，如果哪天希望"改报告也重新部署"，往 `paths` 里加一行 `report/**` 就行。

**5. 本次方案为何无需创建 `gh-pages` 分支？**

因为发布源选的是 GitHub Actions，而不是"从某个分支构建"。`upload-pages-artifact` 把构建产物打成 artifact，`deploy-pages` 直接把这个 artifact 交给 Pages 发布，中间不经过任何分支。传统做法（`mkdocs gh-deploy`）是把 `site/` 强推到 `gh-pages` 分支，再由 Pages 从该分支构建，代价是要维护一条与源码无关的分支历史、需要额外的写权限，回滚也更麻烦。artifact 方案把"产物"和"源码版本管理"解耦，两件事各归各的。
