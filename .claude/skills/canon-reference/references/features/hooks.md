---
feature: hooks
sources:
  - https://code.claude.com/docs/en/hooks.md
  - https://code.claude.com/docs/en/hooks-guide.md
---

# Hooks

## 1. 概要

Hook は、Claude Code のライフサイクルの決まった時点で自動的に実行される、ユーザー定義のハンドラーである。ハンドラーはシェルコマンド・HTTP エンドポイント・MCP ツール呼び出し・LLM プロンプト・サブエージェントのいずれか。[仕様]

- **3段の入れ子**: 設定は「イベント → matcher グループ → hook handler」の3段で書く。イベントが発火して matcher が一致すると、イベントの JSON が handler に渡る（command は stdin、http は POST ボディ）。handler は exit code・stdout の JSON・HTTP のレスポンスで結果を返す。[仕様]
- **コンテキストへの効き方**: hook はモデルの判断を介さず、Claude Code（ハーネス）が毎回実行する。コンテキストに入るのは `additionalContext` と平文 stdout が system reminder になる場合だけで、書かなければ何も入らない。[仕様]
- **mod との関係**: プラグインが JavaScript の関数として登録する hook は mod の機能で、この機能の対象外。この機能の hook は mod と並んで動く。[仕様]
- イベントの一覧は `hook-events:events`、handler の type は `hook-events:handler-types`、共通フィールドは `hook-events:handler-common-fields`、入出力は `hook-events:common-input`・`hook-events:common-output`、exit code は `hook-events:exit-codes` が正である。

## 2. 使う場面・使わない場面

- **使う**: 例外のない規則をモデルの判断に任せず強制したいとき、ツール実行の前後・ターン終了・セッション開始などに決定論的な処理を挟みたいとき。[知見]
  > "If you keep adding emphasis to a CLAUDE.md line and Claude still misses it"

  の続きは、その行は hook に属する、である。[知見]
- **使わない**: 好みにすぎないものに hook を置かない。同じ資料が「hooks for things that are only preferences」は消してモデルに任せるよう述べる。[知見]
- **CLAUDE.md・Rules との違い**: CLAUDE.md は指示で、モデルが従う保証はない。hook は harness が毎回実行する。静的な規約は CLAUDE.md に置く（`additionalContext` は動的な状態向け）。[仕様][知見]
- **permissions との違い**: hook の `"allow"` は deny ルールを越えられず、`"deny"` は `bypassPermissions` を含む全モードでツールを止める。厳密な許可・拒否の強制は permission システムを使う。`if` フィルタは best-effort である。[仕様]
- **PreToolUse と近いイベント**: skill の注入コマンドは PreToolUse で発火せず `PreSkillShellCommand` を使う。ユーザーが直接 `/skill名` と打つ経路は `UserPromptExpansion` を使う。ファイルが何によって書き換わったかを問わず反応するには `FileChanged` を使う（`Edit|Write` の matcher は Bash による書き換えを拾わない）。[仕様]

## 3. 仕様の要約

### 3.1 設定の置き場所と効く範囲

[仕様]

| 場所 | 範囲 |
|---|---|
| `~/.claude/settings.json` | 自分の全プロジェクト |
| `.claude/settings.json` | プロジェクト（コミットして共有できる） |
| `.claude/settings.local.json` | プロジェクト（共有しない） |
| managed policy settings | 組織全体 |
| プラグインの `hooks/hooks.json` | プラグインが有効な間 |
| skill の frontmatter | skill が使われている間 |
| サブエージェントの frontmatter | そのサブエージェントが動いている間（`Stop` は `SubagentStop` に変換される） |

- 設定ファイル間では hook が加算でマージされ、置き換えにならない。同じ handler を複数の設定ファイルに書くと1回だけ走る。プラグインや skill の同じ handler は別扱い。
- 設定ファイル・managed settings・プラグインの hook はサブエージェントの中でも走り、入力に `agent_id`・`agent_type` が入る。
- `allowManagedHooksOnly`（managed settings）はユーザー・プロジェクト・ローカル・プラグインの hook を止める。`disableAllHooks` は managed の hook を、managed レベルの設定でしか止められない。個別の hook だけを無効化する手段は無く、削除するしかない。
- 設定ファイルの hook は、対話セッションではワークスペースの信頼ダイアログを承認するまで走らない。`-p`・SDK ではダイアログが出ず信頼済みとして扱うので、信頼していないリポジトリの `.claude/settings.json` の hook が走る。

