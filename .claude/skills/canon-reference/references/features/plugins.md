---
feature: plugins
sources:
  - https://code.claude.com/docs/en/plugins/overview.md
  - https://code.claude.com/docs/en/plugins/install.md
  - https://code.claude.com/docs/en/plugins/code-intelligence.md
  - https://code.claude.com/docs/en/plugins/create.md
  - https://code.claude.com/docs/en/plugins/components.md
  - https://code.claude.com/docs/en/plugins/dependencies.md
  - https://code.claude.com/docs/en/plugins/loading.md
  - https://code.claude.com/docs/en/plugins/manifest-reference.md
  - https://code.claude.com/docs/en/plugins/cli-reference.md
  - https://code.claude.com/docs/en/sub-agents.md
  - https://code.claude.com/docs/en/plugins/marketplace-reference.md
  - https://code.claude.com/docs/en/plugins/create-marketplace.md
  - https://code.claude.com/docs/en/plugins/host-marketplace.md
  - https://code.claude.com/docs/en/plugins/publish.md
  - https://code.claude.com/docs/en/plugins/relevance.md
---

# プラグイン（マニフェスト・コンポーネント・依存・読み込み・CLI・コードインテリジェンス・marketplace）

marketplace の仕様（`marketplace.json`・plugin source・配布・更新・提案）は、各節の「marketplace」の小節に置く。Mods は `plugin-mods.md` に置く。

## 1. 概要

- プラグインは、skill・agent・hook・MCP サーバー・LSP サーバーなどのコンポーネントを1つのディレクトリにまとめ、Claude Code が1つの単位として install して読み込むもの。マニフェストは `.claude-plugin/plugin.json` で、必須のキーは `name` だけ。マニフェスト自体も任意で、無ければ標準の配置のコンポーネントを読み込む。[仕様]
- 有効なプラグインは、使われないセッションも含め毎セッションに加わる。自動で呼べる skill・agent・command は名前と説明が毎ターンのコンテキストに入り、プラグインの MCP サーバーはセッションごとに動き、hook はそのイベントで発火し、実行するものは利用者の権限で動く。[仕様]
- コンポーネントの名前はプラグイン名の名前空間に入る（skill は `/<plugin>:<name>`、agent は `<plugin>:<name>`、MCP サーバーは `plugin:<plugin>:<server>`、出力スタイルは `<plugin>:<name>`）。同名の skill を2つのプラグインが持っても衝突しない。[仕様]
- コンポーネントの種類・既定の場所・manifest のキーは `plugin-manifest:components`、`plugin.json` のキーは `plugin-manifest:fields`、プラグインのルート配下の配置は `paths:files` の `scope: plugin` の行を正とする。

### marketplace

- marketplace は、プラグインの一覧と各プラグインの取得元を持つカタログで、`.claude-plugin/marketplace.json` を置いたリポジトリかディレクトリである。ホスト型のストアではない。利用者は一度 marketplace を追加し、`<plugin>@<marketplace>` の形でプラグインを install する。[仕様]
- marketplace のルートは、`.claude-plugin/` を含むディレクトリである。相対パスの plugin source は、`.claude-plugin/` でなくこのルートから解決する。[仕様]
- 利用者は同じ `name` の marketplace を2つ同時に登録できない。[仕様]
- Claude Code は、最初の対話セッションで公式の marketplace（`claude-plugins-official`）を自動で追加する（管理ポリシーが禁じる場合を除く）。コミュニティの marketplace は自動では追加されない。[仕様]
- `marketplace.json` のフィールドは `marketplace:fields`、plugin source と marketplace source の型は `marketplace:source-types` を正とする。

## 2. 使う場面・使わない場面

- 使う場面: 複数の skill・agent・hook・MCP サーバーを1単位にして、他人に配る・複数のプロジェクトに入れる・版を付けて公開する。[仕様]
  > "Use a plugin when you want several skills, subagents, hooks, or MCP servers packaged as one unit."
- 使わない場面: 1つのプロジェクトか自分だけで使う設定は、`.claude/` や `~/.claude/` の単体の skill・agent・hook・MCP 設定のままでよい。単体の設定をプラグインに移すと名前にプラグイン名の接頭辞が付き、場所も変わる。[仕様]
- 近い機能との違い:
  - hook は plugin の `hooks/hooks.json` に置く。毎回必ず守らせる規則（保護ファイルへの編集の遮断など）は skill でなく hook にする。[仕様]
  - プラグインのルートの `CLAUDE.md` はコンテキストに読み込まれない。指示を載せたいときは skill に書く。[仕様]
  - プラグインの agent は `hooks`・`mcpServers`・`permissionMode`・`initialPrompt` を無視する（`frontmatter:plugin-agent`）。agent 単位でなく plugin の hooks・MCP サーバーとして置く。[仕様]
  - 言語サーバーは、公式のコードインテリジェンスのプラグインがその言語を覆うならそれを install し、無いときだけ `.lsp.json` を書く。[仕様]
- 配布の方法（marketplace・ディレクトリ掲載・マーケットを使わない共有）は `plugins.md` を参照する。

### marketplace

- 使う場面: チームや組織が選んだ利用者に、プラグインを名前で install させ、更新を届け続けたい。リポジトリは非公開でもよく、複数のプラグインを載せられる。[仕様]
- 使わない場面（近い選択肢）: [仕様]
  - 数人に1つのプラグインを渡すだけなら、marketplace なしでプラグインのフォルダか `.zip` を渡し、`--plugin-dir` か `~/.claude/skills/` で読み込んでもらう（更新は届かない）。
  - 誰にでも届けたいなら、Anthropic のディレクトリへ提出する（有料の claude.ai プランが要る）。公式の marketplace はディレクトリの窓口では提出を受け付けない。
  - 自分で使うだけなら `--plugin-dir` か skills-dir に置く。
- 利用者に選ばせたくない・強制したいときは、marketplace に項目は無く、管理設定の `enabledPlugins`・`strictKnownMarketplaces` などを使う（管理の詳細は扱わない）。[仕様]

## 3. 仕様の要約

### マニフェストとパス

