# PURPOSE - mcp-gemini-cli

## 大目標（North Star）

Google の Gemini CLI を Model Context Protocol (MCP) 経由で AI アシスタントから利用できるようにする**単純なラッパーサーバー**を維持する。これ以外の機能は一切認めない（正本: [SYSTEM_CONSTITUTION.md](SYSTEM_CONSTITUTION.md)）。

成果物は npm パッケージ `@nobu007/mcp-gemini-cli`（MCP / Web デュアルモード、[README.md](README.md)）。

## 非目標（What we are NOT）

SYSTEM_CONSTITUTION.md の完全禁止カテゴリーに従う: 独自のAI処理・推論エンジン・チャットボット、独自の検索実装・キャッシュ、認証・認可・ユーザー管理、データベース・永続化、リッチなUI・管理画面、複数AIプロバイダ対応、プロンプト管理、レートリミット・クォータ管理、ロギング・監視、セッション管理。

## 成功条件

- `bun test`（npm test 相当）が全件 pass すること。
- `bun run build` で `dist/` が生成され、`mcp-gemini-cli` bin が MCP サーバーとして起動すること。
- [README.md](README.md) の手順（`npx @nobu007/mcp-gemini-cli`、`npm run web:dev`）が実装と一致していること。

## 現在のステータス

- 発火 driver: 0本（[AUTOMATION.md](AUTOMATION.md) 2026-09-15 実測。cron・GitHub Actions ともに無し）。
- 自律作業の入口: ワーカー手順は [docs/DOT.md](docs/DOT.md)、現在の作業は [docs/GOAL.md](docs/GOAL.md) の `## Next Action` が指す [docs/MILESTONES.md](docs/MILESTONES.md) の ready Work。
- bounded task の規則: 候補優先順は `bun test` の失敗 → ソース内 TODO/FIXME → README/docs と実装の不一致。1 run = 1 改善、deploy・リリース・対外送信は禁止。
