---
name: vscode-task-setup
description: ユーザーが $vscode-task-setup を明示的に呼び出したときだけ使う。Stream Deck 用に .vscode/tasks.json と VS Code ユーザーの keybindings.json を作成・更新する。開発タスク、Git 操作、GitHub を開くボタンに対応する。
---

# VS Code 開発タスクの設定

ユーザーが `$vscode-task-setup` で明示的に呼び出したときだけ、以下の手順を実行する。

リポジトリごとの開発コマンドを `.vscode/tasks.json` に定義し、タスクラベルを揃える。同じ Stream Deck の `test` ボタンで、前面の VS Code ウィンドウに開いているプロジェクトのテストを実行できる。通常は、リポジトリの `.vscode/tasks.json` と [VS Code ユーザーの `keybindings.json`](#ショートカットの登録) を作成・更新する。対象のファイルやボタンを指定された場合は、その範囲で作業する。

## リポジトリの開発タスク

1. パッケージのマニフェスト、ロックファイル、Makefile、既存の設定やドキュメントを読み、技術スタック、パッケージマネージャー、実行ディレクトリを確認する。
2. 既存の `.vscode/tasks.json` を読み、標準ラベルごとにタスクを追加または更新する。定義済みのスクリプト、ターゲット、設定済みコマンドを優先し、実行方法を確認できないラベルは追加しない。特に `check` 用のコマンドがなければ、ほかのタスクを組み合わせて新設しない。
3. 各タスクの作業ディレクトリを明示する。シェルタスクとプロセスタスクでは `options.cwd` に `${workspaceFolder}` または対象のサブディレクトリを指定する。新規ファイルではタスク定義のバージョンを `2.0.0` にする。
4. `.vscode/tasks.json` の作成・更新時は、次の固定コメントをファイルの先頭（`{` の前）に1回だけ入れる。同じ文言がすでにあれば、その行を再利用する。

   ```jsonc
   // Stream Deck の同じボタンで、開いているプロジェクトのテストやリントを実行できるよう、VS Code のタスクラベルをプロジェクト間で揃えています。
   ```

5. 固定コメントが先頭に1回だけあることを確認する。JSONC として構文を検証し、VS Code のタスク定義に照らして、変更したタスクのラベル、必須フィールド、作業ディレクトリ、参照先を確認する。検証のために開発コマンド自体を実行しない。追加・更新したラベルと、対応するコマンドが見つからなかったラベルを報告する。

## 標準ラベル

- `dev`
- `test`
- `lint`
- `format`
- `build`
- `typecheck`
- `check`

技術スタックにかかわらず、このラベルをそのまま使う。既存の独自タスクと関連設定を保ち、依存パッケージや外部通信、デプロイ、破壊的操作を無断で追加しない。

## Stream Deck の共通設定

1 ウィンドウに 1 リポジトリを開く運用を前提にする。Git の Fetch・Pull・Push は VS Code 組み込みのコマンドを使う。GitHub ボタンのタスクは `Tasks: Open User Tasks` が開く VS Code のユーザー設定に一度だけ登録する。

既存の `github:open` を確認し、同じ動作なら再利用する。新規ファイルでは `version` を `2.0.0` にし、次の定義を `tasks` 配列に入れる。ウィンドウのルートで `gh browse` を実行し、Git のリモート設定から対象リポジトリを特定する。VS Code のタスクから `gh` が見つからない場合は、確認できた実行ファイルの絶対パスを使う。`gh` が未導入なら、GitHub ボタンの追加に必要な前提として報告する。

```json
{
  "label": "github:open",
  "type": "process",
  "command": "gh",
  "args": ["browse"],
  "options": { "cwd": "${workspaceFolder}" },
  "problemMatcher": []
}
```

## ショートカットの登録

1. `Preferences: Open Keyboard Shortcuts (JSON)` が開く、対象の VS Code プロファイルのユーザー `keybindings.json` を特定する。ファイルが存在しなければ、確認した場所に JSON 配列を作成する。既存ファイルは JSONC として読み、他の割り当てやコメントを保って必要な項目を追加する。
2. `.vscode/tasks.json` に実在する標準ラベルを `workbench.action.tasks.runTask` の `args` に指定する。Git は組み込みコマンド ID を指定し、GitHub は `gh` とユーザータスクの `github:open` が揃ったときに割り当てる。別のリポジトリで使う既存の割り当ては保つ。
3. 同じ動作の割り当てや既存の Stream Deck キーを優先して再利用する。新規登録には下の例を使い、必要な項目だけ追加する。使われているキーと衝突する場合は、未使用の組み合わせを選ぶ。
4. 保存後に JSONC の構文、追加したキーの重複、`args` が参照するタスクを確認する。Pull や Push を登録内容の確認のために実行しない。変更したファイルと、ボタン名に対応するキーを報告する。

```json
[
  { "key": "ctrl+alt+shift+1", "command": "git.fetch" },
  { "key": "ctrl+alt+shift+2", "command": "git.pull" },
  { "key": "ctrl+alt+shift+3", "command": "git.push" },
  { "key": "ctrl+alt+shift+4", "command": "workbench.action.tasks.runTask", "args": "github:open" },
  { "key": "ctrl+alt+shift+5", "command": "workbench.action.tasks.runTask", "args": "test" },
  { "key": "ctrl+alt+shift+6", "command": "workbench.action.tasks.runTask", "args": "lint" },
  { "key": "ctrl+alt+shift+7", "command": "workbench.action.tasks.runTask", "args": "dev" },
  { "key": "ctrl+alt+shift+8", "command": "workbench.action.tasks.runTask", "args": "build" },
  { "key": "ctrl+alt+shift+9", "command": "workbench.action.tasks.runTask", "args": "typecheck" },
  { "key": "ctrl+alt+shift+0", "command": "workbench.action.tasks.runTask", "args": "check" },
  { "key": "ctrl+alt+shift+f", "command": "workbench.action.tasks.runTask", "args": "format" }
]
```

Stream Deck では Visual Studio Code に紐づけた Smart Profile に `System → Hotkey` を置き、`keybindings.json` と同じキーを登録する。たとえば `ctrl+alt+shift+1` は macOS の `⌃⌥⇧1` にあたる。GitHub ボタンは別のリポジトリを開いたウィンドウでも試し、表示先が切り替わることを確かめる。
