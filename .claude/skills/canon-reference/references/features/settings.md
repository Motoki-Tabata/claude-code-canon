---
feature: settings
sources:
  - https://code.claude.com/docs/en/settings.md
  - https://code.claude.com/docs/en/settings-reference.md
  - https://code.claude.com/docs/en/settings-example.md
  - https://code.claude.com/docs/en/managed-settings.md
  - https://code.claude.com/docs/en/claude-directory.md
  - https://code.claude.com/docs/en/cli-reference.md
  - https://code.claude.com/docs/en/env-vars.md
  - https://code.claude.com/docs/en/model-config.md
---

# settings

## 1. 概要

settings は、Claude Code の挙動（モデル・permissions・hooks・環境変数・status line など）を JSON のキーで変える仕組みである。Claude Code が直接適用する設定であり、CLAUDE.md のように Claude が指示として読むものではない。[仕様]

> "Unlike CLAUDE.md, which Claude reads as guidance, these are enforced whether Claude follows them or not."

読み込みは次のとおり。[仕様]

- 設定ファイルはセッション開始時に読まれ、実行中の編集は多くのキーでセッションに反映される（`permissions`・`hooks`・`apiKeyHelper` などの資格情報ヘルパーを含む）。一部のキーは起動時に一度だけ読まれ、編集しても実行中のセッションには届かない。
- 設定ファイルは厳密な JSON で、`//` コメントと末尾カンマは構文エラーになる。壊れたファイルは Settings Error として報告される。
- インストールしても設定ファイルは作られない。Claude Code が保存時に作る（`/config` の保存、承認プロンプトの「Yes, and don't ask again」など）。

## 2. 使う場面・使わない場面

- 強制したいこと（ツールの許可・拒否、hooks の配線、環境変数、sandbox、モデルの制限）は settings に置く。Claude が従うかどうかに依存しない。[仕様]
- 指示・慣習・文脈は CLAUDE.md に書く（settings のキーではない）。ただし組織が配る managed の CLAUDE.md は `claudeMd` キーでも `managed-settings.json` に直接書ける。[仕様]
- 個人の好みは user、チーム共有は project、個人のプロジェクト別上書きは local、組織の強制は managed に置く。

| スコープ | ファイル | 主な用途 |
|---|---|---|
| user | `paths:files/user:~/.claude/settings.json` | 個人設定。全プロジェクトに効く |
| project | `paths:files/project:.claude/settings.json` | チーム共有。コミットする |
| local | `paths:files/local:.claude/settings.local.json` | 個人のプロジェクト別上書き。コミットしない |
| managed | `paths:files/managed:managed-settings.json` ほか | 組織のポリシー。最優先 |

[仕様] `~/.claude.json` は Claude Code が自分用に書く状態ファイルで、アカウント・個人の MCP 設定・trust の判断・グローバル設定キーを持つ（`paths:files/user:~/.claude.json`）。

## 3. 仕様の要約

正は `settings:keys`・`settings:global-config-keys`・`env-vars:vars`・`env-vars:ignored-in-env`・`paths:files`。ここでは判断に要る範囲だけを書く。

### 3.1 優先順位

[仕様] 同じキーが複数にあるときは、次の順で高いものが使われる。

1. managed settings（`managed-settings.json`・MDM・server-managed）
2. コマンドライン（`--settings`）
3. project local（`.claude/settings.local.json`）
4. shared project（`.claude/settings.json`）
5. user（`~/.claude/settings.json`）

環境変数はこの階層に入らない。変数と設定キーの両方があるときは、組ごとに決まる（`ANTHROPIC_MODEL` は `model` キーより優先され、`ANTHROPIC_DEFAULT_MODEL` はどのファイルにも `model` が無いときだけ効く）。`env` ブロックは通常のキーで、上の階層に従う。

### 3.2 リストのマージ

[仕様] `permissions.allow` のようなリストのキーは、複数のファイルで設定されると結合される。例外として、`fallbackModel`（位置に意味があるため最優先ファイルの値が丸ごと使われる）、`modelPicker`（user・managed・`--settings` のうち最優先の値が丸ごと使われ、project・local では無視）、`availableModels`（managed が定義すれば managed の一覧がそのまま使われる）、`modelSettings`（モデルごとに解決）は結合されない。

managed の `managed-settings.d/` では、単一値は後のファイルが置き換え、リストは重複を除いて結合し、入れ子のブロックはキーごとにマージし、`extraKnownMarketplaces`・`managedMcpServers` は同名の後のエントリが丸ごと置き換える。`managed-settings.json` を先に、続けて `*.json` をアルファベット順に統合する。

### 3.3 スコープに制限があるキー

[仕様] `settings:keys` の `scopes` と `scope_label` が、キーを置ける場所を表す。

