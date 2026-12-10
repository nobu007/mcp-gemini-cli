# mcp-gemini-cli の現行マイルストーン

目的の正本は [SYSTEM_CONSTITUTION.md](../SYSTEM_CONSTITUTION.md) と [README.md](../README.md)。運用は [AUTOMATION.md](../AUTOMATION.md)、規約は [AGENTS.md](../AGENTS.md)、worker 手順は [DOT.md](DOT.md)。

## MS-001: spec-init 計画台帳と実装証拠を整合させる

Outcome: `.kiro/specs/initialize-spec-structure` の作業台帳がコミット済みの実装・テスト証拠と一致し、残項目の扱いが憲章の単一目的境界に沿った根拠付きの判定として記録されている。
Acceptance: `tasks.md` の各項目が実ファイルの存在に基づく完了状態を示し、未実装項目に実施/不採用の判定と根拠が記録されている。
Evidence: pending
Status: ready
Dependencies: なし（repo 内の docs/実装照合のみ）。
Next: 完了後は、MCP 製品側の次の改善候補を既存の優先順（テスト失敗 → TODO/FIXME → README/docs と実装の不一致）から選び、後続 Work を同じ MILESTONES.md に ready として登録する。

### Work ms-001-reconcile-spec-init-ledger

Status: ready
Task: `.kiro/specs/initialize-spec-structure/tasks.md` を実装証拠と照合する。`lib/core/specs/types.ts`（Spec/ApprovalState）、`lib/services/specification-service.ts`、`lib/services/name-generation-service.ts`、`lib/infrastructure/file-system-service.ts`、および対応する `tests/unit/` 配下のテストの存在を確認し、実装済み項目（1.3, 2.1, 4.1, 4.2 相当）を完了へ更新する。未実装の 3.1/3.2/4.3（spec-init コマンドの CLI 配線と統合テスト）について、[SYSTEM_CONSTITUTION.md](../SYSTEM_CONSTITUTION.md) の「MCP ラッパー以外の機能を認めない」境界との整合を判定し、実施/不採用の結論と根拠を tasks.md に記録する。
Acceptance: tasks.md のチェック状態が参照した実ファイルの存在と一致し、3.1/3.2/4.3 の各項目に判定と根拠（憲章の該当箇所への参照を含む）が記録されている。変更は文書のみで製品コードを含まない。