### 3.2 matcher の評価規則

[仕様] `matcher` はイベントごとに照合対象が違う（対象は `hook-events:events` の `matcher_target`、値の一覧は `matcher_values`）。評価は matcher の文字で決まる。

| matcher の値 | 評価 |
|---|---|
| `"*"`・`""`・省略 | 全件に一致（そのイベントの発火のたびに走る） |
| 英数字・`_`・`-`・空白・`,`・`\|` だけ | 完全一致。`\|` または `,`（前後の空白可）で区切った完全一致の列でもよい |
| それ以外の文字を含む | JavaScript の正規表現（`RegExp.prototype.test`）。アンカーなしで、値のどこかに一致すれば成功 |

- 正規表現の経路は部分一致で、`Edit.*` は `Edit` にも `NotebookEdit` にも一致する。全体一致が必要なら `^Edit$` と書く。
- `FileChanged` と `StopFailure` の完全一致の文字集合は狭く、英数字・`_`・`|` だけ。ハイフン・空白・`,` を含めると正規表現の経路になり、区切りは `|` だけ。
- `FileChanged` の matcher は2つの役を持つ。(1) `|` で区切った各片がワーキングディレクトリのリテラルのファイル名として監視リストに登録される。正規表現は意味を成さず、`*` も `*` という名前のファイルを監視する。(2) 変更されたファイルの basename に対して、通常の matcher 規則でどの hook グループを走らせるかを絞る。動的に決めるグループの matcher は省略する（省略は全一致で、監視リストには何も足さない）。
- マッチャーを持たないイベント（`hook-events:events` で `matcher_target` が null）に書いた `matcher` は、黙って無視される。
- **MCP ツール**: 名前は `mcp__<server>__<tool>`。`mcp__memory` のように英数字と `_`・`-` だけの値は完全一致で扱われ、何にも一致しない。サーバーの全ツールには `mcp__memory__.*` と `.*` を付ける。プラグイン同梱の MCP サーバーのツールは `mcp__plugin_<plugin-name>_<server-name>__<tool>` で、素のサーバー名で書いた matcher は一致しない。
- **プラグインのサブエージェント**: agent type が `my-plugin:reviewer` 形式で、`:` が正規表現の経路に載せる。完全一致には `^my-plugin:reviewer$` と書く。
- **Monitor**: `PreToolUse`・`PermissionRequest` の `Bash` matcher は Monitor ツールのシェルコマンドにも走るが、`allow` と `updatedInput` は効かない。`Bash|Monitor`・`.*`・matcher 省略なら Monitor の入力を受けて `allow`・`updatedInput` も効く。`PostToolUse` の `Bash` matcher は Monitor では走らない。
- **モデル切り替え**: `PreModelSwitch`・`PostModelSwitch` は、切り替え先のモデルの canonical name（`[1m]` を除く。エイリアス・日付付き ID・プロバイダー固有 ID は同じ名前に解決される）と照合する。canonical name を決められないとき（例: LLM ゲートウェイだけが知るカスタム ID）は matcher に関係なく全 hook が走るので、ブロックする hook は入力の `to_model` を自分でも確かめる。
- `SubagentStop` で `agent_type` が空文字になる場合がある（内部エージェント）。agent type を名指しする matcher は空に一致せず、省略・`""`・`"*"`、または空文字に一致する正規表現は一致する。

### 3.3 `if` フィルタ

[仕様] handler の `if`（`hook-events:handler-common-fields/if`）は permission rule 構文で1ルールだけ書き、ツール名と引数をまとめて照合する。

- 評価されるのは `PreToolUse`・`PostToolUse`・`PostToolUseFailure`・`PermissionRequest`・`PermissionDenied`・`PreSkillShellCommand` だけ。それ以外のイベントで `if` を持つ hook は走らない。
- 複数条件の `&&`・`||`・リストは無い。条件ごとに別の handler を書く。1つの `if` が指せるツールは1つで、`Bash` と `PowerShell` の両方を絞るなら handler を2つ書く。
- Bash パターンは行頭の `VAR=value` を取り除き、サブコマンドごとに（`&&` で繋いだ各部、`$()`・バッククォートの中も）照合する。コマンド名より多くを指定したパターン（例: `Bash(git push *)`）は、`$()`・バッククォート・`$VAR` を含むコマンドでも hook を走らせる。入力を分解できないときもパターンに関係なく走る。
- ファイルツールの `dir/**`（例: `Edit(src/**)`）は作業ディレクトリ直下の `src` だけに一致する。どの深さの `src` にも一致させるには `Edit(**/src/**)` と書く。
- `if` は絞り込みであり、強制の手段ではない。厳密な許可・拒否は permission システムで行う。

