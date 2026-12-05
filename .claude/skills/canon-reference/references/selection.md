---
title: 機能選定ガイド
purpose: 要件から Claude Code の機能を選ぶ手順・機能の比較・近い機能の見分け方・制御の強さ・スコープの重なり方・運用の機能の選択肢を扱う。
---

# 機能選定ガイド

要件から、どの機能（`features/*.md` の1ファイルが1機能）に置くかを決めるための文書である。仕様の詳細は各機能ファイルと `data/` に任せ、本書は選ぶための判断材料だけを書く。

## 1. 選ぶ手順

1. **要件を「何をさせたいか」で分ける**。知らせたい事実・規約、繰り返す手順、外部システムへの接続、隔離して任せたい作業、毎回必ず起きるべき処理、許可・禁止、応答の形、表示、配布、のどれかに当てる。1つの要件が複数に当たるときは分けて、それぞれに機能を選ぶ。（この分け方は canon の規律で、公式の仕様ではない）
2. **§2 の比較表で候補を選ぶ**。公式は機能ごとに「いつ使うか」を示し、多くのチームが次の順で足していくと書く。[仕様]

   > "Each feature has a recognizable trigger, and most teams add them in roughly this order"

   - 同じ規約・コマンドの誤りが2度起きた → CLAUDE.md
   - 応答の長さ・形式を毎回頼んでいる → 出力スタイル
   - 同じプロンプトで作業を始めている・同じ手順書を貼っている → Skill
   - Claude が見えないシステムからデータを写している → MCP
   - 補助の作業の出力が会話を埋める → サブエージェント
   - 頼まずに毎回起きてほしい → Hook
   - 2つ目のリポジトリにも同じ構成が要る → プラグイン
3. **近い機能で迷ったら §3 で見分ける**。
4. **「守らせたい」要件は §4 の強さで選ぶ**。指示（CLAUDE.md・Rules・Skill）は守られる保証が無い。例外の無い規則は Hook・permissions・sandbox・managed settings に置く。[仕様]
5. **置く範囲（個人・チーム・組織）を §5 で決める**。
6. **運用の機能（並列・定期実行・CI・PR の自動化）は §6 から選ぶ**。これらは配置するファイルを持たないか、持っても機能ファイルの対象外である。
7. **コンテキストの費用を確かめる**。常に読み込まれる機能（CLAUDE.md・出力スタイル・Skill の description・MCP のツール名）は毎リクエストの入力になる。必要なときだけ読み込まれる形（Skill の本文・`paths` 付きの Rules・サブエージェント）を優先する。[仕様]

## 2. 機能の比較表

| 機能 | 何をするか | いつ読み込まれるか | 使う場面 | 機能ファイル |
|---|---|---|---|---|
| CLAUDE.md | 毎セッション持たせる文脈 | 起動時に全文。サブディレクトリのものは、そのファイルに触れたとき | プロジェクトの規約・ビルドとテストのコマンド・「常に X する」規則 | `features/claude-md.md` |
| Rules | 話題ごと・パスごとの指示 | `paths` が無ければ起動時、あれば一致するファイルを扱うとき | 言語別・ディレクトリ別の規約、CLAUDE.md を短く保つ | `features/rules.md` |
| Skill | 再利用する指示・知識・手順 | 起動時は名前と description、本文は呼び出したときか関連するとき | 手順書・参照資料・`/<name>` で起動する作業 | `features/skills.md` |
| サブエージェント | 隔離されたコンテキストで動き要約を返す作業者 | 起動したとき（別のコンテキスト） | 大量の読み込み・並列の調査・権限を絞った作業者 | `features/subagents.md` |
| Hook | ライフサイクルのイベントで動くスクリプト・HTTP・MCP ツール・プロンプト・サブエージェント | イベントが起きたとき（出力を返さなければコンテキストを使わない） | 毎回必ず起きるべき処理、危険な操作の遮断 | `features/hooks.md` |
| MCP | 外部サービスとツールへの接続 | 起動時はツール名、スキーマは使うとき | 外部のデータ・操作 | `features/mcp.md` |
| settings | 権限・Hook・環境変数・モデルの既定などの設定 | 起動時 | 強制したい設定、チームで共有する設定 | `features/settings.md` |
| permissions | ツールの許可・確認・拒否と sandbox | ツール呼び出しのたび | 操作の許可・禁止、OS レベルの隔離 | `features/permissions.md` |
| 出力スタイル | セッション全体の役割・口調・応答の形式 | 起動時とスタイルを切り替えたとき | 毎回の応答の長さ・形式・役割を変える | `features/output-styles.md` |
| status line | 端末の下に出す情報の行 | 表示の更新のたび（コンテキストに入らない） | コンテキストの使用率・費用・ブランチの表示 | `features/statusline.md` |
| プラグイン | 上の機能を1単位にまとめて配る | 有効にしたとき | 複数のリポジトリや他人への配布、marketplace | `features/plugins.md` |
| Mods | Claude Code の見た目と振る舞いを変える、プラグインの中のコード | プラグインを読み込んだとき（コードはコンテキストに入らない） | ペイン・独自の描画・イベントの書き換え | `features/plugin-mods.md` |

