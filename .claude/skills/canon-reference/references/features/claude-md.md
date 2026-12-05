---
feature: claude-md
sources:
  - https://code.claude.com/docs/en/memory.md
  - https://code.claude.com/docs/en/claude-directory.md
  - https://code.claude.com/docs/en/context-window.md
  - https://code.claude.com/docs/en/best-practices.md
---

# CLAUDE.md（import・AGENTS.md・CLAUDE.local.md・auto memory を含む）

## 1. 概要

CLAUDE.md は、Claude に毎セッション持たせたい指示を書く Markdown ファイルである。Claude Code は新しいセッションごとにコンテキストを空から始めるので、CLAUDE.md と auto memory が知識をセッションをまたいで運ぶ。[仕様]

- **CLAUDE.md 系**: 人が書く指示。プロジェクト・個人・組織のスコープを持つ。リポジトリに `AGENTS.md` があれば、CLAUDE.md の代わりにそれも読める。[仕様]
- **auto memory**: Claude が訂正や好みから自分で書くメモ。`~/.claude/projects/<project>/memory/` に置かれ、起動時には `MEMORY.md` の先頭 200 行または 25KB だけが読み込まれる。[仕様]

読み込みと効き方の要点。[仕様]

- 作業ディレクトリとその上位ディレクトリの `CLAUDE.md`・`CLAUDE.local.md` は起動時に読み込まれ、下位ディレクトリのものは Claude がそのディレクトリのファイルを扱ったときにオンデマンドで読み込まれる。
- 見つかったファイルは上書きではなく連結される。ファイルシステムのルートから作業ディレクトリへ向かう順で並び、同じディレクトリでは `CLAUDE.local.md` が `CLAUDE.md` の後に付く。
- 内容はシステムプロンプトの一部ではなく、システムプロンプトの後のユーザーメッセージとして渡される。厳密な遵守の保証は無い。

> "Claude treats CLAUDE.md files and auto memory as context. They aren't enforced configuration."

## 2. 使う場面・使わない場面

使う場面。[仕様]

- Claude が同じ間違いを2度した、コードレビューで「このコードベースなら知っているはず」と指摘された、前回と同じ訂正をまた打っている、新しいチームメンバーにも同じ文脈が要る、のいずれか。
- 毎セッション持たせたい事実（ビルドとテストのコマンド・規約・プロジェクトの構成・「常に X する」規則）。

使わない場面と、代わりの機能。

| 内容 | 代わりに使うもの | 根拠 |
|---|---|---|
| 必ず起きなければならないこと、例外が無い規則（コミット前の検査・編集後の整形・特定パスの編集禁止） | Hook・`permissions.deny`・managed settings | [仕様] |
| 複数手順の手順書、コードベースの一部にだけ関わる指示 | skill、または `paths` を付けた rule | [仕様] |
| 起動時のシステムプロンプトに入れたい指示 | `--append-system-prompt`（起動時に渡すので、スクリプトと自動化向け） | [仕様] |
| 好みや訂正から Claude に学ばせたいこと | auto memory（Claude が書く） | [仕様] |

> "Claude is allowed to decide a guideline doesn't apply."（CLAUDE.md は指針で、Claude が適用しないと判断してよい。）

近い機能との違い。

- **`.claude/rules/`**: 同じ「指示」だが、`paths` frontmatter で対象ファイルに絞れる。`paths` の無い rule は起動時に `.claude/CLAUDE.md` と同じ優先度で読み込まれる。rule の書式と配置は rules の機能ファイルが持つ。[仕様]
- **skill**: 説明だけが常にコンテキストにあり、本文は呼び出されたときか関連すると判断されたときに読み込まれる。長い手順は CLAUDE.md より軽い。[仕様]
- **auto memory**: 書き手が Claude で、中身は学びとパターン。CLAUDE.md は書き手が人で、中身は指示と規則。[仕様]
- **`AGENTS.md`**: 他のコーディングエージェントと共有する指示ファイル。Claude は既定で、CLAUDE.md 系が無いときだけ読む。[仕様]

