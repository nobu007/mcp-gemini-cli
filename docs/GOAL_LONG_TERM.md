# mcp-gemini-cli — 長期方針の見直し

<!-- BEGIN: GENERATED -->

計画確認日: 2026-12-20。基準: 346a59bf6fc90f1ccf3725226ebc43b34dd749ed。
文書の役割: このリポジトリの長期計画正本（canonical long-term plan）。短期計画は [ORDER.md](../ORDER.md)、実行内容と受入条件は [MILESTONES.md](MILESTONES.md)、次の一手は [GOAL.md](GOAL.md)、専任ワーカー指示は [DOT.md](DOT.md) が持つ。

## 目的と変更してはいけない条件

- 目的: [SYSTEM_CONSTITUTION.md](../SYSTEM_CONSTITUTION.md) / [PURPOSE.md](../PURPOSE.md) が定める大目標 — Google の Gemini CLI を Model Context Protocol (MCP) 経由で AI アシスタントから利用できるようにする**単純なラッパーサーバー**を維持する。これ以外の機能は一切認めない。
- 最終的な成果と判定範囲: npm パッケージ `@nobu007/mcp-gemini-cli`（MCP / Web デュアルモード、[README.md](../README.md)）が `bun test` 全件 pass・`bun run build` で `dist/` 生成・`mcp-gemini-cli` bin が MCP サーバーとして起動し、README の手順と実装が一致する状態。判定範囲は `app/`・`pages/`・`lib/`・`cli.ts`・`index.ts`・`tests/`・計画文書一式。
- 保護制約・資源・権限: [SYSTEM_CONSTITUTION.md](../SYSTEM_CONSTITUTION.md) の完全禁止カテゴリー（独自AI処理・検索実装・認証・DB・リッチUI・複数プロバイダ・プロンプト管理・レートリミット・ロギング監視・セッション管理）、[AGENTS.md](../AGENTS.md) の SDEC×2SCV×ACR、[LOOP.md](../LOOP.md) の bounded 規約（1 run = 1 改善、deploy・リリース・対外送信・秘密の取り扱い禁止）。発火 driver は0本（[AUTOMATION.md](../AUTOMATION.md) 2026-09-15 実測）。権限の追加はしない。
- 他担当/外部システムとの責務境界: push・PR・着地・Dot の実起動は TAS/harness と着地担当の責務。本計画は実装を起動しない。共有標準の正本は tas-repository-standard `registry/standards.yaml`（[relations](llm-wiki/relations.md)）。

## 事業ゴールと計画IDの対応

|Plan ID|Business ID|Goal ID@Revision|Business Activity ID|許可済みTask/Receipt Ref|対象範囲|計画ノード|
|---|---|---|---|---|---|---|
|PLAN-MGC-001|none（Task Packet に許可済み事業参照なし。リポ目的に接続）|none|none|none|.kiro/specs/initialize-spec-structure/, lib/, tests/, docs/GOAL_LONG_TERM.md, ORDER.md, docs/GOAL.md, docs/MILESTONES.md, docs/DOT.md|spec-init 計画台帳と実装証拠の整合（MS-001）の実行波 → [MILESTONES.md](MILESTONES.md)|

IDはTask Packetまたは許可された事業正本の値だけを記す。事業参照がない計画は `none` と理由を記し、リポの既存目的に接続する。事業ゴールを創作して穴埋めしない。
Plan IDはリポ内で一意に発行し、文言・commit・再試行で変更しない。同じ目的・事業参照の既存IDがあれば再利用する。
この表のID列が計画キー（`repository ID + Plan ID`。事業参照は未提供のためキーに含めない）。別台帳や内容hashは作らない。HEAD、日付、説明文、Work状態はキーに含めない。
当該計画を再評価する条件: `SYSTEM_CONSTITUTION.md` の目的・禁止境界の変更、受入完了または失敗、計画スコープ内の新証拠が前提を崩す場合、共通契約・標準の変更、リンク欠落・重複の検出。計画キーと受入証拠が有効でスコープ内に差分がなければ全体を再分析しない。

