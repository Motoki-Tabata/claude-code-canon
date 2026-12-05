---
feature: statusline
sources: [https://code.claude.com/docs/en/statusline.md, https://code.claude.com/docs/en/settings-reference.md]
---

# Status line

## 1. 概要

status line は、Claude Code の画面下部（プロンプトの下、組み込みのフッターバッジの上の独立した行）に出る、設定したシェルコマンドの出力である。コマンドはセッションの JSON を stdin で受け取り、stdout に出したものが表示される。ローカルで動き、API トークンを消費しない。[仕様]

> "The status line runs locally and does not consume API tokens."

- 設定は settings の `statusLine`（`type: "command"`・`command`・任意の `padding`・`refreshInterval`・`hideVimModeIndicator`）。キーの定義は `` `settings:keys/statusLine` ``。[仕様]
- 入力 JSON のフィールドは `` `statusline:input-fields` `` が正である。[仕様]
- カスタムの status line を設定すると、`? for shortcuts` や音声入力のヒントなど一部のフッターヒントが出なくなる。[仕様]
- `/statusline` コマンドに自然言語で頼むと、Claude Code が `~/.claude/` にスクリプトを生成し settings を更新する。削除も `/statusline` に頼むか、`statusLine` を settings から消す。[仕様]

## 2. 使う場面・使わない場面

使う場面（公式の挙げる用途）。[仕様]

- コンテキストウィンドウの使用率を作業中に見たい。
- セッションのコストを追いたい。
- 複数セッションを並行して使い、区別したい（`session_name`・`worktree.*` など）。
- git のブランチや状態を常に見せたい。

使わない場面・近い機能との違い。

- 会話内の ID（issue・レビュー番号）をクリックできるリンクにしたいだけなら、スクリプトを書かず settings の `footerLinksRegexes` を使う。status line はスクリプトで内容を計算する行、`footerLinksRegexes` はスクリプトなしで ID をリンクにするフッターバッジで、両者は併存できる。[仕様]
- 見た目を超えて Claude Code の挙動を変えたい・独自の UI を描きたい場合は mods の領域であり、status line の範囲外。
- status line は表示専用である。Claude の動作を止めたり許可したりする制御には使えない（制御は hooks・permissions の領域）。canon の判断で、公式ページはこの比較を明記していない。

## 3. 仕様の要約

正は `data/statusline.json`。ここでは判断に要る要点だけを書く。

### 設定

- `statusLine` は user settings（`~/.claude/settings.json`）または project settings に置く。`type` は `"command"`、`command` はスクリプトのパスまたはインラインのシェルコマンド。`command` はシェルで実行される。[仕様]
- `padding`: 水平方向の追加の余白（文字数）。既定 `0`。組み込みの余白に足される。[仕様]
- `refreshInterval`: イベント駆動の更新に加えて N 秒ごとにコマンドを再実行する。最小値は `1`。時計のような時間依存の表示や、メインセッションが idle の間にバックグラウンドのサブエージェントが git の状態を変える場合に設定する。未設定ならイベントだけで動く。[仕様]
- `hideVimModeIndicator`: `true` で組み込みの `-- INSERT --` 表示を消す。スクリプトが `vim.mode` を自分で描くときに設定し、二重表示を避ける。[仕様]
- settings の既定は未設定（status line なし）。[仕様]

### 更新の契機

スクリプトは、セッション開始時（再開を含む）に1回動き、その後は次で再実行される。[仕様]

- 新しい assistant メッセージ、`/compact` の完了、permission mode の変更、vim mode の切り替え
- settings の `command` の変更（デバウンスを飛ばして即時）
- `refreshInterval` の経過
- 直前に受け取ったデータ内のレート制限ウィンドウが `resets_at` に達したとき、または warm な prompt cache が `expires_at` に達したとき

更新は 300ms でデバウンスされる。更新が起きたとき前のスクリプトがまだ動いていれば、実行中のスクリプトはキャンセルされる。スクリプトを編集した場合、変更は次の更新契機から反映される。[仕様]

### 出力

- 複数行: `echo`・`print` の1回が1行になる。[仕様]
- 色: ANSI エスケープ（端末が対応していること）。[仕様]
- リンク: OSC 8 エスケープ（iTerm2・Kitty・WezTerm など対応端末。Cmd/Ctrl+クリック）。Terminal.app は非対応。`FORCE_HYPERLINK=1` で検出を上書きできる。[仕様]
- 端末のサイズは環境変数 `COLUMNS`（幅）と `LINES`（高さ）で渡される。`stty size` のように端末へ直接問い合わせる呼び出しは、スクリプトが端末に繋がっていないため失敗しうる。`…` で切れないよう、行は端末の幅より4桁以上狭くする（`padding` を設定したならその2倍も引く）。絵文字は2桁として数える。[仕様]
- 出力は、スクリプトが終了コード 0 で終わった後にだけ表示される。非 0 で終わる、または出力が空だと status line は空になる。[仕様]

> "Claude Code displays your script's output only after the script exits with code 0"

### 入力 JSON

- 全フィールドは `` `statusline:input-fields` ``。`optional: true` の要素は JSON に存在しないことがあり、`nullable: true` の要素は `null` になりうる。[仕様]
- `cwd` と `workspace.current_dir` は同じ値で、公式は `workspace.current_dir` を推奨する。[仕様]
- `context_window.used_percentage` は、ローカルセッションでは `total_input_tokens` を auto-compact ウィンドウ（auto-compact が無効なら `context_window_size`）に対する割合で表す。モデルの全コンテキストウィンドウに対する割合が要るときは `total_input_tokens * 100 / context_window_size` を自分で計算する。[仕様]
- `rate_limits` は claude.ai の Pro・Max・Ultra 契約者、または支出上限を設定した Claude apps gateway の背後でだけ現れ、セッションの最初の API 応答の後に入る。各ウィンドウ（`five_hour`・`seven_day`・`spend_limit`）は個別に無いことがあり、`resets_at` を過ぎると外れる。`spend_limit` の `used_usd`・`limit_usd`・`period` は `spend_limit` があっても無いことがある。[仕様]
- `prompt_cache` はメイン会話の最初の API 応答の後に現れ、サブエージェントのリクエストは数えない。[仕様]
- 前の API 応答の数値を反映するため、`/context`（応答後に追加された分の推定を加える）より status line の値が低く見えることがある。[仕様]

### 無効化・制限

- `disableAllHooks` が managed settings 以外で `true`（settings の優先順位を適用した後）の場合、Claude Code は managed settings の `statusLine` だけを実行する。managed の `statusLine` が無ければ status line は無効になる。`` `settings:keys/disableAllHooks` ``。[仕様]
- 組織が managed settings で `allowManagedHooksOnly` を設定していると、ユーザー・プロジェクトの `statusLine` は警告なしに無効になり、managed settings の値だけが有効になる。`` `settings:keys/allowManagedHooksOnly` ``。`--safe-mode` で起動したときも同じく managed の値に絞られる。[仕様]
- `statusLine` はシェルコマンドを実行するため、hooks と同じ workspace trust の規則に従う。フォルダの信頼ダイアログを承認するまで status line は空で、`claude --debug` に `Status line command skipped: workspace trust not accepted` と出る。[仕様]

### Windows

- Git Bash が入っていれば Git Bash 経由、無ければ PowerShell 経由で実行される。[仕様]
- Git Bash は引用符のないバックスラッシュをエスケープとして扱うので、`command` のパスはスラッシュで書く（`C:/Users/username/.claude/statusline.ps1`）。`~` も使える。[仕様]
- PowerShell スクリプトは `powershell -NoProfile -File <パス>` で呼ぶ。Git Bash 経由でも PowerShell 経由でも動く。[仕様]

## 4. 設計の指針

- **遅いコマンドをキャッシュする**。スクリプトはアクティブなセッション中に頻繁に動くので、`git status`・`git diff` は大きなリポジトリで遅延の原因になる。結果を一時ファイルに入れ、数秒ごとにだけ更新する。キャッシュのファイル名は、呼び出しをまたいで安定し、セッション間で一意でなければならない。`$$`・`os.getpid()`・`process.pid` は呼び出しごとに変わり、キャッシュを無効にする。入力の `session_id` を使う。[仕様]
- **スクリプトを速く保つ**。遅いスクリプトは終わるまで更新を止める。更新が重なると実行中のものはキャンセルされる。[仕様]
- **出力を短くする**。幅が限られるので、長い出力は切れるか見苦しく折り返される。複数行・エスケープシーケンスは、プレーンな1行より表示が崩れやすい。崩れたらプレーンテキストに単純化する。[仕様]
- **欠落と null を前提に書く**。`jq` では `// 0`・`// empty`、Python では `or 0`・`.get()`、Node では `?.` を使う。最初の API 応答の前は多くの値が `null` や 0 になる。[仕様]
- **イベント駆動に任せ、必要なときだけ `refreshInterval` を足す**。主セッションが idle のときイベント契機は静かになるので、時計や外部ソース由来の表示にだけ設定する。[仕様]
- **コンテキスト使用率は `used_percentage` を使う**。計算を自分で組み立てず、公式の事前計算値を使うのが最も単純で正確。[仕様]
- **統制のかかる環境では managed settings で配る**。`allowManagedHooksOnly` 下では managed の `statusLine` だけが動くので、組織で status line を揃えるなら managed settings に置く。[仕様]
- canon の判断として、status line は読み取り専用の表示に徹し、副作用（ファイル書き込み・ネットワーク）を持たせない。キャッシュの一時ファイルは例外とする。これは canon の規律で、公式の仕様ではない。

## 5. 生成の規約

1. スクリプトを `~/.claude/statusline.sh`（プロジェクトで共有するなら、リポジトリ内に置いて project settings から参照する）に書き、`chmod +x` する。`settings.json` に `statusLine` を足す。
2. 先頭で `input=$(cat)` として stdin を1度だけ読み、`jq -r` で必要なフィールドを取り出す。`jq` が無い環境では Python か Node を使う。
3. 欠落しうる・`null` になりうるフィールドにはフォールバックを付ける。
4. 色は ANSI エスケープ、リンクは OSC 8 で出し、`printf '%b'` を使う（`echo -e` よりシェル間で確実）。
5. 端末幅を使うときは `COLUMNS` を読み、`COLUMNS - 4` 以下に収める。
6. 配布前にモック入力で確かめる。

最小の設定:

```json
{
  "statusLine": {
    "type": "command",
    "command": "~/.claude/statusline.sh"
  }
}
```

最小のスクリプト（モデル名・ディレクトリ・コンテキスト使用率）:

```bash
#!/bin/bash
input=$(cat)
MODEL=$(echo "$input" | jq -r '.model.display_name')
DIR=$(echo "$input" | jq -r '.workspace.current_dir')
PCT=$(echo "$input" | jq -r '.context_window.used_percentage // 0' | cut -d. -f1)
echo "[$MODEL] ${DIR##*/} | ${PCT}% context"
```

モック入力での確認（公式の手順）:

```bash
echo '{"model":{"display_name":"Opus"},"workspace":{"current_dir":"/home/user/project"},"context_window":{"used_percentage":25},"session_id":"test-session-abc"}' | ./statusline.sh
```

[仕様]

## 6. 検証ルール

- **V-statusline-01**: settings の `statusLine` は、`type` が `"command"` で、`command` が空でない文字列のオブジェクトである。[仕様]
- **V-statusline-02**: `statusLine.padding` は数値、`statusLine.refreshInterval` は `1` 以上の数値、`statusLine.hideVimModeIndicator` は真偽値である（いずれも省略可）。[仕様]
- **V-statusline-03**: `command` が指すスクリプトファイルが存在し、実行ビットが付いている（インラインのコマンドは対象外）。[仕様]
- **V-statusline-04**: スクリプトが `jq` の式・辞書・プロパティで参照する入力のフィールドのパスは、`statusline:input-fields` のいずれかの `id`（または `id` のドット区切りの接頭辞）と一致する。[仕様]
- **V-statusline-05**: `statusline:input-fields` で `optional: true` または `nullable: true` のフィールドをスクリプトが参照する場合、フォールバック（`// 0`・`// empty`・`or 0`・`?.`・`.get()` など）が付いている。[仕様]
- **V-statusline-06**: モック入力（`statusline:input-fields` の必須のフィールドだけを持つ JSON）をスクリプトの stdin に渡すと、終了コード 0 で、stdout が空でない。[仕様]
- **V-statusline-07**: Windows 向けの `command` は、ファイルパスにバックスラッシュを使わない（スラッシュまたは `~` を使う）。[仕様]
- **V-statusline-08**: スクリプトがキャッシュのファイル名に使う識別子は `session_id` で、`$$`・`os.getpid()`・`process.pid` を含まない。[仕様]
- **V-statusline-09**: スクリプトの `COLUMNS` を使った幅の計算は、`COLUMNS - 4` 以下に収める（`padding` を設定したなら、その2倍も引く）。[仕様]

## 7. 品質基準

- **Q-statusline-01**: 表示する項目は、利用者が作業中に判断に使うものに絞られているか（コンテキスト使用率・コスト・ブランチなど）。目的の無い項目の羅列は、幅を食い、切れる原因になる。[仕様]（出力を短く保つ指針に基づく）
- **Q-statusline-02**: 遅い処理（`git status` など）はキャッシュされ、スクリプト全体が更新のデバウンス（300ms）に比べて十分速いか。[仕様]
- **Q-statusline-03**: 欠落・`null` の扱いが、フィールドごとの実際の出現条件（`rate_limits` は契約形態、`vim` は vim mode、`pr` は open な PR）に合っているか。出ない環境でエラーや空行にならないか。[仕様]
- **Q-statusline-04**: 色・リンク・複数行の装飾は、表示崩れのリスクに見合っているか。装飾が必要でないなら、プレーンな1行にしているか。[仕様]
- **Q-statusline-05**: 端末の対応に依存する機能（OSC 8 リンク）は、非対応の端末でも読めるか（リンクが効かなくても文字が壊れないか）。[仕様]
- **Q-statusline-06**: `refreshInterval` は本当に時間依存の表示があるときだけ設定され、間隔が必要以上に短くなっていないか。canon の判断で、公式は最小値 `1` を示すだけである。
- **Q-statusline-07**: 組織で配る status line は managed settings に置かれ、利用者が自分の設定で上書きする前提になっていないか。[仕様]
- **Q-statusline-08**: status line が表示専用に徹しているか（副作用を持たせない）。canon の規律で、公式の仕様ではない。

## 8. 出典

- spec
  - https://code.claude.com/docs/en/statusline.md
  - https://code.claude.com/docs/en/settings-reference.md
- insight
  - なし