- 最上位キーの一覧と型・既定は `plugin-manifest:fields`。未知の最上位キーは取り除かれてプラグインは読み込まれ、validate は警告する。`userConfig` の各オプション・`channels` の各エントリ・`lspServers` の各設定・`experimental.monitors` の各エントリは strict で、未知のキーはエラーとなりプラグインは読み込まれない。[仕様]
- コンポーネントのパスはプラグインのルートからの相対で、`./` で始める（`commands/foo.md` は検証に失敗する）。例外は、`skills` の `"."`（ルート）と、`mcpServers` の https の bundle URL。パスはプラグインのルートの内側に解決でき、実在する必要がある（`..` を含むと拒否される）。macOS と Linux ではバックスラッシュを含むパスも拒否される。[仕様]
  > "Every component path in a manifest is relative to the plugin root and must start with `./`."
- マニフェストのキーが既定の場所と組み合わさる方法は `plugin-manifest:components` の `combine` が示す。`commands`・`agents`・`outputStyles`・`workflows`・`experimental.themes`・`experimental.monitors` は既定の場所を**置き換える**（既定も残すなら `["./commands/", "./extras/"]` のように明示する）。`skills` は既定に**追加**される。`hooks`・`mcpServers`・`lspServers` は既定のファイルの後に**マージ**され、後の同名サーバーが前を置き換える。[仕様]
- `agents` は `.md` ファイルだけを受け付け（ディレクトリ不可）、`skills` の要素はディレクトリでなければならない。`commands` をオブジェクトで書くときは、各値が `source` か `content` のどちらか1つだけを持つ（両方・どちらも無しは検証失敗）。[仕様]
- `.claude-plugin/` の中に置くのは `plugin.json` だけ。skills・commands・hooks などはプラグインのルートに置く。[仕様]
  > "Only `plugin.json` goes inside `.claude-plugin/`. Components saved there don't load."
- 名前の規則: `name` は空でなく、空白・`@`・`:`・パス区切り・制御文字を含めず、kebab-case にする。Anthropic のものに見える名前（`claude-`・`anthropic-`・`anthropics-`・`cc-plugin-` で始まる名前など）は validate がエラーにし、`claude plugin init` と `claude plugin tag` も拒否する（Claude Code 自体は読み込む）。[仕様]
- マニフェストの `version` を設定すると、利用者は変えるまでその版に留まる。省略すると git の marketplace ではコミット SHA が版になる。詳細は `plugins.md`。[仕様]

### コンポーネント

