# dotfiles

[chezmoi](https://www.chezmoi.io/) で zsh、Git、tmux、CLI ツールと開発環境をセットアップする。macOS（Apple Silicon）、Ubuntu、Arch Linux、WSL2 の Ubuntu に対応する。Linux の対象は x86_64 と aarch64。

| やりたいこと | マニュアル |
| --- | --- |
| このマシンだけに環境変数やエイリアスを追加する | [zsh のローカル設定](docs/shell.md#マシン固有の設定) |
| 共通設定を変更する、インストーラの追記を移す、別のマシンに配る | [chezmoi の運用](docs/chezmoi.md) |
| ファイルを探す、開発環境や AI エージェントを使う | [コマンド早見表](docs/commands.md) |
| SSH の切断後に作業を再開する | [tmux の操作](docs/tmux.md) |
| PATH の優先順位や更新方法を調べる、旧設定から移行する | [設計と移行](docs/design.md) |

## 初回セットアップ

既存の設定がある場合は、先に `~/.zshenv`、`~/.zshrc`、`~/.config/zsh/` のバックアップを取る。適用すると `~/.zshrc` はシンボリックリンクになる。Linux では [旧構成のバイナリの削除条件](docs/design.md#旧構成からの移行) も確認する。

| 環境 | 実行前に確認すること |
| --- | --- |
| Ubuntu / Debian 系 | `curl` がなければ `sudo apt install curl`。パッケージ導入には root 権限または sudo が必要 |
| Arch Linux | パッケージ導入時に `pacman -Syu --noconfirm` でシステム全体を更新する |
| macOS | Homebrew を使用する。初回導入時に管理者パスワードを求められることがある |
| WSL2 / SSH | GUI 関連の設定が不要ならヘッドレスを選ぶ。WSL2 の既定は Yes |

GUI 環境では HackGen Console NF と Ghostty の設定を配置する。macOS と Arch では Ghostty 本体も導入対象になる。Ubuntu で本体が必要な場合は [Ghostty の導入手順](https://ghostty.org/docs/install) を参照する。

### 取得と確認

chezmoi が未導入なら、次のコマンドで `~/.local/bin` に入れる。

```sh
sh -c "$(curl -fsLS https://get.chezmoi.io)" -- -b "$HOME/.local/bin"
export PATH="$HOME/.local/bin:$PATH"
```

次のコマンドで設定を取得し、初回の質問に答える。

```sh
chezmoi init mituduka
```

Git の名前とメールアドレスは必須。選択項目は `y` または `n` で即座に確定する。既定値を使うときだけ Enter を押す。最後の一覧で `n` を押すと保存を中止する。

| 選択項目 | 既定 | Yes の場合 |
| --- | --- | --- |
| ヘッドレス | 環境から判定 | フォントと Ghostty の導入・設定を省く。macOS は GUI 固定 |
| Claude Code / Codex CLI / GitHub Copilot CLI / OpenCode | 各 No | 個別に導入。Linux の Codex CLI には bubblewrap も導入 |
| Node.js | No | fnm で Node.js 24 系を既定にする |
| Rust | No | rustup で stable を導入 |
| 自作の zsh 関数 | Yes | Yazi 終了時にシェルの作業ディレクトリを移す `y` を追加 |

### 適用と動作確認

```sh
chezmoi diff --exclude=scripts
chezmoi status --include=scripts
```

差分と実行予定のスクリプトを確認してから適用する。Go は全体を適用するたびに最新の安定版を確認する。

```sh
chezmoi apply
chezmoi verify --exclude=scripts
```

`verify` が終了コード 0 なら管理ファイルは一致している。ツールの導入結果は、新しい端末で `command -v go` や `opencode --version` などを実行して確かめる。ログインシェルを変更した場合は再ログインする。SSH なら接続し直す。非対話環境でシェルの変更をスキップした場合は、通常の端末で `chsh -s "$(command -v zsh)"` を実行する。

## 設定を変更する

| 目的 | 操作 |
| --- | --- |
| 新しく増えた質問だけに答える | `chezmoi init` |
| 全項目を選び直す | `chezmoi init --prompt` |
| 保存済みの回答を編集する | `chezmoi edit-config` |
| 他のマシンで配布した変更を取り込む | 作業ツリーを確認して `chezmoi update` |

回答は通常 `~/.config/chezmoi/chezmoi.toml` の `[data]` に保存される。変更後は `chezmoi diff` で確認し、`chezmoi apply` で反映する。No に切り替えても導入済みのツールは残る。

設定の追加先に迷ったら、[共通設定とローカル設定の使い分け](docs/chezmoi.md#変更先を選ぶ) を参照する。
