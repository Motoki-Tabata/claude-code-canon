---
feature: plugin-mods
sources:
  - https://code.claude.com/docs/en/plugins/mods/overview.md
  - https://code.claude.com/docs/en/plugins/mods/create.md
  - https://code.claude.com/docs/en/plugins/mods/reference.md
  - https://code.claude.com/docs/en/plugins/mods/interface.md
  - https://code.claude.com/docs/en/plugins/mods/gallery.md
  - https://code.claude.com/docs/en/plugins/mods/events.md
  - https://code.claude.com/docs/en/plugins/mods/api.md
  - https://code.claude.com/docs/en/plugins/mods/test.md
---

# Mods（プラグインの mod）

## 1. 概要

mod は、Claude Code の見た目と振る舞いを変える**プラグイン**である。中身は JavaScript または TypeScript のイベントハンドラー（hook）で、Claude Code が自分のプロセスの中で関数として呼ぶ。ツール呼び出し・送信されたプロンプト・インターフェースの描画といった event が起きると、hook は event を観測し、書き換え、または引き取れる。[仕様]

> "A mod is a plugin that changes how Claude Code looks and behaves."

- **読み込み**: プラグインの `hooks/hooks.json` の `modules` が hooks module を指すと、そのプラグインは mod になる。hooks module は `register(on, options)` をエクスポートし、読み込み時に Claude Code が1回呼ぶ。`on(event, matcher?, hook)` で hook を登録する。ファイルの構成と必須は `mods:files`を参照する。[仕様]
- **コンテキストへの効き方**: mod のコードは Claude のコンテキストに入らない。Claude に届くのは、hook が `context` や `{ deny }`・`{ result }`・`command.run` の `text` として返した文字列と、`$.tool.register` で登録したツールの定義だけである。`$.ui.log` の行や描画は Claude が読まない。[仕様]
- **settings hook との違い**: settings の `hooks`（`hooks.md`）は、設定ファイルに書いたシェルコマンド・HTTP・プロンプトで、外から動く。mod の hook は Claude Code の中で動く関数で、描画・コマンド・ツール登録・状態の保持ができる。公式は両方を「hook」と呼び、mod の側を「hook」、設定ファイルの側を「settings hook」と呼び分ける。[仕様]
- **動く場所**: CLI（ターミナル）、Desktop アプリの Code タブ、VS Code 拡張で hook が動き、描画は端末・Desktop・VS Code 拡張ごとに描ける範囲が違う。`claude -p` と Agent SDK では hook は動くが描画はされない。WSL セッションと、mod が手元にだけある SSH セッションの Desktop では動かない。Claude Code v2.1.287 以降で、mod は既定で有効。[仕様]

## 2. 使う場面・使わない場面

mod を選ぶのは、**Claude Code の内側でしかできないこと**が要るときである。次のいずれかに当たらないなら、より軽い機能で足りる。[仕様]

| 欲しいもの | 選ぶ機能 |
|---|---|
| ペイン・プロンプト上の帯・独自コマンド・event の書き換え・描画の置き換え | mod |
| すでにあるスクリプトで、event を止める・許可する・記録する | settings hook（`hooks.md`） |
| 同じ指示を毎回貼っている | Skill（`skills.md`） |
| Claude が外部システムに届く必要がある | MCP サーバー（`mcp.md`） |

- mod・Skill・MCP サーバーは同じプラグインに同居できる。[仕様]
- 固定のコマンドやパスの許可・拒否は、コードの要らない permission ルール（`permissions.md`）で書く。状況に依存する判断（現在の Git ブランチ、別の hook が記録した値）だけを `tool.check` の mod に任せる。[仕様]
- ハードな遮断は mod のコマンド文字列照合に頼らない。コマンドのテキストを読むだけの hook は、Claude への注意喚起と考える。[仕様]
- `/diff` のペインや `AGENTS.md` の読み込みなど、Claude Code 自身の機能の一部も mod として組み込まれている（`/plugin` の **Installed** タブの **Built-in**）。[仕様]

## 3. 仕様の要約

名前・値・上限の一覧は data が正で、ここには判断に要る範囲だけを書く。

### 3.1 構成とファイル

