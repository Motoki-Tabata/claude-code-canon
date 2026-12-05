---
name: canon-reference
description: Claude Code の公式ドキュメントから作った、カスタマイズの正典リファレンス。CLAUDE.md・ルール・Skill・サブエージェント・Hook・MCP・プラグイン・Mods・settings・permissions・出力スタイル・status line の、選び方・仕様・設計の指針・生成の規約・検証ルール・品質基準を扱い、配置パス・frontmatter・Hook のイベント・ツール名・settings のキーなどの機械可読の一覧を data/ に持つ。機能を選ぶ、設計する、生成する、検証する、レビューするときに参照する。
user-invocable: false
---

# canon-reference（正典リファレンス）

Claude Code のカスタマイズ（ファイルとして配置できる機能）について、公式ドキュメントを根拠にした仕様と、選び方・設計・生成・検証・品質の基準をまとめたリファレンスである。canon の工程（機能選定・設計・生成・検証・レビュー）は、Claude Code の仕様をここから引く。

時点の情報（どの版の公式ドキュメントから作ったか）は `sources.json` の `generated_at` と `claude_code_version` だけが持つ。本文は、その時点の仕様を断定形で書く。

## 読み方

1. 問いに当たるファイルを下の索引で引く。機能ファイルは8つの節を同じ順で持つので、要る節だけを読む。
   1. 概要 / 2. 使う場面・使わない場面 / 3. 仕様の要約 / 4. 設計の指針 / 5. 生成の規約 / 6. 検証ルール / 7. 品質基準 / 8. 出典
2. 一覧（イベント・フィールド・キー・ツール名など）は本文に写していない。本文の `` `<ファイルのid>:<コレクション>/<要素のid>` `` の参照から `data/` を引く。
3. 公式の文面で確かめきれなかった事項は `sources.json` の `unverified` にある。そこに載る事項を、確かめた事実として扱わない。

## 索引（問い → 読むファイル）

| 問い | 読むファイル |
|---|---|
| 要件にどの機能を使うか。近い機能の違い、制御の強さ、スコープの重なり方、運用の機能（並列・定期実行・CI・PR の自動化）、モデルの切り替えとキャッシュ | `references/selection.md` |
| 機能をどう組み合わせるか（委譲・並列・強制・配布の型） | `references/patterns.md` |
| 全機能に共通の検証ルールと品質基準 | `references/quality.md` |
| CLAUDE.md・`CLAUDE.local.md`・`AGENTS.md`・import・auto memory | `references/features/claude-md.md` |
| `.claude/rules/*.md` と `paths` | `references/features/rules.md` |
| Skill（`skills/<name>/SKILL.md`）・コマンドファイル（`commands/*.md`）・組込みのコマンド | `references/features/skills.md` |
| サブエージェント（`agents/*.md`）・agent memory・組込みのサブエージェント・モデルのエイリアス | `references/features/subagents.md` |
| Hook（イベント・ハンドラー・入出力・exit code・matcher） | `references/features/hooks.md` |
| MCP（`.mcp.json`・スコープ・transport・資格情報） | `references/features/mcp.md` |
| settings（ファイルとスコープ・優先順位・主要キー・`~/.claude.json`・managed settings・環境変数） | `references/features/settings.md` |
| permissions（ルールの書式・permission mode・sandbox・組込みのツール） | `references/features/permissions.md` |
| 出力スタイル（`output-styles/*.md`） | `references/features/output-styles.md` |
| status line | `references/features/statusline.md` |
| プラグイン（manifest・コンポーネント・依存・読み込み・CLI・コードインテリジェンス・marketplace） | `references/features/plugins.md` |
| Mods（プラグインの中で Claude Code の見た目と振る舞いを変えるコード） | `references/features/plugin-mods.md` |

## [仕様] と [知見]

