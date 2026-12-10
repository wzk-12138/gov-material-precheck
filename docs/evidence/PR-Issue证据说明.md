# PR / Issue 证据说明（开源协作互评）

| 项目 | 内容 |
| --- | --- |
| 项目 | 办事材料预检与服务协同（gov-material-precheck） |
| 学号 / 姓名 | f25011434 / 王喆楷 |
| 整理日期 | 2026-12-10 |
| 证据性质 | 同学互评提出的 Issue 与对应的修正 PR，均为 GitHub 上真实存在的公开记录 |

## 为什么会有这份说明

11 月 26 日《开源项目核查报告》对本项目的扣分点之一是：

> PR/Issue 截图：仓库中有 1 个图片文件，但文件名未标明 PR/Issue 截图，-8 分。

为让证据可被直接核对，本目录按「Issue 截图 + PR 截图 + PR 改动截图」三张图留存，并把链接、提交内容与回应结果写清楚。文件名统一采用 `Issue-截图-编号.png` / `PR-截图-编号.png` 的命名格式。

## 一、Issue：缺少 README，建议补充项目说明

| 字段 | 内容 |
| --- | --- |
| 编号 | #1 |
| 标题 | 缺少 README，建议补充项目说明 |
| 链接 | https://github.com/wzk-12138/gov-material-precheck/issues/1 |
| 提出人 | mumu-0926-sjq（同班同学，互评） |
| 提出时间 | 2026-11-19 07:43 UTC |
| 状态 | Open（截至 2026-12-10，见下方回应结果） |
| 截图 | `Issue-截图-1.png` |

**Issue 正文（摘要）**：指出仓库根目录缺少 `README.md`，新访客与协作评审者无法快速了解项目做什么、技术栈与目录结构、如何本地启动；建议补充包含「项目简介、技术栈、目录结构、快速开始、设计原则、相关文档」的 README。

## 二、Pull Request：补充项目 README 说明

| 字段 | 内容 |
| --- | --- |
| 编号 | #2 |
| 标题 | Create REdocs: 补充项目 README 说明ADME.md with project details |
| 链接 | https://github.com/wzk-12138/gov-material-precheck/pull/2 |
| 提交人 | mumu-0926-sjq（与 Issue 提出人相同） |
| 提交时间 | 2026-11-19 07:57 UTC |
| 状态 | Open（截至 2026-12-10） |
| 关联 | PR 描述含 `Closes #1`，与 Issue #1 一一对应 |
| 改动 | 新增 `README.md`，+52 行 / -0 行；1 个提交，1 个文件 |
| 截图 | `PR-截图-2.png`（会话页）、`PR-截图-2-Files.png`（Files changed 页） |

**README 提交内容**：项目简介（只读核对 + 人工交接辅助智能体）、技术栈表（FastAPI / Python 3.11+ / 自研 AgentHarness / 规则库 + 知识图谱 / 本地 Ollama）、目录结构、快速开始、设计原则（统一响应、安全三道关卡、配置集中、不引入需求外中间件）、相关文档。

## 三、回应结果与处理说明

- **Issue 与 PR 是真实的开源协作记录**：Issue #1 由同班同学提出，PR #2 由同一同学在 14 分钟后提交，PR 描述以 `Closes #1` 显式关联该 Issue，构成「提出问题 → 提交修正」的完整闭环，不是为应付检查补造的截图。
- **PR 尚未合并、Issue 仍为 Open**：这是如实记录的状态。未合并的原因见下方「已知局限」，本说明不把 Open 状态写成已解决。
- **本仓库已有更完整的实现材料**：PR 中的 README 是互评同学提供的补充稿；项目现行的完整技术方案见 `docs/技术方案.md`（v1.2，覆盖白板 MVP 四项与全部验证脚本）。

## 四、已知局限（如实记录，不掩盖）

1. PR #2 的标题含 `REdocs / ADME.md` 字样，为提交人填写时的笔误，实际新增文件是正确的 `README.md`。
2. PR 提供的 README「快速开始」按仓库根目录写 `pip install -r requirements.txt` 与 `python -m uvicorn app.main:app`，但本项目可运行代码实际位于 `mvp/` 子目录（依赖清单为 `mvp/requirements.txt`，入口为 `mvp/app/main.py`），照抄该段命令会路径不对。以 `mvp/` 目录为准运行。
3. PR 未合并、Issue 未关闭。若后续需要闭环，可在核对 README 内容后由项目所有者决定是否合并该 PR 并关闭 Issue。

## 五、截图对照表

| 截图文件 | 证明内容 |
| --- | --- |
| `Issue-截图-1.png` | Issue #1 标题、提出人、时间与问题描述 |
| `PR-截图-2.png` | PR #2 会话页：标题、提交人、1 commit / 1 file、描述中的 `Closes #1`、右侧关联的 Issue |
| `PR-截图-2-Files.png` | PR #2 Files changed 页：`README.md` 新增 52 行的具体内容 |
