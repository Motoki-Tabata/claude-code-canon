---
title: 機能横断の品質基準と検証ルール
purpose: どの機能にも当てはまる検証ルール（V-common）と品質基準（Q-common）を扱う。機能ごとの規則は各機能ファイルの §6・§7 が持つ。
---

# 機能横断の品質基準と検証ルール

## 1. 使い方

- **検証ルール（V-）** は機械で真偽が決まる規則である。本書の `V-common-NN` は全機能に当て、機能ファイルの §6 の `V-<機能>-NN` はその機能のファイルに当てる。
- **品質基準（Q-）** は意味の判断を要るレビューの観点である。本書の `Q-common-NN` は全機能に当て、機能ファイルの §7 の `Q-<機能>-NN` はその機能のファイルに当てる。
- 判定に `data/` を使う規則は、`` `<ファイルのid>:<コレクション>/<要素のid>` `` で参照する。コレクションの `complete` が `false` なら、一致しないことは違反を意味しない（V-common-01）。
- ID は作り直すたびに01から振り直す。ID を外から引くときは、規則の中身と合わせて確かめる。

## 2. 検証ルール

- **V-common-01**: 名前を `complete: false` のコレクションと照合する規則（本書と機能ファイルのすべて）で、一致しない名前は違反とせず「未判定」と報告する。未判定の名前は、公式のページか、`claude plugin validate` などの公式のツールで確かめる。根拠は、`complete: false` のコレクションに無いことが、存在しないことを意味しないことである（データの規約で、公式の仕様ではない）。
- **V-common-02**: 生成したファイルの置き場が、`paths:files` のいずれかの要素の `path` の形に一致する。`<name>`・`<subdir>`・`<project>` は任意の名前、`*` は任意のファイル名、末尾が `/` の `path` はその下のすべてとして扱う。`paths:files` は `complete: false` なので、一致しないときは V-common-01 に従う。[仕様]
- **V-common-03**: `CLAUDE_CODE_` か `ANTHROPIC_` で始まる環境変数の名前は、`env-vars:vars` のいずれかの `id` と一致する。対象は、生成した settings ファイルの `settings:keys/env` のキーと、Hook のスクリプト・status line のスクリプトが読む変数である。`env-vars:vars` は `complete: false` なので、一致しないときは V-common-01 に従う。[仕様]
- **V-common-04**: 生成した settings ファイルの `settings:keys/env` のキーに、`env-vars:ignored-in-env` の名前（`kind: name`）か形（`kind: pattern`）に当たるものが無い。`ignored_from` が `project-local` の名前は、project と local の settings ファイルだけを対象にする。[仕様]
- **V-common-05**: 生成した JSON の設定ファイル（settings・`.mcp.json`・`plugin.json`・`marketplace.json`・`hooks/hooks.json`）は JSON として解析でき、トップレベルが JSON object である。frontmatter を持つ Markdown（Skill・コマンド・サブエージェント・ルール・出力スタイル）は、1行目が `---` で始まり、閉じの `---` までが YAML として解析できる。[仕様]

## 3. 品質基準

- **Q-common-01**: 常に読み込まれる内容（CLAUDE.md・`paths` の無い Rules・Skill とサブエージェントの description・出力スタイル）が、毎回要るものだけに絞られているか。必要なときだけ要る内容は、Skill の本文・`paths` 付きの Rules・サブエージェント・補助ファイルに移されているか。[仕様][知見]

  > "good context engineering means finding the smallest possible set of high-signal tokens that maximize the likelihood of some desired outcome."

- **Q-common-02**: Claude がすでに知っていることを説明していないか。1段落ごとに、そのトークンに見合うかを問えるか。[知見]

  > "Only add context Claude doesn’t already have."

- **Q-common-03**: 制約を足しすぎていないか。常に正しいとは限らない強い規則（「決して〜しない」）を、文脈と判断に任せられる指示に置き換えられないか。[知見]

  > "Overall, we found that we were overconstraining Claude Code, both through our system prompt and in our CLAUDE.md files and skills."

- **Q-common-04**: CLAUDE.md・Rules・Skill・出力スタイル・サブエージェントの本文の間で、指示が食い違ったり重なったりしていないか。同じ事実を2か所に書かず、1か所を正にして他から参照しているか（1か所を正にするのは canon の規律で、公式の仕様ではない）。[知見]

  > "Claude must think more carefully about these overlapping and conflicting messages before deciding what to do."

- **Q-common-05**: description が「何をするか」と「いつ使うか」の両方を書き、近いほかのカスタマイズと取り違えられない具体さを持つか。Claude は description でタスクとの関連を判断する。[仕様][知見]

  > "The `description` field makes Skill discovery possible and should include both what the Skill does and when to use it."

- **Q-common-06**: 例外の無い規則が、指示でなく Hook・permissions・managed settings に置かれているか。逆に、好みにすぎない規則が強制の側に置かれていないか（`selection.md` §4）。[仕様]
- **Q-common-07**: 権限が作業に要る最小になっているか。サブエージェントと Skill のツール、permission の allow ルール、MCP サーバーのスコープが、必要以上に広くないか。[仕様]
- **Q-common-08**: 秘密の値（トークン・鍵・パスワード）が、コミットするファイル（project の settings・`.mcp.json`・プラグイン）に直接書かれていないか。環境変数の展開か、コミットしない local の設定に置かれているか。[仕様]
- **Q-common-09**: 時とともに古くなる記述（日付・「現在の版では」・期限付きの手順）が本文に無いか。古い手順を残す必要があるなら、それと分かる形に分けているか。[知見]

  > "Don’t include information that will become outdated"

- **Q-common-10**: 1つの概念に1つの用語を使い、ファイルの中と、ファイルの間で揃っているか。[知見]

  > "Choose one term and use it throughout the Skill"

- **Q-common-11**: 置くスコープが、効かせたい相手と合っているか。チームで共有するものは project、個人の好みは user か local、組織の強制は managed に置かれているか（`selection.md` §5）。[仕様]
- **Q-common-12**: 作ったカスタマイズが効くことを、実際の起動の経路で確かめる手段（評価のケース・`claude plugin validate`・`/doctor`・`/context`・`/status` での確認）が用意されているか。[仕様][知見]

  > "Create evaluations BEFORE writing extensive documentation."

## 4. 出典

spec:

- https://code.claude.com/docs/en/features-overview.md
- https://code.claude.com/docs/en/best-practices.md
- https://code.claude.com/docs/en/settings.md
- https://code.claude.com/docs/en/env-vars.md
- https://code.claude.com/docs/en/claude-directory.md
- https://code.claude.com/docs/en/skills.md
- https://code.claude.com/docs/en/permissions.md
- https://code.claude.com/docs/en/mcp.md
- https://code.claude.com/docs/en/plugins/cli-reference.md

insight:

- https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices.md
- https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/