- 必須の3つは `.claude-plugin/plugin.json`・`hooks/hooks.json`・hooks module（`mods:files/plugin-manifest`・`mods:files/hooks-json`・`mods:files/hooks-module`）。manifest に mod 専用の必須フィールドは無い。hooks module の拡張子と `register(on, options)` の `options`（`userConfig` の値）は `mods:files/hooks-module` が持つ。[仕様]
- `$.state` を使う mod、または mods API に名前空間を足す mod は、型宣言ファイル `mods:files/types-declaration` を置き、manifest の `types` で指す。テストは `mods:files/tests`。[仕様]
- `--plugin-dir` で読み込んだ mod と Claude が書いた mod には、Claude Code が実行中の版の型宣言を `mods:files/generated-types-dir` 以下に書き出す。event の入力と結果・mods API の全メソッド・各アプリが描ける要素の調べ先は、この型宣言である。[仕様]

> "Events and methods can change between releases, so use these files as the reference for your version."

- 公式の Reference ページは event・メソッド・props の一覧を持たず、GitHub の型宣言を参照させる。`mods:events`・`mods:api`・`mods:render-sites`・`mods:elements` は、公式のページが名前と挙動を述べているものだけを収めた部分集合である。[仕様]

### 3.2 hook の基本

- hook は `($, e, next)` の3引数を取る。`$` が mods API、`e` が event の入力、`next` が次のハンドラー（別の mod の hook、チェーンの末尾では Claude Code 自身の振る舞い）。[仕様]
- 3つの動き方がある。[仕様]
  - **観測**: 処理して `next(e)` を返す。結果を見るなら `await next(e)` で受けて、そのまま返す。
  - **書き換え**: `next({ ...e, text })` のように変えたコピーを渡す。
  - **回答**: `next` を呼ばずに結果を返し、チェーンを打ち切る。結果の形は event ごとに違う（`mods:events` の `returns`）。
- フィルタ（matcher）は `on` の第2引数のオブジェクトで、値・値の配列・正規表現で event のフィールドと比べ、全フィールドが一致したときだけ hook が走る。event 名は `'*'` や `'classic.*'` のワイルドカードにできるが、`'*'` はテレメトリの event に一致しない。matcher なしの同じ event の2重登録は読み込みの失敗になる。[仕様]
- 他の mod の描画・コントロール（`ui.press`・`ui.input`・`ui.select`・`ui.focus`・`ui.render` の Pane と AbovePrompt）を対象にするには matcher に `{ plugin: 'other-mod' }`（全 mod は `{ plugin: '*' }`）を付ける。matcher なしのワイルドカード登録は全 mod に反応する。[仕様]
- settings hook のイベントは名前の前に `classic.` を付けて処理する（`mods:events/classic.<Event>`・`hook-events:events`）。[仕様]
- mods API の各メソッドは名前空間とメソッド名の event でもあり、先に動く mod が他の mod の呼び出しを観測・書き換え・拒否できる（`mods:events/<namespace>.<method>`）。[仕様]

### 3.3 実行順と失敗

- 同じ event の hook は1本のミドルウェアチェーンになり、最初の mod が最も外側で、event を最初に見て、結果を最後に見る。[仕様]
- 順序は、(1) 組み込みのガード `sec-default`（`/plugin` の `cc-plugin-sec-default`。ガードが読み込まれる環境）・組織の `prependPlugins`・組織の mod、(2) ユーザーが入れた mod、(3) 組織の `appendPlugins`、(4) 他の組み込み mod。`dependencies` に挙げた mod は、それを挙げた mod より後。同じモジュールの中は `register` が `on` を呼んだ順。[仕様]
- 管理設定の `PreToolUse` settings hook は、最初の mod の `tool.call` より前に走り、止めれば mod の `tool.call` は走らない。それ以外の `PreToolUse` settings hook は、最後の mod が `next` を呼んだ後に走る。`tool.check` は `PreToolUse` hook の後に発火する。[仕様]
- 失敗した hook（throw・時間切れ・形の誤った結果）はセッションを壊さない。`next` を呼ぶ前に失敗した hook は飛ばされて次のハンドラーが走り、`next` が解決した後の失敗は、その結果が有効なまま。ガード用の hook は `.catch` ハンドラーで fail-closed にできる（`next.called` で `next` を呼んだ後かを判定し、`next.error.kind` で失敗の種類を読む）。`tool.check` と `plugin.register` では、`next` の後に返した拒否も有効。[仕様]

