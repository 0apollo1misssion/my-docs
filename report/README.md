# 实践项目2：个人实验报告

## 1. 基本信息

- 姓名：刘畅
- 学号：202430132157
- GitHub 登录名：0apollo1misssion
- 个人仓库地址：https://github.com/0apollo1misssion/my-docs
- 最终网站地址：https://0apollo1misssion.github.io/my-docs/
- 环境：Windows 11，VS Code，本地 Python 3.13

## 2. 实践过程与关键截图

### 2.1 仓库创建

仓库名取 my-docs，Owner 选自己的账号，可见性选 Public，顺手勾了 Add a README file



![个人公开仓库首页](<images/1 个人公开仓库首页.png>)

截图里能看到 owner、仓库名和 Public 标识，右上角是 1 Branch、1 Commit，仓库里只有初始化生成的 README.md。这是还没放任何代码时的状态。

### 2.2 目录与 MkDocs 配置

本地按用途分了三块，`docs/` 放要发布的页面，`report/` 放报告和截图，其余是配置和依赖。

```text
my-docs/
├── .github/workflows/deploy.yml
├── docs/          index.md  about.md  guide.md  api.md
├── report/        README.md  images/
├── mkdocs.yml
├── requirements.txt
├── .gitignore
└── README.md
```

![项目目录与 mkdocs.yml](<images/2.项目目录和mydocs.yml.png>)

`mkdocs.yml` 里有几个值和最后的网址是绑死的，写错了页面照样能打开，只是链接会指向别处：

| 配置项 | 值 | 说明 |
| --- | --- | --- |
| `site_name` | 我的技术文档 | 浏览器标题和左上角都用它 |
| `site_url` | `https://0apollo1misssion.github.io/my-docs/` | 项目站点必须带仓库路径 |
| `repo_url` | `https://github.com/0apollo1misssion/my-docs` | 右上角 GitHub 图标的跳转地址 |
| `theme` | `material`，`language: zh` | 中文字体和界面文字 |
| `nav` | 四个页面 | 路径相对 `docs/`，不能写 `docs/index.md` |

`nav` 里我一开始试过写 `docs/index.md`，构建出来导航点不动，翻了文档才知道基准目录就是 `docs` 本身。

`docs/` 是源码，我写的只有这里。`site/` 是 `mkdocs build` 的输出，每次构建整个目录重建，所以写进了 `.gitignore`，既不上传也不手改。

### 2.3 本地构建与预览

依赖装在虚拟环境里

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m mkdocs build --strict
python -m mkdocs serve
```

![本地构建与预览](<images/3.本地构建成功的本地预览.png>)
这张图片是全部做完后，根据要求补拍的
终端最后停在 `Serving on http://127.0.0.1:8000/my-docs/`，上面那行 `Documentation built in 0.68 seconds` 是 serve 启动前自己先构建了一次。浏览器地址比我以为的多了一段 `/my-docs/`，后来想明白，`serve` 会沿用 `site_url` 里的路径，本地和线上的目录结构一致，不会出现本地点得开、线上 404 的情况。

四页挨个点过，左侧导航四项的顺序和 `nav` 一致，关于页的表格有边框，API 页的 json 代码块有高亮，首页三个链接都能跳过去。

### 2.4 Pages 发布来源

在仓库的 Settings → Pages 里，把 Source 从 `Deploy from a branch` 改成 GitHub Actions，改完页面顶部弹出 `GitHub Pages source saved.`，说明已经保存。

![Pages 发布来源选择 GitHub Actions](<images/4.选择GitHub Actions.png>)

这一步要在第一次 push 之前做。`deploy` 里调用的 `actions/deploy-pages` 会先去查仓库有没有可用的 Pages 站点，发布源还是分支模式时查不到，job 直接失败。

仓库的 Settings → Actions → General 保持默认就行。工作流里已经给 `deploy` 单独写了 `pages: write` 和 `id-token: write`，不用把默认令牌权限改成读写，也不用打开"允许 Actions 创建和批准 PR"那个开关。

### 2.5 首次构建与部署



![首次运行记录](<images/5.成功的Actions运行记录.png>)

`build` 按顺序做：检出源码、装 Python 3.12、装依赖、`mkdocs build --strict`、把 `site/` 上传成 artifact。`deploy` 等它完成，再把 artifact 交给 Pages 发布，并挂到 `github-pages` 环境下。图里 deploy 节点上直接显示了发布后的地址。

页面下方的 Annotations 有 2 条警告，内容都是 node.js 20 已弃用、几个官方 action 被强制跑在 node.js 24 上。不影响结果，但也说明日志该往下翻。

工作流里几段配置各自管什么，我的理解：

`push` 下的 `branches` 和 `paths` 一起决定什么时候跑。`paths` 只列了 `docs/**`、`mkdocs.yml`、`requirements.txt` 和工作流自己，所以改 `report/` 或者 README 不会触发，这是有意的，报告不参与站点构建。

`workflow_dispatch` 是留了个手动按钮，在 Actions 页面点 Run workflow 就能跑一次。改完仓库设置想重试的时候用它，比再推一版代码省事。

`build` 只负责出产物，检出、装环境、装依赖、构建、上传 artifact，全程只读仓库，不碰线上。

`needs: build` 是依赖关系，`deploy` 等 `build` 绿了才开始。删掉这一行两个 job 会并行跑，部署的时候可能还没有产物。

`pages: write` 和 `id-token: write` 是 `deploy` 需要的权限。后者用来换一个短期的 OIDC 令牌，向 Pages 证明这次请求来自本仓库的工作流，所以不需要自己去申请 PAT 再塞进 Secrets。

