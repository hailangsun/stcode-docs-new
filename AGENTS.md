# 技术笔记维护指南

本项目使用 VitePress。笔记正文在 `docs/`，导航在 `docs/.vitepress/config.ts`，首页分类卡片在 `docs/index.md`。

## 选择栏目

| 栏目 | 目录 | 收录内容 |
| --- | --- | --- |
| 开发工具 | `components/` | 编辑器、IDE、浏览器调试 |
| 前端 | `web/` | JavaScript、界面框架、模板、包管理 |
| 移动端 | `app/` | uni-app、微信小程序 |
| 后端 | `houduan/` | Java、Python、持久层、数据库与缓存 |
| 运维 | `yunwei/` | 系统配置、容器部署、版本控制、服务安装 |
| AI | `AI/` | AI 平台与应用 |
| 软考 | `ruankao/` | 基础知识、案例、论文 |
| 资料与建站 | `guide/` | 知识库搭建、参考资料和下载地址 |

按读者要完成的任务归类。例如 Redis 命令放在「后端 → 数据库与缓存」，Redis 安装放在「运维 → 服务安装」。同一篇笔记可从相关栏目链接，正文只维护一份。

软考固定使用三个菜单。零散知识点写入 `ruankao/index.md`，以二级标题区分；案例分析写入 `ruankao/cases.md`，论文相关内容写入 `ruankao/papers.md`。

## 新增笔记

1. 先搜索现有文件和侧栏。已有技术的补充内容写入对应页面，用二级标题描述具体问题。独立技术新建 Markdown 文件，文件名采用小写英文和连字符，保留既有路径的大小写。
2. 用一级标题写技术名与主题，例如「MyBatis-Plus 条件查询」。把适用版本、操作步骤和验证方法写在相关示例旁。代码块注明语言，示例里的账号、口令和内部地址使用占位符。
3. 在配置的 `sidebar` 中找到栏目和技术组，添加菜单项。比如新增 PostgreSQL 时，在 `docs/houduan/postgresql.md` 写正文，在「数据库与缓存」添加 `{ text: 'PostgreSQL', link: '/houduan/postgresql' }`，再更新 `docs/houduan/index.md`。顶部下拉菜单复用侧栏分组。
4. 站内链接从栏目路径开始。VitePress 会处理部署前缀。拆分旧长文时保留原地址和标题锚点，可参考 `docs/components/idea.md` 如何引入各工具的独立正文。移动图片时检查相对路径。

## 本地验证

在项目根目录使用 Node.js 22.13 或更高版本和项目指定的 pnpm。首次安装执行 `pnpm install --frozen-lockfile`。运行 `pnpm run dev` 检查栏目、侧栏、正文和图片，运行 `pnpm run docs:build` 生成静态站点。构建产物在 `docs/.vitepress/dist/`。维护笔记时编辑源文件，发布时使用构建产物。

## 修改后的同步

笔记修改并通过本地构建和入口验证后，默认在同一次任务中完成发布。将构建产物和本指南同步至相邻的 `githubdocs/stcode-docs-new` 发布仓库，保留 Git 元数据和 GitHub 工作流，提交并推送到 `origin/main`。同时上传一份到项目既有的云端发布目录。核对 GitHub 远端提交和云端文件校验值后报告结果。用户当次另有发布安排时，按当次要求执行。
