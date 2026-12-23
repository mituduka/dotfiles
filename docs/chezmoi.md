# chezmoi の運用

[変更先](#変更先を選ぶ) · [インストーラの追記](#インストーラに設定を書き換えられたとき) · [配布](#他のマシンへ配る) · [ツールの追加](#ツールを追加する) · [外部アセット](#外部アセットの更新) · [トラブル対応](#困ったとき)

## 変更先を選ぶ

| 変更したい内容 | 編集先 |
| --- | --- |
| このマシンの環境変数・PATH | `~/.config/zsh/.zshenv.local` |
| このマシンのエイリアス・補完 | `~/.config/zsh/.zshrc.local` |
| 全マシンで共有する zsh 設定 | `chezmoi edit ~/.config/zsh/.zshenv` または `chezmoi edit ~/.config/zsh/.zshrc` |
| このマシンの導入項目や Git の名前 | `chezmoi edit-config` |

`.local` の 2 ファイルは必要なときに作成する。どちらも [.chezmoiignore](../.chezmoiignore) で除外している。保存後は新しい zsh を開く。[ローカル設定の例](shell.md#マシン固有の設定)

### 初回の回答を確認する

`chezmoi init` は新しい質問への回答をその場で表示し、最後に保存済みの選択も一覧にする。Git の名前とメールアドレスだけを引数で渡しても、残りは対話で選べる。

```sh
chezmoi init --promptString "Git user.name=Example,Git user.email=dev@example.org"
```

すべての選択に既定値を使うときは `--promptDefaults` を付ける。保存済みの回答は通常そのまま使われる。

### 共通設定を編集する

`~/.zshrc` はシンボリックリンクなので、リンク先を指定する。ファイルを指定して適用すれば、パッケージ導入などのスクリプトを実行せずに済む。

```sh
chezmoi source-path ~/.config/zsh/.zshrc
chezmoi edit ~/.config/zsh/.zshrc
chezmoi diff ~/.config/zsh/.zshrc
chezmoi apply ~/.config/zsh/.zshrc
zsh -n ~/.config/zsh/.zshrc
```

最後のコマンドは構文を調べる。エラーがなければ、新しい端末で動作を確かめる。

### ファイル名と管理範囲

| 管理元の例 | 配置先・意味 |
| --- | --- |
| `dot_zshenv` | `~/.zshenv`。`dot_` は先頭のドット |
| `dot_config/zsh/dot_zshrc.tmpl` | `~/.config/zsh/.zshrc`。テンプレートを展開して配置 |
| `symlink_dot_zshrc` | `~/.zshrc`。ファイルの内容がリンク先 |
| `dot_local/bin/executable_cleanup-python.sh` | `~/.local/bin/cleanup-python.sh` に実行権限を付ける |
| `private_dot_ssh/config` | `~/.ssh` へのアクセスを所有者に限定する例 |

既存ファイルを共有するには、内容を確認して `chezmoi add ~/.config/foo/config` を実行する。環境別に値を変える場合は `--template` を付ける。`chezmoi forget` はホームに残して管理を解除する。`chezmoi destroy` はホームのファイルも削除する。

## インストーラに設定を書き換えられたとき

自動編集を省ける場合はそのオプションを使う。例えば OpenCode では `--no-modify-path` を指定する。

すでに追記された場合は、上書きの確認で `skip` か `quit` を選び、先に差分を見る。

```sh
chezmoi diff ~/.config/zsh/.zshrc ~/.config/zsh/.zshenv
```

`-` の行は適用すると消える。インストーラが追加した行を次のように移す。

1. このマシンだけで使う PATH は `.zshenv.local`、対話用の初期化処理は `.zshrc.local` に書き写す。全マシンで使う行は `chezmoi edit` で共通設定に加える。
2. 元のファイルから移した行だけを削除する。テンプレートから生成したファイルに `chezmoi re-add` は使えない。
3. 差分をもう一度確認する。ほかの変更があれば、必要な行を保存してから対象ファイルを適用する。

```sh
chezmoi diff ~/.config/zsh/.zshrc
chezmoi apply ~/.config/zsh/.zshrc
chezmoi verify ~/.config/zsh/.zshrc
```

`.zshenv` も変更した場合は同様に確認する。新しい端末で補完やエイリアスを試し、`zsh -c 'command -v sometool'` で非対話シェルからも実行できるか調べる。`sometool` は実際のコマンド名に置き換える。

## 他のマシンへ配る

`chezmoi apply` が読むのは `chezmoi source-path` のディレクトリである。開発用の clone と管理元が別なら、片方を編集してももう一方には反映されない。

```sh
src=$(chezmoi source-path)
git -C "$src" status -sb
git -C "$src" diff
```

- **管理元で編集した場合**は、適用結果を確認し、そのディレクトリで変更対象を選んでコミット・プッシュする。
- **開発用の clone で編集した場合**は、そこでコミット・プッシュする。管理元に未保存の変更がないことを確かめて `chezmoi update` を実行する。
- **受け取る側で先に差分を見たい場合**は、以下のように取得と適用を分ける。

```sh
git -C "$(chezmoi source-path)" pull --ff-only
chezmoi diff --exclude=scripts
chezmoi status --include=scripts
```

差分を確認したら `chezmoi apply` を実行する。新しい選択項目を有効にするには、適用前に `chezmoi init` で未回答の項目に答える。

## ツールを追加する

| 変更点 | 編集するファイル |
| --- | --- |
| macOS の Homebrew、Linux のパッケージ対応表 | [パッケージ導入スクリプト](../.chezmoiscripts/run_once_before_10-install-packages.sh.tmpl) |
| リリースバイナリ、フォント、プラグイン、スキル | [外部アセット定義](../.chezmoiexternal.toml.tmpl) |
| AI エージェントの導入先と実行条件 | [エージェント導入スクリプト](../.chezmoiscripts/run_after_60-install-ai-agents.sh.tmpl) |

Linux の対応表は `コマンド名:Debian 系のパッケージ名:Arch のパッケージ名` の順。対象外の欄には `-` を書く。例えば `fd:fd-find:fd`。実行ファイルの配置先は [PATH の優先順位](design.md#ファイルの置き場と-path-の順序) に合わせる。

### 任意のセットアップを足す

1. [.chezmoi.toml.tmpl](../.chezmoi.toml.tmpl) の `$options` に、既存の `openCode` を例にキー、表示名、質問、既定値を追加する。一覧表示と `[data]` への保存は同じ定義を使う。
2. [.chezmoidata.toml](../.chezmoidata.toml) に未回答時の既定値を追加する。既存のマシンでも次の `apply` でキーを参照できる。
3. 導入スクリプトや設定テンプレートに条件を付ける。例えば OpenCode なら `{{ if .openCode }}` と `{{ end }}` で囲む。OS ごとの分岐には `.chezmoi.os`（`linux` / `darwin`）、CPU には `.chezmoi.arch`（`amd64` / `arm64`）を使う。
4. [初回の質問一覧](../README.md#取得と確認) を更新し、有効・無効の両方で展開結果を確認する。

```sh
chezmoi execute-template '{{ .chezmoi.os }} {{ .chezmoi.arch }}'
chezmoi cat ~/.config/zsh/.zshrc
chezmoi apply --dry-run --verbose
```

## スクリプト

`chezmoi status` の `R` は実行予定のスクリプトを示す。全体を適用した直後も、毎回実行するものは表示される。

| 実行条件 | [スクリプト](../.chezmoiscripts) の番号と処理 |
| --- | --- |
| 配置前、展開した内容ごとに一度 | 10 パッケージ導入 |
| 配置後、内容が変わったとき | 30 tmux プラグイン、40 フォントキャッシュ |
| 全体適用のたびに必要性を確認 | 20 ログインシェル、25 旧バイナリ、50 Node.js、55 Rust、57 Go、60 AI エージェント |

`run_once_` は過去に成功した内容を記録する。`run_onchange_` は直前の内容と比較する。導入失敗を警告だけで終えるスクリプトもあるため、対象のコマンドが使えるか別途確認する。

## 外部アセットの更新

管理元で [更新スクリプト](../scripts/update-externals.sh) を実行する。引数なしなら新しい版とチェックサムを照合し、`--diff` なら Claude Code 用スキルの変更を表示する。

```sh
cd "$(chezmoi source-path)"
scripts/update-externals.sh
scripts/update-externals.sh --diff
```

更新内容を確認したら、次の手順で定義を書き換える。同じ版のチェックサムが変わっていたら、配布元の変更を調べてから進める。

```sh
scripts/update-externals.sh --write
git diff -- .chezmoiexternal.toml.tmpl
```

定義を確認し、`chezmoi apply --refresh-externals` で再取得する。再取得だけでは固定した版は変わらない。

## 困ったとき

| 症状 | 確認すること |
| --- | --- |
| 適用後も差分がある | `chezmoi status --exclude=scripts` でファイルだけを確認 |
| 初回導入が途中で止まった | 最初のエラーを解消し、`chezmoi apply` を再実行。後続のファイルが未配置の場合がある |
| 質問をやり直したい | `chezmoi init --prompt`。一部だけ変えるなら `chezmoi edit-config` |
| No にしたツールが残っている | 導入済みの実体やデータは残る。`type -a` で場所を確認 |
| エディタやマージツールが開かない | `chezmoi doctor` で該当するコマンドを確認。テンプレートは `chezmoi edit` で編集 |