- **[仕様]**: `sources.json` の `pages` にある `kind: spec` のページ（code.claude.com の公式ドキュメント）に根拠がある主張。
- **[知見]**: `sources.json` の `insights` にある、Anthropic が発信する設計の知見に根拠がある主張。公式の仕様ではない。
- どちらも付かない主張は、canon の規律（「canon の規律で、公式の仕様ではない」と明記する）か、canon が実測で確かめた事実（「canon が実測した事実で、公式の文面では確かめていない」と明記する）である。
- 判定の根拠になる箇所は、英語の原文を `> "…"` で短く引用する。

## data/ の参照

`data/<ファイルのid>.json` は、一覧を機械で読める形で持つ。すべてのファイルは同じ形をしている。

```json
{
  "id": "<ファイルのid>",
  "description": "…",
  "collections": {
    "<コレクション>": {
      "description": "…",
      "complete": true,
      "complete_basis": "…",
      "stated_total": null,
      "items": [ { "id": "…", "source": { "url": "…", "anchor": "#…" } } ]
    }
  }
}
```

- **参照の書き方**: 要素は `` `<ファイルのid>:<コレクション>/<要素のid>` ``、コレクション全体は `` `<ファイルのid>:<コレクション>` `` と書く（例: `` `hook-events:events/PreToolUse` ``・`` `tools:tools` ``）。要素の id には `:` や `/` が含まれうるので、最初の `:` の後の最初の `/` までをコレクションとして読む。
- **`complete`**: `true` は、公式が全件を列挙していて、それを全部収めたことを表す。`false` のコレクションに無い名前を「存在しない」と扱わない（`quality.md` の V-common-01）。
- **`stated_total`**: 公式が件数を本文に明記しているときだけ、その数を持つ。
- **`source`**: 要素ごとの根拠のページと見出しの anchor。要素の中で根拠が別の値は `{ "value": …, "source": {…} }` の形で包まれている。
- **`description_ja`**: 要素の説明（日本語）。

| ファイル | 中身 | コレクション |
|---|---|---|
| `paths.json` | 配置パス（スコープ・コミットするか・機能） | `files` |
| `frontmatter.json` | frontmatter のフィールド | `skill`・`command`・`subagent`・`plugin-agent`・`rule`・`output-style` |
| `hook-events.json` | Hook のイベント・ハンドラーの種類と共通フィールド・exit code・共通の入出力 | `events`・`handler-types`・`handler-common-fields`・`exit-codes`・`common-input`・`common-output` |
| `tools.json` | 組込みのツール | `tools` |
| `settings.json` | settings のキーと `~/.claude.json` のグローバル設定のキー | `keys`・`global-config-keys` |
| `permissions.json` | permission ルールの書式・permission mode・sandbox のキー | `rule-syntax`・`modes`・`sandbox-keys` |
| `plugin-manifest.json` | `plugin.json` のフィールドとプラグインの構成要素 | `fields`・`components` |
| `marketplace.json` | `marketplace.json` のフィールドと source の種類 | `fields`・`source-types` |
| `mcp.json` | MCP の transport・スコープ・`.mcp.json` のフィールド | `transports`・`scopes`・`mcp-json-fields` |
| `models.json` | モデルのエイリアス | `aliases` |
| `builtin-commands.json` | 組込みのコマンド（`/` を除いた名前） | `commands` |
| `env-vars.json` | 生成で使う環境変数と、settings の `env` で無視される変数 | `vars`・`ignored-in-env` |
| `statusline.json` | status line のスクリプトが受け取る JSON のフィールド | `input-fields` |
| `mods.json` | Mods のイベント・API・ファイル・描画の場所・要素・上限 | `events`・`api`・`files`・`render-sites`・`elements`・`limits` |
| `builtins.json` | 組込みの出力スタイル・サブエージェントの種類・Skill の置換変数 | `output-styles`・`subagents`・`skill-substitutions` |

- `data/settings.json` と `data/mcp.json` は Claude Code が読む設定ファイルではない。Claude Code が読むのは `.claude/settings.json` と `.mcp.json` である。
- スクリプトは `data/*.json` と `sources.json` を読む。ワーカーは本書と `references/` を読む。

## 作り直し

このリファレンスは、`/canon-update` で公式ドキュメントから全ファイルを作り直す。部分的に直さない。手順は `.claude/skills/canon-update/references/build.md` にある。
