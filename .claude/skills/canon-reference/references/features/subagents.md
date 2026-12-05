---
feature: subagents
sources:
  - https://code.claude.com/docs/en/sub-agents.md
  - https://code.claude.com/docs/en/model-config.md
  - https://code.claude.com/docs/en/tools-reference.md
  - https://code.claude.com/docs/en/claude-directory.md
  - https://code.claude.com/docs/en/agent-teams.md
---

# サブエージェント（Subagents）

## 1. 概要

サブエージェントは、独自のコンテキストウィンドウ・システムプロンプト・ツール権限で動く専用のアシスタントである。Claude は各サブエージェントの `description` を見て委譲先を決める。サブエージェントは作業を自分のコンテキストで行い、要約だけを返す。[仕様]

> "Use one when a side task would flood your main conversation with search results, logs, or file contents you won't reference again"

- **定義**: YAML frontmatter を持つ Markdown ファイル（`agents/*.md`）。frontmatter が設定、本文がシステムプロンプトになる。配置は `paths:files` の `project:.claude/agents/`・`user:~/.claude/agents/`、プラグインの `agents/`、セッションだけの `--agents` JSON、組織配布の managed settings。[仕様]
- **コンテキストへの効き方**: 全サブエージェントの `description` だけが常にメイン会話に載る。本文（システムプロンプト）はそのサブエージェントが動くときだけ読み込まれる。[仕様]
- **起動時に持つもの**: 非 fork のサブエージェントは会話履歴を見ない。初期コンテキストは、システムプロンプト（自身の本文＋環境情報）・委譲プロンプト・CLAUDE.md の各階層・git status・事前読込した Skill である。Explore・Plan・`web-fetch` は CLAUDE.md を持たない。出力スタイルと auto memory は届かない。[仕様]
- **組込み**: `builtins:subagents` に種類がある（例 `builtins:subagents/Explore`・`builtins:subagents/Plan`・`builtins:subagents/general-purpose`）。[仕様]
- **fork**: 会話全体を引き継ぐ別種のサブエージェント。システムプロンプト・ツール・モデルが親と同一で、プロンプトキャッシュを共有する。`/subtask` で自分で起動でき、Claude も fork モードが有効なら自分で起動する。fork はこの機能の定義ファイルを持たない。[仕様]

## 2. 使う場面・使わない場面

**使う場面** [仕様]:

- 検索結果・ログ・テスト全文のような大量の出力を、メイン会話の外に出したいとき。
- ツール権限を絞った（読み取り専用など）作業者が欲しいとき。
- 同じ指示の作業者を繰り返し起動するとき（定義して再利用する）。
- 独立した調査を並列に走らせたいとき。

**使わない場面** [仕様]:

- 頻繁なやり取りや反復の修正が要る作業、計画・実装・テストが大きな文脈を共有する作業、小さな変更、遅延が気になる作業（fork でない非 fork のサブエージェントは白紙から文脈を集める）。メイン会話で行う。
- メイン会話の中ですでにある内容への質問は `/btw` を使う。ツールを持たず、回答は履歴に残らない。
- 再利用できるプロンプトや手順をメイン会話のコンテキストで走らせたいときは Skill を選ぶ。

**近い機能との違い** [仕様]:

- Skill: 本文がメイン会話のコンテキストに入る。サブエージェントは隔離された別コンテキストで動く。`skills` フィールドは、サブエージェントが起動時に Skill 本文を読み込む向き、`context: fork` の Skill は Skill 本文を指定したエージェントに渡す逆向きで、どちらも会話履歴なしで始まる。
- 別セッションの並列実行・セッション間メッセージ・agent teams は別の機能で、サブエージェントは1つのセッションの中で動く。teammate は、`tools`・`model`・（in-process なら）`disallowedTools` など定義の一部を再利用できる。
- 多数のサブエージェントをスクリプトで束ねる dynamic workflows は別の機能である。

**知見** [知見]: サブエージェントの利点は並列性・長い出力の隔離・書いた本人でない目による確認・権限の絞り込みであり、同じモデルで動く既定では「より賢い答え」は得られない。使うとトークンが増える（各サブエージェントが自分のリクエストを送る）。

> "You get parallelism or a fresh pair of eyes out of it, but not a smarter answer."

## 3. 仕様の要約