読み込みの時点とコンテキストの費用の根拠は、公式の「Context cost by feature」の表である。[仕様]

## 3. 近い機能の見分け方

| 迷う組み合わせ | 見分け方 | 根拠 |
|---|---|---|
| CLAUDE.md と Skill | 常に知っているべきこと（規約・ビルドコマンド・構成）は CLAUDE.md。ときどき要る参照資料や `/<name>` で起動する手順は Skill。CLAUDE.md は200行未満を目安にし、育ったら Skill か Rules に移す | [仕様] |
| CLAUDE.md と Rules | Rules は `paths` で対象のファイルに絞れる。プロジェクト全体に効く核の規約は CLAUDE.md、言語別・ディレクトリ別の指示は Rules | [仕様] |
| CLAUDE.md と出力スタイル | プロジェクトの事実と規則は CLAUDE.md。応答そのもの（長さ・形式・説明の量・役割）は出力スタイル。どちらも指示で、強制ではない | [仕様] |
| Skill とサブエージェント | Skill の本文はメイン会話のコンテキストに入る。サブエージェントは別のコンテキストで動き、要約だけを返す。サブエージェントは `frontmatter:subagent/skills` で Skill を起動時に読み込め、Skill は `frontmatter:skill/context` の `fork` で隔離して動かせる | [仕様] |
| サブエージェントと dynamic workflow | サブエージェントは Claude が1ターンずつ次を決める。workflow はスクリプトが計画を持ち、数十〜数百のエージェントを動かして結果を突き合わせる | [仕様] |
| MCP と Skill | MCP は接続（ツールとデータ）を与え、Skill はその使い方の知識と手順を与える。組み合わせて使う | [仕様] |
| Hook と Skill | Hook はイベントで Claude の判断なしに毎回動く。Skill は Claude が読んで解釈するので結果がぶれうる。ガードレールは Hook に置く | [仕様] |
| Hook と permissions | 固定のツール・コマンド・パス・ドメインの許可と拒否は permission ルール（コードが要らない）。コマンドの全文を自前の論理で検査したいときは `hook-events:events/PreToolUse` の Hook。Hook の `allow` は deny ルールを越えられない | [仕様] |
| settings の Hook と Mods | 外部のスクリプトでイベントを止める・許す・記録するだけなら settings の Hook。描画・ペイン・独自コマンド・イベントの書き換えが要るなら Mods | [仕様] |
| 単体の構成とプラグイン | 1つのプロジェクトか自分だけで使うなら `.claude/` や `~/.claude/` に置いたままでよい。複数のリポジトリに入れる・他人に配る・版を付けるならプラグイン | [仕様] |

> "Put guardrails in hooks."

## 4. 制御の強さ

公式は、指示を「Claude（モデル）が読んで判断するもの」と「Claude Code（ハーネス）が毎回実行するもの」に分ける。[仕様]

> "If something has to happen every time, make it a hook, a deny rule, or a managed setting."

