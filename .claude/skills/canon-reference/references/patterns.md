---
title: 機能の組み合わせ方
purpose: Claude Code の機能を組み合わせる型（委譲・並列・強制・配布）と、それぞれの前提・費用・落とし穴を扱う。
---

# 機能の組み合わせ方

1つの要件に1つの機能で足りないとき、どう組み合わせるかの型を示す。機能ごとの仕様は `features/*.md`、どの機能を選ぶかは `selection.md` に任せる。

## 1. 組み合わせの基本

- **機能は役割で分ける**。CLAUDE.md は常に効く文脈、Skill は必要なときの知識と手順、MCP は外部への接続、サブエージェントは隔離、Hook は自動化を受け持つ。実際の構成は、作業の流れに合わせてこれらを組み合わせる。[仕様]
- 公式が示す組み合わせ。[仕様]

  | 組み合わせ | 仕組み | 例 |
  |---|---|---|
  | Skill + MCP | MCP が接続を与え、Skill が使い方を教える | MCP でデータベースにつなぎ、Skill にスキーマとクエリの型を書く |
  | Skill + サブエージェント | Skill が並列の作業のためにサブエージェントを起動する | `/audit` の Skill が、セキュリティ・性能・スタイルのサブエージェントを隔離して動かす |
  | CLAUDE.md + Skill | CLAUDE.md に常に効く規則、Skill に必要なときの参照資料 | CLAUDE.md は「API の規約に従う」とだけ書き、Skill に API のスタイルガイドの全文を置く |
  | Hook + MCP | Hook が MCP を通して外部の操作を起こす | 重要なファイルを変えたら、編集後の Hook が Slack に通知する |
  | Hook + Skill | Hook が検査を走らせて結果を Claude に返し、Skill が直し方の規則を与える | `PostToolUse` の Hook で linter を走らせ、`/fix-lint` の Skill に修正の規則を書く |

- **単純な構成から始め、要るときだけ複雑にする**。[知見]

  > "When building applications with LLMs, we recommend finding the simplest solution possible, and only increasing complexity when needed."

- **足すたびにコンテキストを使う**。機能を足すほど、コンテキストが埋まるだけでなく雑音が増え、Skill が正しく起動しない・規約を見失うことがある。[仕様]

## 2. 委譲の型

メインの会話（オーケストレーター）が、作業をサブエージェントに任せて要約だけを受け取る型である。

- **使う理由**: 大量の読み込み・検索・テストの全出力をメインの会話の外に出す。書いた本人でない目で確かめる。権限を絞った作業者を使う。[仕様]
- **費用**: サブエージェントはそれぞれ自分のリクエストを送るので、トークンが増える。白紙から始まるサブエージェントは、メインの会話がすでに持つ文脈を集め直すので、遅くなることもある。既定では同じモデル（か小さいモデル）が動くので、答えが賢くなるわけではない。[仕様]
- **作業者の定義**: 1つのサブエージェントに1つの責務を持たせ、description で1つに絞って選ばれるようにする。ツールは必要な分だけにする（読み取りだけの作業者は `Read, Grep, Glob`）。この制限は Claude Code が強制する。[仕様]（詳細は `features/subagents.md` §4）
- **受け渡しはファイルで行う**。サブエージェントの成果をメインの会話に全文で通すと、呼び出し元のコンテキストが膨らみ、伝言のたびに情報が落ちる。作業者は成果をファイルに書き、呼び出し元にはその場所と短い要約を返す。[知見]

  > "Subagents call tools to store their work in external systems, then pass lightweight references back to the coordinator."

- **要約を短く頼む**。20件の結果が戻ってもコンテキストを埋めないように、短い要約を返させる。[仕様]
- **単純な作業はモデルを下げる**。ファイルの収集やリンクの確認のような作業には `frontmatter:subagent/model` に `haiku` を指定する。[仕様]
- **Skill をサブエージェントに渡す向き**は2つある。サブエージェントの定義の `frontmatter:subagent/skills` は起動時に Skill の本文を読み込む。Skill の `frontmatter:skill/context` を `fork` にすると、Skill の本文を指定したエージェントに渡して隔離して動かす。[仕様]
- **fork** は親の会話・システムプロンプト・ツールを引き継ぐサブエージェントで、親のキャッシュを読める。白紙のサブエージェントは自分のキャッシュを作る。[仕様]

## 3. 並列の型

独立した作業を同時に進める型である。

- **選び方は3つの問いで決まる**。誰が調整するか（Claude が1つの会話で委譲する＝サブエージェント、自分が手放して後で見る＝agent view、Claude がリードとして作業者を監督する＝agent teams、スクリプトが計画を持つ＝dynamic workflows）、作業者同士が話す必要があるか、同じファイルを触るか。[仕様]
- **サブエージェントの並列**: 1つのターンで複数を起動し、それぞれが別のコンテキストで調べて要約を返す。広く浅い調査に向く。[仕様][知見]

  > "Subagents facilitate compression by operating in parallel with their own context windows, exploring different aspects of the question simultaneously before condensing the most important tokens for the lead research agent."