### 3.4 handler の type と共通フィールド

[仕様] type は5つ（`hook-events:handler-types`）。共通フィールドは `hook-events:handler-common-fields`。

- `command`: `args` を指定すると shell なしで実行ファイルを直接起動する（exec form）。省略すると shell に渡す（shell form）。パスのプレースホルダー（`${CLAUDE_PROJECT_DIR}`・`${CLAUDE_PLUGIN_ROOT}`・`${CLAUDE_PLUGIN_DATA}`）を使う hook は exec form を優先する。shell form ではプレースホルダーを二重引用符で囲む。exec form の `command` は実行ファイル名またはパスだけで、空白を含む裸の名前に `args` を併記すると起動に失敗する。
- Windows の exec form では `command` が実体の実行ファイルでなければならず、`.cmd`・`.bat` は shell なしで起動できない。
- プラグインの hook は exec form でだけ `${user_config.*}` を置換できる。shell form の `command` に書くとエラーで走らない（shell form では `$CLAUDE_PLUGIN_OPTION_<KEY>` 環境変数を読む）。
- `http`: ヘッダー値の環境変数は `allowedEnvVars` に挙げたものだけが展開される。`allowedHttpHookUrls` が定義されていれば、一致する URL の handler だけが走る。
- `mcp_tool`: `SessionStart`（起動時）と `Setup` では MCP サーバーがまだ使えないので実行されない（起動時に必要なものは `command` で書く）。判定や結果を変えられるイベントでは、接続中のサーバーを `MCP_TIMEOUT` の範囲で待つ。
- `prompt`・`agent`: プロンプトに `$ARGUMENTS` で入力 JSON を埋め込む。応答は `{ "ok": true|false, "reason", "impossible" }`。`ok: false` の効果はイベントごとに違う（`Stop`・`SubagentStop` は続行、`PreToolUse` は既定でターンを終える、`PermissionRequest` は何もしない、`PermissionDenied` は効果なし）。より細かい制御が要るときは command hook を使う。agent hook は experimental。
- `async`: `async: true` の command hook はバックグラウンドで走り、判定（`decision`・`permissionDecision`・`continue`）は効かない。`timeout` も適用されない。出力は次のターンに届く。`asyncRewake` は exit 2 で Claude を起こす。
- 同じイベントで一致した hook は並列で走る。prompt・agent の hook が12件を超えると、12件まで同時に走り残りは順次。1つが `deny` を返しても同じイベントの他の hook は最後まで走る。
- 実行ディレクトリが消えているときは、起動時のディレクトリ・プロジェクトルート・ホーム・一時ディレクトリの順に最初に存在するものを使う。
- `once` は skill の frontmatter の hook だけで有効。

### 3.5 入力と出力

[仕様]

