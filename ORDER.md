# mcp-gemini-cli ORDER（短期計画）

<!-- BEGIN: GENERATED -->

計画確認日: 2026-12-20。基準: 346a59bf6fc90f1ccf3725226ebc43b34dd749ed。
文書の役割: このリポジトリの短期計画。全体計画（長期方針）の正本は [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md)。実行内容と受入条件は [docs/MILESTONES.md](docs/MILESTONES.md)、次の一手は [docs/GOAL.md](docs/GOAL.md)、専任ワーカー指示は [docs/DOT.md](docs/DOT.md) が持つ。

## 対象計画ノードと Plan ID

- Plan ID: **PLAN-MGC-001** — spec-init 計画台帳と実装証拠の整合（MS-001）。計画キー・事業参照・再評価条件の正本は [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md) の計画ID対応表であり、ここでは複製しない。
- 進む到達点: MS-001「`.kiro/specs/initialize-spec-structure` の作業台帳がコミット済みの実装・テスト証拠と一致し、残項目の扱いが憲章の単一目的境界に沿った根拠付きの判定として記録されている」状態。

## 直近の成果と現状

- 2026-12-10: TAS リポジトリ運用標準の入口3ファイル（GOAL/MILESTONES/DOT）を適用（e8c9a3c）。
- 2026-12-11: LOOP.md 復元と commit guard 同期を着地（20e8826・346a59b）。
- 2026-12-20 照合: `.kiro/specs/initialize-spec-structure/tasks.md` の未チェック項目と実装証拠（lib/core/specs/types.ts・lib/services/specification-service.ts・lib/services/name-generation-service.ts・lib/infrastructure/file-system-service.ts・tests/unit/）が不整合。MS-001 の ready Work を GOAL の Next Action へ接続する。

## 順序

1. ms-001-reconcile-spec-init-ledger — spec-init 台帳の実装証拠照合（ready）。受入条件: [docs/MILESTONES.md](docs/MILESTONES.md#work-ms-001-reconcile-spec-init-ledger)
2. MS-001 完了後 — 次の実行波を LOOP.md の既存優先順（`bun test` の失敗 → ソース内 TODO/FIXME → README/docs と実装の不一致）で選び、同じ MILESTONES へ ready Work として登録する。Plan ID の再評価条件は docs/GOAL_LONG_TERM.md に従う。

## 制約

- 変更不可の目的・境界: [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md)「目的と変更してはいけない条件」が正本（ここへ複製しない）。
- 実行規約: [LOOP.md](LOOP.md)（1 run = 1 改善、deploy・リリース・対外送信禁止）、[AGENTS.md](AGENTS.md) の SDEC×2SCV×ACR。
- 本計画は実装・Dot 起動・push/PR/merge を行わない（TAS/harness と着地担当の責務）。

<!-- END: GENERATED -->
<!-- BEGIN: HUMAN -->
<!-- END: HUMAN -->