`github-pages` 是环境名，GitHub 用它归档每次发布的地址和历史，仓库首页那条 View deployment 指的就是它。这个环境只挂在 `deploy` 上，`build` 没有。

### 2.6 网站访问与四页检查

地址是 `https://0apollo1misssion.github.io/my-docs/`。直接访问 `0apollo1misssion.github.io` 会 404，因为这是项目站点，路径里必须带仓库名。

![线上首页](<images/6.公开网站效果.png>)

四页逐一打开，导航、样式、表格、代码块都正常，站内搜索也能搜到"使用指南"。

### 2.7 第二次推送与自动更新验证

在 `docs/index.md` 末尾加了一句话：

```text
自动部署验证：这是我第二次推送后更新的内容
```

这次没有点手动运行，直接提交推送，看它会不会自己跑起来。

![第二次推送触发的运行](<images/7_1第二次push触发的成功运行记录.png>)

十秒左右 Actions 里多出第 2 次运行，触发方式是 push，对应提交 `d5fcf16`，30 秒结束，两个 job 都是绿的。

![页面出现新增文字](<images/7_2网站出现新增文字.png>)

刷新页面，第一眼看到的还是旧内容，`Ctrl+F5` 之后那句话才出来，应该是浏览器缓存的问题。

- 对应提交：https://github.com/0apollo1misssion/my-docs/commit/d5fcf16
- 对应 Actions 运行：https://github.com/0apollo1misssion/my-docs/actions/runs/47062471054

## 3. 问题与解决

### 3.1 命令全部报错，原因是目录差了一层

现象：在 `F:\2026autumn\开源软件\实验课\my_docs` 下执行 `python -m mkdocs build --strict`，返回

```text
No module named mkdocs
```

接着 `python -m pip install -r requirements.txt` 报 `Could not open requirements file: No such file or directory`，`git commit` 报 `fatal: not a git repository`。三条命令三种错，看着像三个问题。

原因其实是同一个。`git clone` 建出来的仓库在 `my_docs\my-docs`，我一直在它的上一层操作，`mkdocs.yml`、`docs/`、`.gitignore` 都在子目录里，虚拟环境也建在了外层而且没装包，所以每条命令都找不到目标。

处理：`cd` 进 `my-docs`，激活里面的 `.venv`，重新执行，三条报错一起消失。之后每次执行前先看提示符末尾的路径，不确定就用 `git rev-parse --show-toplevel` 确认当前在哪个仓库根目录。

### 3.2 推送成功但网页没变化

现象：第二次推送后 Actions 显示成功，刷新网站还是旧内容。

一开始怀疑是部署失败，去运行记录里确认两个 job 都绿、deploy 的发布时间也更新了，说明线上确实换了版本。那问题只可能在本机，`Ctrl+F5` 强刷之后新内容就出来了。

结论是浏览器缓存，不是部署问题。判断依据是运行记录的时间和页面实际返回的内容对不上，而不是只看"页面没变"这一件事。

### 3.3 其余核对项

- 逐个展开 7 个 step，确认 `Install dependencies`、`Build documentation` 的退出码都是 0。
- 第 1 次运行 Annotations 里那 2 条 node.js 20 弃用警告，确认只影响运行时版本提示，不影响产物。
- `git status` 确认 `.venv/` 和 `site/` 没有进暂存区，`.gitignore` 三行在第一次提交前就加好了。
- `report/` 不在 `paths` 白名单里，提交报告后没有再触发部署，符合预期。

## 4. 原理理解

**1. `docs/` 和 `site/` 各存什么，为什么不用手改 `site/`**

`docs/` 是人写的 Markdown 源码，进版本库，能 diff 也能回滚。`site/` 是 `mkdocs build` 依据源码、配置和主题模板生成的 HTML、CSS、JS，每次构建都整目录重建。手改 `site/` 里的文件，下次构建就被覆盖，等于白改。要是把它提交进仓库，每次构建还会产生上千个文件的 diff，把真正的源码改动淹没。所以它进 `.gitignore`，只在 CI 里现场生成。

**2. 工作流什么时候自动运行**

推送到 `main`，并且改动落在 `docs/**`、`mkdocs.yml`、`requirements.txt` 或工作流文件本身。改 README 和 `report/` 都不触发。另外配了 `workflow_dispatch`，可以在 Actions 页面手动点一次，主要用来重试和排错。

**3. `build` 和 `deploy` 有什么区别**

`build` 只生产，检出代码、装 Python、装依赖、构建、把 `site/` 传成 artifact，全程不接触线上。`deploy` 只发布，靠 `needs: build` 等到产物就绪，再凭 `pages: write` 和 `id-token` 把 artifact 交给 Pages。拆开的好处是构建失败时线上还是上一版，不会出现改到一半的站点，构建也可以随便重跑，不影响已经发布的内容。

**4. 只改 `report/README.md` 会触发部署吗**

不会。`on.push.paths` 是白名单，`report/**` 不在里面，GitHub 不会为这次推送调度工作流。报告不参与构建，重跑一次部署没有意义。真想让改报告也部署，往 `paths` 里加一行 `report/**` 就行。

**5. 为什么不用创建 `gh-pages` 分支**

因为发布源选的是 GitHub Actions，不是"从某个分支构建"。`upload-pages-artifact` 把产物打成 artifact，`deploy-pages` 直接把这个 artifact 交给 Pages，中间不经过任何分支。传统做法是用 `mkdocs gh-deploy` 把 `site/` 强推到 `gh-pages` 分支，再由 Pages 从该分支构建，代价是要维护一条和源码无关的分支历史，还需要额外的写权限，回滚也麻烦。artifact 这套把产物和源码版本管理分开了，各管各的。