- **共通入力**: `hook-events:common-input`。イベント固有のフィールドは `hook-events:events` の `input_fields`。`model` は `SessionStart` だけが受け取りうる。モデルの変化は `PostModelSwitch` の `to_model` で追う。
- **JSON 出力**: `hook-events:common-output`。`hookSpecificOutput` は `hookEventName` にイベント名を入れる必要がある。トップレベルに置くべきでないフィールドをトップレベルに置くと、エラーなしで無視される。
- 判定の型はイベントで違う（置き場所は `hook-events:events` の `decision_fields` の `location`）。(a) トップレベルの `decision: "block"` と `reason`（`UserPromptSubmit`・`UserPromptExpansion`・`PostToolUse`・`PostToolBatch`・`Stop`・`SubagentStop`・`ConfigChange`・`PreCompact` ほか）、(b) `hookSpecificOutput.permissionDecision`（`PreToolUse`・`PreModelSwitch`・`PreSkillShellCommand`）、(c) `hookSpecificOutput.decision.behavior`（`PermissionRequest`）、(d) コンテキストだけ（`SessionStart`・`SubagentStart`・`PostModelSwitch`）、(e) 判定なし。値は `"block"` だけで、許可するときは `decision` を省略する。`PreToolUse` のトップレベルの `decision`/`reason` は非推奨で、`approve`・`block` は `allow`・`deny` に読み替えられる。
- **書き換え**: `PreToolUse` の `updatedInput`（入力全体を置き換える）、`PermissionRequest` の `decision.updatedInput`、`PostToolUse` の `updatedToolOutput`（Claude が見る結果だけを置き換える。ツールはすでに実行済み）。`UserPromptSubmit` はプロンプトを置き換えられず、`additionalContext` を足せるだけ。複数の `PreToolUse` hook が `updatedInput` を返すと、どれが適用されるかは保証されない。1つのツールの入力を書き換える hook は1つにする。
- **`additionalContext`**: system reminder として挿入される。複数の hook の値は全て Claude に渡る。1つの値は10,000文字で打ち切られ、超えた分はファイルに保存されてパスとプレビュー（先頭2,000文字）に置き換わる。`additionalContext`・`systemMessage`・`initialUserMessage` と平文 stdout が対象（`PreCompact` の stdout は除く）。事実の叙述として書く。命令調だとプロンプトインジェクションの防御に反応し、ユーザーに見せられてしまうことがある。
- **平文 stdout がコンテキストになるイベント**: `UserPromptSubmit`・`UserPromptExpansion`・`SessionStart`・`PostModelSwitch`。`PreCompact` では圧縮サマリーへの指示になる。stdout は JSON オブジェクト1つだけを（前後に空白以外を付けずに）出す。シェルの起動スクリプトが echo する行があると JSON として読まれない。
- **`terminalSequence`**: `/dev/tty` に書けない hook が、デスクトップ通知・ウィンドウタイトル・ベルを出す手段。対話セッションで async でない hook だけで有効。tmux・GNU screen の中ではパススルーの設定が要る。
- **`CLAUDE_ENV_FILE`**: `SessionStart`・`Setup`・`CwdChanged`・`FileChanged` の hook でだけ使え、Claude が後で実行する Bash コマンドのための `export` を書く。PowerShell で動く hook には無い。追記（`>>`）で他の hook の変数を残す。

### 3.6 exit code と失敗の扱い

[仕様] 分類は `hook-events:exit-codes`。

- **exit 0**: 成功。JSON のフィールドが適用される。
- **exit 2**: ブロッキングエラー。ブロックできるイベント（`hook-events:events` の `can_block: true`）で操作を止める。理由は stderr（JSON が blocking の判定を返していればその reason）。`PreToolUse` は JSON が `allow` や `continue: false` を返してもブロックされたまま。`PermissionRequest` は exit 2 を判定として読まず、`decision` オブジェクトで拒否する。ブロックできないイベントでの効果は公式の per-event の表に従い、`can_block: false` のイベントでは操作を止めない（`PostToolUse` は stderr が Claude に届く、`SessionStart` などは stderr がユーザーにだけ見える、`Notification`・`Setup`・`InstructionsLoaded` は無視される）。
- **それ以外**: 非ブロックのエラーで、操作は続行する。**exit 1 は強制の手段ではない**。ポリシーを強制するには exit 2 を使う。
- **`onFailure: "block"`**: `command`・`http`・`mcp_tool` の hook に付けると、起動失敗・exit 0/2 以外・HTTP エラー・MCP の失敗・タイムアウト・不正な出力を失敗として扱い、そのイベントの exit 2 と同じ効果にする（`PermissionRequest` は deny）。`Stop`・`SubagentStop`・`TaskCompleted`・`TeammateIdle` と、`async`・`asyncRewake` の hook には効かない。`PreToolUse` でタイムアウトした hook は、`onFailure` が無ければブロックしない。
- `WorktreeCreate`: 非ゼロ exit は全て作成の失敗。`WorktreeRemove`: ディレクトリが残っていれば非ゼロ exit は削除の失敗。`Elicitation`・`ElicitationResult`: exit 0 のときだけ `hookSpecificOutput` が適用される。`StopFailure` のように出力を破棄するイベントは `terminalSequence` 以外を無視する。
- Windows で Git Bash が無いと、`PreToolUse`・`PermissionRequest`・`PreSkillShellCommand` の shell form の command hook は、`onFailure` 未設定でも 0・2 以外の exit を失敗としてブロックしうる。`shell: "powershell"` を明示し、`onFailure` も明示する。
- 背景プロセスを起こす hook は、判定を先に出力してから起こし、そのプロセスの stdout・stderr をリダイレクトする。