## 3. 仕様の要約

正は `data/`。ここでは判断に要る範囲だけを書く。ファイルの一覧・パス・読み込みの時期・上限は `paths:files` を参照する。

### 3.1 置き場所とスコープ

- プロジェクトの指示は `paths:files/project:CLAUDE.md` か `paths:files/project:.claude/CLAUDE.md`、個人のプロジェクト固有の指示は `paths:files/local:CLAUDE.local.md`、全プロジェクト共通の個人の指示は `paths:files/user:~/.claude/CLAUDE.md` に置く。[仕様]
- 公式の表は読み込み順（広いスコープから狭いスコープ）に managed policy・user・project・local と並ぶ。後に読まれるほど文脈の後ろに来る。[仕様]
- 組織が配る managed の CLAUDE.md は `claudeMdExcludes` で除外できず、CLAUDE.md の読み込みを丸ごと切ったセッションでは managed の内容も読まれない。managed スコープの配置と `claudeMd` キーは managed の担当が持つ。[仕様]
- `CLAUDE.local.md` は `.gitignore` に入れる。worktree ごとに別のファイルになるので、worktree 間で共有したい個人の指示は `~/` のファイルを `@~/.claude/<name>.md` で import する。[仕様]
- `/memory` は CLAUDE.md・CLAUDE.local.md・そのほかのメモリファイルを user・project スコープで列挙する（まだ無いファイルも載り、選ぶと作られる）。auto memory の切り替えとフォルダを開く操作もここにある。[仕様]

### 3.2 読み込みの規則

- 起動時: 作業ディレクトリとその上位ディレクトリの `CLAUDE.md`・`.claude/CLAUDE.md`・`CLAUDE.local.md`。[仕様]
- オンデマンド: 作業ディレクトリの下位ディレクトリの `CLAUDE.md`・`CLAUDE.local.md`（`paths:files/project:<subdir>/CLAUDE.md`・`paths:files/local:<subdir>/CLAUDE.local.md`）。Claude がそのディレクトリのファイルを Read・Write・Edit したとき、または単一ファイルへの `cat`・`head` のように読み取りと数えられる Bash を実行したときに読み込まれる。`/context all` の **Memory files** には出ない。[仕様]
- ブロックレベルの HTML コメント（`<!-- 保守者向けメモ -->`）は、コンテキストに入る前に取り除かれる。コードブロック内のコメントは残る。Read ツールで直接開くと見える。[仕様]
- `--add-dir` で足したディレクトリの CLAUDE.md は既定では読み込まれない。環境変数 `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD` を設定すると、その `CLAUDE.md`・`.claude/CLAUDE.md`・`CLAUDE.local.md`・`.claude/rules/*.md`（`paths` を持つ rule を除く）が読み込まれる。`--setting-sources` から `local` を外すと `CLAUDE.local.md` は読まれない。[仕様]
- `claudeMdExcludes` は絶対パスに対する glob で、user・project・local・managed のどの設定層にも書け、配列は層をまたいで結合される。ローカルだけの除外は `.claude/settings.local.json` に書く。[仕様]
- 1ファイルの上限は種類で異なる。起動時に読む CLAUDE.md は 4 MiB 以下なら全文、超えると全体をスキップする。オンデマンドの CLAUDE.md・CLAUDE.local.md（とその import）・サブディレクトリの rule・`paths` 付き rule は、200K コンテキストで 40,000 文字、1M コンテキストで 150,000 文字（Claude Opus 4.6 と Claude Sonnet 4.6 は 200,000 文字）を超えると先頭だけが渡される。[仕様]
- 推奨の長さは 1 ファイル 200 行未満。超えるファイルと、各ファイルが収まっていても合計が上限を超える場合は、起動時と `/status` で警告が出る。CLAUDE.md・rule・`@path` の import はそれぞれ別のファイルとして数える。[仕様]
- コンパクション後は、プロジェクトルートの CLAUDE.md と `paths` の無い rule、auto memory がディスクから再注入される。下位ディレクトリの CLAUDE.md と `paths` 付き rule はオンデマンドで再び読み込まれる。会話の中だけで与えた指示は残らない。[仕様]