正は `frontmatter.json`（`frontmatter:subagent`）・`builtins.json`（`builtins:subagents`）・`models.json`（`models:aliases`）・`paths.json`（`paths:files` の `feature: subagents` の行）。ここでは判断に要る範囲だけを書く。

### frontmatter

- 必須は `name` と `description` だけ。複数語のフィールドは camelCase で表の綴りと完全に一致させる。認識できないフィールドは、エラーなしで無視される。[仕様]
  > "Claude Code ignores a field it doesn't recognize without reporting an error."
- `--agents` の JSON は、キーがエージェント名、値が定義。システムプロンプトは `prompt`（本文に相当。空でもよい）で、残りは `frontmatter:subagent` のフィールド。`color` と `experimental` は受け付けられず無視される。名前は `-` で始めない。非対話モードでは JSON ファイルのパスも渡せる。[仕様]
- プラグインのサブエージェントでは `frontmatter:subagent/hooks`・`frontmatter:subagent/mcpServers`・`frontmatter:subagent/permissionMode`（と `initialPrompt`）が無視される（`plugin_ignored`）。必要なら `.claude/agents/` か `~/.claude/agents/` にコピーする。[仕様]
- スキップされるファイル（debug ログにだけ理由が出る）: `name` が無い（文書とみなされる）・先頭行が `---` でない・`name` が `-` で始まる／`:` を含む／256文字超・`name` はあるが `description` が無い・YAML が解析できない。プラグインのサブエージェントは `name` が無くても解析できなくてもファイル名で読み込まれる。[仕様]
- 事前に確かめるには、`claude plugin validate` に `.claude/agents` などのディレクトリを渡す。frontmatter が解析できないファイルを見つけるが、`name` が無いだけのファイルは指摘しない。綴りの誤りは `claude --debug` のログの `does not recognize or apply` で探す。[仕様]

### ツール

- 全サブエージェントから次のツールが外れる（`tools` に書いても効かない）: `AskUserQuestion`・`EndConversation`・`EnterPlanMode`・`ExitPlanMode`（`permissionMode` が `plan` でなければ）・`propose_skills`・`ScheduleWakeup`・`WaitForMcpServers`・`Workflow`、および深さの上限に達したときの `Agent`。[仕様]
- 既定ではバックグラウンドで動くため、組込みツールが絞られる。fork と再開した foreground のサブエージェントはこの絞り込みを受けない。[仕様]
- `tools` と `disallowedTools` を併記したときは `disallowedTools` を先に適用し、両方に挙がるツールは外れる。`disallowedTools` の `Bash(git push *)` のような specifier 付きの項目はツール全体を外す。コマンド単位の禁止は `permissions.deny` の Bash ルールで行う。[仕様]
- MCP は `mcp__<server>__*` で1サーバー分を `tools` に与え、`disallowedTools` の `mcp__<server>` や `mcp__*` で外す。サーバー名に `__` を含むと一致の仕方が変わる。[仕様]
- 起動するサブエージェントの型の制限 `Agent(worker, researcher)` は、`claude --agent` でメインスレッドとして動くエージェントの `tools` でだけ有効。サブエージェント定義の中では括弧内が無視される。`Agent` を `tools` に書かなければ、そのエージェントはサブエージェントを起動できない。特定の型の禁止は `permissions.deny` の `Agent(<name>)` で行う。`Task(...)` は `Agent` の旧称として動く（`tools:tools/Agent`）。[仕様]
- `memory` を有効にすると Read・Write・Edit が `tools` に追加され、メモリディレクトリの外でも使える。外すには `disallowedTools` に書く。[仕様]

### モデルと effort

- `model` の決まり方の優先順: 呼び出しごとの `model` パラメータ（別名のみ。完全な ID や `inherit` は不可）→ 定義の `model` → `CLAUDE_CODE_SUBAGENT_MODEL` → メイン会話のモデル（入れ子ではスポーンした側のモデル）。[仕様]
- `model` に書けるのは別名（`models:aliases/sonnet`・`models:aliases/opus`・`models:aliases/haiku`・`models:aliases/fable`）、完全なモデル ID、`inherit`。同じ系統の別名は親が同じ系統のモデルなら親のモデルと同じバージョンになる。特定のバージョンには完全な ID を書く。[仕様]
- `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` を `CLAUDE_CODE_SUBAGENT_MODEL` と併せて設定すると、定義の `model` と呼び出しの指定を無視して全サブエージェント（teammate・workflow agent を含む）を1つのモデルで動かす。fork は親のモデルのまま。[仕様]
- `availableModels` の許可リストがサブエージェントのモデルを禁じるときは、同系統で許可された最新版・`CLAUDE_CODE_SUBAGENT_MODEL`・親のモデルの順に代替される。[仕様]
- extended thinking はメイン会話の設定を継承し、サブエージェントごとの設定は無い。`effort` は定義と呼び出しごとのパラメータで指定でき、`CLAUDE_CODE_EFFORT_LEVEL` が最優先になる。どれも無いときの決まり方は公式の節に順序がある。[仕様]
- サブエージェントの入れ子は既定で3層まで（`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`）、同時実行は既定で20以上（`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`）。[仕様]

