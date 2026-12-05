---
feature: rules
sources: [https://code.claude.com/docs/en/memory.md, https://code.claude.com/docs/en/claude-directory.md, https://code.claude.com/docs/en/large-codebases.md, https://code.claude.com/docs/en/features-overview.md, https://code.claude.com/docs/en/hooks.md]
---

# Rules（.claude/rules/）

## 1. 概要

Rules は、指示を話題ごとの Markdown ファイルに分けて `.claude/rules/`（プロジェクト）と `~/.claude/rules/`（ユーザー）に置く機能である。配置は `paths:files` の `` `paths:files/project:.claude/rules/` ``・`` `paths:files/user:~/.claude/rules/` `` を参照する。

- 読み込み: frontmatter に `paths` が無いルールは、起動時に `.claude/CLAUDE.md` と同じ優先度で読み込まれる。`paths` があるルールは、Claude が対象ファイルを扱うときに読み込まれる。[仕様]
- 強制力: ルールは CLAUDE.md と同じく指示であり、Claude Code は強制しない。強制したい動作は Hook か permissions に置く。[仕様]

> "Rules load into context every session or when matching files are opened."

## 2. 使う場面・使わない場面

- 使う: CLAUDE.md が長くなったとき（目安は1ファイル200行未満）に、一部のコードにだけ関わる指示を `paths` 付きのルールに移す。言語別・ディレクトリ別の規約を1か所（リポジトリ直下の `.claude/`）に集めたいとき、散らばった複数のパスに同じルールを当てたいときにも向く。[仕様]
- 使わない: 特定タスクの手順や参照資料など、常にコンテキストに要らない指示。呼び出したとき・関連するときだけ読み込まれる Skill に置く。[仕様]
- 使わない: 例外を許さない規則。指示は強制されないので Hook に置く。[仕様]
- サブディレクトリの CLAUDE.md との違い: サブディレクトリの CLAUDE.md は指示をコードの隣に置き、コードと一緒にバージョン管理する。パス付きルールは中央の `.claude/` に置き、`paths` の glob に合うファイルを扱うときに読み込まれる。ディレクトリの担当者が自分で規約を保守するなら前者、規約を1か所にまとめるなら後者を選ぶ。[仕様]

## 3. 仕様の要約

正は `data/` である。frontmatter は `` `frontmatter:rule` `` を参照する。

### 配置と読み込み

- `.claude/rules/` 配下の `.md` は再帰的に探索される。`frontend/`・`backend/` のようなサブディレクトリに分けてよい。1ファイル1話題とし、`testing.md`・`api-design.md` のような説明的なファイル名にする。[仕様]
- ユーザーのルールはプロジェクトのルールより先に読み込まれ、プロジェクトのルールはコンテキストの後ろに現れる。どちらも他方を上書きしない。両者が食い違うと Claude はどちらにも従いうる。[仕様]
- 追加ディレクトリ（`--add-dir`）の `.claude/rules/*.md` は、環境変数 `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1` を設定したときだけ読み込まれ、`paths` を持つルールは除かれる。[仕様]
- `--setting-sources` から `project` を除くと、プロジェクトのルールは読み込まれない。**Project instructions** を `managed-only` にすると、`.claude/rules/` のルールは起動時に読み込まれず、サブディレクトリの `.claude/rules/` と `paths` 付きルールだけがオンデマンドで読み込まれる。[仕様]
- `claudeMdExcludes` の glob（絶対パスに対して照合する）で、ほかのチームのルールファイルを除外できる。シンボリックリンク経由のルールは、`.claude/rules/` 配下のパスとリンク先のどちらに合わせて書いてもよい。[仕様]
- `AGENTS.md` を読むかどうかの判定では、`.claude/rules/` のファイルは CLAUDE.md として数えられず、`AGENTS.md` と並んで読み込まれる。[仕様]
- `InstructionsLoaded` Hook は、CLAUDE.md や `.claude/rules/*.md` の読み込みを記録できる。読み込み理由は `session_start`・`nested_traversal`・`path_glob_match`・`include`・`compact` で、パス付きルールの確認に使える。[仕様]

### paths の読み込みと glob

- パス付きルールは、Claude が Read・Write・Edit で一致するファイルを扱うときに読み込まれる。単一ファイルへの `cat`・`head` のような、読みと数えられる Bash コマンドで見たときも読み込まれる。プロジェクトのディレクトリへのシンボリックリンク経由でも照合する。[仕様]
- パターンの基準: プロジェクトのルールは `.claude` を含むディレクトリ、ユーザーのルールはセッションの primary working directory。兄弟の git worktree のファイルに対してパス付きルールを効かせるには、その worktree で Claude Code を起動するか `/cd` で移る。[仕様]
- glob の例: `**/*.ts`（配下すべての `.ts`）・`src/**/*`・`*.md`（どの深さでも）・`/*.md`（基準ディレクトリ直下だけ）・`src/components/*.tsx`（直下だけ）。[仕様]
- `[` は括弧式の開始として扱われる。括弧式として読めない `[`（例: `photos [2024/**`）を含むパターンは無効で、何にも一致しない。そのルールの他のパターンは有効なまま。文字どおりの `[` はシングルクォートの中でエスケープする（`'photos \[2024/**'`）。[仕様]
- ブレース展開（`src/**/*.{ts,tsx}`）は使える。1つのルールの `paths` 全体で、展開後のパターン数は 1,000、サイズは 4 MiB を上限とする（ブレースの無いパターンは数えない）。超えるパターンは展開されずそのまま使われ、リテラルのブレースはどのファイルにも一致しない。[仕様]

### frontmatter

- Claude Code が読むのは `paths` だけで、ほかのフィールドはエラーなしで無視される。frontmatter は、ルールをコンテキストに入れる前に取り除かれる。[仕様]
- frontmatter の YAML が構文エラーなら、frontmatter は無視されて `paths` の無いルール（常に読み込む）として扱われる。原因は `claude --debug` で見える。[仕様]

### シンボリックリンクとサイズ

- `.claude/rules/` はシンボリックリンクに対応する。循環リンクは検出されて処理される。作業ディレクトリの外を指すリンクは外部インポートと同じ扱いで、プロジェクトの承認後も `paths` の無いルールだけが読み込まれる。承認なしで共有ルールを使うには `~/.claude/rules/` に置く。UNC 共有や `/net`・`/Network` 配下のネットワークパスを指すリンクは辿られず、読み込まれない。[仕様]
- オンデマンドで読み込まれるファイル（サブディレクトリの CLAUDE.md・サブディレクトリの `.claude/rules/` のルール・`paths` 付きのルール）には、1ファイルあたりの文字数の上限がある。200K のコンテキストウィンドウでは 40,000 文字、1M のウィンドウでは 200,000 文字（Claude Opus 4.6 と Claude Sonnet 4.6）または 150,000 文字（それ以降のモデル）。超えると Claude は先頭部分だけを受け取り、残りは Read ツールで読むよう促す注記が付く。[仕様]
- 起動時に読み込まれる CLAUDE.md・ルール・`@path` インポートは、それぞれ別のファイルとして数えられ、推奨の長さ（200行）を超えるファイルや合計が上限を超える場合は警告が出る。[仕様]
- コンパクション（`/compact`）後、`paths` 付きのルールは再びオンデマンドで読み込まれる。一致するファイルを扱うまでは、そのルールはコンテキストに戻らない。[仕様]

## 4. 設計の指針

- 1ファイル1話題にし、説明的な名前を付ける。複数の話題を混ぜない。[仕様]
- 一部のコードにだけ効かせたい規則は、`paths` 付きのルールにして、無関係な作業でコンテキストを使わないようにする。[知見]
- 常に守らせたい規則は `paths` を付けない。パス付きルールは対象ファイルを扱うまで読み込まれないため、その前の作業（新しいファイルの作成など）には効かない。[仕様]（この帰結は読み込みの条件からの canon の整理）
- ユーザーのルールとプロジェクトのルールが食い違わないようにする。優先関係が無く、Claude はどちらにも従いうる。[仕様]
- 例外の無い規則は、ルールに強調語を足すのではなく Hook に移す。[知見]
- 個人の好みで全プロジェクトに効かせたいものは `~/.claude/rules/` に置く。プロジェクト固有の個人の好みは `CLAUDE.local.md` に置く。[仕様]

> "If a rule only matters in one part of the codebase, put it in .claude/rules/ with a paths: filter so it only loads when Claude is actually working there."

## 5. 生成の規約

- 置き場所は `.claude/rules/<topic>.md`（必要なら `.claude/rules/<subdir>/<topic>.md`）。ユーザーのルールは `~/.claude/rules/<topic>.md`。
- frontmatter を書くなら `paths` だけにする。ほかのキーは無視されるので書かない。`paths` はYAMLのリストで書き、各パターンは引用符で囲む。
- `paths` を省くなら frontmatter 自体を省く。本文は指示の箇条書きにする。
- 1ファイルの文字数は、on-demand の上限（40,000 文字）に収まる長さにする。

最小の例（`.claude/rules/api.md`）:

```markdown
---
paths:
  - "src/api/**/*.ts"
---

# API Development Rules

- All API endpoints must include input validation
- Use the standard error response format
```

## 6. 検証ルール

- **V-rules-01**: ルールファイルの置き場所は `.claude/rules/`・`~/.claude/rules/` 配下の `.md` である（`paths:files` の `project:.claude/rules/*.md`・`user:~/.claude/rules/*.md`）。ほかの場所のファイルは Claude Code にルールとして読み込まれない。[仕様]
- **V-rules-02**: ルールの frontmatter が持つキーは `frontmatter:rule` の `id`（`paths`）だけである。それ以外のキーは無視されるので、書かれていれば違反にする。[仕様]
- **V-rules-03**: ルールの frontmatter の YAML が構文として正しく解釈できる。解釈できないと frontmatter 全体が無視され、`paths` が効かない。[仕様]
- **V-rules-04**: `paths` の値は文字列のリストか、カンマ区切りの1つの文字列である（`frontmatter:rule/paths`）。[仕様]
- **V-rules-05**: `paths` の各パターンに、括弧式として閉じていない `[` が無い。ある場合は文字どおりの `[` をシングルクォート内でエスケープしている。[仕様]
- **V-rules-06**: 1つのルールの `paths` をブレース展開した後のパターン数は 1,000 以下である。[仕様]
- **V-rules-07**: `paths` 付きのルールの文字数（`wc -m`）は 40,000 以下である（on-demand のファイルの上限のうち最小の値）。[仕様]
- **V-rules-08**: `.claude/rules/` 内のシンボリックリンクのリンク先が、UNC パス・`/net`・`/Network` 配下でない。[仕様]

## 7. 品質基準

- **Q-rules-01**: ルールは1ファイル1話題で、ファイル名が内容を表している。[仕様]
- **Q-rules-02**: 一部のコードにだけ関わる指示は `paths` で絞られ、常時読み込む必要のある指示と混ざっていない。[知見]
- **Q-rules-03**: 常に守らせる必要がある規則に `paths` を付けていない。付けると、対象ファイルを扱う前の作業には効かない。[仕様]
- **Q-rules-04**: 例外を許さない規則や、機械で強制できる規則を、ルールに書いて済ませていない。Hook か permissions に置いている。[仕様]
- **Q-rules-05**: ユーザーのルールとプロジェクトのルールが矛盾せず、CLAUDE.md とも重複・矛盾していない。[仕様]
- **Q-rules-06**: 手順や参照資料のように常には要らない内容を、ルールに置かず Skill に置いている。[仕様]
- **Q-rules-07**: `paths` のパターンが基準ディレクトリ（プロジェクトのルールは `.claude` を含むディレクトリ）からの相対で書かれ、狙ったファイルだけに一致する。[仕様]

## 8. 出典

spec:

- https://code.claude.com/docs/en/memory.md
- https://code.claude.com/docs/en/claude-directory.md
- https://code.claude.com/docs/en/large-codebases.md
- https://code.claude.com/docs/en/features-overview.md
- https://code.claude.com/docs/en/hooks.md

insight:

- https://www.anthropic.com/engineering/claude-code-best-practices