## 全体構造と現在地

|実際の経路/責務|コード・契約|実装/受入/運転の状態|証拠と観測日|残る原因|
|---|---|---|---|---|
|MCP ラッパー製品（Gemini CLI 呼出→MCP/Web 応答）|cli.ts, index.ts, app/api/, pages/api/, lib/|実装済み・npm 公開済み（`@nobu007/mcp-gemini-cli`、MCP/Web デュアルモード）|README.md・package.json・tests/ 配置 2026-12-20 観測|なし（改善候補は LOOP.md の優先順で逐次選ぶ）|
|spec-init 計画台帳|.kiro/specs/initialize-spec-structure/tasks.md|証拠不整合（未チェック多数だが参照先の実装・テストは存在）|tasks.md と lib/core/specs/types.ts・lib/services/specification-service.ts・lib/services/name-generation-service.ts・lib/infrastructure/file-system-service.ts・tests/unit/ の照合 2026-12-20|tasks.md のチェック状態が実ファイルの存在と一致せず、未実装 3.1/3.2/4.3 の実施/不採用判定が未記録|
|計画・受入正本|docs/GOAL_LONG_TERM.md, ORDER.md, docs/GOAL.md, docs/MILESTONES.md, docs/DOT.md|整備済み（入口3ファイルは 2026-12-10 適用、長期・短期計画を今回接続）|dot-milestone-loop 適用 2026-12-20|なし|

## 以前の計画から変える判断

|以前の前提・順序|最新の事実|維持/変更/後回し/終了|理由・影響先|
|---|---|---|---|---|
|計画正本が GOAL/MILESTONES の入口のみで長期・短期計画が未整備|dot-milestone-loop は全リポの正本を docs/GOAL_LONG_TERM.md（長期）と ORDER.md（短期）に固定|変更|本文書と ORDER.md を新設し、MILESTONES の Plan Ref・GOAL・DOT・AGENTS の入口を接続。影響先: ORDER.md, docs/GOAL.md, docs/MILESTONES.md, docs/DOT.md, AGENTS.md|
|GOAL の Active Goal「入口を整備し ready な Work を公開する」|入口3ファイルと commit guard は適用済み（e8c9a3c・346a59b）|終了|入口整備は完了。実行可能な成果は MS-001 の台帳整合であり、Active Goal をその成果へ更新する。影響先: docs/GOAL.md|

古い成功・失敗はその候補/条件の記録として保持する。現在の仕様・実績へ付け替えない。

## 到達状態から逆算した段階

|段階|利用者が得る成果|必要な証拠|未達原因・依存|次の実行波に進む条件|
|---|---|---|---|---|
|MS-001 spec-init 台帳整合|tasks.md が実ファイルの存在に基づく完了状態を示し、未実装項目に根拠付きの実施/不採用判定が記録された計画台帳|MILESTONES MS-001 の Acceptance を満たす tasks.md の更新|Work ms-001-reconcile-spec-init-ledger|MS-001 の全 Work が done/not_needed|
|次段階（製品側の改善波）|LOOP.md 優先順で選ばれた次の1改善|該当改善の受入証拠（テスト・検証結果）|MS-001 完了後に既存の優先順（`bun test` の失敗 → TODO/FIXME → README/docs と実装の不一致）から選定|上記条件を満たす|

現在の実行波は [MILESTONES.md](MILESTONES.md) に約30分単位で定義し、順序・制約の短期計画は [ORDER.md](../ORDER.md) が持つ。
遠い段階の実装詳細は、入力・必要性が確定した時に分割する。目的・保護条件以外の計画を変えるときは理由、影響する依存、再検証範囲を残す。

<!-- END: GENERATED -->
<!-- BEGIN: HUMAN -->
<!-- END: HUMAN -->