### 3.7 イベントの要点

[仕様] 全イベントの一覧・matcher・入力・判定のフィールドは `hook-events:events` に従う。判断に要る要点だけを書く。

- 3つの周期: セッション単位（`hook-events:events/SessionStart`・`hook-events:events/SessionEnd`）、ターン単位（`hook-events:events/UserPromptSubmit`・`hook-events:events/Stop`・`hook-events:events/StopFailure`）、エージェントループ内のツール呼び出し単位（`hook-events:events/PreToolUse`・`hook-events:events/PostToolUse`。`EndConversation` はどちらも発火しない）。
- `PreToolUse` は全権限モードより先に走り、`"deny"` は `bypassPermissions` でも効く。`"allow"` は deny ルールを越えず、`always_ask` のツールや network path の読み取りなどの確認も飛ばせない。`AskUserQuestion`・`ExitPlanMode` を hook で答えるには `"allow"` と `updatedInput` を組み合わせる。`"defer"` は `-p` で、1ターンにツール呼び出しが1つのときだけ効く。
- `Stop` は連続8回ブロックされると Claude Code が上書きしてターンを終える。`stop_hook_active` を見て、すでに継続中なら exit 0 にする。
- `UserPromptSubmit` は既定の timeout が30秒で、モデルの処理をブロックする。ユーザーが打っていないターン（スケジュールタスク・バックグラウンドのサブエージェントの報告・他セッションからのメッセージ）でも発火する。タイムアウトした hook の出力は捨てられ、プロンプトはそのまま Claude に届く。
- `PermissionRequest` は権限確認の直前、`Notification` の `permission_prompt` は約6秒待った後に発火する。
- `PreSkillShellCommand` は注入コマンドの権限チェックを通ったものだけを受ける。auto モードで承認が要るコマンドは skill の読み込み中に走らず、後でツール呼び出しになれば `PreToolUse` が発火する。1つのスクリプトを両方のイベントに登録する。
- `SessionEnd` の hook は1.5秒の予算を共有する。
- `SessionStart` は起動時の `mcp_tool` を実行しない。プラグインの読み込みがセッション開始後に終わると、そのプラグインの hook の context が最初のプロンプトに間に合わないことがある。

## 4. 設計の指針

- **決定論の要る規則だけ hook にする**: 守らせたいがモデルが外す規則は hook、好みは CLAUDE.md。[知見]
- **強制するなら止める手段を選ぶ**: 規則を強制する hook は exit 2 か `permissionDecision: "deny"` を使い、起動失敗や timeout でも通したくないなら `onFailure: "block"` を足す。exit 1 や、失敗を通す既定のまま強制のつもりにしない。[仕様]
- **イベントを正しく選ぶ**: ツール実行前の阻止は `PreToolUse`。実行後の hook は取り消せない。`PostToolUse` で結果を差し替えても副作用は残り、OpenTelemetry は元の出力を記録する。[仕様]
- **`if`・matcher で絞って起動コストを減らす**: `if` で一致しない呼び出しではプロセスを起こさない。matcher で絞れるイベントは matcher で絞る。[仕様]
- **同期 hook は速く、長い処理は非同期に**: `UserPromptSubmit` のように毎回モデルの処理をブロックするイベントでは、重い処理を同期で走らせない。長い処理は `async: true` にする。ただし async の hook は判定を返せない。[仕様]
- **判定を出すスクリプトは1つに**: 同じイベントに複数の hook が一致すると、全部が最後まで走り、`deny` が他の副作用を止めない。副作用のある hook と判定の hook は役割を分ける。1つのツール入力を書き換える hook は1つにする。[仕様]
- **コンテキストの注入は事実の叙述で**: `additionalContext` は「現在のブランチは…」のような事実で書く。静的な規約は CLAUDE.md に置く。[仕様]
- **`prompt`・`agent` の hook の使いどころ**: 実ファイルの検査が要らない判定は prompt、要るなら agent（experimental なので本番の強制は command を優先）。[仕様]
- **信頼境界を意識する**: command hook はユーザーの全権限でシェルを実行する。入力を検証し、変数を引用し、`..` を拒否し、絶対パスを使い、`.env`・`.git/`・鍵を避ける。`-p`・SDK ではリポジトリの `.claude/settings.json` の hook が信頼確認なしで走る。[仕様]
- **ファイル変更の監査は Bash も含める**: `Edit|Write` だけでは Bash によるファイル変更を拾えない。全変更が要るときは `Stop` で作業ツリーを調べるか、`Bash|PowerShell` も matcher に含めて `git status --porcelain` で調べる。[仕様]