- **skills**: `skills/<name>/SKILL.md`。コマンド名は `/<plugin>:<ディレクトリ名>`で、frontmatter の `name` はプラグイン接頭辞を残したまま最後のセグメントを置き換える。skills/ も `skills` キーも無いルートに `SKILL.md` があると単一の skill として読み込まれるが、その場合は `name` を frontmatter に設定する（無いと marketplace 経由の install でキャッシュのディレクトリ名が skill 名になる）。[仕様]
- **commands**: 古い形式。新しいプラグインには skills/ を使う。skill と同じ frontmatter を取る。[仕様]
- **agents**: `agents/**/*.md`。サブフォルダは名前に入る（`agents/review/security.md` は `my-plugin:review:security`）。frontmatter の対応は `frontmatter:plugin-agent`。`name` が256文字を超えるとそのフィールドは無視されてファイル名が agent 名になり、frontmatter が解析できないと全フィールドが無視されて、ファイル名の agent（説明は `Agent from <plugin> plugin`）として読み込まれる。[仕様]
- **hooks**: `hooks/hooks.json` と manifest の `hooks` の両方が読み込まれ、合わさる。ファイルは最上位の `"hooks"` キーで包み、インラインのオブジェクトは包まないイベントの対応そのもの。イベント名・ハンドラーは `hook-events:events`・`hook-events:handler-types` を参照する。プラグインの hook は、プラグインの skill の利用を待たず、セッションが読み込んだ時点から発火する。同名のプラグインが2つ有効なときは、片方の `hooks/hooks.json` の hook だけが登録される。`hooks/hooks.json` に `modules` キーで JavaScript のモジュールを列挙したプラグインは Mod になる（`plugin-mods.md`）。[仕様]
- **MCP サーバー**: `.mcp.json`（`mcpServers` ラッパーは省略できる）。サーバー名は `plugin:<plugin>:<server>`、ツール名は `mcp__plugin_<plugin>_<server>__<tool>` で、権限規則と hook の matcher にはこのツール名を書く（サーバー名だけの matcher は発火しない）。`.mcpb`・`.dxt` の bundle もパスか https の URL で指せる。[仕様]
- **LSP サーバー**: `.lsp.json`（ラッパー無しで、サーバー名を直接設定に対応づける）。`command` と `extensionToLanguage` が必須で、各設定は strict。プラグインは接続を設定するだけで、サーバーのバイナリは入れない（無いと起動に失敗する）。同じ拡張子を2つの有効なサーバーが主張すると、先に登録された方だけが使われる。stdout には LSP のプロトコルだけを出し、ログは stderr に出す。[仕様]
- **bin/**: プラグインが有効な間、Bash ツールの `PATH` に入る（利用者の `PATH` の後ろ）。claude.ai と Cowork は、`bin/` を持つプラグインを install しない。[仕様]
- **monitors**: `monitors/monitors.json`。セッション開始時（または `when` の条件）に起動し、出力が通知として Claude に届く。`-p` では起動しない。コマンドはサンドボックスの外で利用者の全権限で動く。[仕様]
- **出力スタイル・テーマ・workflow**: `output-styles/`・`themes/`・`workflows/`。出力スタイルの書式は `output-styles.md`、workflow は選定ガイド（`selection.md`）、テーマは扱わない。[仕様]
- **channels**: MCP サーバーに結びつく `channels` エントリ。`server` は `mcpServers` のキーと一致させる。[仕様]

### 変数と userConfig

- `${CLAUDE_PLUGIN_ROOT}`（インストール先。更新で変わるので状態を書かない）・`${CLAUDE_PLUGIN_DATA}`（更新をまたいで残る。`node_modules` やキャッシュ用）・`${CLAUDE_PROJECT_DIR}` がある。hook・MCP・LSP のプロセスには環境変数として渡るが、Claude が Bash ツールで実行するコマンドには渡らない。skill・command・agent の本文では `${...}` を書けば読み込み時に置換される。monitor のコマンドには環境変数としては渡らない。[仕様]
- `userConfig` の値は、`${user_config.KEY}`（MCP・LSP の設定、exec 形式の hook の `args`、skill・agent の本文で置換。skill・agent の本文では `sensitive` でない値だけ）か、環境変数 `CLAUDE_PLUGIN_OPTION_<KEY>`（hook プロセス）で参照する。shell 形式の hook のコマンド・monitor のコマンド・MCP の `headersHelper` は `${user_config.*}` を拒否し、エラーになる。`sensitive: true` の値は settings.json でなく安全な保管先に入る。[仕様]
- 設定ダイアログは `/plugin` で install・有効化したとき、未設定のオプションに対して開く。`claude plugin install` は尋ねない（`--config KEY=VALUE` で渡すか、`claude plugin configure --values-stdin` で保存する）。`--plugin-dir` で読み込んでもダイアログは出ず、`/plugin configure <plugin>` で開く。[仕様]
- shell 形式の hook（`args` を使わず `command` に書く形）では、`${CLAUDE_PLUGIN_ROOT}` を二重引用符で囲み、パスが空白を含んでも1語に保つ。exec 形式（`args`）なら引用符は不要。引用符の外に置くと validate が警告する。[仕様]

### 依存

- `dependencies` の書式は `plugin-manifest:fields/dependencies`。バージョン制約を付けると、利用者は制約の範囲の版を受け取り続ける。制約は git のタグ `<plugin-name>--v<version>` に対して解決される（`claude plugin tag` で作る）。タグを持たない source（`npm`・`archive`・`command`）では、依存先の `plugin.json` の `version` が検査され、`version` の無い `plugin.json` はどの制約も満たさない。[仕様]
- 別の marketplace の依存は、既定では install されない。ルートの marketplace の `allowCrossMarketplaceDependenciesOn` にその marketplace を載せる（詳細は `plugins.md`）。[仕様]
- `name` と `dependencies` だけのプラグインは、プラグイン一式を1コマンドで入れる束（バンドル）として使える。[仕様]
- install すると依存も同じスコープで install・有効化される。他の有効なプラグインが依存している間は disable できない。uninstall では自動で入った依存が残り、`claude plugin prune` で消す。複数のプラグインの制約が重ならないと、2つ目の install は失敗する。[仕様]

### 読み込みと有効化

- プラグインの id は `<name>@<origin>`。origin は marketplace の名前のほか、`inline`（`--plugin-dir`・`--plugin-url`・`CLAUDE_CODE_PLUGIN_DIRS`）・`skills-dir`（`~/.claude/skills/` か `.claude/skills/` に置いたプラグイン）・`synced`（claude.ai アカウントから同期）の予約名がある。[仕様]
- 有効化は `enabledPlugins` で決まり、低い方から `--add-dir`・`user`・`project`・`local`・`flag`・`managed` の6つの出所の中で、そのプラグイン id を書いた最も優先度の高いものが効く。インストールのスコープは `user`・`project`・`local` の3つで、`project` の `enabledPlugins` はコミットして共有できるが、各自の機械では別途 install が要る。[仕様]
- プラグインは次の3段階を通る: 設定で宣言される → `~/.claude/plugins/`（`known_marketplaces.json`・`installed_plugins.json`・`cache/`）に取得される → 実行中のセッションに読み込まれる。install・update・enable・disable を `/plugin` の外で行ったら `/reload-plugins` か新しいセッションで反映する。[仕様]
- marketplace 経由のプラグインはキャッシュ（`cache/<marketplace>/<plugin>/<version>/`）に複製されて読み込まれるため、プラグインのディレクトリの外のファイル（`../shared` など）は見つからない。ローカルパスの marketplace の相対パスのプラグイン・`--plugin-dir`・skills-dir のプラグインは、その場で読み込まれる。[仕様]
- プラグインの `package.json` とロックファイル（`bun.lock`・`npm-shrinkwrap.json`・`package-lock.json` のいずれか）が両方あると、キャッシュへの複製時に Node.js の依存が自動で入る（スクリプト無し・レジストリのパッケージだけ・60秒で打ち切り）。無効にする設定は無い。入らなかったときは、hook から `${CLAUDE_PLUGIN_DATA}` へ入れる。[仕様]
- プロジェクトのリポジトリ経由で共有するプラグイン（`.claude/skills/` や `enabledPlugins`）は、信頼の確認を通ってから読み込まれ、MCP の bundle・プラグインの外のファイルを指す MCP サーバー・バックグラウンドの monitor は読み込まれない。管理者が `strictPluginOnlyCustomization` や `strictKnownMarketplaces` で制限すると、skills-dir のプラグインは黙ってスキップされることがある。[仕様]

### CLI

- `claude plugin <subcommand>` は `init`・`install`・`uninstall`・`enable`・`disable`・`update`・`list`・`details`・`configure`・`restore-set-aside`・`prune`・`eval`・`tag`・`test`・`validate` と、`marketplace` の `add`・`list`・`remove`・`update`。全コマンドの終了コードは成功が `0`、失敗が `1` で、`validate` だけが予期しない失敗で `2` を返す。`--scope` は `user`・`project`・`local`（`update` は `managed` も）。[仕様]
- `claude plugin validate <path>` は、plugin の manifest・marketplace・skills・agents・commands のフロントマターを検査し、`Validation passed`（`0`）・`Validation passed with warnings`（`0`）・`Validation failed`（`1`）を返す。`--strict` は警告も失敗にする。`--json` は同じ判定を JSON で出す。`.lsp.json` の不正は validate を通ってしまい、`/plugin` の Errors タブにだけ出る。[仕様]
- `/plugin` はセッション内の管理画面（`/plugins`・`/marketplace` は別名）。非対話の `claude -p` では使えない。`/reload-plugins [--force]` は保留中の変更を実行中のセッションに適用し、プロンプトキャッシュを壊す変更（MCP サーバーや `LSP` ツールの増減）は `--force` が要る。[仕様]
- 開発中は `claude --plugin-dir <path>`（ディレクトリか `.zip`。フォルダにプラグインを並べたものも可）か `--plugin-url` で、install せずにそのセッションだけ読み込む。`~/.claude/skills/<name>/` 以下に `.claude-plugin/plugin.json` を持つフォルダを置く（`claude plugin init` が作る）と、毎セッション `<name>@skills-dir` として読み込まれる。同名のプラグインがあると、セッション限りのコピーが優先される。[仕様]

### コードインテリジェンス

- 言語サーバーのプラグインは、診断（編集後に型エラーなどをコンテキストに流す）とコード移動（読み取り専用の `LSP` ツール）を Claude に与える。公式 marketplace に言語ごとのプラグインがあり、言語サーバーのバイナリは利用者が別に入れる。端末のセッションで動き、クラウドのセッションでは起動しない。[仕様]
- 言語サーバーのバイナリが `PATH` にあって対応するプラグインが無いと、編集後に「LSP plugin recommendation」ダイアログが最大1セッション1回出る。「無効化」・「5回無視」の状態は `~/.claude.json` のキーで持つ。[仕様]

### marketplace

#### marketplace.json

- 必須は `name`・`owner`（`name` が必須）・`plugins`。各エントリで必須なのは `name` と `source`（`marketplace:fields`）。未知のキーは無視され、validate が警告する（タイプミスが黙って通る）。[仕様]
- `name`（marketplace・プラグインとも）は英数字・`.`・`_`・`-` で、英数字で始める。plugin id（`plugin@marketplace`）の各部分は a-z・A-Z・数字・`.`・`_`・`-` だけで、英数字で始める。違うと install できず、validate が失敗にする。[仕様]
- 予約された marketplace 名（公式・コミュニティ・ディレクトリの名前、それらの別綴り、`inline`・`builtin`・`skills-dir`・`synced`・`claude-plugin-test`、`claudeai-` で始まる名前、JavaScript のオブジェクトが持つメンバー名、既に登録された GitHub の `<owner>-<repo>` の取得先フォルダ名）は使えない。公式・コミュニティの名前は、`github` か `git` の source が `github.com/anthropics/` のときだけ許される。[仕様]
- エントリのフィールドは、固有のもの（`marketplace:fields/plugins[].source`・`plugins[].strict`・`plugins[].relevance`・`plugins[].headers`・`plugins[].headersHelper` など）に加え、ディレクトリ掲載用を除くすべての `plugin.json` のフィールドを受け付ける。[仕様]

#### エントリと plugin.json の関係

- `plugin.json` が無いプラグインでは、エントリがマニフェストになる（`strict` に関係なく）。エントリの `hooks` はインラインのオブジェクトで書く（ファイルパスや配列はロード時にエラー。validate は通る）。[仕様]
- `plugin.json` があるとき、`strict` が `true`（既定）なら、エントリの `commands`・`agents`・`skills`・`outputStyles`・`themes` は `plugin.json` に追記され、`hooks` はイベントごとにエントリの matcher が置き換える。`strict: false` でエントリがこれらのどれかを宣言すると競合になり、プラグインは読み込まれない（`Plugin <name> has conflicting manifests`）。エントリの `mcpServers`・`lspServers`・`userConfig`・`channels` は `plugin.json` があると効かない。[仕様]
- `defaultEnabled` と表示用のフィールドは、エントリの値が `plugin.json` に優先する。`version` は `plugin.json` が優先する。[仕様]
- 取得前に `plugin.json` を読めるのは相対パスの source だけで、それ以外の source は、install まで利用者にエントリの値だけが見える。[仕様]

#### plugin source

- 型は `marketplace:source-types` の `plugin:*`（相対パス・`github`・`url`・`git-subdir`・`npm`・`archive`・`command`）。同じ型名の `url`・`github`・`npm` が marketplace source にもあり、意味が違う（marketplace の `url` は `marketplace.json` への直接のリンクで、plugin の `url` は clone する git リポジトリ）。[仕様]
- 相対パスの source は、marketplace のファイルを Claude Code が持つ場合（`github`・`git`・`file`・`directory`）だけ解決できる。`marketplace.json` の URL だけで追加した marketplace（`url`）では相対パスが解決できず、`settings` の source では拒否される。オブジェクトの source（`github`・`git-subdir` など）を使う。[仕様]
- `github`・`url`・`git-subdir` は `ref`（分岐かタグ）と `sha`（40文字の小文字のコミット）を取り、両方あれば `sha` をチェックアウトする。`archive` は `sha256`（64桁の16進）で固定できる。[仕様]
- `command` source は、利用者の機械でコマンドを実行してプラグインを得る。利用者が表示されたコマンドを承認する必要があり、Claude Code は承認されたコマンドだけを実行する。Claude Code は `command` source の依存を自動では install しない。[仕様]
- 取得元を取りまちがえやすい点: 相対パスに `..`・バックスラッシュ（macOS・Linux）は不可。`npm` の package に git アドレス・フォルダ・`file:`・`npm:` のエイリアスは不可。`archive` の URL は https で、loopback・link-local・クラウドメタデータのホストは不可。ダウンロードの上限は marketplace.json が5 MiB（10秒）、archive の zip が256 MiB（120秒、リダイレクト5回まで）。[仕様]

#### 版と更新

- プラグインの版は、source が `command` のもの以外では、`plugin.json` の `version`、次に marketplace エントリの `version`、どちらも無ければ source の種類で決まる（git の source はコミット SHA の先頭12文字、`archive` は SHA-256 の先頭12文字、`npm` や git でないローカルは `unknown`）。`command` では、出力のハッシュから導く。[仕様]
- 版が変わらない限り、利用者は更新を受け取らない。`version` を固定して新しいコミットを push しても届かない。リリースのたびに `version` を上げるか、`plugin.json` とエントリの両方で `version` を省いてコミット追従にする。両方に `version` を書くと `plugin.json` が黙って優先され、validate が不一致を警告する。[仕様]
- 自動更新は marketplace ごとの設定で、`marketplace.json` にその項目は無い。Anthropic の公式の marketplace と claude.ai から追加した marketplace は既定でオン、他の marketplace は既定でオフ。利用者が `/plugin` の Marketplaces で、または管理者が `extraKnownMarketplaces` の `autoUpdate` で切り替える。自動更新は、最初のメッセージの後、最大10分のランダムな遅延の後に走り、更新を実行中のセッションに反映するには `/reload-plugins` が要る。`headersHelper` を持つエントリは自動更新で飛ばされる。[仕様]
- 利用者は、`/plugin marketplace update <name>` か `claude plugin update <plugin>@<name>` で更新する。`name@marketplace` の install は先に marketplace を更新する。[仕様]
- 特定の版に留めるには、エントリの `ref` と `sha`、追加コマンドの `#<ref>`、`<plugin>--v<version>` のタグを使う。安定版と先行版は、別の `name` の marketplace を2つ置き、同じプラグインを異なる `ref` で指す。[仕様]
- 名前の変更・削除: プラグインの `name` は変えない。変えるときは `renames`（旧名から新名へ、削除したものは `null`）を足し、`forceRemoveDeletedPlugins` で利用者の機械から消せる。`renames` は追記だけの履歴として扱い、鎖は `plugins` の名前か `null` で終わらせる。[仕様]
- 版タグ: `claude plugin tag` が `<name>--v<version>` の注釈付きタグを作る（`plugin.json` とエントリの版が合い、作業ツリーが綺麗で、タグが無いことを確かめる）。他のプラグインの `dependencies` の制約はこのタグに対して解決される。[仕様]
- 古い Claude Code の利用者に合う版を残すには、`engines` を `plugin.json` に置き（エントリには置かない）、範囲外になった版より前の互換リリースを、最上位から5つ以内のタグに残す。[仕様]

#### 配布・アクセス

- ホストは GitHub・他の git ホスト・`marketplace.json` の URL・共有ファイルシステムのディレクトリのいずれか。`owner/repo` の省略形は常に github.com を指す。他の git ホストは完全な URL を渡す。プロジェクトで共有するには `claude plugin marketplace add <source> --scope project` で `.claude/settings.json` を書いてコミットする。[仕様]
- 非公開の git の marketplace は、利用者の機械の git の資格情報で複製される（SSH は `ssh-agent`、HTTPS は資格情報ヘルパー。プロンプトは出ない）。marketplace.json に git のトークンを持たせる項目は無い。git アカウントの無い利用者には、`archive`（HTTPS の zip）の source か公開リポジトリの `url`・`git-subdir` を使う。Git LFS の中身は取得されない。[仕様]
- 追加する形: `claude plugin marketplace add <source>`（`owner/repo`・`owner/repo#ref`・git の URL・`marketplace.json` の URL・ローカルのパス）。`--scope` は `user`（既定）・`project`・`local`、`--sparse` は git の sparse checkout、`--claudeai` は claude.ai の marketplace。`remove` は最後に宣言したスコープから消すとき、キャッシュを消してそこから install したプラグインを uninstall する。[仕様]

#### 提案（relevance）

- エントリの `relevance`（`marketplace:fields/plugins[].relevance`）に、`topic` と `signals` を書くと、セッションが信号に合ったとき Claude Code が、そのプラグインを提案する（スピナーのヒント・セッション開始時の通知・`/plugin` の Discover の先頭）。信号の照合はローカルで行われ、報告されない。自動では install せず、必ず利用者が確認する。[仕様]
- 提案は、管理者が marketplace を `pluginSuggestionMarketplaces` に載せたときだけ端末に出る。上限を超える値があると、エントリ全体が無効になり、利用者は install できない。[仕様]

#### 検証メッセージ

- `claude plugin validate <marketplace のルート>` は、JSON の構文・必須フィールド・名前の規則・`..` を含む相対 source・未知のフィールド（警告）・`engines` の範囲・`renames` の鎖・相対パスのプラグインの `plugin.json` を検査する。次は検査しない: 存在しない相対 source のディレクトリ・取得元（`github` の `repo` や `path`）の誤り・エントリの `hooks` がファイルパスのとき（これらは追加や install のときに失敗する）。[仕様]

## 4. 設計の指針

- 単体の設定で足りる間はプラグインにしない。プラグインは、配る・複数のプロジェクトに入れる・版を付けたいときの形で、配った瞬間に毎セッションのコンテキスト・プロセスの費用を負う。[仕様]
- 1つのプラグインに入れるコンポーネントは、同じ利用者が同時に要るものだけにする。使われない skill・agent の説明も毎ターンのコンテキストに入るため（自動で呼ばれる skill・agent・command）。[仕様]（まとめ方の基準は canon の規律で、公式の仕様ではない。）
- 手順・知識は skill、毎回必ず起きるべきことは hook、外部システムは MCP サーバー、言語の診断は LSP サーバーに分ける。プラグインはそれらの入れ物にすぎず、決定論が要る部分を指示文に書かない。[仕様]（選び方は `selection.md`。）
- 状態は `${CLAUDE_PLUGIN_ROOT}` でなく `${CLAUDE_PLUGIN_DATA}` に置く。ルートは更新のたびに変わる。依存パッケージは、自動で入る条件（`package.json` とロックファイル）を満たすか、`${CLAUDE_PLUGIN_DATA}` に hook で入れる。[仕様]
- 秘密・トークンは `userConfig` に `sensitive: true` で宣言し、skill・agent の本文には書かない（`sensitive` の値は本文に置換されない）。shell 形式の hook には `${user_config.*}` を書かず、環境変数か exec 形式の `args` で渡す。[仕様]
- プラグインの名前は一度決めたら変えない（利用者の install・設定が名前に紐づくため）。表示名を変えたいときは `displayName` を使う。[仕様]
- 依存するプラグインには、検証した範囲のバージョン制約を付け、制約を満たすタグを依存先に打ってもらう。制約が無いと、依存先の更新があなたのプラグインを壊す。[仕様]
- 評価（`claude plugin eval`）で、プラグインが Claude の振る舞いを意図どおりに変えるかを確かめる。ロードできることと効くことは別である。[仕様] [知見]
  > "Create evaluations BEFORE writing extensive documentation."
- 配布先が claude.ai や Cowork を含むなら、`bin/` を持たせず、ローカルの stdio の MCP サーバーでなくリモート（https）のサーバーを使う。claude.ai と Cowork で読み込まれる成分は Claude Code と違う。[仕様]

### marketplace

- marketplace に載せる前に、プラグインを単体で `claude plugin validate --strict` し、ローカルの marketplace から install して読み込めることを確かめる。[仕様]
- 同じリポジトリに複数のプラグインを載せるなら、各プラグインを marketplace のルートのサブディレクトリ（`./plugins/<name>`）に置く。プラグインがルートにあると、1つの `SKILL.md` や設定が、サブモジュールを全部取得させる原因になりうる。[仕様]
- エントリの `name` は、プラグインの `plugin.json` の `name` と同じにする。違うと、マニフェスト名で install する利用者が「見つからない」と言われる。[仕様]
- marketplace の `name` は、他の作者が選びにくい名前にする。重なると同じ名前を同時に登録できない。[仕様]
- 版は、リリースごとに `version` を上げるか、省いてコミットに追従させるかのどちらかに決める。迷ったら `plugin.json` だけに `version` を置く。[仕様]
- 取得元は信頼できるものに固定する。公開するリポジトリ・`archive` では、`sha`・`sha256` で固定すると、取得先が変わっても別の内容が入らない。[仕様]（固定を勧めるのは、安全側へ倒す canon の規律で、公式は固定の方法を示すだけである。）
- 公式のプラグインのうち、claude.ai・Cowork 向けのものは、`bin/` を持たず、リモート MCP を使う。組織の同期では、プラグインの source も受け付ける型が限られる。[仕様]
- プラグインの提案（relevance）は、利用者の作業に確かに関係する信号だけに絞る。`cwd` は唯一、セッション開始時に照合できる。[仕様]

## 5. 生成の規約

最小のプラグイン（skill 1つ）:

```text
my-plugin/
├── .claude-plugin/
│   └── plugin.json
└── skills/
    └── hello/
        └── SKILL.md
```

```json
{
  "name": "my-plugin",
  "description": "このプラグインが提供するものの短い説明",
  "version": "1.0.0",
  "author": { "name": "作者名" }
}
```

- 書く場所と手順（canon の規律で、公式の仕様ではない）: `plugin.json` は `.claude-plugin/` に置き、他のコンポーネントはプラグインのルートに置く。標準の配置（`plugin-manifest:components`）に置けるものは manifest にパスを書かない。パスを書くときは `./` で始め、`${CLAUDE_PLUGIN_ROOT}` は hook・MCP・LSP の設定の中だけで使う。
- 既定の場所を置き換えるキー（`commands` など）を使うときは、既定のディレクトリも一緒に列挙するか、既定のフォルダの中のパスを指す。さもないと既定のフォルダは無視され、`claude plugin list` と `/plugin` に警告が出る。[仕様]
- hook は `hooks/hooks.json` に `"hooks"` で包んで書く。MCP サーバーは `.mcp.json`、LSP サーバーは `.lsp.json`（ラッパー無し）に書く。MCP のツール名を matcher に書くときは `mcp__plugin_<plugin>_<server>__<tool>` の形にする。[仕様]
- `skills/<name>/SKILL.md` の frontmatter は `frontmatter:skill`、`agents/*.md` は `frontmatter:plugin-agent`、出力スタイルは `output-styles.md` に従う。[仕様]
- 生成したら、プラグインのディレクトリで `claude plugin validate . --strict` を実行して終了コード `0` を確かめ、`claude --plugin-dir .` で読み込んで `/plugin` の Errors タブが空であることを確かめる。[仕様]

### marketplace

最小の marketplace:

```text
my-marketplace/
├── .claude-plugin/
│   └── marketplace.json
└── plugins/
    └── my-first-plugin/
        ├── .claude-plugin/
        │   └── plugin.json
        └── skills/
```

```json
{
  "name": "my-marketplace",
  "description": "チーム向けのプラグイン",
  "owner": { "name": "管理者名" },
  "plugins": [
    {
      "name": "my-first-plugin",
      "source": "./plugins/my-first-plugin",
      "description": "プラグインの説明"
    }
  ]
}
```

- `.claude-plugin/marketplace.json` を marketplace のルートに置き、相対パスの `source` はルートから `./` で始める。リポジトリ全体が1つのプラグインなら `"source": "./"` と書く。[仕様]
- プラグインのリポジトリ自体を marketplace にするときは、同じ `.claude-plugin/` に `marketplace.json` を置き、エントリの `name` を `plugin.json` の `name` と同じにして `"source": "./"` を指す。[仕様]
- 外のリポジトリのプラグインは `{ "source": "github", "repo": "owner/repo" }` や `{ "source": "git-subdir", "url": "owner/repo", "path": "tools/x" }` で指す。`ref`・`sha` は必要なときだけ付ける。[仕様]
- 書いたら、marketplace のルートで `claude plugin validate .` を実行し、`claude plugin marketplace add ./<path>` と `claude plugin install <plugin>@<marketplace>` で install して、`claude plugin list` に `enabled` で出ることを確かめる。[仕様]
- 利用者向けの手順（canon の規律で、公式の仕様ではない）: README に、marketplace の追加と install の2行（`claude plugin marketplace add <source>`・`claude plugin install <plugin>@<marketplace>`）を書く。`claude plugin validate` は、README にこの行が無いと助言（Advice）を出す（判定には影響しない）。

## 6. 検証ルール

- **V-plugins-01**: `.claude-plugin/plugin.json` は JSON として解析でき、トップレベルが JSON object である。[仕様]
- **V-plugins-02**: `plugin.json` の `name` は空でなく、空白・`@`・`:`・パス区切り・制御文字を含まず、kebab-case で、`plugin-manifest:fields/name` の予約の規則（`claude-` などの接頭辞・予約語）に当たらない。[仕様]
- **V-plugins-03**: `.claude-plugin/` の直下にあるのは `plugin.json`（と、marketplace のルートでは `marketplace.json`）だけで、skills・commands・agents・hooks などのコンポーネントを置かない。[仕様]
- **V-plugins-04**: `plugin.json` の最上位キーは `plugin-manifest:fields` のいずれかの `id`（`experimental.*` は `experimental` の下のキー）と一致する。[仕様]
- **V-plugins-05**: `plugin.json` が宣言するコンポーネントのパス（`plugin-manifest:fields` の `skills`・`commands`・`agents`・`hooks`・`mcpServers`・`lspServers`・`outputStyles`・`workflows`・`experimental.themes`・`experimental.monitors` の値）は、`./` で始まり（`skills` の `"."` と `mcpServers` の https の bundle URL を除く）、`..` を含まず、プラグインのルートの内側に実在する。[仕様]
- **V-plugins-06**: `agents` の各要素は `.md` ファイルで（ディレクトリでない）、`skills` の各要素はディレクトリである。`mcpServers` の bundle のパス・URL は `.mcpb` か `.dxt` で終わる。[仕様]
- **V-plugins-07**: `commands` をオブジェクトで書くとき、各値は `source` と `content` のどちらか1つだけを持つ。[仕様]
- **V-plugins-08**: `userConfig` のキーは英数字と下線で、数字で始まらない。各オプションは `type`（`string`・`number`・`boolean`・`directory`・`file`）・`title`・`description` を持ち、`plugin-manifest:fields/userConfig` の `sub_fields` にないキーを持たない。`options` は `multiple`・`sensitive` でない `string` にだけ付き、各要素は1〜64文字である。[仕様]
- **V-plugins-09**: `lspServers`（と `.lsp.json`）の各設定は `command` と、1件以上の `extensionToLanguage`（キーは `.` で始まる）を持ち、`plugin-manifest:fields/lspServers` の `sub_fields` にないキーを持たない。`.lsp.json` はサーバー名を最上位に置き、ラッパーで包まない。[仕様]
- **V-plugins-10**: `experimental.monitors`（と `monitors/monitors.json`）の各エントリは `name`・`command`・`description` を持ち、`when` は `always` か `on-skill-invoke:<skill>` の形で、`command` に `${user_config.` を含まない。[仕様]
- **V-plugins-11**: `channels` の各エントリは `server` を持ち、その値は同じプラグインの `mcpServers`（`.mcp.json` を含む）のキーに実在する。[仕様]
- **V-plugins-12**: `hooks/hooks.json` と、manifest の `hooks` が指す `.json` ファイルは、最上位の `"hooks"` キーで包まれ、その下のキーは `hook-events:events` の `id` である。manifest にインラインで書く場合は包まず、イベント名のキーを直接置く。[仕様]
- **V-plugins-13**: shell 形式の hook の `command` と monitor の `command` と MCP の `headersHelper` に `${user_config.` を書かない。shell 形式の `command` で `${CLAUDE_PLUGIN_ROOT}` を使うなら二重引用符で囲む。[仕様]
- **V-plugins-14**: `agents/**/*.md` の frontmatter に、`frontmatter:plugin-agent` の `supported` が `false` のキー（`permissionMode`・`hooks`・`mcpServers`・`initialPrompt`）を書かない。`isolation` は `worktree` だけである。[仕様]
- **V-plugins-15**: プラグインのルートに `CLAUDE.md` を置かない（読み込まれず、validate が警告する）。[仕様]
- **V-plugins-16**: `dependencies` の各要素は、文字列（`name` か `name@marketplace`）か、`name` を持つオブジェクトである。オブジェクトの `version` は semver の範囲で、`marketplace` は文字列である。[仕様]
- **V-plugins-17**: `engines` はオブジェクトで、`claude-code` の値は semver の範囲（`>=2.1.0` の形）である。[仕様]
- **V-plugins-18**: `plugin.json` の `homepage` は URL として解析できる。ディレクトリ掲載用の `icon`・`documentationUrl`・`supportUrl`・`privacyPolicyUrl`・`termsOfServiceUrl` は `plugin.json` にだけ書き、marketplace のエントリには書かない。[仕様]
- **V-plugins-19**: プラグインのディレクトリで `claude plugin validate <path> --strict` が終了コード `0` を返す。[仕様]
- **V-plugins-20**: hook の matcher がプラグイン自身の MCP ツールを指すときは、`mcp__plugin_<plugin>_<server>__<tool>` の完全な名前になる（サーバー名だけの matcher を書かない）。[仕様]

- **V-plugins-21**: `.claude-plugin/marketplace.json` は JSON として解析でき、トップレベルが JSON object で、`marketplace:fields/name`・`marketplace:fields/owner`・`marketplace:fields/plugins` を持つ。`owner.name` は空でない。[仕様]
- **V-plugins-22**: `marketplace.json` の `name` は英数字・`.`・`_`・`-` で英数字から始まり、`..` を含まない。`marketplace:fields/name` の `reserved_names`（公式・コミュニティ・ディレクトリの名前、Claude Code が内部で使う名前、JavaScript のオブジェクトのメンバー名）のどれでもなく、`reserved_prefix`（`claudeai-`）で始まらない。[仕様]
- **V-plugins-23**: 各エントリは `name` と `source` を持つ。`name` は英数字・`.`・`_`・`-` で英数字から始まり、marketplace の中で重複しない。[仕様]
- **V-plugins-24**: 各エントリの `source` は、`./` で始まる相対パス（`.` と `metadata.pluginRoot` の下の素の名前を除く）か、`source` キーが `marketplace:source-types` の `plugin:*` のいずれかの型を指すオブジェクトである。相対パスは `..` を含まず、marketplace のルートの内側に実在する。[仕様]
- **V-plugins-25**: `github` の source は `repo` を持つ。`sha` は40文字の小文字の16進、`archive` の `sha256` は64桁の16進、`archive` の `url` は `https://` である。`command` の `timeout` は1〜600の整数で、`mode` は `copy` か `link` である。`npm` の `package` は git アドレス・フォルダ・`file:`・`npm:` でない。[仕様]
- **V-plugins-26**: `plugin.json` を持つ相対パスのプラグインのエントリは、`strict: false` のとき `commands`・`agents`・`skills`・`hooks`・`outputStyles`・`themes` を宣言しない。エントリの `hooks` はファイルパスや配列でなく、イベント名をキーにしたオブジェクトである。[仕様]
- **V-plugins-27**: `headers` と `headersHelper` は `archive` の source のエントリにだけ付く。`headersHelper` を付けるエントリは `"strict": false` である。[仕様]
- **V-plugins-28**: `renames` の各鎖は、`plugins` のプラグインの `name` か `null` で終わる。有効なプラグイン名でない値を指さない。[仕様]
- **V-plugins-29**: エントリの `engines` はオブジェクトで、`claude-code` の値は semver の範囲である。[仕様]
- **V-plugins-30**: エントリの `relevance` はオブジェクトで、`topic` は64文字以内、`signals` は `marketplace:fields/plugins[].relevance` の `sub_fields` の上限（各信号の件数と文字数）を超えない。[仕様]
- **V-plugins-31**: 相対パスのプラグインでは、エントリの `name` はそのプラグインの `plugin.json` の `name` と同じである。`version` を、エントリと `plugin.json` の両方に書かない。[仕様]
- **V-plugins-32**: 他の marketplace を指す `dependencies` の要素（`marketplace` を持つもの）は、その marketplace の名前が、ルートの `allowCrossMarketplaceDependenciesOn` に含まれる。[仕様]
- **V-plugins-33**: marketplace のルートで `claude plugin validate <path> --strict` が終了コード `0` を返す。[仕様]
- **V-plugins-34**: 他のプラグインがバージョン制約で依存するプラグインの各リリースには、タグ `<plugin-name>--v<version>` があり、`<version>` は、そのコミットの `plugin.json` の `version` と一致する。[仕様]