- `scope_label` が `User or managed`・`User, local, or managed`・`User`・`Managed` のキー、およびグローバル設定のキーは、共有の `.claude/settings.json`（リポジトリ）では効かない。リポジトリがユーザーを縛れないようにするための制限である。
- グローバル設定のキー（`settings:global-config-keys`）は `~/.claude.json` にだけ置く。`settings.json` に書いても無視される。
- `permissions.defaultMode` の `auto`・`bypassPermissions` は project・local からは有効にならない。
- project・local の `env` では、リポジトリが制御すべきでない変数が無視される（`env-vars:ignored-in-env`）。`ignored_from` が `project-local` のものは project・local の `env` で、`all-files` のものはどの設定ファイルの `env` でも無視される。
- 共有ファイルの `permissions.allow`・`permissions.additionalDirectories`・`extraKnownMarketplaces`・多くの `env` の値は、各自がフォルダを trust するまで適用されない。`deny` と `ask` は即座に適用される。

### 3.4 managed の例外

[仕様] 制限的な値に限り、managed より下位のスコープの値が優先されるキーがある。たとえば `permissions.blockReadsOutsideWorkingDirectories` と `permissions.blockWritesOutsideWorkingDirectories` はどのスコープの `true` も有効で、`permissions.denyInsteadOfPrompting` は `~/.claude/settings.json` か `--settings` の `true` が有効、`maxEffortLevel` は最も低い上限が適用される。全一覧は settings の「Exceptions to managed settings precedence」の表にある。

### 3.5 managed settings の配備

[仕様] managed settings の配布経路は、server-managed、MDM・OS ポリシー（macOS の `com.anthropic.claudecode` ドメイン・Windows の HKLM レジストリ）、ファイル、Windows の HKCU レジストリの4つ。ファイル配備の置き場所は OS ごとに異なり、`paths:files` の managed の行の `os_paths` が持つ。`C:\ProgramData\ClaudeCode\managed-settings.json` は読まれない。

複数の managed ソースが届くときは、`managedSourcesBehavior` が既定の `first-wins`（最上位の1つだけ）か `merge`（全部）かを決める。優先順は remote、MDM、ファイル、HKCU の順である。

### 3.6 status line と file suggestion のゲート

[仕様] `statusLine` と `fileSuggestion` には、次の2段のゲートがかかる（settings-reference の `#status-line-and-file-suggestion-gates`）。

- **全面オフ**: managed settings が `disableAllHooks` を設定しているとき、またはフォルダが hooks と同じ workspace trust の規則で信頼されていないとき。
- **managed に限定**: `allowManagedHooksOnly` が設定されているとき、`disableAllHooks` が managed の外で `true` のとき、`--safe-mode` で起動したとき。managed の値が配備されていればそれを実行し、無ければ警告なしでユーザーの値を飛ばす（status line は無効、`@` 補完は組み込みに戻る）。

### 3.7 CLI フラグと環境変数

[仕様] 1セッションだけ値を変えるには、`--settings`（ファイルまたはインライン JSON。managed の上限を超えられず、2 MiB 以下の通常ファイル。managed・グローバル設定のキーは設定できない）、キー専用のフラグ（`--model`・`--effort`・`--permission-mode`）、対になる環境変数を使う。`--setting-sources` は読むソース（`user`・`project`・`local`）を限る。`--settings` は永続化されない。

### 3.8 リポジトリの設定が届かない場面

[仕様] cloud セッションでは user・local の設定は読まれず、`managed-settings.json` や MDM も届かない（server-managed settings は届く）。プロジェクトの cloud スレッドでは、リポジトリの `.claude/settings.json` の permission ルール・hooks・`env` は適用されない。

## 4. 設計の指針

- **置く場所を先に決める**。チーム全員に効かせたい permissions・hooks・plugins・`env` は project、個人の好みは user、個人のプロジェクト別の上書きは local、強制は managed。[仕様]
- **リポジトリに置いてはならないキーを project に置かない**。`scope_label` が付くキーは project では効かない。効かないキーをコミットすると、効いているという誤解が残る。[仕様]
- **単一値は上書き、リストは結合として設計する**。project の `permissions.allow` に足した項目は user の項目を消さない。逆に、上位で置き換えたいキーはスコープごとの単一値であることを確かめる。[仕様]
- **強制が目的なら managed に置き、ロックのキーとセットにする**。`permissions.allow` は結合されるので、許可を managed に限るには `allowManagedPermissionRulesOnly`、MCP は `allowManagedMcpServersOnly`、hooks は `allowManagedHooksOnly` を併せて置く。[仕様]
- **秘密値を settings に書かない**。`env` の値は平文で全サブプロセスに渡る。API 認証情報は `apiKeyHelper` を使う。[仕様]
- **個人の上書きを共有ファイルに混ぜない**。local はコミットしない。手で作った場合は自分で gitignore に入れる（Claude Code が書き込んだときは global の git 除外に自動で入る）。[仕様]
- **`~/.claude.json` を生成物にしない**。Claude Code が書く状態ファイルで、編集は不要。グローバル設定キーは `/config` が書く。[仕様]

## 5. 生成の規約

canon の規律で、公式の仕様ではない。

