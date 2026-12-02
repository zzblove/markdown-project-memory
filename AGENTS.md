<!-- shared-memory:BEGIN -->
## 项目共享记忆（memory/）

所有 AI agent 通过同一 `memory/` 共享长期记忆。Markdown 是事实源，SQLite 索引与 `memory/.digests/` 摘要均为派生视图。

### 读（先概览/检索，再核对原文）
1. **看全局**：新会话了解项目全貌、决策脉络或跨模块背景，执行 `python scripts/mem.py brief`（可加 `--scope <范围>`）。纯本地只读，自动拼接摘要后的最新增量；无摘要时降级为 L1 分组摘要。
2. **找细节**：定位具体问题执行 `python scripts/mem.py search "<关键词>"`（默认 3 条/1500 字符；无嵌入 key 自动本地检索，显式本地加 `--mode local`）。无结果时用 `rg -n -i "<关键词>" memory/` 或查 `memory/index.md`。
3. **核原文**：摘要与搜索片段仅用于筛选；引用数字、指标、路径、哈希或命令前，必须用 `python scripts/mem.py show "<路径>" --lines A-B` 或 `--grep "<关键词>" -C 2` 复核原文。当前代码与用户说法优先于历史记忆。

### 写（长期结论及时落盘）
- 按类型归档：`decision`（决策/理由/被否方案）、`fact`（环境事实）、`howto`（有效步骤）、`correction`（更正旧条目，保留原文）。
- 优先通过 `python scripts/mem.py add --type <类型> --title "<主题>" --summary "<摘要>" --body-file "<正文文件>"`（可加 `--scope` / `--source` / `--verified-at` / `--supersedes`）写入；禁止记录临时调试、代码直接可见内容、密钥和密码。
- 区分原文结论、假设/计划与实际实验结果，指标须附配置、版本与依据路径。

### 跨项目共享与子智能体边界
<!-- shared-memory:SHARED_LIBRARY -->
- `search` 默认同时查项目库（`memory/`）与共享库（`shared/`），采用共享经验前须核对适用范围；通用结论用 `add --shared` 写入共享库，两库更正互不交叉。
- `CODEX_TEAM_CHILD=1` 的受委派子智能体仅可只读（`brief` / `show` / 本地 `search`），禁止写入、更正或维护；请在回复末尾返回“记忆候选”（无则写“无”），由主控核验后入库。

### 维护与诊断
- 定期整理与分层摘要：`python scripts/mem.py summarize --preview/--apply`、`maintain --watch`（配置见 `memory/.maintenance.json`）；诊断用 `doctor`；其余命令（`reindex` / `outdated` / `audit` / `annotate` / `handoff` / `eval`）见 `python scripts/mem.py -h` 与 `README.md`。
- `memory/`（含 `.digests/`）随 Git 提交，前缀 `memory:`；SQLite、锁文件与密钥不提交。
<!-- shared-memory:END -->