## 7. 品質基準

- **Q-plugins-01**: プラグインにする理由（配る・複数のプロジェクトに入れる・版を付ける）があるか。1つのプロジェクトか自分だけで使う設定なら単体の配置を勧める。[仕様]
- **Q-plugins-02**: 1つのプラグインのコンポーネントが、同時に要る単位にまとまっているか。毎ターンのコンテキストに説明が入る自動呼び出しの skill・agent・command が多すぎないか。[仕様]（まとまりの基準は canon の規律）
- **Q-plugins-03**: 決定論が要る規則を skill や agent の指示文に書かず、hook にしているか。指示を載せるつもりで `CLAUDE.md` をプラグインのルートに置いていないか。[仕様]
- **Q-plugins-04**: 状態・キャッシュ・依存を `${CLAUDE_PLUGIN_DATA}` に置き、`${CLAUDE_PLUGIN_ROOT}` に書いていないか。ルートの外のファイル（`../`）に依存していないか（marketplace 経由ではキャッシュに複製されるため見つからない）。[仕様]
- **Q-plugins-05**: 秘密の値を `userConfig` の `sensitive: true` で受け、本文・設定ファイルに直書きしていないか。[仕様]
- **Q-plugins-06**: `name` が恒久的な識別子として選ばれているか（kebab-case。表示名は `displayName`）。後から変えると既存の利用者の install が失われる。[仕様]
- **Q-plugins-07**: 依存するプラグインに、検証したバージョン範囲の制約が付いているか。制約が広すぎて依存先の更新で壊れないか。[仕様]
- **Q-plugins-08**: 言語サーバーのプラグインで、バイナリを利用者が別に入れる前提（`PATH` にあること）が README などに書かれ、公式のプラグインが既にその言語を覆っていないか確かめられているか。[仕様] [知見]
  > "Avoid assuming tools are installed"
