# mcp-gemini-cli の現行マイルストーン

目的の正本は [SYSTEM_CONSTITUTION.md](../SYSTEM_CONSTITUTION.md) と [README.md](../README.md)。運用は [AUTOMATION.md](../AUTOMATION.md)、規約は [AGENTS.md](../AGENTS.md)、worker 手順は [DOT.md](DOT.md)。
計画基準: 2026-12-20 / 346a59bf6fc90f1ccf3725226ebc43b34dd749ed。長期方針は [GOAL_LONG_TERM.md](GOAL_LONG_TERM.md)、短期計画は [ORDER.md](../ORDER.md)。状態はこの基準時点の観測であり、実行時にmain/PR/runから再確認する。

## Plan ID と Work ID

|Plan ID|計画ノード|Work IDs|
|---|---|---|
|PLAN-MGC-001|[GOAL_LONG_TERM.md](GOAL_LONG_TERM.md)（短期計画: [ORDER.md](../ORDER.md)）: spec-init 計画台帳と実装証拠の整合（MS-001）|ms-001-reconcile-spec-init-ledger|

canonical plan が適用される Work の `Plan Ref` は PLAN-MGC-001 を一つだけ指す。事業ゴールの内容や ID は ORDER 側に置き、ここでは計画ノードへの参照だけを保持する。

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

## 作業カード詳細

|Work ID|Plan Ref|主旨|入力・対象|依存・着手条件|担当・変更範囲|
|---|---|---|---|---|---|
|ms-001-reconcile-spec-init-ledger|PLAN-MGC-001|spec-init の計画台帳をコミット済み実装・テスト証拠と整合させ、未実装項目の扱いを憲章境界で判定する|.kiro/specs/initialize-spec-structure/tasks.md、lib/core/specs/types.ts、lib/services/、lib/infrastructure/file-system-service.ts、tests/unit/|なし|.kiro/specs/ 配下の台帳文書のみ。製品コードは変更しない|

## 完了と再計画

- 1WPは1振る舞い・1課題・1境界。doneには Acceptance と必要な配達ゲートが要る。
- pending/ready/in_progress/waiting/done/not_needed を区別する。実行時の観測で状態を再確認し、計画作成時の「未着手」を現在値にしない。
- 追加修正片は親WPに束縛し、無関係なbacklogを増やさない。
- 実行時刻・commit/hash・PR・run は実行元から取得する。欠測を0で埋めない。
- runtime進捗とraw証拠は既存の run/PR 記録に置き、計画MDへ日誌として追記しない。
- 現在の実行波の終了条件: ms-001-reconcile-spec-init-ledger が done または根拠付き not_needed となり、MS-001 の Acceptance を満たすこと。終了時は [GOAL_LONG_TERM.md](GOAL_LONG_TERM.md) の次段階（製品側の改善波）へ計画を再評価する。
