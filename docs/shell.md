# zsh の使い方

[ローカル設定](#マシン固有の設定) · [起動順](#起動時に読むファイル) · [略語](#略語と移動) · [キー操作](#入力補助と履歴) · [自作の関数](#自作の関数)

## マシン固有の設定

`~/.config/zsh/` に必要なファイルだけを作る。共通設定の末尾で読み込むため、マシンごとに値を上書きできる。どちらも chezmoi の管理対象外で、別のマシンには配布されない。

### コマンドやスクリプトでも使う設定

`~/.config/zsh/.zshenv.local` に環境変数や PATH を書く。起動のたびに実行するので、画面出力や入力待ちを伴う処理は避ける。

```zsh
export PROJECT_ROOT="$HOME/src"
if [[ -d "$HOME/.example/bin" ]]; then
    path=("$HOME/.example/bin" $path)
fi
```

`export` した値は zsh から起動したプロセスにも渡る。特定のプロジェクトだけで使う値には [direnv](commands.md#direnv) が使える。cron や systemd がプログラムを直接起動する場合は、実行元で環境変数を設定する。

### 端末を操作するときだけ使う設定

`~/.config/zsh/.zshrc.local` にエイリアス、補完、ツールの初期化処理を書く。

```zsh
alias work='cd ~/src'
if command -v sometool >/dev/null 2>&1; then
    eval "$(sometool init zsh)"
fi
```

`sometool` は利用するツールの初期化コマンドに置き換える。上の例を保存したら、新しい zsh で確認する。

```sh
zsh -c 'print -r -- "$PROJECT_ROOT"'
zsh -ic 'alias work'
```

インストーラが共通設定に直接追記した場合は、[追記された行を移す手順](chezmoi.md#インストーラに設定を書き換えられたとき) を参照する。

## 起動時に読むファイル

`~/.zshenv` が `ZDOTDIR` を `~/.config/zsh` に設定し、その中の `.zshenv` を読み込む。以降のファイルも同じディレクトリにある。

| 起動例 | `.zshenv` | `.zprofile` | `.zshrc` |
| --- | --- | --- | --- |
| `zsh -c 'pwd'` | 読む | — | — |
| `zsh -lc 'pwd'` | 読む | 読む | — |
| `zsh -ic 'pwd'` | 読む | — | 読む |
| 対話ログイン（SSH など） | 読む | 読む | 読む |

`.zprofile` はログイン時に PATH の順序を整える。`.zshrc` は補完やプラグインを初期化する。ホーム直下の `~/.zshrc` は、そこに書き込むツールのために用意したリンクである。

## 略語と移動

略語の後で Space を押すと、展開後のコマンドを編集できる。`eza` があれば `ls` はアイコン、Git 状態、ファイル種別を表示する。元の `ls` は `command ls` で呼べる。

| 入力 | 動作 |
| --- | --- |
| `ll` / `la` | 詳細表示 / 隠しファイルも含めて詳細表示 |
| `lt` / `l` | ツリー表示 / 画面を消して一覧表示 |
| `gcd` | ghq のリポジトリを fzf で選んで移動 |
| `z dotfiles` | zoxide の移動履歴から候補を選んで移動 |
| `zi` | 移動履歴を対話的に検索 |

共有する略語は `chezmoi edit ~/.config/zsh-abbr/user-abbreviations` で追加する。例は `abbr gs="git status"`。同じパスを `chezmoi apply` に渡し、新しい端末を開く。

## 入力補助と履歴

| キー | 動作 |
| --- | --- |
| Tab | 補完候補を表示・選択 |
| → / Ctrl-E | 行末で履歴からの提案を受け入れる |
| Alt-F | 次の単語まで進む |
| Ctrl-R | fzf で履歴を検索 |
| Ctrl-T | 選んだファイルのパスを挿入 |
| Alt-C | 選んだディレクトリに移動 |
| Esc / Ctrl-C | fzf を中止 |

履歴は `~/.local/state/zsh/history` に最大 10 万件を保存し、端末間で共有する。重複は最新の 1 件にまとめ、行頭にスペースを付けたコマンドは履歴から除外する。`!!` などで展開した行は実行前に編集できる。

## 自作の関数

`zshFunctions` が有効なら、`y` で Yazi を開き、`q` で終了するとシェルも最後のディレクトリへ移る。元の場所に残るには `Q` で終了する。

関数を追加するには、管理元の [functions](../dot_config/zsh/functions) に関数名と同じ名前のファイルを作る。例えば `mkcd` には本体だけを書く。

```zsh
emulate -L zsh
mkdir -p -- "$1" && cd -- "$1"
```

`chezmoi apply ~/.config/zsh/functions` の後、新しいシェルで `mkcd sample` を試す。先頭が `_` のファイルは補完用として自動登録の対象から外れる。

## 起動時の切り分け

- **補完が古い**ときは `~/.cache/zsh/zcompdump` を退避し、新しい端末を開く。
- **Node.js の版が切り替わらない**ときは `fnm list` と `print -r -- "$FNM_MULTISHELL_PATH"` を確認する。実行時ディレクトリが読み取り専用なら既定版を使う。
- **プロンプトが出ない**ときは `echo "$TERM"` と `[[ -t 2 ]]` を確認する。標準エラーが端末につながり、TERM が空でも `dumb` でもない場合に Starship を初期化する。