canon は、要件の `strength_needed` をこの区別に対応させ、次の3段階で扱う（段階の名前は canon の規律で、公式の仕様ではない）。

| 段階 | 機能 | 何が保証されるか |
|---|---|---|
| advisory | CLAUDE.md・Rules・Skill・出力スタイル・サブエージェントの本文 | 何も保証されない。Claude はふつう従うが、指針が当てはまらないと判断してよい [仕様] |
| deterministic | Hook（`command`・`http`・`mcp_tool`）。失敗時にも止めるなら `hook-events:handler-common-fields` の `onFailure: "block"` | イベントのたびに Claude Code が実行する。`prompt`・`agent` の Hook は別のモデルが判断するので決定的ではない [仕様] |
| enforced | permissions の deny ルール・sandbox（strict）・managed settings | deny ルールは auto と `bypassPermissions` を含む全モードで効く。sandbox は OS のレベルでファイルとネットワークを制限する。managed settings は個人の設定で上書きできない [仕様] |

- permission ルールはツール呼び出しに一致するもので、意図には一致しない。Bash ルールは書かれたコマンド文字列に一致するだけで、スクリプトの中の操作は止めない。ファイルとネットワークの境界が要るなら sandbox を併せる。[仕様]
- auto モードの classifier は1つずつの操作を判断するもので、規則ではない。「決してしない」規則は deny ルールか Hook に置く。[仕様]
- 強制は少なく保つ。Hook と deny ルールはときに誤って発火し、それぞれ保守が要る。好みにすぎないものは指示に戻す。[仕様]

## 5. スコープと、複数のレベルの重なり方

| スコープ | 誰に効くか | 主な置き場 |
|---|---|---|
| managed | 組織の全員。個人の設定で上書きできない | `paths:files` の `scope: managed` の行 |
| user | 自分の全プロジェクト | `~/.claude/` の下 |
| project | リポジトリで作業する全員（コミットする） | リポジトリの `.claude/` と、ルートの `CLAUDE.md`・`.mcp.json` |
| local | 自分のこのプロジェクトだけ（コミットしない） | `.claude/settings.local.json`・`CLAUDE.local.md` |
| plugin | プラグインを有効にした人 | プラグインのルートからの相対（`paths:files` の `scope: plugin`） |

同じ機能が複数のレベルにあるときの重なり方は機能ごとに違う。[仕様]

- **CLAUDE.md** は足し合わされる。すべてのレベルの内容が同時にコンテキストに入り、食い違えば Claude が判断する。
- **Skill とサブエージェント** は名前で上書きされる。Skill は managed > user > project、サブエージェントは managed > CLI フラグ > project > user > plugin の順で1つが勝つ。プラグインの Skill は名前空間が付くので衝突しない。
- **MCP サーバー** は名前で上書きされる（local > project > user）。
- **Hook** は合わさる。登録されたすべての Hook が、出どころによらず一致するイベントで動く。
- **settings** の優先順位とキーごとの結合（単一値は上書き、配列は結合）は `features/settings.md` に従う。

## 6. 運用の機能の選択肢

配置する機能ファイルを持たない運用の機能である。要件に当たるときは、選択肢として示し、設定の詳細は公式のページに任せる。

### 並列・委譲

| 選択肢 | 何をくれるか | 使う場面 | 根拠 |
|---|---|---|---|
| サブエージェント | 1セッションの中の委譲。別のコンテキストで動き要約を返す | 補助の作業が会話を埋めるとき | `features/subagents.md` |
| agent view | バックグラウンドのセッションを1画面で起動・監視する（research preview） | 独立した作業を手放し、状態だけ見たいとき | [仕様] |
| agent teams | リードが複数のセッションを束ね、共有のタスクリストとメッセージで協調する（実験的で既定は無効） | 作業を分割・割り当てし、作業者を同期させたいとき | [仕様] |
| dynamic workflows | Claude が書くスクリプトが多数のサブエージェントを動かし、結果を突き合わせる。`.claude/workflows/*.js` に保存すると `/<name>` で再実行できる | 数個のサブエージェントでは足りない作業、相互に検証させたい調査・監査・大規模な移行 | [仕様] |
| worktrees | セッションごとに別の git の作業ツリー。`.worktreeinclude` で gitignore 済みのファイルを写す。サブエージェントは `isolation` で使える | 並行するセッションが同じファイルを触るとき | [仕様] |
| cross-session messaging | 自分の他のセッションに Claude が伝言する | 自分で動かす複数のセッションの間で発見を渡すとき | [仕様] |