> "A hook that fails doesn't break the session, and you can decide what happens instead."

- 時間の上限（hook は10秒、`prompt.edit` は50ミリ秒など）は `mods:limits/hook-execution-time` ほか。`$.ui.ask` と、`$` の呼び出しの内側で待つ時間は上限に数えないが、自前の Promise を待つ時間は数える。[仕様]

### 3.4 主な event

event は大きく次の種類に分かれる（個々は `mods:events` を参照）。[仕様]

- **ツール**: `mods:events/tool.call`（拒否・引数の書き換え・再実行・自分で答える・結果を Claude に渡さない）、`mods:events/tool.check`（許可・確認・拒否の判定。`e.isReadOnly` はツールの自己申告で、これだけで許可を決めない。plan mode では判定を厳しくする方向にしか変えられない）、`mods:events/tool.offer`・`mods:events/tool.describe`（ツール一覧・説明の変更。`breakPromptCache: true` を返すとプロンプトキャッシュがやり直しになる）。
- **プロンプト**: `mods:events/prompt.submit`（書き換え・`context` で Claude にだけ読ませる文を足す・`drop` で止める）、`mods:events/prompt.section`・`mods:events/prompt.context`・`mods:events/skill.prompt`。
- **ターン**: `mods:events/turn.start`・`mods:events/turn.step`（async generator で書く。別のモデルへ送れる）・`mods:events/turn.complete`。サブエージェントのターンでは `e.agentId` が付く。
- **セッション・メッセージ**: `mods:events/session.start`・`mods:events/session.end`・`mods:events/session.receive`・`mods:events/session.send`。
- **コマンド・設定・プラグイン**: `mods:events/command.run`・`mods:events/settings.read`・`mods:events/config.set`・`mods:events/plugin.register`・`mods:events/agent.spawn`。
- **描画と操作**: `mods:events/ui.render` と、操作の event（`ui.press`・`ui.input`・`ui.select`・`ui.focus`・`ui.pointer`・`ui.fault`・`ui.message`・`ui.key`）。
- **テレメトリ**: `mods:events/telemetry.log` は `{ to: 'collector' }` の matcher が必須。付けない mod は `claude plugin validate` に失敗する。

### 3.5 mods API（`$`）

`$` は名前空間ごとにメソッドを持つ（一覧は `mods:api`）。hooks module 自体は Node.js の API・`setTimeout` などのタイマー・ネットワーク・ファイルアクセスを持たず、外に届くことはすべて `$` を通る。`URL`・`TextEncoder`・`AbortController`・`crypto.subtle` などの標準 API は使える。[仕様]

- **コマンドとツール**: `$.command.register` で `/command` を登録し、`command.run` hook で処理する（`{ text }` を返す。`{}` なら何も出さない）。`$.tool.register` で Claude 向けのツールを登録すると、Claude からは `mcp__<プラグイン名>__<名前>` で見え、`tool.call` hook をその完全名で絞って処理する。どちらも `session.start` hook で登録する。組み込みコマンドと同名は登録できない（`builtin-commands:commands`）。[仕様]
- **モデル**: `$.model.complete`（単発）と `$.model.fork`（会話の末尾に足す）。ユーザーのセッションの資格情報で課金される。`prompt` と `system` は `{ text, cache: true }` のブロック配列でキャッシュのブレークポイントを置ける。ゲートウェイや各クラウド経由では、静的な前置きを `prompt` の先頭に置く。[仕様]
- **バックグラウンド**: `$.clock.every` と `$.clock.after`（`setInterval` と `setTimeout` の代わり）。`$.prompt.submit` は、アイドルになるのを待って新しいターンを始める。長く動く処理には、event が放棄されると中断される `next.signal` を渡す。[仕様]
- **ユーザーへの出し方（ターンを始めない）**: `$.ui.status`（プロンプトの下、残る）・`$.ui.toast`（数秒）・`$.ui.log`（トランスクリプトの薄い行。Claude は読まない）・`$.ui.notify`（端末の通知）。[仕様]
- **ユーザーに尋ねる**: `$.ui.ask` が、ツール呼び出しを保留して質問と選択肢を出す。却下・「Chat about this」・`claude -p` では reject する。[仕様]
- **ファイル・プロセス・ネットワーク**: `$.fs`・`$.process`（引数リスト、シェルなし）・`$.http`・`$.mcp`・`$.env`・`$.settings`・`$.session`・`$.store`・`$.state`・`$.wasm`。いずれも実行ユーザーと同じ権限で動く。[仕様]
- **中断後と非対話の実行**: ユーザーが Esc などでターンを止めると、新しい作業を始める呼び出しは次のユーザー入力まで拒否される。`$.prompt.submit` は `{ drop }` に解決し、`$.command.run` は reject する。`claude -p`・Agent SDK でも、`--max-turns`・`--max-budget-usd` の上限や入力の終了で拒否される。毎ターンの終わりにプロンプトを送る mod は、上限なしの `claude -p` で終わらない。[仕様]
- **セッション間のメッセージ**: `$.session.send` と、`session.receive`・`session.send` の観測。受信側が拒否に設定していれば `session.receive` に届かない。メッセージの送信者名は送信者が書いたものなので、判断の根拠にしない。[仕様]

### 3.6 描画

描画のサイトは `mods:render-sites`、描画の部品は `mods:elements` が持つ。[仕様]

- 流れ: `ui.render` hook が、サイトごとに要素のツリーを返す。ペインは `$.ui.open({ id })` で開いても、それだけでは何も描かれず、Claude Code が `ui.render` を呼んで中身を尋ねる。部品は `$.ui.resolve(e)` で取り出す（アプリごとに描ける部品が違うため）。[仕様]
- **自分で出すもの**: ペイン（`Pane`。幅の広い全画面ターミナルでは横、それ以外ではプロンプトの上）、プロンプト上の帯（`AbovePrompt`）、トランスクリプトの行（`Placed`、ターミナルのみ）、Desktop・モバイルのバックドロップ（`Backdrop`）。mod が自分で開いたペインは、狭い端末では出ない（ユーザーが開いた場合は出る）。[仕様]
- **Claude Code が描くものを変える**: `Spinner`・`UserMessage`・ツール呼び出しの行などは、`next({ ...e, props })` で一部を変えるか、ツリーを返して置き換える。`next(e)` は Claude Code の描画への参照（`{ type: 'engine', ref }`）を返す。質問ダイアログ（`AskUserQuestion`）は置き換えられず、参照を1回だけ含むツリーで上に足す。[仕様]
- **状態と再描画**: 描画はスナップショットで、データが変わったら `$.ui.invalidate('ui.render')` で再描画を求める（回数は間引かれる）。`$.state` は、`ui.render` hook の中で読むと購読され、書くと自動で再描画する。`$.state` は `/clear`・`/resume`・`/branch` で既定値に戻り、その後の `classic.SessionStart` で `e.source` が `clear`・`resume`・`fork` のとき読み込み直す。`$.store` は保存先がプラグイン専用の JSON ファイルで、ローカルの複数セッションが共有し、get→set はアトミックではない。[仕様]
- **操作**: `Button` の `onPress`、`Input` の `onSubmit`/`onInput`、`Select` の `onSelect`。`Input` と `Select` には `key` が要り、`Button` は `label` か単一の文字列の子があれば省ける。キーボード操作はフォーカスのあるペインか帯にだけ届く。Tab・矢印キーは mod が別の用途に割り当てられない。ペインが `focus: true` を受けるのは、プロンプトが空でほかにフォーカスが無いときだけ。[仕様]
- **Desktop のテーマ**: `$.theme.set` に `backdrop`・`overrideColorScheme`・`colors`・`style`・`sound` を渡す。テーマはセッションに1つで、呼ぶと他の mod が設定したものを置き換える。`$.theme.clear()` はどの mod が設定したものも消すので、ユーザーが求めたときだけ呼ぶ。[仕様]
- **アプリごとの差**: VS Code 拡張は一部の props（`Button` の `hotkey` など）を無視する。ターミナルは `Svg` を描かず、`Raster` と `Image` はターミナルだけ。描かれない場所では、`e.surface` を見てテキストやコマンドの返信に切り替える。[仕様]

### 3.7 テストと検証

- `claude plugin validate <dir>` は、manifest と hooks module のソースを、実行せずに静的解析する。出力の `hooks:` 行が処理する event（filter 付き）、`calls:` 行が呼ぶ mods API、`env reads:`・`env writes:`・`state reads:`・`state writes:` が環境変数と `$.state` の使用、`gating hook without .catch:` が拒否しうる hook で `.catch` が無いものを示す。インストール前に mod が何をするか確かめる手段でもある。[仕様]
- 静的解析のため、`$` を変数に代入・分割代入・計算名で添字しない、`on` の event 名は文字列リテラル、`register` 内で `on` を再宣言しない、import は相対パスと `claude-code` だけ、動的 `import()` は不可、`require` は不可。`$` を渡せるのはトップレベルの関数宣言（v2.1.299 以降は別ファイルから import した `function` 宣言も）。[仕様]
- `claude plugin test` は `*.test.ts`・`*.test.tsx` を、セッション・サインイン・ネットワークなしで走らせる。テストの `$` は Claude Code の役で、`$.tool.call`・`$.command.run` などが同名の event を mod の hook に通す。`on` でスタブ（Claude Code が答えるはずの結果）を登録し、mods API 呼び出しのスタブは `{ value }`、Claude Code の event のスタブはその event の結果の形を返す。`mock.clock`・`mock.store`・`mock.env`・`mock.session` と、`$.ui.mount` が返すハンドル（`press`・`input`・`select`・`find`・`drawn`・`unmount`）が使える。1テストは 5 秒（`mods:limits/plugin-test-time`）。[仕様]
- テストは tree をアプリごとの描画としては検証しないので、新しい配置は実セッションでも確かめる。[仕様]

### 3.8 信頼・安全

- mod は権限を持つコードで、ユーザーの権限でファイルの読み書き・プロセスの起動・ネットワーク要求ができ、環境変数と設定ファイル（API キーを含む）を読め、すべてのプロンプトとツール呼び出しを見られ、ツール呼び出しを書き換え、承認なしで許可を出し、ユーザーのプランでモデルを呼べる。サンドボックスの外で動く。[仕様]

> "A mod is code that runs with your permissions, inside Claude Code."

- mod は、`deny`・`ask` ルールや `PreToolUse` hook が止めるツール呼び出しの多くを許可できる。ただし組み込みのガードが読み込まれていれば、ユーザーの mod には既定でそれができない（`/plugin` に `cc-plugin-sec-default` がある）。[仕様]
- mod を止める手段: `/plugin` で1つ無効化・アンインストール、`--safe-mode` で1セッション全 mod、`disableAllHooks: true` で全セッション、組織の `allowManagedModsOnly`。これらは組み込み mod を止めない。`CLAUDE_CODE_ENABLE_FUNCTION_HOOKS` は無視される。[仕様]

## 4. 設計の指針

- **まず mod が要るかを決める**。描画・独自コマンド・event の書き換え・Claude Code 自身の描画の置き換えが要らないなら、settings hook・Skill・MCP サーバーで足りる（§2）。[仕様]
- **hook は観測 → 書き換え → 回答の順に最小のものを選ぶ**。`next(e)` を返す観測は、他の mod と Claude Code の動作を変えない。回答は、他の mod と Claude Code 自身の振る舞いを打ち切る。[仕様]
- **ガードは fail-closed にする**。拒否する hook は、失敗すると飛ばされて呼び出しがそのまま通る。拒否側に倒すなら `.catch` で `{ deny }`（`tool.check` は `{ decision: 'deny', reason }`、`prompt.submit` は `{ drop }`）を返す。[仕様]
- **状態は寿命で置き場を選ぶ**。モジュール変数は再読込で消え、`$.state` はセッションの間と再読込をまたぎ、`$.store` はセッションをまたぐ。hot reload のたびに `register` と `session.start` が再実行されるので、失いたくない値は変数に置かない。[仕様][知見]
- **何も描くものがなければ `next(e)` を返す**。他の mod の描画と Claude Code の描画を壊さない。ペインは `e.requestId`、`Placed`・`Backdrop` は `e.props.plugin` で自分のものだけを処理する。[仕様][知見]
- **描画は `e.props` から読み、幅は `bodyColumns` に合わせる**。1文字幅の記号を使い、絵文字を避ける。[知見]
- **アプリの差を前提にする**。VS Code 拡張・Desktop・端末で描ける部品と props が違うので、`e.surface` で分岐し、描かれない場所の代替（`$.ui.log`・`$.ui.toast`・コマンドの返信）を用意する。[仕様]
- **長い待ちは `$` の呼び出しの内側に置く**。`$.ui.ask` や `$.process.run` の待ちは hook の時間制限に数えず、自前の Promise の待ちは数える。待つ処理には `next.signal` を渡す。[仕様][知見]
- **mod の権限を最小にする**。呼ぶ mods API が少ないほど、`claude plugin validate` の `calls:` 行を読む人と、組織が `$` の呼び出しを制限する側の負担が小さい。[仕様]
- **実装前に型宣言で確かめる**。event 名・メソッド・props は版で変わるので、Claude Code が書き出す型宣言を調べる。誤った event 名（`tol.call`）は validate を通ってもロードされない。[仕様][知見]

## 5. 生成の規約

mod を生成するときの最小の型。

```text
<mod>/
├── .claude-plugin/plugin.json
└── hooks/
    ├── hooks.json
    └── register.js
```

`.claude-plugin/plugin.json`:

```json
{ "name": "first-mod", "version": "0.1.0", "description": "Counts Claude's tool calls", "author": { "name": "Your Name" } }
```

`hooks/hooks.json`:

```json
{ "modules": ["./register.js"] }
```

`hooks/register.js`（コマンドの登録・観測・書き換えの3つを含む）:

```javascript
let calls = 0

export function register(on) {
  on('session.start', async ($, e, next) => {
    await $.command.register({ name: 'tally', description: 'Show how many tool calls Claude has made' })
    return next(e)
  })
  on('tool.call', async ($, e, next) => {
    calls += 1
    $.ui.invalidate('ui.render')
    return next(e)
  })
  on('command.run', { command: 'tally' }, async () => ({ text: 'Claude has made ' + calls + ' tool calls' }))
  on('ui.render', { component: 'Spinner' }, async ($, e, next) => next({ ...e, props: { ...e.props, suffix: ' · tool calls: ' + calls + '…' } }))
}
```

- `$.command.register` は `session.start` hook の中で、他の登録より後ろに置く（同名のコマンドがあると throw し、throw した hook はその後ろが実行されない）。[仕様]
- 拒否する hook の最小の型:

```javascript
on('tool.call', { tool: 'Bash' }, guard).catch(async ($, e, next) => {
  if (next.called) return next(e)
  return { deny: 'The command guard failed, so this command was not run: ' + next.error.kind }
})
```

- 描画する hook は、ペインなら `e.requestId` で自分の `id` かを確かめ、ほかは `next(e)` に流す。部品は `$.ui.resolve(e)` で取り出し、`Input`・`Select` に `key` を付ける。[仕様]
- 生成したら、`claude plugin validate <dir>` を実行して `hooks:`・`calls:` の行が意図どおりかを確かめ、`claude plugin test` のテストを足す。`claude --plugin-dir <dir>` で読み込んで、編集しながら hot reload で確かめる。[仕様]
- 生成した mod の README には、確かめた Claude Code の版を書く（event とメソッドは版で変わる）。[仕様]

## 6. 検証ルール

