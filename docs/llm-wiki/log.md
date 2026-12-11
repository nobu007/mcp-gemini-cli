# GoalDev Log

永続的決定と完了記録を追記する。各エントリに日付と検証を必ず付ける
（原則: contracts `llm-wiki-discipline` の log-is-append-with-correction）。

## 2026-09-26 — llm-wiki スキャフォールド

contracts の llm-wiki-discipline 原則に基づき `docs/llm-wiki/` を新設した。

- **Verification**: 原則 `registry/principles/llm-wiki-discipline.yaml`（contracts リポ commit 3ab5768）。

## 2026-09-26 — 親の確定（jinno確定）

relations.md の親草案を確定版へ訂正した（親: business_operation_notes）。

**Verification**: contracts registry `registry/organization/repositories/mcp-gemini-cli.yaml` の spec.parent と一致することを確認（contracts commit ecbc226、validate/lint 0 errors 済み）。

## 2026-12-11 — TAS リポジトリ標準の適用（skill repository-standard-rollout）

`docs/GOAL.md`・`docs/MILESTONES.md`・`docs/DOT.md` を新設し、AGENTS.md を共有標準へ配線した。GOAL の Next Action は ready Work `ms-001-reconcile-spec-init-ledger`（`.kiro` spec-init 台帳と実装証拠の照合）を指す。relations.md に tas-repository-standard との consumer 関係を追加。

**Verification**: `docs/GOAL.md` の `## Next Action` が `MILESTONES.md#work-ms-001-reconcile-spec-init-ledger` への単一リンクで、同 revision の `### Work ms-001-reconcile-spec-init-ledger` が Status: ready・Task・Acceptance を持つことを確認。文書のみの変更で製品コード無変更。

## 2026-12-11 — commit guard と残 entrypoint の適用（skill repository-standard-rollout, OI-20261211-139）

pinned bundle の `commit_guard.py` を `tools/commit_guard.py` へ複製し（blob `10d29132` 照合済み）、`COMMIT_GUARD.json` を baseline の2標準 rule で作成、`python3 tools/commit_guard.py --install` で共通 hooks へ `commit-msg` guard を導入した（外部 `core.hooksPath` の delegate 確認済み）。欠落していた `PURPOSE.md`（憲法・README・AUTOMATION から派生）と `REPO_ENVIRONMENT.json`（contracts `scripts/repo_env_scan.py` 生成）を追加。

**Verification**: `python3 tools/commit_guard.py` が staged index で exit 0。installer preflight 合格。文書と標準ファイルのみで製品コード無変更。