- **Q-plugins-09**: claude.ai・Cowork へも届ける設計なら、`bin/` を持たず、リモート MCP を使い、そこで読み込まれる成分の違いを踏まえているか。[仕様]
- **Q-plugins-10**: プラグインの内容を段階的に開示する形（概要は短く、詳細は参照先に置く）になっているか。プラグインに入れる skill の本文が最初から全部コンテキストに入る作りになっていないか。[知見]
  > "Claude loads information in stages as needed, rather than consuming context upfront."
- **Q-plugins-11**: `claude plugin eval` などの評価ケースで、プラグインが振る舞いを変えることを確かめているか。[仕様] [知見]

- **Q-plugins-12**: marketplace を作る理由（選んだ利用者に名前で install させ、更新を届ける）があるか。1つのプラグインを数人に渡すだけなら、marketplace なしの共有で足りないか。[仕様]
- **Q-plugins-13**: 版の戦略（`version` を上げるか、省いてコミットに追従させるか）が1つに決まっていて、`plugin.json` とエントリで二重に書かれていないか。[仕様]
- **Q-plugins-14**: プラグインの `name` が恒久的か。変更・削除の必要が出たとき、`renames` で利用者を移せるか。[仕様]
- **Q-plugins-15**: 取得元の固定（`sha`・`sha256`）と、利用者に求める承認（`command` の source・`headersHelper`）が、利用者に説明できるものか。[仕様]（固定の勧めは canon の規律）
- **Q-plugins-16**: 非公開の marketplace のアクセスが、利用者の機械の git の資格情報で成り立つか。git アカウントの無い利用者に届ける経路（`archive`・共有ディレクトリ）が要るか。[仕様]
- **Q-plugins-17**: 配布先に claude.ai・Cowork を含むなら、`bin/` やローカルの stdio の MCP サーバーに頼っていないか。[仕様]
- **Q-plugins-18**: 提案の信号（relevance）が、そのプラグインが本当に役に立つ作業だけに合うか。広すぎる信号で無関係なセッションに提案していないか。[仕様]
- **Q-plugins-19**: 利用者の追加・install 手順が README などに書かれているか（validate の助言が出ていないか）。[仕様]
- **Q-plugins-20**: `marketplace.json` の URL だけで配る marketplace（`url` の marketplace source）のエントリが、相対パスの `source` を持たず、オブジェクトの source（`github`・`git-subdir` など）を使っているか。[仕様]

## 8. 出典

spec:

- https://code.claude.com/docs/en/plugins/overview.md
- https://code.claude.com/docs/en/plugins/install.md
- https://code.claude.com/docs/en/plugins/code-intelligence.md
- https://code.claude.com/docs/en/plugins/create.md
- https://code.claude.com/docs/en/plugins/components.md
- https://code.claude.com/docs/en/plugins/dependencies.md
- https://code.claude.com/docs/en/plugins/loading.md
- https://code.claude.com/docs/en/plugins/manifest-reference.md
- https://code.claude.com/docs/en/plugins/cli-reference.md
- https://code.claude.com/docs/en/sub-agents.md
- https://code.claude.com/docs/en/plugins/marketplace-reference.md
- https://code.claude.com/docs/en/plugins/create-marketplace.md
- https://code.claude.com/docs/en/plugins/host-marketplace.md
- https://code.claude.com/docs/en/plugins/publish.md
- https://code.claude.com/docs/en/plugins/relevance.md

insight:

- https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices.md
- https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview.md