## 5. 生成の規約

- 設定は `hooks` キーの下に、イベント名 → matcher グループの配列 → `hooks` の配列、の3段で書く。プラグインは `hooks/hooks.json` に任意の `description` と `hooks` を書く。[仕様]
- パスは exec form（`command` に実行ファイル、`args` に引数）と `${CLAUDE_PROJECT_DIR}`・`${CLAUDE_PLUGIN_ROOT}` を使う。引用符の扱いを考えずに済む。[仕様]
- 強制の hook は `onFailure: "block"` を付け、exit 2 か `deny` で止める。[仕様]（強制の hook に必ず `onFailure` を付けるのは canon の規律で、公式の仕様ではない）
- 最小の例（`.claude/settings.json` の `PreToolUse` で `rm` を止める）。[仕様]

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "if": "Bash(rm *)",
            "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-rm.sh",
            "args": [],
            "onFailure": "block"
          }
        ]
      }
    ]
  }
}
```

スクリプトは stdin の JSON を読み、止めるときは stderr に理由を書いて `exit 2` する。判断しないときは `exit 0` で、通常の権限の流れに任せる（何も言わないことは許可ではない）。

```bash
#!/bin/bash
command=$(jq -r '.tool_input.command')
if [[ "$command" == rm* ]]; then
  echo "Blocked: rm commands are not allowed" >&2
  exit 2
fi
exit 0
```

- JSON で判定を返すなら、exit 0 で `hookSpecificOutput` に `hookEventName` を入れて出す。exit code と JSON はどちらか一方で制御する。[仕様]

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "Destructive command blocked by hook"
  }
}
```

## 6. 検証ルール

対象は、設定ファイルの `hooks`、プラグインの `hooks/hooks.json`、skill・サブエージェントの frontmatter の `hooks` の中の hook。

- **V-hooks-01**: `hooks` の直下のキーは `hook-events:events` のいずれかの `id` と一致する。[仕様]
- **V-hooks-02**: 各 handler の `type` は `hook-events:handler-types` のいずれかの `id` である。[仕様]
- **V-hooks-03**: 各 handler の `type` は、そのイベントの `hook-events:events` の `supported_handler_types` に含まれる（例: `SessionStart` は `command`・`mcp_tool` だけ、`Setup` は `command` だけ、`PermissionRequest` は `agent` 不可、`PreSkillShellCommand` は `prompt`・`agent` 不可）。[仕様]
- **V-hooks-04**: 各 handler は、その `type` の `hook-events:handler-types` の `fields` で `required: true` のフィールドを全て持つ（`command` は `command`、`http` は `url`、`mcp_tool` は `server` と `tool`、`prompt`・`agent` は `prompt`）。[仕様]
- **V-hooks-05**: `matcher` を持たないイベント（`hook-events:events` の `matcher_target` が null）の matcher グループに `matcher` を書かない。書いても黙って無視される。[仕様]
- **V-hooks-06**: `if` を持つ handler のイベントは `PreToolUse`・`PostToolUse`・`PostToolUseFailure`・`PermissionRequest`・`PermissionDenied`・`PreSkillShellCommand` のいずれかである。それ以外では `if` のある hook は走らない。[仕様]
- **V-hooks-07**: `if` の値は permission rule 構文の1ルールで、`&&`・`||` を含まない。[仕様]
- **V-hooks-08**: `once` は skill の frontmatter の hook にだけ書く。設定ファイルとサブエージェントの frontmatter では無視される。[仕様]
- **V-hooks-09**: `async`・`asyncRewake` は `type: "command"` の handler にだけ書く。[仕様]
- **V-hooks-10**: `PreSkillShellCommand` の handler は `async`・`asyncRewake` を持たない（async の hook はブロックできない）。[仕様]
- **V-hooks-11**: `onFailure` は `type` が `command`・`http`・`mcp_tool` の handler にだけ書き、値は `"continue"` か `"block"` である。[仕様]
- **V-hooks-12**: `onFailure` を `Stop`・`SubagentStop`・`TaskCompleted`・`TeammateIdle` の hook に書かない。`async`・`asyncRewake` の hook にも書かない。効かない。[仕様]
- **V-hooks-13**: `continueOnBlock` は `type: "prompt"` の handler にだけ書き、値は真偽である。[仕様]
- **V-hooks-14**: `shell` は `"bash"` か `"powershell"` である。[仕様]
- **V-hooks-15**: `args` を持つ handler の `command` は、空白を含む裸の名前（パス区切りなし）でない。[仕様]
- **V-hooks-16**: プラグインの hook で `args` を持たない（shell form の）`command` に `${user_config.` を書かない。[仕様]
- **V-hooks-17**: `shell: "powershell"` の hook の `command` に、裸の `$CLAUDE_PROJECT_DIR` を書かない（`${CLAUDE_PROJECT_DIR}` か `$env:CLAUDE_PROJECT_DIR` を使う）。[仕様]
- **V-hooks-18**: MCP ツールの matcher が `mcp__<server>` だけ（`__<tool>` も `.*` も無い）の形でない。完全一致として扱われて何にも一致しない。[仕様]
- **V-hooks-19**: `http` の handler で `headers` の値が参照する環境変数名は、全て `allowedEnvVars` に含まれる。含まれないものは空文字になる。[仕様]
- **V-hooks-20**: `timeout` を書くなら正の数値（秒）である。[仕様]