### 権限・Hook・MCP・メモリ

- `permissionMode` の効き方は、メイン会話のモードで決まる。メインが `bypassPermissions`・`acceptEdits`・auto のときは値が無視され、`plan` のときは plan のまま。メインが `default`・`dontAsk` のときに効く。[仕様]
- frontmatter の `hooks` で多いイベントは `PreToolUse`・`PostToolUse`・`Stop`（実行時に `SubagentStop` へ変換）。`settings.json` の `SubagentStart`・`SubagentStop` はエージェント型名（プラグインならスコープ付き識別子）で matcher できる。プロジェクトのサブエージェントの frontmatter Hook とインライン MCP は、そのフォルダを信頼するまでスキップされる。[仕様]
- `memory` のスコープと置き場所は `paths:files` の `project:.claude/agent-memory/`・`local:.claude/agent-memory-local/`・`user:~/.claude/agent-memory/` にある。`MEMORY.md` の先頭200行または25KBが読み込まれ、auto memory を無効にすると `memory` は効かない。[仕様]
- サブエージェントは会話をまたいで再開できる。再開は `SendMessage` に ID か名前を渡す。トランスクリプトは `~/.claude/projects/{project}/{sessionId}/subagents/` に置かれ、`cleanupPeriodDays` で削除される。[仕様]

### 出力の走査

サブエージェントの最終報告は Claude が読む前に走査される。`<system-reminder>` を模した文字列にはバックスラッシュが挿入され、権限設定への言及などには `[harness: subagent output matched instruction-shaped pattern(s):` で始まる行が付く。内容は削られず、報告が呼ぶツールは通常の権限確認を通る。[仕様]

## 4. 設計の指針

- **1サブエージェント1責務にし、description で1つに絞って選ばれるようにする**。description は委譲の判断に使われ、全サブエージェント分が常時コンテキストに載るため短くする。詳細は本文に移す。[仕様]
  > "Write descriptions that single out one subagent"
- **ツールは必要最小限にする**。権限の絞り込みは、プロンプトでの依頼ではなく Claude Code が強制する制限になる。読み取り専用の作業者は `tools: Read, Grep, Glob` にする。ただし `Bash` を入れるとファイルを変更できる。[知見]
  > "that limit is enforced by Claude Code rather than requested in a prompt"
- **安く済む作業は小さいモデルにする**。ファイルの収集や単純な確認の作業者は `model: haiku` にする。[知見]
- **委譲の入力を設計する**。非 fork のサブエージェントはメイン会話を見ない。メイン会話の全文の CLAUDE.md に頼らず、必要な制約（例「`vendor/` を無視する」）は委譲プロンプトに書く。サブエージェントには目的・出力の形式・使うツールの指針・作業の境界を渡す。[仕様][知見]
  > "Each subagent needs an objective, an output format, guidance on the tools and sources to use, and clear task boundaries."
- **返す内容を要約に絞る**。サブエージェントは大量のトークンを使って探索しても、短い要約だけを返すのが利点である。要約を求めないと結果がメインのコンテキストを埋める。[知見]
- **fork と非 fork の使い分け**: 文脈が大量に要るなら fork、白紙から始められる自己完結の作業なら非 fork。fork は親のプロンプトキャッシュを再利用するため、同じ文脈の作業では安い。[仕様]
- **権限の境界を Hook で補強する**。`tools` では許す・許さないしか選べない。一部の操作だけ止めたいときは、frontmatter の `PreToolUse` Hook で検査する。システムプロンプトの禁止は補助で、Hook は最後の砦になる。ただし Hook は検査したキーワードを通るものを止めない。[仕様]
- **共有か個人かでスコープを選ぶ**。コードベース固有のものは `project`（コミットしてチームで改善）、個人用は `user`、1セッションの試用や自動化は `--agents`。同名なら managed → `--agents` → project → user → プラグインの順で優先される。[仕様]
- **メモリのスコープ**: `project` が推奨の既定。コミットしない知識は `local`。[仕様]
- **入れ子を制限したいサブエージェントは `Agent` を tools に入れない**（読み取り専用のレビュアーなど）。[仕様]

