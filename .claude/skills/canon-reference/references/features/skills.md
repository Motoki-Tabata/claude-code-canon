---
feature: skills
sources: [https://code.claude.com/docs/en/skills.md, https://code.claude.com/docs/en/commands.md, https://code.claude.com/docs/en/claude-directory.md, https://code.claude.com/docs/en/tools-reference.md, https://code.claude.com/docs/en/model-config.md, https://code.claude.com/docs/en/artifacts.md, https://code.claude.com/docs/en/mcp.md, https://code.claude.com/docs/en/hooks.md]
---

# Skills（skills/<name>/SKILL.md・commands/*.md）

## 1. 概要

Skill は、手順・チェックリスト・参照知識を `SKILL.md` に書いて Claude の道具に加える機能である。Claude が関連すると判断したときに使うか、ユーザーが `/skill-name` で直接起動する。[仕様]

- **コンテキストへの効き方**: 通常のセッションでは、skill の名前と description だけが一覧としてコンテキストに載り、本文は起動されたときにだけ読み込まれる。長い参考資料は使うまでほぼコストにならない。[仕様]
- **一度起動した後**: レンダリングされた `SKILL.md` は1つのメッセージとして会話に入り、以後のターンも残る。Claude Code はファイルを再読込しない。自動コンパクトでは、各 skill の直近の起動分の先頭5,000トークンまでが、合計25,000トークンの予算で引き継がれる。[仕様]
- **コマンドとの統合**: カスタムコマンドは skill に統合された。`.claude/commands/` のファイルは今も動き、Claude も入力なしで起動できる。[仕様]
- **規格**: Claude Code の skill は Agent Skills のオープン標準に従い、起動制御・サブエージェント実行・動的コンテキスト注入などを拡張している。[仕様]

> "Custom commands have been merged into skills. Your existing `.claude/commands/` files keep working."

## 2. 使う場面・使わない場面

| 状況 | 選ぶもの | 根拠 |
|---|---|---|
| 同じ指示・チェックリスト・複数手順を何度もチャットに貼る。CLAUDE.md の一節が事実でなく手順に育った | skill | [仕様] 公式の使いどころ |
| 毎セッション必ず効かせたい事実・規約 | CLAUDE.md（skill は起動されるまで本文を読まない） | [仕様] |
| 毎回必ず守らせたい規則（編集前の検査など） | Hook（skill は助言で、Claude が従わないことがある） | [仕様] skills.md の「Claude stops following a skill」 |
| 副作用のある手順（deploy・commit・送信） | skill に `disable-model-invocation: true` | [仕様] |
| 背景知識でコマンドとして意味が無いもの | skill に `user-invocable: false` | [仕様] |
| 会話履歴から切り離して調べさせたい | skill に `context: fork`（会話を丸ごと引き継ぐ分岐ではない） | [仕様] |
| 補助ファイル（スクリプト・参照文書）が要る | skill ディレクトリ（コマンドファイルは単一ファイルのみ） | [仕様] |
| 配布 | プロジェクトの `.claude/skills/` をコミット、プラグインの `skills/`、managed 設定 | [仕様] |

新規は `.claude/commands/` でなく skill で作る。コマンドファイルは単一ファイルで、補助ファイルを持てない。[仕様]

## 3. 仕様の要約

正は `data/` に置く。以下は判断に要る範囲の要約である。

### 3.1 配置と読み込み

- 配置の一覧は `paths:files`（`feature: skills` の行）。主な場所は、enterprise（managed 設定ディレクトリの `.claude/skills/`）、個人（`~/.claude/skills/<name>/SKILL.md`）、プロジェクト（`.claude/skills/<name>/SKILL.md`）、nested（`<subdir>/.claude/skills/`）、`--add-dir` の追加ディレクトリ、プラグイン（`<plugin>/skills/<name>/SKILL.md`）、claude.ai アカウント。[仕様]
- 同名のとき: enterprise > personal > project。skill とコマンドファイルが同名なら skill。プラグイン skill は `/plugin-name:skill-name` と名前空間が付くので衝突しない。ビルトインコマンドと同名の自分の skill は、ローカルの端末セッションでビルトインを置き換える（エイリアスは置き換えない）。[仕様]
- 起動位置の下にある nested skill は起動時に読まれず、そこのファイルを Claude が読み書きしたときに初めて読み込まれる。サンドボックスが有効な間は読み込まれない。[仕様]
- 読み込まれない名前: `synced`（フォルダ名）、`anthropic-skills` または `anthropic-skills:` で始まる名前、`<`・`>`・ゼロ幅空白・制御文字などを含む名前（プラグイン外）。[仕様]
- セッション中の追加・編集・削除は検知される（bare モードを除く）。見えなければ `/reload-skills`。[仕様]
- `.claude/skills/` の下に書けるファイルの形は `paths:files/project:.claude/skills/<name>/SKILL.md`（必須）と、補助ファイル `paths:files/project:.claude/skills/<name>/*`。

### 3.2 Skill として認識されるのは SKILL.md

公式は、skill を「`SKILL.md` を持つフォルダ」と定義する。

> "Every skill needs a `SKILL.md` file with two parts: YAML frontmatter … and markdown content with the instructions Claude follows when the skill runs."

skill ディレクトリの構成例で、公式は `SKILL.md` だけを「required」とし、`reference.md`・`examples.md` を「loaded when needed」、`scripts/` を「executed, not loaded」と書く。補助ファイルは `SKILL.md` から参照して、Claude に何が入っていていつ読むかを伝える。[仕様]

> "Reference supporting files from `SKILL.md` so Claude knows what each file contains and when to load it"

`.claude/commands/` の Markdown は、`SKILL.md` とは別の単一ファイル形式（コマンドファイル）として扱われ、ファイル名（拡張子なし）が名前になる。[仕様]

公式の文面は、「skill ディレクトリ内の `SKILL.md` 以外の `.md` が別の skill として登録されない」ことを明示した文では書いていない。上の構成の記述（`SKILL.md` のみ required・他は補助ファイル）からの読みであり、canon はこの読みに従って補助 `.md` を skill 扱いしない設計にする。この点の公式の明文は確認できていない（`unverified` に記載）。

### 3.3 frontmatter

- skill のフィールドは `frontmatter:skill`、コマンドファイルのフィールドは `frontmatter:command`（skill のフィールドから `name` と `paths` を除いたもの）。[仕様]
- 全フィールドが任意で、推奨は `description` だけ。フィールド名は表と完全一致させる必要があり、未知のフィールドはエラーなしで無視される。[仕様]
- frontmatter は開きの `---` がファイルの1行目のときだけ読まれる。YAML が壊れていても skill は本文だけで読み込まれ、フィールドは何も設定されない（`/name` では動くが description で照合できない）。[仕様]
- description と `when_to_use` の合計は skill 一覧で 1,536 文字に切り詰められる（`skillListingMaxDescChars` で変更可）。一覧の総量は context window の1%を既定の予算とし、超えると使用頻度の低い skill から description が落ちる。名前は常に残る。[仕様]
- 主な制御フィールド:
  - `` `frontmatter:skill/disable-model-invocation` ``: Claude が自動で読み込まない。
  - `` `frontmatter:skill/user-invocable` ``: false で `/` メニューから隠れ、入力しても動かない。Claude は Skill ツールで起動できる。
  - `` `frontmatter:skill/allowed-tools` ``: 起動したターンの間だけ許可を事前付与。ツールを制限するものではない。
  - `` `frontmatter:skill/context` ``・`` `frontmatter:skill/agent` ``・`` `frontmatter:skill/background` ``: サブエージェントでの実行。
  - `` `frontmatter:skill/model` ``・`` `frontmatter:skill/effort` ``: `/name` で実行したターンのモデルと努力。Claude が実行したときは、`model` はセッションのモデルを維持する。
- Agent Skills 仕様の外では、claude.ai アップロード・Skills API・`package_skill.py` が `name`・`description`・`license`・`compatibility`・`metadata`・`allowed-tools` の6つだけを受け付け、他のフィールドがあると失敗する。[仕様]

### 3.4 起動の条件（メッセージの先頭か、平文の後か）

| 書く場所 | 例 | 起こること |
|---|---|---|
| メッセージの先頭 | `/deploy staging` | skill を直接実行する |
| 平文の後（句読点の付かない独立した語として） | `go ahead and /deploy to staging` | 直接は実行されない。そのメッセージの間は、Claude がその skill を実行する許可になり、実行するかは文言から Claude が判断する |

[仕様] skills.md「Where you write the skill's name」。コマンド一般でも同じで、公式は「A command is only recognized at the start of your message」と書く（commands.md）。`disable-model-invocation: true` の skill は、メッセージに `/name` が独立した語として含まれないまま Claude が起動しようとするとブロックされる。

- 端末のプロンプトでは、メッセージの先頭に最大6つまで skill を並べて起動できる（`/write-tests /fix-issue 123` は両方を読み込み、末尾の `123` を各々の `$ARGUMENTS` に渡す）。フォークする skill や、引数が別コマンドで始まりうる `/loop` のようなものに当たると、そこで展開が止まり、以降が全 skill の引数テキストになる。Agent SDK と `claude -p` では最初の skill だけが読み込まれる。[仕様]

### 3.5 組込みのコマンドと同梱 Skill

- 組込みの全コマンドは `builtin-commands:commands`。公式の表で **Skill** と印の付いたものが同梱 Skill（`is_skill: true`）、**Workflow** が同梱の動的ワークフロー、印なしがロジックを CLI に持つビルトインコマンドである。[仕様]
- 同梱 Skill はプロンプトベースで、詳細な指示を Claude に渡して道具で作業させる。ビルトインの大半は固定のロジックを直接実行する。同梱 Skill は `disableBundledSkills` 設定で無効化できる（`/doctor` だけは入力できるまま残り、隠すには `DISABLE_DOCTOR_COMMAND` か `skillOverrides` の `"doctor": "off"`）。[仕様]
- 自分の skill が同梱 Skill と同名なら、自分の skill が優先される（予約された名前を除く）。`ship`・`ship-local`・`steward` は `/ship` が使える環境では同梱が優先され、自分のものは読み込まれない。[仕様]
- `verify` または `simplify` という名前の skill（enterprise・personal・project の場所にあり、Claude が起動でき、`includeGitInstructions` を切っていない）があると、コミットの指示が「コミット直前にそれを実行する」ことを Claude に求める（docs とテストのみの変更を除く）。[仕様]
- 一部の組込みコマンドは Skill ツールからも使える。公式が名指しするのは `/init` と `/security-review`。`/compact` などは使えない。[仕様] 同梱 Skill が Claude から自動起動されるかは skill ごとに違い、公式は一般に「Claude invokes some bundled skills automatically when relevant」としか書かない。個別に明記があるものは `builtin-commands:commands` の `model_invocable` に入れた。

#### `/design` の展開の結果

`` `builtin-commands:commands/design` `` は同梱 Skill で、`/design <brief>` を実行すると、Claude が UI モックアップ・画面遷移・ランディングページ・ポスターを**アートボードとして1枚のキャンバス**に起案し、そのキャンバスを **Claude Design アーティファクトとして公開**する。公開されたアーティファクトをデスクトップのブラウザで開き、アートボード上の要素を選んで編集でき（編集は自動保存）、アートボードごとに PNG か PDF でエクスポートできる。[仕様] artifacts.md「Draft a design canvas」・commands.md

> "run `/design` with a brief. Claude drafts the design as artboards on one canvas and publishes the canvas as a Claude Design artifact."

- 使える条件: アーティファクトが使えるセッション（Anthropic API。Amazon Bedrock・Google Cloud の Agent Platform・Microsoft Foundry・Claude Platform on AWS では使えない）、Design テンプレートが有効なアカウント（組織が切っていると下書きしない）、Claude Code v2.1.265 以降。[仕様]
- 関連: `` `builtin-commands:commands/design consent` ``・`` `builtin-commands:commands/design revoke` `` は Claude Design へのアクセスの許可・取り消し。Claude に求められたら自分で入力する。`` `builtin-commands:commands/design-sync` `` は別の同梱 Skill（React デザインシステムを Design System アーティファクトとして公開）。[仕様]
- 起動の条件は 3.4 のとおり、メッセージの先頭に置いたときだけ `/design` として直接実行される。平文の後に置くと実行されない（許可として扱われるだけ）。
- モデルが `/design` を自分から起動できるか: 公式の文面にこの記述は無い。`model_invocable` は null のままにした（`unverified` に記載）。

### 3.6 置換変数・引数・動的コンテキスト

- 置換変数の一覧は `builtins:skill-substitutions`（`$ARGUMENTS`・`$N`・`$name`・`${CLAUDE_SKILL_DIR}` など）。`${CLAUDE_SKILL_DIR}` と `${CLAUDE_PROJECT_DIR}`（プラグイン skill では `${CLAUDE_PLUGIN_ROOT}`・`${CLAUDE_PLUGIN_DATA}` も）は、本文と `allowed-tools` の Bash ルールの2か所で置換される。同じ変数を両方に使うと、同梱スクリプトを確認なしで実行できる。[仕様]
- どのプレースホルダーも引数を受けないときは、`ARGUMENTS: <入力>` が本文の末尾に追記される。引数の値に含まれる `$1` などは展開されない。`\$1.00` で引数トークンをエスケープする。[仕様]
- `` !`<command>` ``（行頭または空白の直後）と ` ```! ` ブロックは、skill 本文が Claude に送られる前にシェルコマンドを実行して出力で置き換える。コマンドの失敗（0以外の終了コード）は skill の起動全体を中止する。注入コマンドは権限ルールで検査され、deny に当たれば中止される。`PreToolUse` フックは注入コマンドでは発火しない。[仕様]
- `disableSkillShellExecution` 設定で、user・project・plugin・synced・追加ディレクトリの skill とコマンドの `!` を無効化できる（同梱・managed は対象外）。[仕様]

### 3.7 サブエージェントでの実行（`context: fork`）

- フォークした skill は、`agent` で指定した種類の新しいサブエージェントに本文をプロンプトとして渡す。会話履歴は渡らない。既定はバックグラウンド実行で、`background: false` か非対話モード（`-p`）などでは結果を待つ。[仕様]
- `Explore`・`Plan` は CLAUDE.md と git status なしで始まる。本文だけで完結するタスクを書く。ガイドラインだけでタスクの無い skill をフォークすると、サブエージェントは実行すべきことを持たず、意味のある出力を返さない。[仕様]
- 逆向き（サブエージェントが skill を参照知識として preload する）は `subagents.md` が扱う。`disable-model-invocation: true` の skill は preload できない。[仕様]

### 3.8 権限と可視性の制御

- Skill ツールの権限: `Skill`（全拒否）、`Skill(name)`（完全一致）、`Skill(name *)`（前方一致）。allow ルールを足しても Claude の利用はそれらに限られない。deny ルールは、エイリアスや nested skill の修飾名にも及ぶ。[仕様]
- `skillOverrides` 設定は skill 自身の frontmatter を編集せずに可視性を制御する（`on`・`name-only`・`user-invocable-only`・`off`）。プラグイン skill には効かない。`/skills` メニューが書き込む。[仕様]
- `disable-model-invocation: true` は skill を Claude のコンテキストから完全に隠す。`user-invocable: false` だけでは Claude は起動できる。[仕様]
- `allowManagedPermissionRulesOnly` や、`strictPluginOnlyCustomization` が `hooks` を含む場合、プロジェクト・個人の skill の `allowed-tools` の事前許可は効かなくなる。[仕様]
- Skill ツールの定義は `tools:tools/Skill`（メイン会話で skill を実行。`allowed-tools`・`disallowed-tools`・`hooks` を持つ skill と MCP skill で確認が出うる）。[仕様] tools-reference.md

### 3.9 MCP サーバーが提供する Skill

- MCP サーバーは tools と並べて skill を提供できる（claude.ai コネクタ・自分で追加したサーバー・プラグインのサーバー）。名前は `<server>:<skill>`（例 `docs:pdf`）で、`/` メニューや `/skills` に出る。Claude が読む補助ファイルは MCP リソースとして取得される。[仕様] mcp.md「Use skills from MCP servers」
- 公開ベータで、v2.1.331 以降が必要。サーバーを作る側は MCP の Skills extension を実装する。1サーバーにつき最大100個の skill を表示する。[仕様]
- ローカル skill の次の機能は MCP skill では使えない（サーバーが内容を供給するため）。[仕様]
  - frontmatter の `allowed-tools`・`disallowed-tools`・`hooks`・`model`・`effort`・`context`・`agent`・`background`・`shell`・`paths`・`metadata` は無視される。
  - `!` コマンドは実行されず、`@` 参照のファイルは添付されず、`${CLAUDE_PROJECT_DIR}`・`${CLAUDE_SESSION_ID}` は置換されない。
  - `allowed-tools` による許可の付与が無い。
- 承認と権限: auto モード（既定）では分類器が読み込みの可否を決め、手動・`acceptEdits` では確認が出る。サーバーの skill への規則はサーバー単位で書く（例 `deny` に `Skill(mcp__docs__*)`、特定の skill は `Skill(docs:pdf)`）。skill 名での `allow` では確認を飛ばせない。[仕様] mcp.md「Approvals for MCP skills」
- 組織では、Team・Enterprise は `/login` では既定でオフ（管理者が有効化する）。[仕様]

### 3.10 `PreSkillShellCommand` フック

skill やコマンド（`/security-review` など）の読み込み中に走る注入コマンド（`` !`…` `` と ` ```! ` ブロック）の直前に走るフックイベント。注入コマンドでは `PreToolUse` が発火しないため、ログや拒否にはこちらを使う。[仕様] hooks.md「PreSkillShellCommand」

- v2.1.332 以降が必要。古い版が設定ファイルにこのイベントを見つけると、`Unknown hook event "PreSkillShellCommand" was ignored` の警告が出て、注入コマンドはフックを呼ばずに動く。
- 拒否したい場合の設定: matcher は `Bash|PowerShell`、type は非 async の `command`・`http`・`mcp_tool`（`prompt`・`agent` は実行できず、該当するコマンドをすべてブロックする）、置き場は settings か plugin（skill 自身の frontmatter の `hooks` は初回読み込みとサブエージェント内の読み込みでは効かない）、`onFailure: "block"`。
- 判定は拒否のみ（許可に回せない）。`hook-events:events/PreSkillShellCommand` を参照する。

## 4. 設計の指針

- **起動の種類で frontmatter を決める**。参照知識（インラインで会話に混ぜる）なら既定のまま、タスク（`/name` で直接起動したい手順）は `disable-model-invocation: true`、背景知識なら `user-invocable: false`。[仕様]
- **description は「何をするか」と「いつ使うか」を書き、主な用途を先頭に置く**。キーワードはユーザーが自然に言う語を入れる。1,536 文字で切られ、一覧が予算を超えると description が落ちる。[仕様] [知見]
- **本文は短く、命令形で**。起動後の本文は以降のターンで毎回コストになる。500行以内にし、詳細は補助ファイルへ出す。補助ファイルは `SKILL.md` から直接（1階層で）参照する。[仕様] [知見]
- **最重要の指示は本文の先頭に置く**。コンパクト後は skill の先頭部分しか残らない。[仕様]
- **全体に効かせたい指針は、全体にかかる文言にする**。本文は一度しか読まれず、以後は会話に残るだけなので、「テストを実行する」でなく「編集のたびにテストを実行する」と書く。必ず守らせたい規則は Hook にする。[仕様]
- **`context: fork` の skill は、本文だけで完結するタスクを書く**。サブエージェントは会話を見ない。タスクの無いガイドラインをフォークしない。[仕様]
- **ツールの許可は最小に**。`allowed-tools` は skill を起動したターンの間だけ有効で、制限ではなく事前許可である。リポジトリにコミットする skill は、レビューなしに広い権限を自分に与えられるので、書く側も読む側も範囲を見る。[仕様]
- **スクリプトは skill に同梱し、`${CLAUDE_SKILL_DIR}` で参照する**。`allowed-tools` の Bash ルールにも同じ変数を使うと、確認なしで実行できる。[仕様]
- **新規は commands/ でなく skills/**。単一ファイルのコマンドを複数ファイルに育てるなら、`.claude/commands/deploy.md` を `.claude/skills/deploy/SKILL.md` に移す（`/deploy` は変わらない）。[仕様]
- **プラグインで配る skill は名前空間付きで呼ばれる**（`/plugin-name:skill-name`）。プロジェクトに置く skill の名前は他のコマンドと衝突させない。[仕様]

## 5. 生成の規約

最小の skill:

```markdown
---
description: Summarizes uncommitted changes and flags anything risky. Use when the user asks what changed, wants a commit message, or asks to review their diff.
---

## Current changes

!`git diff HEAD`

## Instructions

Summarize the changes above in two or three bullet points, then list any risks you notice.
```

- 置き場所は `.claude/skills/<name>/SKILL.md`（プロジェクト・コミットする）か `~/.claude/skills/<name>/SKILL.md`（個人）。ファイル名は `SKILL.md` で固定する。補助ファイルは同じディレクトリに置き、`SKILL.md` から相対パスで参照する。[仕様]
- 作業ディレクトリの外にある skill（`~/.claude/skills/` の個人の skill など）の補助ファイルは、Read に許可が要ることがあり、`claude -p` では読めなかった。これは canon が `claude -p` で実測した事実で、公式の文面では確かめていない。
- 書く frontmatter は、効かせたいものだけにする。`name` は省略するとディレクトリ名になる。frontmatter は1行目の `---` から始める。[仕様]
- 副作用のある手順:

  ```yaml
  ---
  name: deploy
  description: Deploy the application to production
  disable-model-invocation: true
  ---
  ```

- 引数を受ける skill は `$ARGUMENTS`（または `$0`・`$1`、`arguments` で宣言した `$name`）を本文に書く。書かないと末尾に `ARGUMENTS: <入力>` が追記される。[仕様]
- サブエージェントで実行する skill:

  ```yaml
  ---
  name: deep-research
  description: Research a topic thoroughly
  context: fork
  agent: Explore
  ---

  Research $ARGUMENTS thoroughly:
  1. Find relevant files using Glob and Grep
  2. Read and analyze the code
  3. Summarize findings with specific file references
  ```

- 注入コマンド（`!`）を使う skill は、コマンドが0以外で終わると skill 全体が中止されるため、失敗しうるコマンドには `|| true` を付ける。[仕様]
- コマンドファイル（`.claude/commands/*.md`）を書くなら、frontmatter に `name`・`paths` を書かない。[仕様]
- 生成する skill で `anthropic-skills`・`synced` を名前にしない。`<`・`>` を name に使わない。description の `<` `>` は `[ ]` に置き換えるか `argument-hint` に移す。[仕様]

## 6. 検証ルール

- **V-skills-01**: `skills/<name>/SKILL.md` の frontmatter のキーは、すべて `frontmatter:skill` のいずれかの `id` と一致する（未知のキーは Claude Code が黙って無視するため、綴りの誤りの検出になる）。[仕様]
- **V-skills-02**: `commands/*.md` の frontmatter のキーは、すべて `frontmatter:command` のいずれかの `id` と一致する（`name`・`paths` は書けない）。[仕様]
- **V-skills-03**: skill の本体ファイル名は `SKILL.md`（大文字小文字を含め一致）で、`skills/<name>/` の直下にある。[仕様]
- **V-skills-04**: frontmatter は、ファイルの1行目が `---` で始まり、YAML がパースできる。[仕様]
- **V-skills-05**: `effort` は `frontmatter:skill/effort` の `allowed_values` のいずれか、`context` は `fork`、`shell` は `bash` か `powershell`。[仕様]
- **V-skills-06**: `disable-model-invocation`・`user-invocable`・`background` の値は、`true`・`false`・`yes`・`no`・`on`・`off`・`1`・`0` のいずれか（大文字小文字を問わない）。[仕様]
- **V-skills-07**: `agent` または `background` を書く skill は `context: fork` も持つ。[仕様]
- **V-skills-08**: skill のディレクトリ名と frontmatter の `name` は、`<`・`>`・制御文字・ゼロ幅空白・前後の空白・連続した空白を含まず、`synced`・`anthropic-skills` および `anthropic-skills:` で始まる名前でない（プラグイン外）。[仕様]
- **V-skills-09**: `description` と `when_to_use` の文字数の合計は 1,536 文字以下で、`description` に `<`・`>` を含まない。[仕様]
- **V-skills-10**: `SKILL.md` は 500 行以内。[仕様]
- **V-skills-11**: 本文の `$name` 形のプレースホルダーは、frontmatter `arguments` に宣言された名前である。`${CLAUDE_PLUGIN_ROOT}`・`${CLAUDE_PLUGIN_DATA}` はプラグインの skill でのみ使う（`builtins:skill-substitutions`）。[仕様]
- **V-skills-12**: frontmatter `hooks` のキーは、`hook-events:events` のいずれかの `id` と一致する。[仕様]
- **V-skills-13**: `SKILL.md` から相対パスでリンクした補助ファイルが、skill のディレクトリの中に存在する。[仕様]
- **V-skills-14**: `allowed-tools`・`disallowed-tools` の各要素は `ToolName` か `ToolName(specifier)` の形で、`ToolName` は `tools:tools` のいずれかの `id` か `mcp__` で始まる名前である。[仕様]

## 7. 品質基準

- **Q-skills-01**: description が「何をするか」と「いつ使うか」の両方を書き、ユーザーが自然に言う語を含み、主な用途が先頭にある。[仕様] [知見]
- **Q-skills-02**: 起動の種類（Claude が自動で使うか・ユーザーだけか・背景知識か）が、副作用の有無に見合っている。副作用のある skill は `disable-model-invocation: true` にしている。[仕様]
- **Q-skills-03**: 本文が簡潔で、命令形・手順形で書かれ、毎ターンのコストに見合う内容だけがある。長い参考資料は補助ファイルに出し、`SKILL.md` から1階層で参照している。[仕様] [知見]
- **Q-skills-04**: 最重要の指示が本文の先頭にあり、全体に効かせる指針が「毎回」「すべて」のかかる文言になっている。必ず守らせたい規則を skill に頼らず Hook にしている。[仕様]
- **Q-skills-05**: `context: fork` の skill は、会話履歴なしで実行できるタスクを本文に持つ。[仕様]
- **Q-skills-06**: `allowed-tools` の範囲が skill の仕事に必要な最小で、Bash は具体的なコマンドのパターンに絞られている。[仕様]
- **Q-skills-07**: skill が CLAUDE.md・rules・サブエージェント・Hook など、より適した機能の仕事を抱えていない（毎セッション効かせる事実は CLAUDE.md、強制は Hook）。[仕様]
- **Q-skills-08**: description が三人称で、他の skill と区別でき、読み込みが過剰（常に起動）にも過少（起動しない）にもならない。[知見]
- **Q-skills-09**: 補助ファイルが、何が入っていていつ読むかを `SKILL.md` に書いて参照されている。[仕様] [知見]
- **Q-skills-10**: 注入コマンド（`!`）を持つ skill は、失敗時の扱い（`|| true`）と権限（`allowed-tools`・組織の `PreSkillShellCommand`）を考慮している。[仕様]

## 8. 出典

spec:

- https://code.claude.com/docs/en/skills.md
- https://code.claude.com/docs/en/commands.md
- https://code.claude.com/docs/en/claude-directory.md
- https://code.claude.com/docs/en/tools-reference.md
- https://code.claude.com/docs/en/model-config.md
- https://code.claude.com/docs/en/artifacts.md
- https://code.claude.com/docs/en/mcp.md
- https://code.claude.com/docs/en/hooks.md

insight:

- https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices.md
- https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills
