# Skills

## vscode-task-setup

プロジェクトにある開発コマンドを調べて、VS Code の `.vscode/tasks.json` を作成・更新するスキル。使えるコマンドを `dev`、`test`、`lint`、`format`、`build`、`typecheck`、`check` の共通ラベルに割り当てる。

Stream Deck でテスト、リント、Git 操作などのボタンの実行先を、開いているプロジェクトに応じて切り替えるために使う。VS Code のタスクラベルを揃えておくと、同じ `test` ボタンで各プロジェクトのテストを実行できる。

### Install

スキルを使うプロジェクトのルートで実行する。

```bash
pnpx skills add ryotaKFC/ryotaKFC --skill vscode-task-setup -a codex
```

`pnpx` の代わりに `npx` でも実行できる。`-a codex` は Codex をインストール先に指定するオプション。

### Usage

Codex では `$vscode-task-setup` を明示的に呼び出したときだけ動く。「`$vscode-task-setup` を使って、このプロジェクトの VS Code タスクを設定して」と依頼する。設定後は VS Code のコマンドパレットで `Tasks: Run Task` を開き、実行したいタスクを選ぶ。