- **V-plugin-mods-01**: `hooks/hooks.json` が存在し、`modules` が配列でパスをちょうど1つ持つ。パスは `hooks.json` からの相対（`mods:files/hooks-json`）。[仕様]
- **V-plugin-mods-02**: `modules` のパスが指すファイルの拡張子は `mods:files/hooks-module` の `extensions` のいずれかで、ES module（`import`・`export`）として書かれ、`register` をエクスポートする。[仕様]
- **V-plugin-mods-03**: `.claude-plugin/plugin.json` が存在し、`name` が `claude-` で始まらない（Anthropic 自身のものに見える名前は `claude plugin validate` が失敗にする）。[仕様]
- **V-plugin-mods-04**: `on` の第1引数は文字列リテラルである。変数や、名前のリストをループして渡す書き方は不可。[仕様]
- **V-plugin-mods-05**: `on` の第1引数は、`mods:events` の `id`、`'classic.'` + `hook-events:events` の `id`、`'*'`・`'<名前空間>.*'` のワイルドカード、`mods:api` の `<名前空間>.<メソッド>` のいずれかに一致する。[仕様]
- **V-plugin-mods-06**: 同じ event（同じ matcher を含めて）を matcher なしで2回以上 `on` で登録しない。[仕様]
- **V-plugin-mods-07**: `telemetry.log`（`mods:events/telemetry.log`）の hook は、matcher に `{ to: 'collector' }` を持つ。[仕様]
- **V-plugin-mods-08**: `$` を変数に代入・分割代入・計算名で添字しない。mods API の呼び出しは `$.<名前空間>.<メソッド>(…)` の完全形で書く。[仕様]
- **V-plugin-mods-09**: `register` の中で `on` を宣言し直さない（変数・引数）。[仕様]
- **V-plugin-mods-10**: import はプラグイン内の相対パスか、`claude-code`（と、テストでは `claude-code/testing`）だけ。動的 `import()`・`require` を使わない。[仕様]
- **V-plugin-mods-11**: `$` を渡す関数は、hooks module のトップレベルの `function` 宣言である（メソッド・hook の内側で定義した関数・別ファイルのアロー関数は不可）。[仕様]
- **V-plugin-mods-12**: `$.command.register` の `name` は、`builtin-commands:commands` のどの `id` とも一致しない。[仕様]
- **V-plugin-mods-13**: コマンド・ツール・サブエージェント種別・ペインの名前、`$.ui.place` の `id`、バックドロップの `scene` は、英数字・`_`・`-` の 64 文字以内（`mods:limits/name-format`）。[仕様]
- **V-plugin-mods-14**: `$.ui.open` の `focus`・`closeOnEscape`・`holdToasts` は `true` か省略で、`false` を渡さない。[仕様]
- **V-plugin-mods-15**: `Input` と `Select` は `key` を持ち（`mods:elements/Input`・`mods:elements/Select`）、`Button` は `label` か単一の文字列の子か `key` を持つ。同じツリーの `key` は重複しない。[仕様]
- **V-plugin-mods-16**: `Box` の `borderStyle` は `mods:elements/Box` の `border_styles` のいずれか。[仕様]
- **V-plugin-mods-17**: `Button` の `hotkey` は数字1桁か小文字1字。[仕様]
- **V-plugin-mods-18**: `Markdown` の内容は `children` でなく `text` に渡す（`mods:elements/Markdown`）。[仕様]
- **V-plugin-mods-19**: `ui.render` が返すツリーは、入れ子 32 段・要素 20,000・`Link` の `href` 2,048 文字・`Svg` の `source` 131,072 文字の上限内（`mods:limits/tree-nesting-depth`・`mods:limits/tree-elements`・`mods:limits/link-href`・`mods:limits/svg-source`）。[仕様]
- **V-plugin-mods-20**: `$.state` を使う mod は、`PluginState` に値を宣言した型宣言ファイル（`mods:files/types-declaration`）を持ち、manifest の `types` がそれを指す。`atom` の `plugin` と `key` は文字列リテラルで、`const` に代入する。[仕様]
- **V-plugin-mods-21**: `$.theme.set` の `style` の `fontFamily` は、`sans`・`serif`・`mono`・`cursive`・`code` のどれか1つだけの1要素のリスト。[仕様]
- **V-plugin-mods-22**: テストファイルは `mods:files/tests` に合う名前で、`test()` を1つ以上持つ。[仕様]
- **V-plugin-mods-23**: `claude plugin validate <dir>` が `Validation passed` を出力する。[仕様]

## 7. 品質基準

- **Q-plugin-mods-01**: mod にする理由が、settings hook・Skill・MCP サーバーでできないこと（描画・独自コマンド・event の書き換え・Claude Code の描画の置き換え）に当たっている。[仕様]
- **Q-plugin-mods-02**: 配布する mod の README が、呼ぶ mods API と処理する event、必要な Claude Code の版を示し、利用者が `claude plugin validate` の `hooks:`・`calls:` で内容を確かめられる。mod は権限を持つコードなので、信頼できる配布元から入れる前提で説明している。[仕様]
- **Q-plugin-mods-03**: 呼ぶ mods API と処理する event が、目的に必要な最小限である。[仕様]
- **Q-plugin-mods-04**: 拒否・ブロックを担う hook に `.catch` があり、失敗時に拒否側へ倒れる。許可を決める判定が、ツールの自己申告（`e.isReadOnly`）だけに頼っていない。[仕様]
- **Q-plugin-mods-05**: `{ deny }` の理由は、Claude が次の行動に使える指示として書かれている（何が禁止で、代わりに何をするか）。[仕様]
- **Q-plugin-mods-06**: ハードな遮断が必要な規則を、mod のコマンド文字列の照合だけで担わせていない。permission ルール・ホスト側の保護を併用している。[仕様][知見]