### 3.3 import

`paths:files/project:CLAUDE.md` などの CLAUDE.md から `@path/to/import` の構文で別のファイルを取り込む。[仕様]

- 相対パスと絶対パスの両方が使える。相対パスは import を書いたファイルを基準に解決する（作業ディレクトリ基準ではない）。import は再帰でき、深さは最大4ホップ。
- 空白を含むパスは空白の前にバックスラッシュを置く（`@Design\ Docs/api-conventions.md`）。引用符で囲んだパスは import されない。
- コードスパンとフェンス付きコードブロックの中の `@...` は import として解釈されない。パスを書くだけで import したくないときはバッククォートで囲む。
- import は整理のための仕組みで、コンテキストの節約にはならない。import 先は import 元の CLAUDE.md と一緒に読み込まれる。
- プロジェクトレベルのメモリファイルで、解決したパスが作業ディレクトリの外に出る import は外部 import になる。そのプロジェクトで初めて外部 import に出会うと承認ダイアログが出て、拒否すると無効のままダイアログは再び出ない。ユーザースコープのファイル（`~/.claude/CLAUDE.md`・`~/.claude/rules/`）の import は、Cowork セッションを除き、ダイアログ無しで読み込まれる。
- 作業ディレクトリの外を指す `.claude/rules/` の symlink も外部 import と同様に扱われる。UNC 共有・`/net`・`/Network` 配下のネットワークパスを指す `.claude/rules/` や `CLAUDE.md` の symlink は辿られず、指示は読み込まれない。

### 3.4 AGENTS.md

[仕様] 以下はすべて memory.md の AGENTS.md の節による。

- 既定（**Project instructions** が `claude-md-or-agents-md`）では、作業ディレクトリとその上位に `CLAUDE.md`・`.claude/CLAUDE.md`・`CLAUDE.local.md` が1つも無いときだけ `AGENTS.md` を読む。1つでもあれば CLAUDE.md 系だけを読む。`CLAUDE.md` が `@AGENTS.md` を import していれば、`AGENTS.md` は import 経由で含まれる。
- 数えないもの（`AGENTS.md` と並んで読み込まれ続ける）: `~/.claude/CLAUDE.md`、組織の managed `CLAUDE.md`、`.claude/rules/`。
- 読むもの: 起動時に作業ディレクトリとその上位の `AGENTS.md` と `.claude/AGENTS.md` すべて。サブディレクトリでは、Claude がそこのファイルを Read で開き、かつそこに3種の `CLAUDE.md` が無いとき。`AGENTS.md` の中の `@path` import と `claudeMdExcludes` は有効。
- 読まないもの: `AGENTS.local.md`・`AGENTS.override.md`・`.agents/` ディレクトリ配下。
- `CLAUDE.local.md` も数えるので、`AGENTS.md` に頼るプロジェクトで個人用の `CLAUDE.local.md` を足すと `AGENTS.md` が読まれなくなる。両方読みたいときは **Project instructions** を `claude-md-and-agents-md` にする。
- 設定値は `/config` の **Project instructions**、または `~/.claude/settings.json`・`--settings` ファイル・managed settings の `pluginConfigs` の `cc-plugin-agents-md@builtin` の `options.instructionFiles`（project・local の設定ファイルでは無視される）。取りうる値は次の4つ。

  | 値 | 読むもの |
  |---|---|
  | `claude-md-or-agents-md`（既定） | CLAUDE.md 系。CLAUDE.md・CLAUDE.local.md が無いときだけ AGENTS.md |
  | `claude-md-and-agents-md` | CLAUDE.md 系と AGENTS.md の両方（各ディレクトリで CLAUDE.md 系が先、AGENTS.md が後）。import や symlink で読み込み済みの AGENTS.md は重ねて読まない |
  | `claude-md` | CLAUDE.md 系だけ |
  | `managed-only` | managed の CLAUDE.md と auto memory だけ。project・local・user の CLAUDE.md、`.claude/rules/`、すべての AGENTS.md を除く。下位ディレクトリの CLAUDE.md と `.claude/rules/`、`paths` 付き rule はオンデマンドで読み込まれる |