## 5. 生成の規約

canon の生成の規約（公式の仕様ではなく canon の規律）:

- 配置は `.claude/agents/<name>.md`（プロジェクト）を既定にする。個人用は `~/.claude/agents/`。1ファイル1サブエージェントで、ファイル名は `name` に合わせる（公式は一致を要求しない）。
- frontmatter は `name`・`description` に、必要な `tools`（または `disallowedTools`）と `model` を足す。使わないフィールドは書かない。
- `description` には「いつ委譲するか」を1〜2文で書く。積極的に使わせたいときだけ「Use proactively」を入れる。
- 本文はそのサブエージェントの役割・手順・出力の形式を書く。Claude Code 全体の規則は書かない（サブエージェントは Claude Code のシステムプロンプトを持たない）。
- `permissionMode`・`hooks`・`mcpServers` はプラグイン配布のファイルに書かない（無視される）。

最小の例 [仕様]（`sub-agents.md` の例に基づく）:

```markdown
---
name: code-reviewer
description: Reviews code for quality and best practices. Use after writing or modifying code.
tools: Read, Glob, Grep
model: sonnet
---

You are a code reviewer. When invoked, analyze the code and provide
specific, actionable feedback on quality, security, and best practices.
```

Hook で書き込みを止める例（`PreToolUse` で終了コード 2 を返す）:

```markdown
---
name: db-reader
description: Execute read-only database queries. Use when analyzing data or generating reports.
tools: Bash
hooks:
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "./scripts/validate-readonly-query.sh"
---
```

## 6. 検証ルール

- **V-subagents-01**: サブエージェントのファイルは `paths:files` の `project:.claude/agents/`・`user:~/.claude/agents/`（配下の `<subdir>` を含む）、またはプラグインの `agents/` にあり、拡張子は `.md` である。[仕様]
- **V-subagents-02**: ファイルの先頭行は `---` で、frontmatter の YAML が解析できる。[仕様]
- **V-subagents-03**: frontmatter に `name` と `description` があり、どちらも空でない。[仕様]（`frontmatter:subagent/name`・`frontmatter:subagent/description`）
- **V-subagents-04**: `name` は256文字以内で、`-` で始まらず、`:` を含まない。[仕様]（`frontmatter:subagent/name`）
- **V-subagents-05**: frontmatter のキーはすべて `frontmatter:subagent` のいずれかの `id` と綴りまで一致する（大文字小文字を含む）。[仕様]
- **V-subagents-06**: `permissionMode`・`memory`・`effort`・`isolation`・`color` の値は、それぞれの `allowed_values` のいずれかである。[仕様]（`frontmatter:subagent/permissionMode`・`frontmatter:subagent/memory`・`frontmatter:subagent/effort`・`frontmatter:subagent/isolation`・`frontmatter:subagent/color`）
- **V-subagents-07**: `autoCompactWindow` は 100000 以上の整数である（`200k` のような表記ではない）。[仕様]（`frontmatter:subagent/autoCompactWindow`）
- **V-subagents-08**: `background`・`omitClaudeMd` は真偽値である。`cacheTtl` は `experimental` の中にあり、値は `5m` か `1h` である。[仕様]（`frontmatter:subagent/background`・`frontmatter:subagent/omitClaudeMd`・`frontmatter:subagent/experimental`）
- **V-subagents-09**: `model` の値が別名のとき、`models:aliases` の `in_subagent_model_field` が真の4つ（`sonnet`・`opus`・`haiku`・`fable`）のいずれかである。`inherit`・完全なモデル ID は別名ではないので対象外。[仕様]（`frontmatter:subagent/model`）
- **V-subagents-10**: `tools` と `disallowedTools` の両方に同じツールを挙げない（両方に挙がるツールは外れる）。[仕様]
- **V-subagents-11**: `tools` に `Skill` を書いて Skill を事前読み込みしようとしない。事前読み込みには `skills` を使う。[仕様]（`frontmatter:subagent/skills`）
- **V-subagents-12**: `skills` の名前は32個を超えず、指す Skill の `disable-model-invocation` は `true` でない。[仕様]（`frontmatter:subagent/skills`・`frontmatter:skill/disable-model-invocation`）
- **V-subagents-13**: プラグインの `agents/` 内のファイルは `frontmatter:subagent` の `plugin_ignored` が真のフィールド（`hooks`・`mcpServers`・`permissionMode`・`initialPrompt`）を持たない。[仕様]
- **V-subagents-14**: `--agents` の JSON の各定義が持つフィールドは `prompt` と `frontmatter:subagent` のフィールド（`color` と `experimental` を除く）のいずれかで、エージェント名は `-` で始まらない。[仕様]
- **V-subagents-15**: `permissions.deny` の `Agent(<name>)` の `<name>` が組込みを指すなら、`builtins:subagents` のいずれかの `id` と一致する。[仕様]
- **V-subagents-16**: `memory` を使う定義の置き場所は、`user` が `~/.claude/agent-memory/<name>/`、`project` が `.claude/agent-memory/<name>/`、`local` が `.claude/agent-memory-local/<name>/` で、`local` の `paths:files` の行（`local:.claude/agent-memory-local/`）は `commit` が偽なのでコミットしない（`.gitignore` に入れる）。[仕様]（canon が `.gitignore` を求めるのは規律）
- **V-subagents-17**: `tools`・`disallowedTools` の各要素は、`tools:tools` のいずれかの `id`（`Agent(worker)` のように括弧付きなら括弧の前）か、`mcp__` で始まる MCP のパターンである。[仕様]（`frontmatter:subagent/tools`・`frontmatter:subagent/disallowedTools`）

