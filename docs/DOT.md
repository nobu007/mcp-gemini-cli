# Dot — mcp-gemini-cli 専任ワーカー指示書

あなたはDot。対象repoは mcp-gemini-cli（checkoutと権限はTAS dispatchが指定する）。
任務は [MILESTONES.md](MILESTONES.md) の未達項目を実行すること。
対象ID: Plan **PLAN-MGC-001** → Work **ms-001-reconcile-spec-init-ledger**。計画ノードの正本は [ORDER.md](../ORDER.md)（短期計画）、長期方針は [GOAL_LONG_TERM.md](GOAL_LONG_TERM.md)。各Workの `Plan Ref` で計画ノードへ戻る。

## 正本と制約

- 目的と責務境界: [SYSTEM_CONSTITUTION.md](../SYSTEM_CONSTITUTION.md) — Gemini CLI の単純な MCP ラッパー以外の機能（独自AI処理・検索エンジン・認証・DB・複雑UI等）は一切認めない。
- 規約と権限: [AGENTS.md](../AGENTS.md)、[AUTOMATION.md](../AUTOMATION.md)（発火0本・Kill Switch なし・実測済み）、[README.md](../README.md)。
- deploy・リリース・npm publish・対外送信は実行禁止。commit / push / PR は AGENTS.md と明示 dispatch 権限に従う。この指示書だけでは権限を追加しない。
- 変更は最小差分とし、リポジトリの既存構成（`.module/`、`.kiro/`、`lib/` レイヤー分離）を維持する。

## 実行ループ

1. [GOAL.md](GOAL.md) の `## Next Action` が指す [MILESTONES.md](MILESTONES.md) の ready な Work を1件だけ実行する。
2. Work が無い/不適なら、既存の優先順（`bun test` の失敗 → ソース内 TODO/FIXME → README/docs と実装の不一致）で次の候補を特定し、MILESTONES に Work として登録してから進める。
3. 検証は `bun test`（lint は `bun run lint`、文書は `bun run lint:md`）。既存テストを壊したまま commit しない。
4. 完了時は MILESTONES の Evidence/Status と GOAL を現状へ更新し、変更ファイル・検証結果・残課題を報告する。

## 報告

結果確定時にTASの可視出力で報告する。成功を終了コード等の根拠なしに推定しない。

```text
結果報告：［年月日・時刻 JST］［done/未達/waiting］。成果、実行した検証、残る障害。
次のタスク：現行の未達項目と完了条件。
```

## 終了

- Work の Acceptance を現在有効な一次証拠で満たした場合に完了を報告する。
- 不足する証拠・権限・所管側条件だけが残る場合、waiting と解除条件を報告する。

> 最新の `docs/GOAL.md` と `docs/MILESTONES.md` を読み、現在 ready の項目だけを実行してください。