- AGENTS.md を直接読めないセッション（`/config` に **Project instructions** が出ない）では CLAUDE.md だけを読む。`/plugin` で AGENTS.md を読む組み込みプラグインを無効にしたとき、`/config` に項目が出ないバージョンのとき、などが該当する。そこでは CLAUDE.md から `@AGENTS.md` を import する。
- 設定経由で読んだ `AGENTS.md` は CLAUDE.md と次の点で異なる。`InstructionsLoaded` フック（`hook-events:events/InstructionsLoaded`）が発火しない（CLAUDE.md が import・symlink した AGENTS.md では発火する）。`CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD` を設定しても `--add-dir` 先の AGENTS.md は読まれない。作業ディレクトリ外の `@path` import は、そのプロジェクトで外部 import を承認済みのときだけ、確認なしで読み込まれる。
- AGENTS.md を共有ファイルとして保つ方法は2つある。`CLAUDE.md` に `@AGENTS.md` と書き、その下に Claude 固有の指示を足す方法と、`ln -s AGENTS.md CLAUDE.md` の symlink。symlink では Edit・Write ツールが symlink 経由の書き込みを拒否して実体の `AGENTS.md` の編集を促す。Windows で作業する人がいるときは import を使う（symlink には管理者権限か開発者モードが要り、Git は `core.symlinks` が無効だと symlink をテキストファイルとしてチェックアウトする）。
- 以前の回避策の扱い: `@AGENTS.md` を含む CLAUDE.md は残してよい（二重には読まれない）。「AGENTS.md を読め」と文で書くだけの CLAUDE.md は、`AGENTS.md` を Claude が開くと決めたときにしか見られないので、削除するか `@AGENTS.md` の import に替える。`AGENTS.md` を出力する `SessionStart` フックは、直接読まれるようになったら二重になるので外す。
- 他ツールの指示の取り込み: `/init` は `.cursor/rules/`・`.cursorrules`・`.github/copilot-instructions.md` を生成する CLAUDE.md に取り込み、`CLAUDE_CODE_NEW_INIT=1` では `AGENTS.md`・`.devin/rules/`・`.windsurf/rules/`・`.windsurfrules`・`.clinerules` も対象になる。`/import` は対応するコーディングエージェントの設定を取り込み、`AGENTS.md` などの指示ファイルは対応する `CLAUDE.md` に1回限りのコピーとして追記する。

### 3.5 auto memory

[仕様] 以下は memory.md の Auto memory の節による。