- 生成する設定ファイルは `$schema` を先頭に置き、strict JSON（コメント・末尾カンマなし）で書く。`"$schema": "https://json.schemastore.org/claude-code-settings.json"` は公式の例が使う。スキーマは最新の CLI に遅れることがある。[仕様]
- 生成に使うキー名は `settings:keys` から選ぶ。そこに無いキーを書くときは、公式の settings-reference で確かめてから書く。
- 1つのファイルにはスコープで許されるキーだけを置く。
- 最小の例（project の共有設定）。[仕様]

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "allow": ["Bash(npm run lint)", "Bash(npm run test *)"],
    "deny": ["Read(./.env)", "Read(./.env.*)"]
  }
}
```

- managed の例（強制と排他）。[仕様]

```json
{
  "permissions": {
    "deny": ["Read(./.env)", "Read(./secrets/**)"],
    "disableBypassPermissionsMode": "disable"
  },
  "allowManagedPermissionRulesOnly": true
}
```

## 6. 検証ルール

- **V-settings-01**: `settings.json`・`settings.local.json`・`managed-settings.json`・`managed-settings.d/*.json` は strict JSON としてパースでき、トップレベルがオブジェクトである。[仕様]
- **V-settings-02**: project の `.claude/settings.json` のトップレベルのキーに、`settings:keys` の `scopes` が `project` を含まないキー、および `settings:global-config-keys` の `current` のキーが無い。[仕様]
- **V-settings-03**: `settings:global-config-keys` の `id` に一致するキーが `settings.json` 系のファイルにあれば、それは `kind` が `current` でも `removed` でも誤配置である（`~/.claude.json` にだけ置く）。[仕様]
- **V-settings-04**: `settings:keys` の `allowed_values` が配列のキーの値は、その配列のいずれかである（例: `permissions.defaultMode`）。[仕様]
- **V-settings-05**: `settings:keys` の `type` が `boolean` のキーの値は真偽値、`list` は配列、`object` はオブジェクト、`number` は数値である。[仕様]
- **V-settings-06**: project・local の設定ファイルの `env` のキーに、`env-vars:ignored-in-env` の `ignored_from` が `project-local` または `all-files` である名前・パターンが無い。[仕様]
- **V-settings-07**: どの設定ファイルの `env` のキーにも、`env-vars:ignored-in-env` の `ignored_from` が `all-files` である名前が無い。[仕様]
- **V-settings-08**: `env` の値はすべて文字列である。[仕様]
- **V-settings-09**: `permissions.defaultMode` が `auto` または `bypassPermissions` の設定は project・local のファイルにない。[仕様]
- **V-settings-10**: `settings:keys` の `scopes` が `managed` のみのキーは、`managed-settings.json`・`managed-settings.d/*.json` 以外のファイルにない。[仕様]
- **V-settings-11**: managed の設定ファイルは `paths:files/managed:managed-settings.json` の `os_paths` のいずれかの場所に置かれ、`managed-settings.d/` は同じディレクトリの直下にある。[仕様]
- **V-settings-12**: `statusLine` を設定するとき、`type` は `"command"` で `command` は文字列である。[仕様]

## 7. 品質基準

- **Q-settings-01**: 各キーは、そのキーを置けるスコープのうち最も狭く適切なファイルにある（個人の好みを project に、チーム全員に要る設定を local に置いていない）。[仕様]
- **Q-settings-02**: 強制が目的のキーは managed に置かれ、必要なロック（`allowManaged*Only`）が併せて設定されている。強制が要らないものを managed に置いていない。[仕様]
- **Q-settings-03**: リストのキーを複数スコープで設定するときは、結合されることを前提に重複や矛盾（allow と deny の食い違い）が無い。[仕様]
- **Q-settings-04**: `env` に秘密値が平文で書かれていない。認証は `apiKeyHelper` などのヘルパーを使っている。[仕様]
- **Q-settings-05**: 設定ファイルは最小である。既定値と同じ値や、生成の目的に関係しないキーを書いていない。canon の規律で、公式の仕様ではない。
- **Q-settings-06**: `statusLine`・`fileSuggestion` を project に置くときは、managed の `allowManagedHooksOnly` や `disableAllHooks` で飛ばされる場合があることを、読み手が理解できる形で説明がある。[仕様]
- **Q-settings-07**: 管理者が変更を強制する場面で、開発者が `--model`・`--permission-mode`・環境変数で変えられるキーを、対応するロックのキー（`deniedModels`・`permissions.disableBypassPermissionsMode`・`maxEffortLevel` など）で補っている。[仕様]

## 8. 出典

spec:

- https://code.claude.com/docs/en/settings.md
- https://code.claude.com/docs/en/settings-reference.md
- https://code.claude.com/docs/en/settings-example.md
- https://code.claude.com/docs/en/managed-settings.md
- https://code.claude.com/docs/en/claude-directory.md
- https://code.claude.com/docs/en/cli-reference.md
- https://code.claude.com/docs/en/env-vars.md
- https://code.claude.com/docs/en/model-config.md

insight: なし
