# Skills

## vscode-task-setup

プロジェクトにある開発コマンドを調べて、VS Code の `.vscode/tasks.json` を作成・更新するスキル。使えるコマンドを `dev`、`test`、`lint`、`format`、`build`、`typecheck`、`check` の共通ラベルに割り当てる。

### Install

スキルを使うプロジェクトのルートで実行する。

```bash
pnpx skills add https://github.com/ryotaKFC/ryotaKFC/tree/vscode-task-setup/skills/vscode-task-setup --skill vscode-task-setup -a codex
```

`pnpx` の代わりに `npx` でも実行できる。`-a codex` は Codex をインストール先に指定するオプション。

`main` にマージされた後は、リポジトリ名だけで指定できる。

```bash
pnpx skills add ryotaKFC/ryotaKFC --skill vscode-task-setup -a codex
```

### Usage

Codex に「`$vscode-task-setup` を使って、このプロジェクトの VS Code タスクを設定して」と依頼する。設定後は VS Code のコマンドパレットで `Tasks: Run Task` を開き、実行したいタスクを選ぶ。