- **dynamic workflows**: 数個のサブエージェントで足りない作業、結果を相互に検証させたい作業では、計画をスクリプトに移す。中間の結果はスクリプトの変数に残り、Claude のコンテキストには最終の答えだけが入る。[仕様]
- **同じファイルを触るなら隔離する**。サブエージェントと自分で動かすセッションは、それぞれ別の worktree を使える。agent teams は teammate を worktree で隔離しないので、作業を分けてファイルの持ち主を決める。[仕様]
- **費用**: 並列に動かすほどトークンの使用量は増える。[仕様][知見]

  > "In our data, agents typically use about 4× more tokens than chat interactions, and multi-agent systems use about 15× more tokens than chats."

## 4. 強制の型

モデルの判断に任せられない規則を、ハーネスに実行させる型である。強さの段階は `selection.md` §4 を見る。

- **指示と強制を分ける**。CLAUDE.md・Skill の規則は指針で、Claude は当てはまらないと判断してよい。例外の無い規則だけを、Hook・deny ルール・managed settings に移す。CLAUDE.md の1行を強調し続けても守られないなら、その行は Hook に属する。逆に、好みにすぎない Hook は消して Claude に任せる。[仕様]
- **編集の後に必ず走らせる処理**: `hook-events:events/PostToolUse` の Hook（matcher は `Edit|Write`）で整形・lint を走らせる。Claude が覚えているかに依存しない。[仕様]
- **特定の操作を止める**: 固定のパスやコマンドは `permissions.deny` に書く。コマンドの全文を自前の論理で判定するなら `hook-events:events/PreToolUse` の Hook で exit code 2 を返す。Bash を経由した読み取りまで止めたいなら sandbox を併せる。[仕様]
- **完了の条件を検査する**: `hook-events:events/Stop` の Hook で、テストや型検査を走らせ、通らなければ止まらせない。[仕様]
- **Hook が落ちても止める**: 秘密の検査のように、検査が動かないなら操作を通したくない Hook には `onFailure: "block"` を付ける。[仕様]
- **組織で強制する**: 個人の設定で上書きさせたくない規則は managed settings に置く。チームで共有するなら `.claude/settings.json` に置いてコミットする（deny ルールはすぐ効き、allow ルールと Hook はフォルダの trust の後に効く）。[仕様]
- **強制は少なく保つ**。Hook と deny ルールは、それぞれ保守が要り、ときに誤って発火する。[仕様]

## 5. 配布の型

同じ構成を、複数のリポジトリや他人に届ける型である。

| 届け先 | 型 | 根拠 |
|---|---|---|
| このリポジトリで作業する全員 | `.claude/` の下と `CLAUDE.md`・`.mcp.json` をコミットする（project スコープ） | [仕様] |
| 自分の全プロジェクト | `~/.claude/` の下に置く（user スコープ） | [仕様] |
| 複数のリポジトリ・他人 | プラグインにまとめる。プラグインの Skill は `<plugin>:<name>` の名前空間が付く | [仕様] |
| 選んだ利用者に名前で install させ、更新を届ける | marketplace にプラグインを載せる | [仕様] |
| 組織の全員に強制する | managed settings（`enabledPlugins`・`strictKnownMarketplaces` などで許すプラグインを絞る） | [仕様] |

- **プラグインに移すと名前と場所が変わる**。単体の Skill・agent をプラグインに移すと、名前にプラグイン名の接頭辞が付く。1つのプロジェクトで使うだけなら単体のままでよい。[仕様]
- **プラグインの agent は一部のフィールドを無視する**（`frontmatter:plugin-agent`）。Hook・MCP サーバーは agent 単位でなく、プラグインの `hooks/hooks.json`・`.mcp.json` に置く。[仕様]
- **プラグインのルートの `CLAUDE.md` は読み込まれない**。プラグインで指示を配るなら Skill に書く。[仕様]
- **プラグインに評価を付ける**。`claude plugin eval` でプラグインなしの基準と比べ、CI で判定できる。[仕様]

## 6. 出典

spec:

- https://code.claude.com/docs/en/features-overview.md
- https://code.claude.com/docs/en/best-practices.md
- https://code.claude.com/docs/en/agents.md
- https://code.claude.com/docs/en/workflows.md
- https://code.claude.com/docs/en/sub-agents.md
- https://code.claude.com/docs/en/prompt-caching.md
- https://code.claude.com/docs/en/hooks.md
- https://code.claude.com/docs/en/hooks-guide.md
- https://code.claude.com/docs/en/permissions.md
- https://code.claude.com/docs/en/plugins/overview.md
- https://code.claude.com/docs/en/plugins/components.md
- https://code.claude.com/docs/en/plugins/create-marketplace.md
- https://code.claude.com/docs/en/plugin-evals.md

insight:

- https://www.anthropic.com/engineering/building-effective-agents
- https://www.anthropic.com/engineering/multi-agent-research-system