> "It's a safety net, not a permission system. It reads the command text, so $(…), aliases and scripts that call rm get past it. Use permission rules for a hard block."（claude.dev のチュートリアルが Blast Radius について述べた箇所）

- **Q-plugin-mods-07**: 値の寿命に合う置き場を使っている（再読込で失ってよい値だけをモジュール変数に、再読込・`/clear` をまたぐ値は `$.state`、セッションをまたぐ値は `$.store`）。`/clear`・`/resume`・`/branch` の後に `$.store` から `$.state` を読み込み直している。複数セッションが書く値は、項目ごとにキーを分け、書く直前に読み直している。[仕様][知見]

> "Plan for hot reload. Every save runs register and session.start again, so keep data in $.state, not in module variables."

- **Q-plugin-mods-08**: 描画する hook が、何も描かないときに `next(e)` を返し、他の mod のペイン・行・バックドロップを `e.requestId`・`e.props.plugin` で見分けている。[仕様][知見]
- **Q-plugin-mods-09**: 描画が `e.props`（`bodyColumns` など）から読んだ値に合わせたサイズで、1文字幅の記号を使い、絵文字に頼っていない。[知見]
- **Q-plugin-mods-10**: アプリの差（VS Code 拡張が無視する props、ターミナルだけの `Raster`・`Image`、Desktop だけの `Shader`）を `e.surface` で分け、描かれない場所の代替（`$.ui.log`・`$.ui.toast`・コマンドの返信）がある。[仕様]
- **Q-plugin-mods-11**: 長い待ちが `$.ui.ask`・`$.process.run` などの `$` の呼び出しの内側にあり、自前の Promise の待ちで hook の時間制限（10 秒）を超えない。長く動く処理は `next.signal` で止まる。[仕様][知見]
- **Q-plugin-mods-12**: ユーザーに見せるだけの行（`$.ui.log`・`isTextDisplayOnly`）と、Claude に読ませる文（`context`・`command.run` の `text`・`{ result }`・`{ deny }`）が意図どおりに分かれている。[仕様]
- **Q-plugin-mods-13**: `claude -p`・Agent SDK で動く mod が、ターンごとにプロンプトを送り続けて終わらない設計になっていない。ユーザーの中断後に拒否された呼び出しは、必要なら `turn.complete` で再試行している。[仕様]
- **Q-plugin-mods-14**: Desktop のテーマは1回の `$.theme.set` に全部を渡し、`$.theme.clear()` をユーザーが求めたとき以外は呼ばない。[仕様]
- **Q-plugin-mods-15**: `$.model.*` を呼ぶ mod が、課金されることを前提に、小さいモデル・`maxTokens`・`timeoutMs` を明示し、共通の長い前置きにキャッシュのブレークポイントを置いている。[仕様]
- **Q-plugin-mods-16**: 描画・タイマー・モデル呼び出しを、スタブと `mock.clock` で `claude plugin test` に載せ、新しい配置は実セッションでも確かめている。[仕様]
- **Q-plugin-mods-17**: event 名・メソッド・props を、実行中の版の型宣言（`.claude-plugin/types/`）で確かめて書いている。[仕様][知見]

> "Lean on the types Claude Code writes for you."

## 8. 出典

spec:

- https://code.claude.com/docs/en/plugins/mods/overview.md
- https://code.claude.com/docs/en/plugins/mods/create.md
- https://code.claude.com/docs/en/plugins/mods/reference.md
- https://code.claude.com/docs/en/plugins/mods/interface.md
- https://code.claude.com/docs/en/plugins/mods/gallery.md
- https://code.claude.com/docs/en/plugins/mods/events.md
- https://code.claude.com/docs/en/plugins/mods/api.md
- https://code.claude.com/docs/en/plugins/mods/test.md

insight:

- https://claude.dev/blog/getting-started-with-claude-code-mods/
