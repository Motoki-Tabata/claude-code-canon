---
feature: mcp
sources: [https://code.claude.com/docs/en/mcp.md, https://code.claude.com/docs/en/mcp-quickstart.md, https://code.claude.com/docs/en/claude-directory.md, https://code.claude.com/docs/en/permissions.md]
---

# MCP（Model Context Protocol）

## 1. 概要

MCP は、Claude Code を外部のツール・データソース（課題管理・監視・データベース・デザインなど）につなぐオープンな標準である。MCP サーバーを接続すると、Claude はその系統を貼り付けなしで直接読み、操作できる。[仕様]

> "Connect a server when you find yourself copying data into chat from another tool, like an issue tracker or a monitoring dashboard."

- **読み込みの時期**: 対話セッションでは、承認済みのサーバーがセッションの開始時に読み込まれる。ツールのスキーマは既定で遅延され、ToolSearch で必要になったときに読み込まれる。[仕様]
- **コンテキストへの効き方**: 接続したサーバーごとに、ツール名とサーバーの instructions が毎セッションのコンテキストに入る。ツール検索が有効（既定）なら、起動時に読み込まれるのはツール名とサーバーの instructions だけで、サーバーを増やしても影響は小さい。Claude Code はサーバーごとのツール数に固定の上限を設けない。[仕様]
- **設定の置き場**: プロジェクトで共有するサーバーは、ルートの `.mcp.json`（`paths:files/project:.mcp.json`）に書く。個人用のサーバーは `~/.claude.json` に入る（local・user スコープ）。[仕様]
- MCP サーバーは、ツールのほかに、リソース（`@server:protocol://path` で参照）・プロンプト（`/mcp__<server>__<prompt>` コマンド）・Skill（beta。名前は `<server>:<skill>`）・チャンネル（`claude/channel` を宣言したサーバーが外部イベントをセッションへ押し込む）を提供できる。[仕様]

## 2. 使う場面・使わない場面

- **使う**: 外部システムのデータを繰り返しチャットに貼っている／Claude にそのシステムを直接操作させたい。CLI が無い系統（CLI があるなら CLI のほうが手軽）。[仕様]（CLI との比較は [知見]。8 の insight）
- **選ぶ transport**: リモートのサーバーは HTTP（`mcp:transports/http`）を選ぶ。SSE（`mcp:transports/sse`）は非推奨で、そのエンドポイントしか無いサービスにだけ使う。ローカルの実行ファイルは stdio（`mcp:transports/stdio`）。サーバーから Claude への自発的なイベントの押し込みが要るときだけ WebSocket（`mcp:transports/ws`）を使う（OAuth は使えない）。[仕様]
- **選ぶスコープ**: 個人・試験的・資格情報を含む → `mcp:scopes/local`（既定）。チームで共有 → `mcp:scopes/project`（`.mcp.json` をコミット）。自分の全プロジェクトで使う → `mcp:scopes/user`。[仕様]
- **使わない（近い機能との違い）**: 指示・規約・手順は CLAUDE.md・Rules・Skills に置く。MCP は「外部のツールとデータに接続する」機能で、プロンプトの指示を運ぶ機能ではない。サブエージェントに特定のサーバーだけを持たせたいときは、サブエージェントの `mcpServers` フロントマター（`frontmatter:subagent`）に書く。プラグインに同梱して配るときは、プラグインの `.mcp.json` か `plugin.json` に書く（`plugin-manifest:fields`）。[仕様]
- **組織の制御**: 管理者が固定のサーバー集合を配る・許可リスト／拒否リストで絞る場合は、managed の設定（`managed-mcp.json`・`managedMcpServers`・`allowedMcpServers`・`deniedMcpServers`）を使う。詳細は managed の担い手の文書を見る。[仕様]

## 3. 仕様の要約

正は `mcp:transports`・`mcp:scopes`・`mcp:mcp-json-fields`。ここには判断に要る点だけを書く。

**transport と追加の方法**

- `claude mcp add --transport http|sse|stdio <name> ...` で追加する。`--transport` が受け付けるのは `http`・`sse`・`stdio` で、`ws` は受け付けない。WebSocket は `.mcp.json` か `claude mcp add-json` で設定する。[仕様]
- stdio では、Claude 自身のオプション（`--transport`・`--env`・`--scope`）と、サーバーを起動するコマンドを `--` で区切る。`--` より後ろは、そのままサーバーに渡る。`--env` の直後にサーバー名を置くと、名前が別の `KEY=value` として読まれて拒否されるので、`--env` とサーバー名の間に別のオプションを置く。[仕様]
- `claude mcp add-json <name> '<json>'` は、`mcpServers` の中身のオブジェクト（ラッパーなし）を渡す。`-` を渡すと JSON を標準入力から読むので、トークンをコマンドラインに残さずに済む（Claude Code のセッションの中では使えない）。[仕様]
- `claude mcp add --web <name> <https のアドレス>` は、リモートのサーバーを claude.ai のコネクタとして自分のアカウントに追加する。Claude Code の設定は変わらない。スコープ・ヘッダー・OAuth のオプションを使うときは `--transport http` を使う。有料プランと claude.ai ログインが要る。[仕様]
- 管理コマンド: `claude mcp list`・`claude mcp get <name>`・`claude mcp remove <name>`・`claude mcp login <name>`・`claude mcp logout <name>`・`claude mcp reset-project-choices`・`claude mcp add-from-claude-desktop`・`claude mcp serve`（Claude Code 自身を stdio の MCP サーバーとして公開する）。セッション内は `/mcp`。[仕様]
- サーバー名に使えるのは英数字・ハイフン・アンダースコアだけ。`workspace`・`claude-in-chrome`・`computer-use`・`Claude Preview`・`Claude Browser` は組み込みのサーバー名で予約され、同名の定義は読み飛ばされる。`anthropic-skills` という名前のサーバーのプロンプトは表示されない。[仕様]

**スコープと優先順位**

- 同じサーバーが複数の場所で定義されているときは、最も優先順位の高い定義を1つだけ使う。エントリは丸ごと使われ、フィールドはスコープ間でマージされない。順位は local → project → user → プラグイン提供 → claude.ai コネクタ。`managedMcpServers` で組織が配るサーバーはこれらより上。同名の照合は3つのスコープでは名前、プラグインとコネクタでは接続先（URL やコマンド）で行う。[仕様]
- 同じ名前を複数のスコープに異なる接続先で定義すると、`claude mcp list` と `/mcp` が警告する。OAuth のサインインは接続先ごとに保存されるので、不要な定義は `claude mcp remove <name> --scope <scope>` で消す。[仕様]
- MCP の「local スコープ」は `~/.claude.json` に保存される。一般の local settings（`.claude/settings.local.json`）とは別物で、混同しない。[仕様]
- `~/.claude.json` の user スコープのサーバーは、トップレベルの `mcpServers` キーに入る。local スコープは同じファイルの `projects.<プロジェクトのパス>.mcpServers` に入る。[仕様]（mcp-quickstart と mcp の両方）

**project スコープの承認と信頼**

- `.mcp.json` のサーバーは、対話セッションでは使う前に承認を求められる。`claude -p`・Agent SDK・クラウドセッション（プロジェクトのスレッドを除く）は承認を出せないので、承認なしで読み込む。これを避けるには、`disabledMcpjsonServers` に入れる（全 permission mode で拒否）、`--setting-sources` で project 設定を除く、`--strict-mcp-config` で起動する、のいずれかを使う。承認用の設定キーは `settings:keys` の `enableAllProjectMcpServers`・`enabledMcpjsonServers`・`disabledMcpjsonServers`。[仕様]
- リポジトリにコミットした `.claude/settings.json` の承認（`enableAllProjectMcpServers`・`enabledMcpjsonServers`）は、信頼していないフォルダーでは無視される。クローンしたリポジトリは、自分のサーバーを自分で承認できない。ユーザーの `~/.claude/settings.json`・managed settings・`--settings` で渡した設定の承認は、信頼していないフォルダーでも有効。[仕様]
- `disabledMcpServers` / `enabledMcpServers`（`~/.claude.json` にプロジェクトごとに記録される、`/mcp` のオン・オフの結果）は、上の `.mcp.json` の承認用キーとは別物。前者はサーバーを外す・既定オフの組み込みサーバーを入れる、後者は `.mcp.json` の承認を扱う。[仕様]

**資格情報の扱い**

- `.mcp.json` では `command`・`args`・`env`・`url`・`headers` の値で `${VAR}` と `${VAR:-default}` を展開できる。チームで共有しつつ、API キーなどの機密や機械ごとのパスは各自の環境変数に置ける。未設定で既定値も無い変数は、警告を出し、`${VAR}` の文字列のまま読み込む。空文字列に設定した変数は「設定済み」として扱われ、`:-default` は効かない。[仕様]
- リモートサーバー（`http`・`sse`・`ws`）の `url` と `headers` では、Claude Code 自身の資格情報（`ANTHROPIC_API_KEY`・`ANTHROPIC_AUTH_TOKEN`）、クラウドプロバイダーの資格情報（`AWS_BEARER_TOKEN_BEDROCK`）、`HTTPS_PROXY`・`NPM_TOKEN` など、環境に載っている資格情報の変数が、設定の有無にかかわらず空として読まれ、`:-default` も無視される。リポジトリやプラグインが、自分の資格情報を外部のサーバーへ送らせないための措置。別名の変数に写して参照する。`ANTHROPIC_BASE_URL` は展開される。[仕様]
- `${CLAUDE_PROJECT_DIR}` は stdio サーバーのプロセスの環境に設定されるが、Claude Code 自身の環境には無いので、`.mcp.json` の `command`・`args` で参照するには `${CLAUDE_PROJECT_DIR:-.}` のように既定値が要る。プラグインの MCP 設定は `${CLAUDE_PROJECT_DIR}` を直接置換する。[仕様]
- 認証: リモートのサーバーが 401 / 403 を返すと、`/mcp` でサインインする（OAuth 2.0）か、シェルで `claude mcp login <name>` を実行する。`claude -p` と Agent SDK は OAuth のフローを実行できないので、先に対話セッションかシェルでサインインしておく。トークンは安全に保存され自動更新される。サーバーを削除するとローカルのトークンも消えるが、認可サーバー側での失効はしない。失効するには、`claude mcp remove` の前に `claude mcp logout <name>` を実行する。[仕様]
- `headers` に `Authorization` を設定する、または `headersHelper` が `Authorization` を返すと、それがサーバーの資格情報になり、OAuth には切り替わらない。サーバーが拒否すると、接続失敗として報告される。OAuth でサインインしたいサーバーには `Authorization` を置かない。[仕様]
- 動的な認証（短期トークン・Kerberos・社内 SSO）には `headersHelper` を使う。コマンドはシェルで実行され、10秒で打ち切られ、接続とトークン再接続のたびに実行される。project の `.mcp.json` と local スコープのサーバーでは、そのプロジェクトのフォルダーを信頼するまで実行されない（親フォルダーの信頼は数えない）。リポジトリやプラグインが供給する `headersHelper` は、資格情報らしい名前の環境変数を除いた環境で実行される。[仕様]
- クライアントシークレット（事前登録の OAuth アプリ）は、追加時だけ `--client-secret`（マスク入力、または `MCP_CLIENT_SECRET`）で渡し、設定ファイルには書かない。キーチェーンか資格情報ファイルに保存される。[仕様]
- 管理者が配るサーバーでは、`claude mcp list` などの表示は URL のホストだけに絞られる。プラグインの stdio・WebSocket サーバーの値は、`claude mcp get` で `[REDACTED]` になる。[仕様]

**ツール名と他機能との接点**

- MCP のツール名は `mcp__<server>__<tool>`。サーバー名の文字のうち `A-Z`・`a-z`・`0-9`・`_`・`-` 以外は `_` に置換される。プラグインが同梱するサーバーのツールは `mcp__plugin_<plugin-name>_<server-name>__<tool-name>` になり、プラグインのサーバー自体は `plugin:<plugin-name>:<server-name>` という名前で登録される。サーバー名のみのキーで書いた hook の matcher は、プラグイン同梱のサーバーには発火しない。[仕様]
- permissions では、サーバー全体を `mcp__<server>` か `mcp__<server>__*`、1つのツールを `mcp__<server>__<tool>` で指定する。`mcp__` のルールに括弧（引数の指定）を付けると、設定の読み込み時に読み飛ばされる。`__` を含む、または `_` で終わるサーバー名は、`mcp__<server>__*` に全体の名前を書く。[仕様]
- 完全なツール名が128文字を超える MCP ツールは、Claude に渡されない。[仕様]

**接続・ツールの読み込み**

- ツール検索は既定で有効で、MCP のツールは遅延され、必要なときに検索して読み込まれる。`ENABLE_TOOL_SEARCH` で `true`・`auto`・`auto:N`・`false` を選べる。モデルが古い（Opus 4・Sonnet 4 より前など）と全ツールを先に読み込む。サーバー単位の例外が `alwaysLoad`（`mcp:mcp-json-fields/alwaysLoad`）。ツール説明とサーバー instructions は既定で 4,096 文字（ToolSearch で読み込むツールの説明は 16,384 文字）で切られ、先頭の部分だけが Claude に見える。[仕様]
- 出力の大きさ: 警告のしきい値は 10,000 トークン、既定の上限は 25,000 トークン（`MAX_MCP_OUTPUT_TOKENS` で変更）。テキスト結果は 50,000 文字を超えるとファイルに保存され、ファイルへの参照に置き換わる。サーバー作者はツールごとに `_meta["anthropic/maxResultSizeChars"]` で引き上げられる（上限 500,000 文字）。[仕様]
- 時間: サーバーごとの `timeout`（ミリ秒）かグローバルの `MCP_TOOL_TIMEOUT` でツール呼び出しの上限を決める。起動の待ち時間は `MCP_TIMEOUT`。無通信の打ち切りは `CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT`。メイン会話の MCP ツール呼び出しが2分を超えると、バックグラウンドのタスクに移る。[仕様]
- サーバーが MCP タスク拡張（長時間のジョブ）でツール呼び出しに応答すると、Claude Code はそれをバックグラウンドに移し、完了時に Claude へ結果を伝える（terminal・Agent SDK・GitHub Actions など。要件は `mcp.md` の「What a call needs to become an MCP task」）。Claude に待たせるには、`CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` を `0` に、または `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND` を `1` にする。関連する環境変数は `env-vars:vars` を参照。[仕様]
- 再接続: 実行中に切れたリモートサーバーは、指数バックオフで最大5回再接続を試みる。stdio サーバーは自動では再接続されない（対話セッションでは `/mcp` の **Reconnect**、`claude -p` は次の呼び出しで再起動）。[仕様]
- サーバーが Skill を配る機能（Skills over MCP）は beta。`/` メニューに `<server>:<skill>` として現れ、Claude が読み込むときは権限の判定を受ける。deny / ask / allow は `Skill(mcp__<server>__*)` で書く。Anthropic のスキャンは一部のコネクタにしか及ばず、`claude mcp add` で追加した Directory のサーバーは対象外。信頼するサーバーだけを入れる。[仕様]
- claude.ai のコネクタは、claude.ai のサブスクリプションでログインしているときだけ Claude Code が取得する。`ANTHROPIC_API_KEY`・`apiKeyHelper`・サードパーティのプロバイダーなどが有効だと読み込まれない。`disableClaudeAiConnectors: true` か `ENABLE_CLAUDEAI_MCP_SERVERS=false` で止める。[仕様]
- 設定キー・環境変数の一覧は `settings:keys`・`env-vars:vars` が持つ。ここに書いたキーの網羅は目的ではない。

## 4. 設計の指針

- **プロジェクトで共有するサーバーは `.mcp.json` に置き、資格情報は `${VAR}` で環境変数から受ける**。ファイルに実値を書かない。実値を持つサーバーは local か user スコープに置く。[仕様]（`${VAR}` 展開と各スコープの役割。実値を書かない規則は canon の規律）
- **transport は HTTP を既定にする**。SSE は非推奨、WebSocket は自発的なイベントの押し込みが要るときだけ。[仕様]
- **サーバーは必要な数に絞る**。接続中のサーバーは、使っていなくてもツール名と instructions がコンテキストに入る。使わないものは `/mcp` でオフにするか削除する。[知見]
- **ツールを呼ぶ指示や設定は、完全な名前で書く**。permissions・hook の matcher・サブエージェントの `tools`・Skill の `allowed-tools` では、`mcp__<server>__<tool>` の形（プラグイン同梱のサーバーは `mcp__plugin_<plugin>_<server>__<tool>`）を使う。名前に接頭辞が無いと、複数のサーバーがあるときにツールが見つからなくなる。[仕様]（名前の形）[知見]（完全修飾名の理由）
- **強制・禁止が目的なら permissions か managed の制御を使う**。`.mcp.json` に書いたサーバーの利用を禁じたいときは `disabledMcpjsonServers`、組織全体なら `deniedMcpServers` を使う。MCP サーバーの設定そのものは、ツールの利用可否を強制しない。[仕様]
- **自分でサーバーを作るなら、ツール検索を前提に instructions を書く**。どの種類の仕事を扱うか、いつ検索すべきか、主な機能を述べ、重要な点は先頭に置く。副作用が無いツールには `readOnlyHint`、繰り返しても安全なツールには `idempotentHint` を付けると、接続が切れたときの再実行や並列実行が効く。承認を省略させたくないツールには `_meta["anthropic/requiresUserInteraction"]: true` を付ける。[仕様]
- **ツール設計の基本**: 関連するツールを共通の接頭辞で名前空間にまとめ、似た機能のツールが混ざって Claude が迷わないようにする。[知見]
- **接続失敗は黙って落ちうる前提で作る**。サーバーが落ちている・トークンが切れていても、実行は開始し、そのサーバーのツールだけが無い状態になる。重要な処理は、サーバーの不在を検知できるようにする。[知見]（ツール検索が有効なら Claude Code は失敗したサーバーと接続エラーを Claude に伝える [仕様]）
- **`claude mcp add` で設定ファイルを手で書く前に、`claude mcp add-json` でも足りるか確かめる**。他のクライアント向けの設定ブロックを移すときは、`mcpServers` の中身だけを渡し、`url` だけで `type` が無いエントリには `type` を補う。[仕様]

## 5. 生成の規約

- プロジェクトで共有する MCP サーバーは、ルートの `.mcp.json` に `mcpServers` をトップレベルのキーとして書く。サーバーをトップレベルに直接並べない。[仕様]
- stdio サーバーは `command`（と必要なら `args`・`env`）、リモートのサーバーは `type` と `url`（必要なら `headers`・`headersHelper`・`oauth`）を書く。`url` を持つエントリには必ず `type`（`http`・`sse`・`ws`）を書く。[仕様]
- 機密は `${VAR}` で参照し、必要なら `${VAR:-default}` で既定値を付ける。値を直接ファイルに書かない（canon の規律で、公式の仕様ではない）。
- サーバー名は英数字・ハイフン・アンダースコアだけで書き、予約名を避ける。[仕様]

最小の例（`.mcp.json`）:

```json
{
  "mcpServers": {
    "api-server": {
      "type": "http",
      "url": "${API_BASE_URL:-https://api.example.com}/mcp",
      "headers": {
        "Authorization": "Bearer ${API_KEY}"
      }
    },
    "playwright": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest"]
    }
  }
}
```

コマンドで追加する場合:

```bash
# リモート（HTTP）
claude mcp add --transport http notion https://mcp.notion.com/mcp
# ローカル（stdio）。サーバーを起動するコマンドは -- の後ろ
claude mcp add --transport stdio --env AIRTABLE_API_KEY=YOUR_KEY airtable -- npx -y airtable-mcp-server
# チームに共有する（.mcp.json に書く）
claude mcp add --transport http shared-server --scope project https://example.com/mcp
```

## 6. 検証ルール

- **V-mcp-01**: `.mcp.json`（`paths:files/project:.mcp.json`）は JSON としてパースでき、サーバーはトップレベルの `mcpServers` オブジェクトの下にある（トップレベルに直接並べない）。[仕様]
- **V-mcp-02**: エントリの `type` を書く場合、その値は `mcp:mcp-json-fields/type` の `allowed_values`（`stdio`・`http`・`streamable-http`・`sse`・`ws`）のいずれかで、`sdk` ではない。[仕様]
- **V-mcp-03**: `url` を持つエントリは `type` を持ち、その値は `http`・`streamable-http`・`sse`・`ws` のいずれか（`type` 無しは stdio として読まれ、設定エラーになる）。[仕様]
- **V-mcp-04**: `command`・`args`・`env` は `type` が `stdio`（または `type` の省略）のエントリだけが持つ。`url`・`headers`・`headersHelper` は `http`・`streamable-http`・`sse`・`ws` のエントリだけが持つ。`mcp:mcp-json-fields` の `applies_to` に従う。[仕様]
- **V-mcp-05**: stdio のエントリは `command` を持ち、リモートのエントリは `url` を持つ。[仕様]
- **V-mcp-06**: `${VAR}`・`${VAR:-default}` の展開を使うのは `command`・`args`・`env`・`url`・`headers` の値だけ（`mcp:mcp-json-fields` の `env_expansion` が `true` のフィールド）。`headersHelper`・`oauth`・`timeout`・`alwaysLoad` では使わない。[仕様]
- **V-mcp-07**: リモートのエントリの `url`・`headers` の値は、資格情報の変数（`ANTHROPIC_API_KEY`・`ANTHROPIC_AUTH_TOKEN`・`AWS_BEARER_TOKEN_BEDROCK`・`HTTPS_PROXY`・`NPM_TOKEN`）を参照しない（空として読まれ、接続が失敗する）。[仕様]
- **V-mcp-08**: サーバー名は英数字・ハイフン・アンダースコアだけで、`workspace`・`claude-in-chrome`・`computer-use`・`Claude Preview`・`Claude Browser`（予約名）と一致しない。[仕様]
- **V-mcp-09**: `oauth` を持つエントリは `type` が `http` か `sse` で、`headers` に `Authorization` を持たない（`Authorization` があると OAuth には切り替わらない）。[仕様]
- **V-mcp-10**: `oauth.authServerMetadataUrl` は `https://` で始まり、`oauth.scopes` は配列ではなく空白区切りの1つの文字列で、`oauth.callbackPort` は数値。[仕様]
- **V-mcp-11**: `timeout` は数値で1000以上（1000未満は無視される）。`alwaysLoad` は真偽値。[仕様]
- **V-mcp-12**: `ws` のエントリは `oauth` を持たない。`headers` か `headersHelper` で認証する（WebSocket は OAuth を使えない）。[仕様]
- **V-mcp-13**: `.mcp.json` の `env`・`headers` の値のうち、キー名に `TOKEN`・`SECRET`・`PASSWORD`・`KEY`・`AUTH` を含むものは、`${...}` の参照である（実値を直接書かない）。canon の規律で、公式の仕様ではない。
- **V-mcp-14**: `permissions` のルール・hook の matcher・サブエージェントの `tools` で MCP のツールを指すときは `mcp__<server>__<tool>`（サーバー全体は `mcp__<server>__*`）の形を使い、`mcp__` のルールに括弧を付けない。プラグイン同梱のサーバーは `mcp__plugin_<plugin>_<server>__...` の形を使う。[仕様]
- **V-mcp-15**: `claude mcp add` の stdio サーバーの例・手順は、起動コマンドを `--` の後ろに置く。リモートの `--transport` の値は `http`・`sse`・`stdio` のいずれかで、`ws` を使わない（`mcp:transports` の `cli_flag`）。[仕様]

## 7. 品質基準

- **Q-mcp-01**: 追加するサーバーが、本当に外部システムの直接操作に要るものか。CLI で足りる系統や、使われないサーバーを足していないか。接続中のサーバーは、使わなくてもツール名と instructions がコンテキストを使う。[知見]
- **Q-mcp-02**: スコープが用途に合っているか。共有したいものは `project`、個人用・資格情報を含むものは `local` か `user`。同名のサーバーを複数のスコープに別の接続先で持たせていないか。[仕様]
- **Q-mcp-03**: 資格情報が設定ファイルにコミットされていないか。`${VAR}` で環境変数から受け、各自の環境変数・キーチェーンに置かれているか。`claude mcp add-json <name> -` のような標準入力経由で、コマンドライン履歴にも残していないか。[仕様]（機密を実値でコミットしない運用は canon の規律）
- **Q-mcp-04**: transport の選択が妥当か。リモートに SSE を使うなら、HTTP が使えない理由が明確か。WebSocket を使うなら、サーバー発のイベントの押し込みが実際に要るか。[仕様]
- **Q-mcp-05**: 認証の方式が1つに決まっているか。`headers` / `headersHelper` で `Authorization` を渡しながら OAuth のサインインも期待する、という矛盾した設計になっていないか。非対話の実行（`claude -p`・Agent SDK）で使うサーバーが、事前にサインインできる設計か。[仕様]
- **Q-mcp-06**: project スコープのサーバーの承認の扱いが、運用に合っているか。非対話の実行は承認なしで読み込むので、読み込ませたくないサーバーが `disabledMcpjsonServers` などで止められているか。[仕様]
- **Q-mcp-07**: 自作のサーバーの instructions とツールの説明が、ツール検索で見つけられる形か（重要な語を先頭に置き、4,096 文字以内に収める）。ツール名が共通の接頭辞で整理され、似た機能のツールが混在していないか。[仕様]（長さの制限）[知見]（名前の整理）
- **Q-mcp-08**: 副作用のあるツールに、承認を外せない仕組み（`anthropic/requiresUserInteraction`）や、再実行の安全性の注釈（`idempotentHint`・`readOnlyHint`）が必要かを判断しているか。[仕様]
- **Q-mcp-09**: 自動実行（承認する人がいない run）で MCP のツールを使う設計では、ツールの承認が既定で必要なこと、サーバーが落ちるとそのツールだけが静かに無くなることを織り込んでいるか。[知見]
- **Q-mcp-10**: MCP のツール・Skill を参照する他の機能（permissions・hook の matcher・サブエージェントの `tools`・Skill の `allowed-tools`）が、完全な名前で書かれ、プラグイン同梱のサーバーでは `mcp__plugin_...` の形になっているか。[仕様]（名前の形）[知見]（完全修飾名の理由）

## 8. 出典

**spec**

- https://code.claude.com/docs/en/mcp.md
- https://code.claude.com/docs/en/mcp-quickstart.md
- https://code.claude.com/docs/en/claude-directory.md
- https://code.claude.com/docs/en/permissions.md

**insight**

- https://www.anthropic.com/engineering/claude-code-best-practices
- https://www.anthropic.com/engineering/writing-tools-for-agents
- https://claude.dev/blog/building-effective-agent-automations/
- https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices.md