- Claude は4種のメモを書く。種別は memory ファイルの frontmatter の `type` に記録される: `user`（役割・専門性・好み）、`feedback`（訂正と確認した進め方）、`project`（進行中の作業・期限・コードや git 履歴から導けない決定）、`reference`（課題管理やダッシュボードなど外部の情報の在処）。コードから導けるもの、CLAUDE.md が既に述べていることは保存しない。毎セッション保存するわけではない。
- ローカルセッションでは既定で有効。セルフホスト環境のセッションは既定で無効（Claude Tag セッションを除く）。切り替えは `/memory` のトグルで、`~/.claude/settings.json` の `autoMemoryEnabled` に保存される。プロジェクトだけで切るなら、そのプロジェクトの設定に `autoMemoryEnabled: false`。環境変数は `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`。バックグラウンドセッションと、別の Claude Code セッションが起動したセッションでは、トグルは無効にできるが有効に戻せない。
- 保存先は `paths:files/user:~/.claude/projects/<project>/memory/`。`autoMemoryDirectory`（絶対パスか `~/` 始まり）で変えられ、user・project・local・policy・`--settings` のどこでも読まれる。project と local の設定ファイルで指定した場合はワークスペースの信頼の規則に従う。`permissions.blockReadsOutsideWorkingDirectories` が有効なとき、リポジトリが供給する設定ファイルが選んだディレクトリからは auto memory を読まず、書きもしない。`CLAUDE_CODE_PROJECT_DIR_NAME` を `CLAUDE_CONFIG_DIR` と併せて設定すると、その名前が `<project>` ディレクトリになる。
- `paths:files/user:~/.claude/projects/<project>/memory/MEMORY.md` は索引で、先頭 200 行または 25KB のうち先に達したほうまでが読み込まれる。トピックファイル（`paths:files/user:~/.claude/projects/<project>/memory/*.md`）は起動時には読まれない。MEMORY.md が上限に近いと Claude Code が短くするよう促し、超えると書き込み自体は成功するが、索引を書き直すようエラーで知らせる（上限を超えた分は次の読み込みで落ちる）。
- 上限は MEMORY.md だけに掛かる。起動時に読む CLAUDE.md は 4 MiB 以下なら全文が Claude に渡る。
- メイン会話の auto memory はサブエージェントには読み込まれない（会話を継承する fork を除く）。サブエージェント自身の auto memory は `memory` フィールドで有効にする別のディレクトリで、subagents の機能ファイルが持つ。
- memory ファイルは普通の Markdown で、いつでも編集・削除できる。保持期間の掃除（`cleanupPeriodDays`）はこのディレクトリのファイルを消さない。

### 3.6 確認とデバッグの手段

[仕様]

- `/context all` の **Memory files** で、起動時に読まれた CLAUDE.md・CLAUDE.local.md を確認できる（fullscreen では `/context` だけだとこの一覧が折りたたまれる）。AGENTS.md を直接読んだ場合は `/memory` に載る。
- `Instruction file not loaded` の通知が出たときは公式のエラーページを見る。
- `InstructionsLoaded` フック（`hook-events:events/InstructionsLoaded`）で、どの CLAUDE.md と rule がいつ・なぜ読み込まれたかを記録できる。
- `/doctor prompt-audit` は、古いモデル向けに書かれた指示・存在しないファイルやコマンドへの参照・矛盾するファイルを報告し、提案する編集は頼むまで適用しない。対象は CLAUDE.md・CLAUDE.local.md・AGENTS.md と、`.claude/`・`~/.claude/` 配下の rule・skill・command・subagent・output style で、パスを渡すと1つに絞れる。同梱の `/claude-api` skill 経由で動くので、`skillOverrides` や `disableBundledSkills` で skill を切ると使えない。
- `/doctor` は、チェックイン済みの CLAUDE.md について、ディレクトリ構成・依存の一覧・アーキテクチャ概説のようなコードから導ける内容を削り、落とし穴・理由・ツールの既定と異なる規約を残す削減案を出す。
- `/init` は CLAUDE.md を自動生成する（既存の CLAUDE.md があれば上書きせず改善案を出す）。`CLAUDE_CODE_NEW_INIT=1` で、設定する成果物（CLAUDE.md・skill・hook）を選ぶ対話の複数段階の流れになる。個人用を選ぶと `CLAUDE.local.md` を作る。
- 組み込みコマンドは `builtin-commands:commands/memory`・`builtin-commands:commands/init`・`builtin-commands:commands/context`・`builtin-commands:commands/doctor`・`builtin-commands:commands/import`・`builtin-commands:commands/config`。

### 3.7 CLAUDE.md が効かないときの原因

[仕様]

- `/context all` の **Memory files** に無いファイルは Claude から見えない。
- 下位ディレクトリの CLAUDE.md は起動時に読まれず、読み込まれると `Loaded` の行が端末に出る。新しいものを試すときは、Claude に書かせず自分でシェルから作り、そのディレクトリのファイルを読ませる。
- 指示が曖昧・矛盾している（矛盾する2つのうち Claude は任意の一方に従いうる）。
- Claude Code 自身が足す指示と競合している。コミットや PR の規則を CLAUDE.md に書くなら、組み込みのものを `includeGitInstructions` で切り、帰属テキストを `attribution` で設定する。
- 特定のタイミング（コミット前・ファイル編集後）に必ず行いたいことは、CLAUDE.md ではなく Hook にする。
- 下位ディレクトリの CLAUDE.md の末尾が無視される場合は、オンデマンドの1ファイルごとの上限（3.2）を超えている。`wc -m <file>` で文字数を測って上限と比べ、超えていれば縮めるか rule に分ける（rule はそれぞれ別に上限を数える）。