## 7. 品質基準

- **Q-hooks-01**: hook は、例外のない規則でモデルが外すものに限られているか。好みや、CLAUDE.md の指示で足りるものを hook にしていないか。
  > "if you have hooks for things that are only preferences, delete them and let Claude decide."

  [知見]
- **Q-hooks-02**: ポリシーを強制する hook が、失敗・タイムアウトで素通りしない設計か（exit 2 か `deny`、必要なら `onFailure: "block"`）。exit 1 や失敗の握りつぶしで強制のつもりになっていないか。[仕様]
- **Q-hooks-03**: イベントの選択が目的に合うか。事前に止めるなら `PreToolUse`、事後の通知・整形なら `PostToolUse`（取り消せない）、skill の注入コマンドは `PreSkillShellCommand`、直接の `/skill` は `UserPromptExpansion`、ファイルの外部変更は `FileChanged`。[仕様]
- **Q-hooks-04**: matcher と `if` が必要以上に広くないか、また `matcher` の評価規則（完全一致か正規表現か、部分一致か）の取り違えで一致しない・一致しすぎになっていないか。[仕様]
- **Q-hooks-05**: 同期 hook が重くないか。モデルの処理をブロックするイベント（`UserPromptSubmit` など）で重い処理を同期で走らせていないか。長い処理は `async` で、判定が要る処理を `async` にしていないか。[仕様]
- **Q-hooks-06**: `Stop`・`SubagentStop` の hook が `stop_hook_active` を確認し、解消しない条件で継続し続けないか。[仕様]
- **Q-hooks-07**: `additionalContext` を事実の叙述で書いているか。静的な規約をコンテキスト注入に使っていないか。[仕様]
- **Q-hooks-08**: 1つのツール入力を複数の hook が `updatedInput` で書き換えていないか。判定と副作用の hook が分かれているか。[仕様]
- **Q-hooks-09**: スクリプトが入力を信用せず、変数を引用し、`..` やセンシティブなファイルを扱っていないか。手元の信頼していないリポジトリの hook が `-p` で走る経路を考慮しているか。[仕様]
- **Q-hooks-10**: hook が permission システムの代わりに厳密な許可・拒否を担っていないか（`if` は best-effort）。ここで「permission システムを優先する」とは、公式が `if` について述べた推奨である。[仕様]
- **Q-hooks-11**: `agent` hook（experimental）を本番の強制に使っていないか。[仕様]
- **Q-hooks-12**: hook の置き場所が共有の範囲に合うか。個人のものは `~/.claude/settings.json` か `.claude/settings.local.json`、チームのものは `.claude/settings.json` かプラグイン、組織のものは managed settings。[仕様]

## 8. 出典

- spec:
  - https://code.claude.com/docs/en/hooks.md
  - https://code.claude.com/docs/en/hooks-guide.md
- insight:
  - https://www.anthropic.com/engineering/claude-code-best-practices