> "The right approach depends on who coordinates the work, whether the workers need to communicate, and whether they edit the same files"

### 続ける・定期実行・外からの起動

| 選択肢 | 動く場所 | 使う場面 | 根拠 |
|---|---|---|---|
| `/goal` | 今のセッション | 条件が満たされるまでターンを続けさせる。別のモデルが毎ターン条件を評価する | [仕様] |
| `/loop` | 今のセッション（機械とセッションが開いている間） | 作業中の短い間隔のポーリング | [仕様] |
| Stop の Hook | 設定のスコープの全セッション | 毎ターン後に決定的な検査を走らせる。`hook-events:events/Stop` | [仕様] |
| Desktop の scheduled tasks | 自分の機械 | ローカルのファイルとツールが要る定期実行 | [仕様] |
| cloud の scheduled tasks | Anthropic のクラウド（新しいクローン） | 機械を起こしておかずに動く定期実行・API や GitHub のイベントでの起動 | [仕様] |
| channels | 動いているローカルのセッション | CI・監視・チャットのイベントをセッションに押し込む（MCP サーバーとして作る） | [仕様] |
| `claude -p`（headless） | スクリプト・CI | 非対話で実行し、構造化した出力を受け取る | [仕様] |

> "Use **cloud tasks** for work that should run reliably without your machine."

### PR とレビュー

| 選択肢 | 何をするか | リポジトリに置くもの | 根拠 |
|---|---|---|---|
| GitHub Actions・GitLab CI/CD | 自分の CI の中で Claude Code を動かす | ワークフローの定義 | [仕様] |
| Code Review（Claude Ship） | GitHub の PR を Claude がレビューし、指摘を検証してから行内に書く | `REVIEW.md`（レビューだけの規則。サービスは `CLAUDE.md` と `REVIEW.md` の両方を読む） | [仕様] |
| PR Steward（Claude Ship） | 失敗した検査・衝突・レビューの指摘に対して修正を push する | `.claude/skills/steward/SKILL.md`（`/steward` と共用の指示） | [仕様] |
| Claude Approvals（Claude Ship） | パスごとに必要な承認の人数と、Claude が承認してよい範囲を、ポリシーファイルと PR の検査で決める | `.claude/approvals.yml`、分類器を足すなら `.claude/classifiers/<name>/def.yml` | [仕様] |
| `/ship`・`/steward` | ローカルのセッションから PR を開き、レビューと修正を見守る | `.claude/skills/steward/SKILL.md` | [仕様] |
| `/code-review`・ultrareview | 自分のセッション（ultrareview はクラウドの複数エージェント）でブランチの変更を調べる。`/code-review` は `CLAUDE.md` を読み、`REVIEW.md` は読まない | なし | [仕様] |

> "Put guidance you want applied in both places in `CLAUDE.md`, and keep `REVIEW.md` for rules specific to pull request review."

### モデルの選択とプロンプトキャッシュ

- サブエージェントのモデルの決まり方は `features/subagents.md` §3、エイリアスは `models:aliases` を見る。単純な作業のサブエージェントには `haiku` を指定すると費用が下がる。[仕様]
- **セッションの途中でモデルを切り替えると、キャッシュが効かない**。モデルごとにキャッシュが別なので、`/model` の次のリクエストは会話の全履歴をキャッシュなしで読む。[仕様]

  > "Each model has its own cache. Switching with [`/model`](https://code.claude.com/docs/en/model-config#setting-your-model) means the next request reads the entire conversation history with no cache hits, even though the content is identical."

  - `opusplan` は plan モードの出入りごとにモデルが変わるので、その切り替えのたびにキャッシュが作り直される。[仕様]
  - Skill・コマンドの `frontmatter:skill/model` がセッションのモデルと違うとき、そのターンはモデルの切り替えになる。`context: fork` の Skill では、モデルはサブエージェントに渡り、そのサブエージェントが自分のキャッシュを持つ。[仕様]
  - 出力スタイルの切り替え・permission モードの切り替え（`opusplan` を除く）・Skill の起動・CLAUDE.md の編集は、キャッシュを壊さない。[仕様]
  - advisor の有効化と無効化は、メインのモデルのキャッシュを壊さない。advisor の呼び出しは毎回会話の全体を読み直す。[仕様]
