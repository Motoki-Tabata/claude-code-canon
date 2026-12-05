---
feature: output-styles
sources: [https://code.claude.com/docs/en/output-styles.md, https://code.claude.com/docs/en/claude-directory.md, https://code.claude.com/docs/en/plugins/components.md, https://code.claude.com/docs/en/prompt-caching.md]
---

# 出力スタイル（output-styles）

## 1. 概要

- 出力スタイルは、セッション中のすべての応答について Claude の役割・口調・応答の形式を決める指示の集まりである。[仕様]
  > "An output style is a set of instructions that sets Claude's role, tone, and response format for every response in a session."
- Claude Code は、アクティブなスタイルの指示を毎リクエストに載せて送る。[仕様]
- 組込みのスタイルは Default（スタイル未選択）と、Default の指示を保ったまま独自の指示を足す4つ（`builtins:output-styles/Proactive`・`Concise`・`Explanatory`・`Learning`）。自作するときは、Markdown ファイル（frontmatter と指示本文）を置く。[仕様]
- 自作のスタイルは、完全なシステムプロンプトでは Claude Code の組込みのソフトウェアエンジニアリング指示の節（変更の範囲の決め方・コメントの書き方・作業の検証など）を外す。`keep-coding-instructions: true` で残せる。[仕様]
- 切り替えは次のメッセージから効く。切り替え後の指示は会話中のメッセージとして届くので、システムプロンプトと過去の会話のキャッシュは保たれる。[仕様]
- ターミナルでは起動時にスタイルのファイルを読む。作成・編集したら Claude Code を再起動する。[仕様]
- 出力スタイルは指示であり、強制ではない。[仕様]
  > "An output style gives Claude instructions to follow. It doesn't guarantee that something always happens or never happens."

## 2. 使う場面・使わない場面

使う場面（[仕様]）:

- 毎回の応答の口調・長さ・形式を変えたい、または Claude を別の役割（執筆の補助・データ分析など）にしたい。
- プロンプトごとに同じ依頼を繰り返したくない。

近い機能との違い（[仕様]）:

| 欲しいもの | 使う機能 |
|---|---|
| プロジェクトの規約・コマンド・構成を Claude に知らせる | CLAUDE.md（どのスタイルでも読み込まれたまま） |
| ある種のタスクだけの手順（リリースの手順・レビューの手順） | Skill（呼び出したとき、またはタスクが合うときだけ読み込む。無関係な応答には影響しない） |
| 毎回例外なく起きるべきこと（編集後の整形・コマンドの遮断） | Hook（Claude Code が実行するので、指示に従うかどうかに依存しない） |
| 独自の指示・モデル・ツールを持つ、焦点を絞った作業者 | サブエージェント（別のコンテキストで動き、要約を返す） |
| 起動時に渡すシステムプロンプトへの追記 | `--append-system-prompt`（何も除かずに追記する） |

- これらは組み合わせられる（知らせるのは CLAUDE.md、応答の仕方は出力スタイル、保証は Hook）。[仕様]
- サブエージェントには効かない。出力スタイルはメイン会話と、親の会話全体とシステムプロンプトを引き継ぐフォークに適用される。それ以外のサブエージェントは自前のシステムプロンプトで動く。[仕様]

## 3. 仕様の要約

正は `data/` である。判断に要る範囲だけを書く。

**配置**（`paths:files/project:.claude/output-styles/*.md`・`paths:files/user:~/.claude/output-styles/*.md`）[仕様]

- ファイル名がスタイル名になる（`name` を設定した場合を除く）。ユーザー、プロジェクト、managed policy（managed settings ディレクトリ内の `.claude/output-styles`）の3レベルがある。プラグインは `output-styles/<name>.md` に置き、`/output-style` には `<plugin>:<name>` として出る。
- プロジェクトのスタイルは、作業ディレクトリからリポジトリのルートまでの各 `.claude/output-styles/` から読む。同名があれば作業ディレクトリに最も近いものを使う。ユーザーとプロジェクトに同名があればプロジェクトのスタイルを使う。

**frontmatter**（`frontmatter:output-style`）[仕様]

- 4フィールド（`name`・`description`・`keep-coding-instructions`・`force-for-plugin`）はすべて任意。キーは小文字をハイフンでつなぐ。
- 綴りを誤ったキーはエラーなしで無視される。YAML がパースできないとき、スタイルはファイル名のままフィールド無しで読み込まれる。原因は `claude --debug` で見る。
- `keep-coding-instructions` は、完全なシステムプロンプトにだけ効く。短いシステムプロンプトでは効果がない。確実に効かせるには `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT` を `0` にして完全なプロンプトを選ぶ。
- `force-for-plugin` はプラグインのスタイルだけで使う。有効な間は自動で適用し、ユーザーの `outputStyle` の設定を上書きする。

**切り替え**（`builtin-commands:commands/output-style`）[仕様]

- `/output-style <style>` で切り替える。引数なしなら選べるスタイルを一覧し、現在のものに印を付ける。ターミナルの `/config` の **Output style** からも選べる。コマンドとメニューの選択は `.claude/settings.local.json`（ローカルプロジェクトのレベル）に保存される。
- 設定ファイルの `outputStyle` に直接書いてもよい。この値は大文字小文字を区別する（`Proactive`・`Concise`・`Explanatory`・`Learning`）。一致しない値（例: `explanatory`）は Default になる。`/output-style` コマンドは大文字小文字を区別しない。
- プロジェクト横断の既定は `~/.claude/settings.json` の `outputStyle` に書く。プロジェクトの設定ファイルがそれより優先する。
- 非対話モードと Agent SDK のセッションでも `/output-style` は使える。Remote Control 経由（モバイル・Web）では、組込みのスタイルだけを一覧・選択できる。

**組込みスタイルの性質**（`builtins:output-styles`）[仕様]

- Proactive は権限モードを変えない。確認の指示は Claude が従う指示であり、権限プロンプトとは別である。
- Concise は、依頼された説明と、安全に動くために要る内容を省略しない。
- Explanatory と Learning は Default より応答が長くなる設計で、出力トークンが増える。Concise は逆に短くする。スタイルの指示は入力トークンを増やすが、最初のリクエスト以降はプロンプトキャッシュが費用を下げる。

## 4. 設計の指針

- **出力スタイルは「応答の仕方」だけに使う。** 保証が要るものは Hook、プロジェクトの知識は CLAUDE.md、特定のタスクの手順は Skill に置く。指示は守られない可能性があるので、必須の振る舞いを出力スタイルだけに頼らない。[仕様]（選び分けは公式の表による。「頼らない」という言い方は canon の規律）
- **コーディングを続けるなら `keep-coding-instructions: true`、コーディングをしない役割なら省く。** 口調や形式だけを変えるのに指定を省くと、組込みのエンジニアリング指示が外れて作業の質が変わりうる。[仕様]
- **既存の組込みスタイルで足りるなら自作しない。** 長さなら Concise、確認の少なさなら Proactive、理由の説明なら Explanatory、実習なら Learning が合う。[仕様]
- **プロジェクトで共有するスタイルは `.claude/output-styles/` にコミットし、個人の好みは `~/.claude/output-styles/` に置く。** 同名ならプロジェクトが勝つので、名前の衝突を避ける。[仕様]（コミットの扱いは claude-directory の記述。使い分けの助言は canon の規律）
- **プラグインで配るスタイルに `force-for-plugin: true` を付けるのは、そのプラグインの目的がスタイルの適用そのものであるときに限る。** ユーザーの `outputStyle` の設定を上書きし、複数あると最初のものだけが使われるため。[仕様]（限定する助言は canon の規律）
- **スタイルの指示は短く保つ。** 毎リクエストに載るので、入力トークンを毎回消費する。[仕様]（短く保つ助言は canon の規律）
- 切り替えのたびのキャッシュの扱いは、`prompt-caching` の Changing output style を参照する。[仕様]

## 5. 生成の規約

- ファイルは `.claude/output-styles/<name>.md`（ユーザー用は `~/.claude/output-styles/<name>.md`、プラグインは `output-styles/<name>.md`）に置く。
- frontmatter は `---` で囲んだ YAML で、使うキーは `frontmatter:output-style` の4つだけにする。`name` を省くとファイル名が名前になる。
- 本文は Claude への指示として書く。何を・どの形式で・どの条件で出すかを具体的にし、守る範囲を明示する。
- `outputStyle` に自作のスタイルを指定するときは、`name`（省略時はファイル名）と大文字小文字まで一致させる。

最小の例（公式の例を元にしたもの）:

```markdown
---
name: Diagrams first
description: Lead every explanation with a diagram
keep-coding-instructions: true
---

When explaining code, architecture, or data flow, start with a Mermaid diagram showing the structure, then explain in prose.

## Diagram conventions

Use `flowchart TD` for control flow and `sequenceDiagram` for request paths. Keep diagrams under 15 nodes.
```

組込みのスタイルを既定にする設定の例:

```json
{
  "outputStyle": "Explanatory"
}
```

## 6. 検証ルール

- **V-output-styles-01**: 出力スタイルの frontmatter のキーは `frontmatter:output-style` のいずれかの `id` と一致する。一致しないキーは無視される。[仕様]
- **V-output-styles-02**: frontmatter が `---` で囲まれた YAML として構文エラーなくパースできる。パースできないと、フィールド無しの状態で読み込まれる。[仕様]
- **V-output-styles-03**: `keep-coding-instructions` と `force-for-plugin` の値は真偽値（`frontmatter:output-style/keep-coding-instructions`・`frontmatter:output-style/force-for-plugin` の `type`）である。[仕様]
- **V-output-styles-04**: `force-for-plugin` は、プラグインの `output-styles/` にあるファイルにだけ書く。プロジェクト・ユーザーの出力スタイルには書かない。[仕様]
- **V-output-styles-05**: 出力スタイルのファイルは、`.claude/output-styles/`（`paths:files/project:.claude/output-styles/*.md`）・`~/.claude/output-styles/`（`paths:files/user:~/.claude/output-styles/*.md`）・プラグインの `output-styles/` のいずれかの直下にある `.md` ファイルである。[仕様]
- **V-output-styles-06**: settings の `outputStyle` が組込みのスタイルを指すときは、`builtins:output-styles` の `id`（`default` を除く）と大文字小文字まで一致する。一致しない値は Default になる。自作のスタイルを指すときは、そのスタイルの `name`（省略時はファイル名）と一致する。[仕様]
- **V-output-styles-07**: 同じスコープ（同じ `.claude/output-styles/`）に、同じ名前（`name`、省略時はファイル名）のスタイルを2つ置かない。[仕様]（同名の扱いは公式。1スコープ内の重複禁止は canon の規律）

## 7. 品質基準

- **Q-output-styles-01**: 要件が「応答の口調・長さ・形式・役割」であり、出力スタイルが合っている。保証が要るなら Hook、知識なら CLAUDE.md、特定のタスクなら Skill、焦点を絞った作業者ならサブエージェントを選んでいる。[仕様]
- **Q-output-styles-02**: 組込みのスタイルで要件を満たせないことを確かめてから自作している。[仕様]（確かめる手順は canon の規律）
- **Q-output-styles-03**: `keep-coding-instructions` の指定が、そのスタイルの役割（コーディングを続けるか、別の役割か）と整合している。[仕様]
- **Q-output-styles-04**: 本文が Claude への具体的な指示（何を・どの形式で・どの条件で）になっており、毎リクエストに載るコストに見合う短さである。[仕様]（短さの基準は canon の規律）
- **Q-output-styles-05**: 必須の振る舞いを出力スタイルの指示だけに頼っていない。[仕様]
- **Q-output-styles-06**: サブエージェントの応答を変える目的で出力スタイルを使っていない（効かない）。サブエージェントの応答はそのサブエージェントの指示で決める。[仕様]
- **Q-output-styles-07**: `force-for-plugin: true` が、ユーザーの `outputStyle` を上書きしてよいほどそのプラグインの中心の機能になっている。[仕様]（「中心の機能」という基準は canon の規律）

## 8. 出典

**spec**

- https://code.claude.com/docs/en/output-styles.md
- https://code.claude.com/docs/en/claude-directory.md
- https://code.claude.com/docs/en/plugins/components.md
- https://code.claude.com/docs/en/prompt-caching.md

**insight**

- なし