## 7. 品質基準

- **Q-subagents-01**: サブエージェントは1つの責務に絞られ、description が他のサブエージェントと見分けられる（Claude が description だけで正しい委譲先を選べる）。[仕様]
- **Q-subagents-02**: description が短く、委譲の条件（いつ使うか）を述べている。全サブエージェントの description の合計が 15,000 トークンに近づいていない（超えると起動時に警告）。[仕様]
- **Q-subagents-03**: ツールは作業に要る最小限で、読み取り専用を意図する定義が `Bash` や `Write`・`Edit` を持たない（`Bash` はファイルを変更できる）。[仕様][知見]
- **Q-subagents-04**: 単純な作業のサブエージェントに高価なモデルを固定していない（`haiku` などを検討したか）。モデルを固定する理由が description か本文から読み取れる。[知見]
- **Q-subagents-05**: 本文が、目的・手順・返す出力の形式（短い要約）・作業の境界を持つ。サブエージェントが持たない文脈（メイン会話の履歴・出力スタイル・auto memory）に頼っていない。[仕様][知見]
- **Q-subagents-06**: 一部の操作だけを止めたいとき、プロンプトの禁止だけでなく Hook か権限ルールで強制している。Hook が検査するキーワードの範囲が過不足ないか確認されている。[仕様]
- **Q-subagents-07**: `permissionMode` に `bypassPermissions` を安易に使っていない。メイン会話のモードが優先されて無視される場合があることを踏まえている。[仕様]（canon の規律として、緩い権限モードを定義に固定しない）
- **Q-subagents-08**: 永続メモリを使うなら、共有するか（`project`）個人か（`user`・`local`）の選択が妥当で、本文にメモリの読み書きの指示がある。[仕様]
- **Q-subagents-09**: 入れ子を許す（`Agent` を `tools` に入れる）サブエージェントは、それが必要な設計（親が分割して子へ委譲する）に限られる。[仕様]
- **Q-subagents-10**: 並列に多数を走らせる設計では、各サブエージェントが返す量とトークンの費用を見積もっている。多数の詳細な結果はメインのコンテキストを消費する。[仕様][知見]
- **Q-subagents-11**: 組込みの Explore・Plan で足りる用途に、同等のカスタムサブエージェントを重複して作っていない。上書きするなら（同名の定義が組込みを上書きする）意図がある。[仕様]

## 8. 出典

**spec**

- https://code.claude.com/docs/en/sub-agents.md
- https://code.claude.com/docs/en/model-config.md
- https://code.claude.com/docs/en/tools-reference.md
- https://code.claude.com/docs/en/claude-directory.md
- https://code.claude.com/docs/en/agent-teams.md

**insight**

- https://www.anthropic.com/engineering/claude-code-best-practices
- https://www.anthropic.com/engineering/multi-agent-research-system
- https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