- サブエージェントはメインとは別のキャッシュを持つ。fork は親のキャッシュを読める。[仕様]

### その他

| 選択肢 | 使う場面 | 根拠 |
|---|---|---|
| advisor | 手順の多い長い作業で、要所だけ強いモデルに相談させたいとき | [仕様] |
| Code Mode（実験的） | 関連する多数のツール呼び出しを、Claude が書く JavaScript で1歩にまとめたいとき | [仕様] |
| Artifacts | 作業の結果を claude.ai の対話的なページとして見せたい・共有したいとき。組込みの `/design` は brief からキャンバスを作り Claude Design の artifact として公開する（`features/skills.md`） | [仕様] |
| checkpointing | Claude の編集と会話を巻き戻す。Bash による変更は追跡しないので、版管理の代わりにはならない | [仕様] |
| sandbox の環境（dev container・sandbox runtime・VM・cloud） | 無人で動かすとき。`--dangerously-skip-permissions` はコンテナ・VM・sandbox runtime の中でだけ使う | [仕様] |
| plugin evals | プラグインの評価のケースを書き、プラグインなしの基準と比べて CI で判定する | [仕様] |
| code intelligence のプラグイン | 型のある言語・大きなコードベースで、記号の定義と参照を言語サーバーで引く | [仕様] |

## 7. 出典

spec:

- https://code.claude.com/docs/en/features-overview.md
- https://code.claude.com/docs/en/best-practices.md
- https://code.claude.com/docs/en/agents.md
- https://code.claude.com/docs/en/workflows.md
- https://code.claude.com/docs/en/worktrees.md
- https://code.claude.com/docs/en/agent-teams.md
- https://code.claude.com/docs/en/agent-view.md
- https://code.claude.com/docs/en/cross-session-messaging.md
- https://code.claude.com/docs/en/goal.md
- https://code.claude.com/docs/en/scheduled-tasks.md
- https://code.claude.com/docs/en/desktop-scheduled-tasks.md
- https://code.claude.com/docs/en/routines.md
- https://code.claude.com/docs/en/channels.md
- https://code.claude.com/docs/en/headless.md
- https://code.claude.com/docs/en/github-actions.md
- https://code.claude.com/docs/en/gitlab-ci-cd.md
- https://code.claude.com/docs/en/claude-ship.md
- https://code.claude.com/docs/en/code-review.md
- https://code.claude.com/docs/en/code-review-customize.md
- https://code.claude.com/docs/en/pr-steward.md
- https://code.claude.com/docs/en/approvals.md
- https://code.claude.com/docs/en/approvals-policy.md
- https://code.claude.com/docs/en/ship-command.md
- https://code.claude.com/docs/en/code-review-local.md
- https://code.claude.com/docs/en/ultrareview.md
- https://code.claude.com/docs/en/prompt-caching.md
- https://code.claude.com/docs/en/advisor.md
- https://code.claude.com/docs/en/code-mode.md
- https://code.claude.com/docs/en/artifacts.md
- https://code.claude.com/docs/en/checkpointing.md
- https://code.claude.com/docs/en/sandbox-environments.md
- https://code.claude.com/docs/en/plugin-evals.md
- https://code.claude.com/docs/en/plugins/code-intelligence.md
- https://code.claude.com/docs/en/permissions.md
- https://code.claude.com/docs/en/hooks.md
- https://code.claude.com/docs/en/sub-agents.md
- https://code.claude.com/docs/en/model-config.md

insight:

- なし
