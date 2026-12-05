---
feature: permissions
sources: [https://code.claude.com/docs/en/permissions.md, https://code.claude.com/docs/en/permission-modes.md, https://code.claude.com/docs/en/sandboxing.md, https://code.claude.com/docs/en/tools-reference.md, https://code.claude.com/docs/en/sandbox-environments.md, https://code.claude.com/docs/en/auto-mode-config.md, https://code.claude.com/docs/en/settings-reference.md, https://code.claude.com/docs/en/skills.md, https://code.claude.com/docs/en/sub-agents.md]
---

# permissions（permission ルール・permission モード・サンドボックス・組込みツール）

## 1. 概要

permissions は、Claude Code がどのツールを承認なしで使えるか・何を禁じるかを決める、Claude Code 本体が強制する仕組みである。次の4つで成り立つ。

- **permission ルール**: `Tool` または `Tool(specifier)` の書式で書く allow・ask・deny の規則。`settings.json` の `permissions`、`--allowedTools`・`--disallowedTools`、`/permissions`、skill の `allowed-tools` で使える。
- **permission モード**: 確認の出し方の基準線を決める（`permissions:modes`）。ルールはその上に重ねる。
- **サンドボックス**: Bash・PowerShell・Monitor のコマンドとその子プロセスに対し、OS が強制するファイルシステムとネットワークの境界。
- **組込みのツール**: ツール名がそのままルールの識別子になる（`tools:tools`）。

[仕様] ルールは Claude Code が強制し、モデルは関与しない。

> "Permission rules are enforced by Claude Code, not by the model."

プロンプトや `CLAUDE.md` の指示は Claude の試みを方向づけるだけで、これらのルールを変えない。

## 2. 使う場面・使わない場面

制御の強さは、指示（CLAUDE.md）、Hook、permissions、サンドボックスの順に強い。選び分けの要点は次のとおり。

- **permission ルールを使う**: 特定のツール・コマンド・ファイル・ドメインを許可・確認・禁止したいとき。チームで `.claude/settings.json` に入れて共有できる。
- **サンドボックスを足す**: コマンド文字列に依存しないファイルシステム・ネットワークの強制が要るとき。[仕様] Bash ルールは書かれたコマンド文字列に一致するだけで、`/usr/bin/curl` や `sh -c '…'`、`git -C . push` のような別の形は止めない。ルールは「Claude がふつう書く形を止める」ものであり、プログラムを囲むセキュリティ境界ではない。
- **Hook を使う**: コマンド全文を自前の論理で検査したいとき（PreToolUse）。[仕様] PreToolUse の `"allow"` は deny・ask ルールを越えられず、exit 2 のブロックは allow ルールより先に効く。
- **CLAUDE.md に書く**: Claude の試みを方向づけるだけで、強制ではない。境界にするには上のどれかと併用する。
- **permission モードを選ぶ**: 確認の頻度の基準線を決めたいとき。分離環境の外で `bypassPermissions` を使わない。
- **auto モードの classifier を調整する**: 信頼するインフラ（リポジトリ・バケット・ドメイン）を `autoMode` で伝える（`settings:keys/autoMode`）。classifier は permission システムの後に走る2番目の関門で、deny ルールが先に効く。

[知見] 決定的に効く制御と、モデルの判断に依存する制御は区別して選ぶ。

> "Deny rules, the sandbox in strict mode, managed settings"

は、同じ文書が決定的な（Claude Code が強制する）側に挙げている。

## 3. 仕様の要約

正は `permissions:rule-syntax`・`permissions:modes`・`permissions:sandbox-keys`・`tools:tools`。ここでは判断に要る要点だけを書く。

### 3.1 ルールの評価と優先順位

- [仕様] 評価順は deny、ask、allow。最初に一致したものが結果を決め、具体性は順序を変えない。`Bash(aws *)` の deny は、より狭い `Bash(aws s3 ls)` の allow があってもすべての一致を止める。ask も allow に勝つ。
- [仕様] deny はどのスコープにあっても勝つ。managed の deny は `--allowedTools` で覆せず、ユーザーの deny はプロジェクトの allow に勝つ。ルールは全設定レベルと CLI 引数から結合される（`settings:keys/permissions.allow`・`settings:keys/permissions.ask`・`settings:keys/permissions.deny`）。
- [仕様] 裸のツール名の deny（`Bash`・`Bash(*)`・glob の `mcp__*`）はツールを Claude のコンテキストから外す。`Bash(rm *)` のような絞った deny はツールを残し、一致する呼び出しだけを止める。`EndConversation` は他のツールが残る限り deny・ask で外せない。
- [仕様] 設定ファイルの allow と `additionalDirectories` のうち、プロジェクトの `.claude/settings.json` にあるものは、そのフォルダの workspace trust を承認するまで適用されない。deny・ask は制限するだけなので trust を待たない。
- [仕様] ルールに使うのはツールの正規名で、transcript や権限ダイアログの表示ラベルではない。たとえば `Stop Task` と表示されるツールの正規名は `TaskStop` で、`Stop Task` と書いたルールは一致しない（`tools:tools/TaskStop`）。deny・ask でどのツールにも一致しない名前は起動時に警告される。

### 3.2 ルール書式の要点

ツールごとの specifier の形は `permissions:rule-syntax` を見る。判断に要る点は次のとおり。

- [仕様] **Bash**（`permissions:rule-syntax/Bash`）: `*` は空白を含む任意の文字列に一致する。`Bash(ls *)` は `ls` にも一致し `lsof` には一致しない。`*` はサブコマンドの後ろに置く（`Bash(git * main)` のように前に置く allow は起動時に警告される）。末尾の `:*` は `Bash(ls *)` と等価。`Bash(command:rm *)` のような主な内容フィールドへのパラメータ形は無視される。
- [仕様] **複合コマンド**: `&&`・`||`・`;`・`|`・`|&`・`&`・改行で分け、allow は全部分の許可が要る。deny・ask はどの部分が一致しても（サブシェルやコマンド置換の中も含めて）適用される。
- [仕様] **ラッパー**: `timeout`・`time`・`nice`・`nohup`・`stdbuf`・`command`・`builtin`・`noglob` とフラグなしの `xargs` は照合の前に外され、`Bash(npm test *)` が `timeout 30 npm test` に一致する。`direnv exec`・`devbox run`・`npx`・`docker exec` などは外されず、`Bash(devbox run *)` は `devbox run rm -rf .` にも一致する。環境ランナーの内側を許すには、ランナーと内側のコマンドの両方を書く。
- [仕様] **Read・Edit**（`permissions:rule-syntax/Read`・`permissions:rule-syntax/Edit`）: gitignore の書式。`//path` が絶対パス、`~/path` がホーム、`/path` は設定ファイルの出どころ基準（ユーザー設定では `~/.claude` 基準で、プロジェクトのルートではない）、`path` と `./path` がカレント基準。`Edit` ルールはファイルを編集するすべての組込みツールに適用される。`Write`・`NotebookEdit`・`Glob`・`Grep` へのパス付きルールは照合に使われないので、`Edit(path)`・`Read(path)` で書く。
- [仕様] 相対パターンの `src/**` は、allow では `<cwd>/src` だけに、deny・ask では任意の深さの `src` に一致する。任意の深さの allow は `**/src/**` と書く。
- [仕様] `Read` の deny は同じパスの Edit・Write もブロックする。`Read`・`Edit` の deny は、Claude が解析できる Bash コマンド（リダイレクト先や `cat`・`head`・`sed`・`tee` など）にも適用されるが、ファイル名を挙げずに読むコマンド（`grep -r pattern .`）やスクリプトが自分でファイルを開く場合は止められない。OS レベルの制限にはサンドボックスを使う。
- [仕様] シンボリックリンク: allow は要求パスと解決先の両方が一致して初めて効き、deny はどちらかが一致すれば効く。
- [仕様] **WebFetch**: `domain:<host>` 形。`*.example.com` はサブドメインに一致し `example.com` 自身には一致しない。裸の `WebFetch` と `WebFetch(domain:*)` は全 URL に及ぶが、`domain:` 形だけがサンドボックスの許可・拒否ドメインに反映される。
- [仕様] **MCP**: `mcp__<server>__<tool>`。allow ルールに括弧の specifier を付けると何にも一致しない。設定ファイルは括弧付きの `mcp__` ルールを読み飛ばす。MCP ツールのパラメータで deny するには `--disallowedTools` を使う。
- [仕様] **パラメータ形** `Tool(param:value)` は deny・ask だけが使える（`permissions:rule-syntax/any-builtin-tool`）。allow は各ツール自身の specifier を使う。

> "A rule like `Bash(command:rm *)` would be bypassable by a compound command, so Claude Code ignores it and emits a startup warning."

### 3.3 permission モード

6つのモード（`permissions:modes`）。`permissions.defaultMode` と `--permission-mode` に書く値で、`default` には別名 `manual` がある。

- [仕様] 開始時のモードは、`--permission-mode`（または `--dangerously-skip-permissions`）、設定ファイルの `permissions.defaultMode`（`settings:keys/permissions.defaultMode`）、組込みの既定の順で決まる。`auto` と `bypassPermissions` を `.claude/settings.json`・`.claude/settings.local.json` に書いても効かない（`auto` は組込みの既定に、`bypassPermissions` は Manual になる）。
- [仕様] `claude -p` と Agent SDK で permission モードを指定しないと Manual で始まり、承認が要る呼び出しは拒否される。通すには allow ルール（`--allowedTools`）か `--permission-mode auto` を使う。
- [仕様] 「どのモードも自動承認しない操作」がある。ask ルールに一致する呼び出し、`AskUserQuestion`、critical path への `rm`・`rmdir` などで、`bypassPermissions` でも確認か拒否になる。deny ルールはすべてのモードで効き、allow ルールは `bypassPermissions` で効かない。
- [仕様] `bypassPermissions` は保護パス（`.git`・`.claude`・`.mcp.json` など）への書き込みも許し、Linux・macOS では root・sudo で起動を拒否する。`permissions.disableBypassPermissionsMode` と `permissions.disableAutoMode` を `"disable"` にして、それぞれのモードを外せる（`settings:keys/permissions.disableBypassPermissionsMode`・`settings:keys/disableAutoMode`）。
- [仕様] `dontAsk` は確認が出るはずの呼び出しを自動で拒否する。事前承認したツールと承認不要の操作だけが動く。CI で `--allowedTools` と組み合わせる。クラウドセッションは設定ファイルの `dontAsk`・`bypassPermissions` を無視する。
- [仕様] `plan` はソースを編集せずに調べる。計画を承認すると、承認の選択肢が指すモードに切り替わる。
- [仕様] `AskUserQuestion` と `ExitPlanMode` はユーザーの操作が要るツールで、`claude -p` では、プロンプトを受け取る permission host（Agent SDK の `canUseTool` コールバック、`--permission-prompt-tool` の MCP ツール）がある run でだけ提示される。PreToolUse の Hook が `"allow"` と、答えを入れた `updatedInput` を返すこともこの条件を満たす（`"allow"` だけでは足りない）。canon が `claude -p` で段階の Skill を通したとき、plan mode の承認の手前で止まった。これは canon が `claude -p` で実測した事実で、公式の文面では確かめていない。

  > "`AskUserQuestion` and `ExitPlanMode` require user interaction. In non-interactive mode with the `-p` flag, Claude Code offers them only when the run has a permission host"（hooks.md）
- [仕様] `auto` は classifier が実行前に確認する。決定の順序は、(1) allow・ask・deny ルール、(2) 読み取りと作業ディレクトリ内の編集、(3) それ以外は classifier。auto に入ると、任意のコード実行を許す広い allow（`Bash(*)`・`Bash(python*)`・`Agent`・`Monitor` など）は外される。classifier が3回連続・計20回ブロックすると確認に戻る。
- [仕様] 保護パスへの書き込みの扱いはモードごとに違う（`permissions:modes` の `protected_path_writes`）。保護パスは `permissions.allow` ルールでは事前承認できない。

### 3.4 作業ディレクトリ

- [仕様] 既定のアクセス範囲は起動したディレクトリで、`--add-dir`・`/add-dir`・`permissions.additionalDirectories`（`settings:keys/permissions.additionalDirectories`）で広げる。`permissions.additionalDirectories` はファイルアクセスだけを与え、設定の探索元にはならない。
- [仕様] `Edit(*)`・`Write(*)`・`NotebookEdit(*)` の allow は作業ディレクトリ内でしか事前承認しない。外のパスも許すには裸のツール名を書く。`permissions.blockReadsOutsideWorkingDirectories`・`permissions.blockWritesOutsideWorkingDirectories` を `true` にすると、すべてのモードで作業ディレクトリの外へのファイルツールの読み書きを拒否できる（シェルコマンドと MCP ツールは限定しない）。

### 3.5 サンドボックス

- [仕様] サンドボックスは既定でオフ。`/sandbox` または `sandbox.enabled`（`permissions:sandbox-keys/sandbox.enabled`）で有効にする。macOS・Linux・WSL2 で動き、ネイティブ Windows では動かない。
- [仕様] 既定の境界: 書き込みは作業ディレクトリ・ユーザーごとの temp・追加したディレクトリ、読み取りはほぼマシン全体（認証情報ファイルを含む）、ネットワークはプロキシ経由で許可ドメインが空から始まる。保護パスは書き込みが拒否される。
- [仕様] ファイル・Web ツール・hooks・ローカル MCP サーバー・mod はサンドボックスの外で動く。`denyRead` は Read ツールを止めず、`allowedDomains` は WebFetch を制限しない。これらは permission ルールで制御する。
- [仕様] 2つのサンドボックスモード: auto-allow（サンドボックス内のコマンドを確認なしで実行。`sandbox.autoAllowBashIfSandboxed: true`）と通常の権限モード。auto-allow でも deny ルール・内容で絞った ask ルール・critical path の削除は通常の流れを通る（`permissions:sandbox-keys/sandbox.autoAllowBashIfSandboxed`）。
- [仕様] サンドボックスで失敗したコマンドは、既定では `dangerouslyDisableSandbox` でサンドボックスの外から再試行できる。`sandbox.allowUnsandboxedCommands: false`（strict sandbox mode）で無効にできる（`permissions:sandbox-keys/sandbox.allowUnsandboxedCommands`）。`sandbox.failIfUnavailable: true` で、サンドボックスを起動できないときサンドボックスなしに動かさず起動を止める。
- [仕様] 組織向け: managed 設定で `allowUnsandboxedCommands: false` または `network.allowManagedDomainsOnly: true` を設定すると admin-required になり、リポジトリの設定の `excludedCommands`・`allowedDomains`・`allowWrite` などは無視される。`enabled` も一緒に設定する。
- [仕様] 認証情報の保護は `sandbox.credentials`。`deny` はファイル読み取りの遮断・環境変数の除去、`mask` はセンチネル値で見せてプロキシが実値に置き換える（`network.tlsTerminate` が要る）。組込みの deny リストは無い。
- [仕様] ルールとサンドボックスの設定は最終的なサンドボックス設定にマージされる。`Edit` の allow は `sandbox.filesystem.allowWrite` と同様に書き込みを許し、`Read`・`Edit` の deny はアクセスを塞ぎ、`WebFetch(domain:...)` のルールはドメインを制御する。
- [仕様] サンドボックスは完全な隔離境界ではない。許可ドメインの広いワイルドカードはドメイン fronting による持ち出しの経路になりうる。完全に無人の実行には、コンテナ・VM・sandbox runtime などの外側の境界を足す（sandbox-environments）。

### 3.6 組込みツールと権限

- [仕様] ツール名は、権限ルール・subagent のツール一覧・hook のマッチャーで使う正確な文字列で、全54行の表が `tools:tools`（正規名・確認が要るか・説明）。旧称は `aliases` に持つ（`tools:tools/Agent` の `Task`）。
- [仕様] `Permission required` の列は、Manual モードで作業ディレクトリ内のパスに対して確認が出るかを示す。`Read`・`Grep`・`Glob` は「No」でも、作業ディレクトリ外のパスでは確認が出る。`Bash` は「Yes」でも、組込みの読み取り専用コマンドは確認なしで動く。
- [仕様] ルールの specifier の書式を共有するツール: `Bash` と `Monitor`、`Read` と `Grep`・`Glob`・`LSP`、`Edit` と `Write`・`NotebookEdit`。
- [仕様] `Bash` の deny ルールは `PowerShell` ツールも無効にする。

## 4. 設計の指針

- **機密の制限は deny ルールで書く**: [仕様] `.claudeignore` は効かない。`Read(./.env)`・`Read(./secrets/**)` のような `Read` の deny に移す。[知見] deny はすべての permission モードで効くので、`.env` の保護はここに置く。
- **ルールは決定性の高い順に重ねる**: 守りたい境界は deny とサンドボックスで、確認の頻度は permission モードと allow・ask で調整する。CLAUDE.md の指示は強制ではない（canon の規律）。
- **ルールだけで境界にしない**: [仕様] Bash の deny・ask は別の形を止めない。ネットワークとファイルシステムの強制が要るなら、サンドボックスの許可ドメインと `denyRead`・`denyWrite` を併用する。[知見] WebFetch の deny は同じドメインへの `curl` を止めないので、安全性が要るならサンドボックスと両方を使う。
- **広い allow を避ける**: インタプリタ（`Bash(python*)`）・ラッパーだけのワイルドカード・環境ランナーへのワイルドカード（`Bash(devbox run *)`）は、任意のコマンドを許すのと同じになる。具体的なコマンドを列挙する（`Bash(npm test)`）。
- **allow は絞り、ask で人の関門を残す**: `git push` のような不可逆な操作は `ask` に置く。[仕様] ask ルールは auto モードの classifier より先に評価され、確認が出る。
- **無人実行の設計**: CI では `dontAsk` と `--allowedTools` の完全な許可リストを組み合わせる。コンテナ・VM・sandbox runtime の中でだけ `--dangerously-skip-permissions` を使う。[知見] `bypassPermissions` は deny・ask が覆わないすべてを承認するので、使い捨てのコンテナでのみ意味がある。
- **管理者の設計**: `permissions.disableBypassPermissionsMode`・`permissions.disableAutoMode` を managed 設定に置き、サンドボックスは `enabled`・`failIfUnavailable`・`allowUnsandboxedCommands: false` を managed で固定する。`allowManagedPermissionRulesOnly` で権限ルールの出どころを managed に限れる。
- **サンドボックスは範囲を狭く**: [仕様] 書き込みが要るツールは `excludedCommands` で外に出すより `filesystem.allowWrite` で足す。`excludedCommands` は全権限で動き、広いパターン（`docker *`）はそのツールのできる全部を許す。
- **trust の扱い**: リポジトリが供給する `permissions.allow` は trust 承認まで効かない。`claude -p` で信頼していないリポジトリを動かすときは `--setting-sources user` や `--bare` で、プロジェクトの設定を読まない。

## 5. 生成の規約

- 権限は `.claude/settings.json` の `permissions` に書く（共有する規則）。個人用は `.claude/settings.local.json`。キーは `settings:keys` の `permissions.allow`・`permissions.ask`・`permissions.deny`・`permissions.defaultMode` など。
- ルールは `Tool` か `Tool(specifier)`。ツール名は `tools:tools` の正規名で書き、パスは `Edit`・`Read` で書く。
- ユーザー設定に書く絶対パスのルールは `//path` か `~/path` を使う。単独の `/path` は設定ファイルの出どころ基準になり、絶対パスにならない。
- `defaultMode` に `auto` と `bypassPermissions` を書くなら、`.claude/settings.json`・`.claude/settings.local.json` ではなくユーザー設定に書く（`~/.claude/settings.json`）。
- サンドボックスのキーは `permissions:sandbox-keys` の id で書く。`sandbox.enabled` を `true` にしたうえで、必要なら `autoAllowBashIfSandboxed`・`filesystem.allowWrite`・`network.allowedDomains` を足す。

最小の例。

```json
{
  "permissions": {
    "allow": ["Bash(npm run *)", "Bash(git commit *)"],
    "ask": ["Bash(git push *)"],
    "deny": ["Read(./.env)", "Read(./secrets/**)", "WebFetch(domain:internal.example.com)"],
    "defaultMode": "acceptEdits"
  },
  "sandbox": {
    "enabled": true,
    "filesystem": { "allowWrite": ["~/.kube"] },
    "network": { "allowedDomains": ["github.com", "*.npmjs.org"] }
  }
}
```

## 6. 検証ルール

- **V-permissions-01**: settings の `permissions.allow`・`permissions.ask`・`permissions.deny` の各要素は `Tool` または `Tool(specifier)` の書式で、括弧は対になっている。[仕様]
- **V-permissions-02**: 上のルールのツール名は `tools:tools` のいずれかの `id`（または `aliases`）、`Cd`、`mcp__` で始まる名前、deny・ask のツール名 glob（`permissions:rule-syntax/tool-name-glob`）のいずれかである。[仕様]
- **V-permissions-03**: `permissions.defaultMode` の値は `permissions:modes` のいずれかの `id`、または `default` の別名 `manual` である。[仕様]
- **V-permissions-04**: `.claude/settings.json` と `.claude/settings.local.json` の `permissions.defaultMode` は `auto` でも `bypassPermissions` でもない（その2値は効かない）。[仕様]
- **V-permissions-05**: `Write`・`NotebookEdit`・`Glob`・`Grep` のルールにパスの specifier を付けない（`Edit(path)`・`Read(path)` で書く）。`permissions:rule-syntax/Write`・`permissions:rule-syntax/Glob` を参照する。[仕様]
- **V-permissions-06**: `mcp__` で始まるルールに括弧の specifier を付けない（allow では何にも一致せず、設定ファイルでは読み飛ばされる）。[仕様]
- **V-permissions-07**: allow のツール名 glob は `mcp__<server>__` で始まり、サーバー部分に glob を含まない。deny・ask のツール名 glob にはこの制約が無い。[仕様]
- **V-permissions-08**: `Tool(param:value)` のパラメータ形は `deny`・`ask` にだけ書き、`command`・`file_path`・`path`・`notebook_path`・`url` を `param` にしない。`permissions:rule-syntax/any-builtin-tool` を参照する。[仕様]
- **V-permissions-09**: `WebFetch` の specifier は `domain:` で始まる。[仕様]
- **V-permissions-10**: `sandbox` オブジェクトの各キーは `permissions:sandbox-keys` のいずれかの `id` と一致する（`sandbox.` 配下のドット区切りで照合する）。[仕様]
- **V-permissions-11**: `permissions:sandbox-keys` で `scope` が「managed のみ」または「user または managed」のキーは、`.claude/settings.json`・`.claude/settings.local.json` に置かない。[仕様]
- **V-permissions-12**: 成果物に `.claudeignore` を含めない。読み取りの制限は `Read` の deny ルールで書く。[仕様]
- **V-permissions-13**: 設定の `Skill`・`Agent` のルールは `Skill(<name>)`・`Skill(<name> *)`・`Skill(skill:<name>)`、`Agent(<name>)` の形に従う。`permissions:rule-syntax/Skill`・`permissions:rule-syntax/Agent` を参照する。[仕様]

## 7. 品質基準

- **Q-permissions-01**: 機密ファイル・秘密情報を守る規則が、`Read` の deny（と必要なら `Edit` の deny）として書かれており、CLAUDE.md の指示だけに頼っていない。[仕様]
- **Q-permissions-02**: 強制が要る境界は、Bash ルールの文字列照合だけに頼らず、サンドボックス（`denyRead`・`denyWrite`・許可ドメイン）か PreToolUse hook で補われている。[仕様] Bash ルールは別の形（絶対パス・`sh -c`・`git -C`）を止めない。
- **Q-permissions-03**: allow ルールが最小限で、インタプリタ・環境ランナー・ラッパーだけのワイルドカードのように任意のコマンドを許すものがない。`*` はサブコマンドの後ろに置かれている。[仕様]
- **Q-permissions-04**: 不可逆な操作（`git push` など）に `ask` ルールで人の関門が残されている。[仕様]
- **Q-permissions-05**: permission モードの選択が用途に合っている。`bypassPermissions` を使う構成には、コンテナ・VM・sandbox runtime などの隔離環境が前提になっていて、使い捨てかどうかが説明されている。[仕様] [知見]
- **Q-permissions-06**: 無人の実行（`claude -p`・CI）は `dontAsk` と `--allowedTools` の許可リスト、または auto モードのどちらかで設計され、承認が要る呼び出しが拒否されることが織り込まれている。[仕様]
- **Q-permissions-07**: サンドボックスを有効にする構成では、サンドボックスの外で動くもの（ファイルツール・hooks・ローカル MCP サーバー・`excludedCommands`・`!` で打つコマンド）が、permission ルールかほかの境界で扱われている。`excludedCommands` のパターンは狭い。[仕様]
- **Q-permissions-08**: 管理者向けの構成では、managed 設定で外せない上書き（`disableBypassPermissionsMode`・`disableAutoMode`・サンドボックスの `enabled`・`failIfUnavailable`・`allowUnsandboxedCommands: false`）が意図どおりに置かれ、開発者が広げられるキー（`enableWeakerNestedSandbox` など）が必要なら `false` で固定されている。[仕様]
- **Q-permissions-09**: ルールの根拠が説明でき、同じ効果のルールが allow・ask・deny に重複して矛盾していない（deny が勝つ順序で意図どおりになっている）。canon の規律で、公式の仕様ではない。
- **Q-permissions-10**: 認証情報のあるマシンでサンドボックスを使う構成には `sandbox.credentials`（または `denyRead`）が書かれている。[仕様] 既定の読み取りポリシーは `~/.ssh` や `~/.aws/credentials` を読める。

## 8. 出典

spec:

- https://code.claude.com/docs/en/permissions.md
- https://code.claude.com/docs/en/permission-modes.md
- https://code.claude.com/docs/en/sandboxing.md
- https://code.claude.com/docs/en/tools-reference.md
- https://code.claude.com/docs/en/sandbox-environments.md
- https://code.claude.com/docs/en/auto-mode-config.md
- https://code.claude.com/docs/en/settings-reference.md
- https://code.claude.com/docs/en/skills.md
- https://code.claude.com/docs/en/sub-agents.md
- https://code.claude.com/docs/en/hooks.md

insight:

- https://www.anthropic.com/engineering/claude-code-best-practices