## 4. 設計の指針

- **書くのは、コードから導けない事実だけにする。** 公式は `/doctor` の削減案の基準として、ディレクトリ構成・依存の一覧・アーキテクチャ概説は削り、落とし穴・理由・ツールの既定と異なる規約は残すとしている。[仕様]

  > "every line in it takes a little of Claude’s attention on every task, whether it’s relevant or not"

  公式のベストプラクティスは、残す内容の例として、確認のための正確なテスト・型検査・lint のコマンドと単一テストの実行方法、コードが誤解を招く箇所、リポジトリに無い決定、2度訂正したことを挙げる。[知見]
- **指示は検証できる具体さで書く。** 「Use 2-space indentation」であって「Format code properly」ではない。「Run `npm test` before committing」であって「Test your changes」ではない。[仕様]
- **短く、構造化し、矛盾させない。** 1 ファイル 200 行未満を目標にし、関連する指示を見出しと箇条書きでまとめる。矛盾する2つの指示は Claude が任意の一方に従いうるので、CLAUDE.md・下位ディレクトリの CLAUDE.md・`.claude/rules/`・`~/.claude/` を定期的に見直す。[仕様]
- **一部にだけ関わる指示は、CLAUDE.md の外へ出す。** `paths` を付けた rule は一致するファイルを扱うときだけ読まれる。手順書は skill にする。import は整理には使えるがコンテキストは減らない。[仕様] 公式のブログは、CLAUDE.md を全知識の置き場にせず、適切なときに読み込めるファイルの木にすることを勧める。[知見]

  > "consider having a tree of files that can be loaded at the right time"
- **強制が要るものは設定側に置く。** CLAUDE.md は指針で、強制するのは Hook・`permissions.deny`・managed settings。強調語（IMPORTANT）を足しても効かない行は Hook に移す。逆に、好みにすぎないものに作った Hook は外して Claude に任せる。例外が多い規則（`Prefer named exports` など）は CLAUDE.md に残す。[仕様]
- **コンパクションをまたいで残したい指示は、プロジェクトルートの CLAUDE.md に置く。** `paths` 付き rule と下位ディレクトリの CLAUDE.md は会話履歴に読み込まれるので、コンパクションで要約される（その後オンデマンドで再び読み込まれるが、そのファイルを再び扱うまで戻らない）。[仕様]
- **個人の好みは `CLAUDE.local.md` か `~/.claude/CLAUDE.md` に置く。** チェックインする CLAUDE.md には、チームで共有するプロジェクトの規約だけを書く。[仕様]
- **AGENTS.md との共存は、先にどちらを正にするかを決める。** AGENTS.md だけのリポジトリは何も足さずに読まれる。CLAUDE.md も必要なら、`@AGENTS.md` を import した CLAUDE.md を置いて Claude 固有の指示をその下に足す。[仕様]
- **過剰な制約を避ける。** 公式のブログは、システムプロンプト・CLAUDE.md・skill で Claude Code を過剰に縛っていたと述べ、`/doctor` でこれらを適正な大きさに直すよう勧める。[知見]

  > "we were overconstraining Claude Code, both through our system prompt and in our CLAUDE.md files and skills"

  CLAUDE.md は、常にコンテキストへ入れておく手段として、必要に応じて検索で取りに行くファイルとは対になる。公式のブログによれば、CLAUDE.md は先にコンテキストへ入り、glob と grep はその場で取りに行く。[知見]

  > "CLAUDE.md files are naively dropped into context up front"
- **auto memory は canon が生成しない。** Claude が書く領域なので、生成する成果物（`change-plan.md` の対象）には含めず、人が `/memory` で確認・編集するものとして扱う。これは canon の規律で、公式の仕様ではない。

## 5. 生成の規約

CLAUDE.md を書く・直すときの型と最小の例。

- 置き場所は `paths:files/project:CLAUDE.md`（ルート）か `paths:files/project:.claude/CLAUDE.md`。どちらか1つにする。チームで共有するものはリポジトリにコミットし、個人のものは `paths:files/local:CLAUDE.local.md` に分けて `.gitignore` に入れる。[仕様]
- 見出しと箇条書きで構造化し、コマンド・パス・規約は原文のままの識別子で書く。[仕様]
- 長い補足は `@path` で import せず、本当に毎回要るものだけ本文に置く。分けたいが常には要らないものは、`paths` を付けた rule か skill にする。import が必要なときは、相対パスを import 元のファイルから解決し、深さを4ホップ以内にする。[仕様]
- 保守者向けのメモは `<!-- ... -->` のブロックコメントにする（コンテキストに入らない）。ただし、コードブロックの中のコメントは残り、Read で開くと見える。[仕様]
- 既存の `CLAUDE.md` を改訂するときは、既存の内容を保ったまま追記・修正する。「頼まれたこと以外を書き換えない」は canon の規律で、公式の仕様ではない。

最小の例（プロジェクトの CLAUDE.md）。

```markdown
# <プロジェクト名>

## コマンド
- テスト: `npm test`（1ファイルだけ: `npm test -- path/to/file.test.ts`）
- lint: `npm run lint`

## 規約
- API ハンドラーは `src/api/handlers/` に置く
- 旧パターン `legacy/` は新しいコードで真似しない

@docs/git-instructions.md
```

AGENTS.md と共有する CLAUDE.md の例。

```markdown
@AGENTS.md

## Claude Code

Use plan mode for changes under `src/billing/`.
```

## 6. 検証ルール

- **V-claude-md-01**: プロジェクトの CLAUDE.md は `paths:files/project:CLAUDE.md` か `paths:files/project:.claude/CLAUDE.md` のどちらかにあり、両方を同時に作らない。[仕様]（片方だけにするのは canon の規律）
- **V-claude-md-02**: `CLAUDE.local.md`（`paths:files/local:CLAUDE.local.md`・`paths:files/local:<subdir>/CLAUDE.local.md`）はコミットしない対象として `.gitignore` に載っている。[仕様]
- **V-claude-md-03**: 起動時に読まれる CLAUDE.md・CLAUDE.local.md のサイズは 4 MiB 以下である。[仕様]
- **V-claude-md-04**: 1ファイルの行数は 200 行未満である（公式の目標値を canon が機械の閾値にした）。[仕様]
- **V-claude-md-05**: 下位ディレクトリの CLAUDE.md・CLAUDE.local.md（`paths:files/project:<subdir>/CLAUDE.md`）は 40,000 文字以下である（200K コンテキストの上限。1M コンテキストの上限はこれより大きい）。[仕様]
- **V-claude-md-06**: `@path` の import は、相対パスを import 元のファイルから解決して実在し、再帰の深さが4ホップ以内である。[仕様]
- **V-claude-md-07**: 空白を含むパスの import は空白の前にバックスラッシュがあり、引用符で囲んだ `@"..."` の形を使わない（引用符で囲んだパスは import されない）。[仕様]
- **V-claude-md-08**: `@` で始まる語が、import するつもりのないパス・名前を指すときはバッククォートで囲んである（コードスパンとコードブロックの外の `@path` は import として解釈される）。[仕様]
- **V-claude-md-09**: プロジェクトの CLAUDE.md の `@path` import が、解決後に作業ディレクトリの外を指すとき（`~/` や外部の絶対パス）、外部 import の承認が要ることを承知のうえで置いている。承認なしで読めるのはユーザースコープのファイルからの import だけである。[仕様]
- **V-claude-md-10**: 指示を `AGENTS.local.md`・`AGENTS.override.md`・`.agents/` 配下に書かない（読まれない）。[仕様]
- **V-claude-md-11**: `paths:files/project:AGENTS.md` と CLAUDE.md 系の両方が作業ディレクトリの階層にあるとき、CLAUDE.md が `@AGENTS.md` を import していなければ、AGENTS.md の内容は読まれない（`instructionFiles` が `claude-md-and-agents-md` でない限り）。この組み合わせを意図せず作らない。[仕様]
- **V-claude-md-12**: `settings.json` の `autoMemoryDirectory` の値は絶対パスか `~/` で始まる。[仕様]
- **V-claude-md-13**: `claudeMd` キーは managed settings にだけ置く（user・project・local の設定に置いても効かない）。[仕様]
- **V-claude-md-14**: `pluginConfigs` の `cc-plugin-agents-md@builtin` の `options.instructionFiles` は、`claude-md-or-agents-md`・`claude-md-and-agents-md`・`claude-md`・`managed-only` のいずれかであり、project・local の設定ファイルには書かない（無視される）。[仕様]
- **V-claude-md-15**: `MEMORY.md`（`paths:files/user:~/.claude/projects/<project>/memory/MEMORY.md`）は 200 行以下かつ 25KB 以下で、1メモリ1行の索引である。[仕様]

## 7. 品質基準

- **Q-claude-md-01**: 各指示は、読んだ人が守れているかを確かめられる具体さで書かれている（「Format code properly」のような曖昧な指示が無い）。[仕様]
- **Q-claude-md-02**: 中身は、コードから導けない事実（確認のコマンド、紛らわしい箇所、リポジトリに無い決定、2度訂正したこと）に絞られ、ディレクトリ構成・依存の一覧・アーキテクチャ概説で膨らんでいない。[仕様][知見]
- **Q-claude-md-03**: 例外のない規則や必ず起きなければならない処理は、CLAUDE.md ではなく Hook・`permissions.deny`・managed settings に置かれている。逆に、好みにすぎないものに Hook を作っていない。[仕様]
- **Q-claude-md-04**: 複数手順の手順書や、一部のコードにだけ関わる指示が、CLAUDE.md に入っておらず、skill か `paths` 付き rule に分けられている。import を「コンテキストの節約」として使っていない。[仕様]
- **Q-claude-md-05**: CLAUDE.md・下位ディレクトリの CLAUDE.md・`.claude/rules/`・`~/.claude/CLAUDE.md` の間で指示が矛盾していない。[仕様]
- **Q-claude-md-06**: チェックインする CLAUDE.md にチームの規約だけがあり、個人の好みや個人の URL は `CLAUDE.local.md` か `~/.claude/` に分けられている。[仕様]
- **Q-claude-md-07**: AGENTS.md を持つリポジトリで、CLAUDE.md との関係が意図どおり（AGENTS.md だけ・`@AGENTS.md` の import・両方を読む設定のいずれか）になっていて、「AGENTS.md を読め」という文だけの CLAUDE.md が残っていない。[仕様]
- **Q-claude-md-08**: コンパクションをまたいで必要な指示が、プロジェクトルートの CLAUDE.md にある（`paths` 付き rule や下位ディレクトリの CLAUDE.md にだけ置いていない）。[仕様]
- **Q-claude-md-09**: 過剰な制約になっていない。新しいモデルなら自分で判断できる内容を、強い言い回しで縛っていない。[知見]
- **Q-claude-md-10**: CLAUDE.md を、全知識を詰め込む場所ではなく、必要なときに読み込まれるファイル（skill・rule）への入口として設計している。[知見]
- **Q-claude-md-11**: auto memory の内容（`MEMORY.md` とトピックファイル）を、canon が事前に書いたり成果物にしたりしていない。これは canon の規律で、公式の仕様ではない。

## 8. 出典

spec

- https://code.claude.com/docs/en/memory.md
- https://code.claude.com/docs/en/claude-directory.md
- https://code.claude.com/docs/en/context-window.md
- https://code.claude.com/docs/en/best-practices.md

insight

- https://www.anthropic.com/engineering/claude-code-best-practices
- https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/
