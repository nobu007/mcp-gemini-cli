# Repository relations

Repository: mcp-gemini-cli

## 階層関係（エスカレーション経路）

- 親: business_operation_notes（jinno確定 2026-09-26）
- 根拠: Gemini CLI の MCP ラッパーという開発ツール
- 出典: contracts registry `registry/organization/repositories/mcp-gemini-cli.yaml` の spec.parent（contracts commit ecbc226）。2026-09-26 の一括レビュー表output/repo-parent-review-2026-09-26.md（ローカル output ディレクトリ）を jinno が現状案で承認。

## tas-repository-standard

- Status: confirmed
- Relationship: consumer — 本リポは TAS 共有リポ運用標準の適用対象で、入口（AGENTS.md 配線、docs/GOAL.md, docs/MILESTONES.md, docs/DOT.md）と commit guard（tools/commit_guard.py, COMMIT_GUARD.json）を保持する。標準カタログと skill、guard runner は tas-repository-standard が所有。
- Responsibility: 共通ルールの正本は tas-repository-standard `registry/standards.yaml` と `skills/repository-standard-maintenance/SKILL.md`。`tools/commit_guard.py` は同 skill バンドルの pinned 複製で、標準 rule ID は `commit_guard.baseline.json` が正本。本リポは目的・発火・作業入口の自前正本（SYSTEM_CONSTITUTION.md, PURPOSE.md, AUTOMATION.md, docs/GOAL.md, docs/MILESTONES.md, docs/DOT.md）を所有する。
- Canonical sources: tas-repository-standard registry/standards.yaml, skills/repository-standard-maintenance/SKILL.md（GitHub: jinno0/tas-repository-standard）
- Change rule: 共有標準の改版時は TAS repository-standard-rollout が入口3ファイル（GOAL/MILESTONES/DOT）と guard 2ファイル（tools/commit_guard.py, COMMIT_GUARD.json の標準 rule）を同じ公開commitで再照合する。GOAL.md の `## Next Action` は MILESTONES.md の一意な `Status: ready` Work を指すこと。
- Evidence: mcp-gemini-cli:AGENTS.md sha256:6c87ec8719a0ef944efa6569c0c51eb9cff27a3d8205715a5d7b6c4edd29c321
- Evidence: mcp-gemini-cli:docs/DOT.md sha256:838af4c585a2ae9bf97795e38f2ce1109f172649d7d4e04627e3b78db8cc3c03
- Evidence: mcp-gemini-cli:PURPOSE.md sha256:45b92167ea68171ce50fd83e5a2f8e437e1cf2344686956f2669a0dcaeaf1793
- Evidence: mcp-gemini-cli:REPO_ENVIRONMENT.json sha256:524b974c60e662e6d8cf116bb210b098c1b45e248a082356980eb12380e76785
- Evidence: mcp-gemini-cli:COMMIT_GUARD.json sha256:1cec5cdfd129803b67e5e68cdadb16680c859c15e2735f8e5a0931d8b026da23
- Evidence: mcp-gemini-cli:tools/commit_guard.py sha256:65893e41d302fa22474e89c73ba46f70d85fb639e8d66e9c9f35f8bf63219b08
