# 設計と移行

[PATH](#ファイルの置き場と-path-の順序) · [導入と更新](#導入と更新のタイミング) · [AI エージェント](#ai-エージェントの入れ方) · [旧構成からの移行](#旧構成からの移行)

## ファイルの置き場と PATH の順序

[.zshenv のテンプレート](../dot_config/zsh/dot_zshenv.tmpl) は次の順に実行ファイルを探す。zsh の `typeset -gU path PATH` で重複を取り除き、最初の位置を残す。

| 順位 | ディレクトリ | 主な用途 |
| --- | --- | --- |
| 1 | `~/.local/bin` | 個人用コマンド、AI エージェント、Linux の互換リンク |
| 2 | `~/.opencode/bin` | OpenCode |
| 3 | `~/.local/share/fnm/aliases/default/bin` | Node.js の既定版（有効時） |
| 4 | `~/.local/share/cargo/bin` | rustup と Cargo のコマンド（有効時） |
| 5 | `~/.local/share/dotfiles/go/current/bin` | 検証済みの Go |
| 6 | `/usr/local/sbin`、継承した PATH | OS や Homebrew のコマンド |
| 7 | `~/.local/share/dotfiles/bin` | Linux で配布パッケージを補うバイナリ |

親シェルがすでに末尾のディレクトリを含む場合は、先に現れた位置が残る。対話シェルで fnm が有効になると、シェル専用の Node.js が先頭に入る。実際の順序は `print -l $path`、同名の候補は `type -a node` などで確認する。

macOS ではログイン時の `path_helper` と対話時の `brew shellenv` が PATH を組み替える。それぞれの後で `_dotfiles_set_path` を呼び、個人用コマンドの優先順位を戻す。

### zsh の設定を分ける理由

`~/.zshenv` は `ZDOTDIR` を `~/.config/zsh` に固定する。親プロセスの XDG 設定が異なっても、chezmoi が配置したファイルを読める。`~/.zshrc` はインストーラがホーム直下に追記する場合に備え、実際の設定へのリンクにしている。

環境変数は `.zshenv`、履歴・補完・プロンプトは `.zshrc` に置く。スクリプトから起動する zsh に、対話用のオプションや初期化コストを持ち込まずに済む。[マシン固有の設定](shell.md#マシン固有の設定) は各ファイルの最後に読み込む。

Ghostty は Option と左右矢印の組み合わせを専用のキー列で送る。zsh はそのキー列を単語移動に、tmux はペイン移動に使う。macOS の Ghostty では Ctrl-Enter でクイックターミナルを切り替えられる。

## 導入と更新のタイミング

| 対象 | 導入・更新方法 |
| --- | --- |
| OS パッケージ | [スクリプト 10](../.chezmoiscripts/run_once_before_10-install-packages.sh.tmpl) が展開後の内容ごとに一度実行 |
| Linux の配布バイナリ、フォント、Claude Code 用スキル | 版やリビジョンとチェックサムを定義で固定。[更新手順](chezmoi.md#外部アセットの更新) に従う |
| zsh プラグイン、TPM | chezmoi の外部 Git リポジトリとして取得。tmux の各プラグインは TPM で管理 |
| Go | 全体の適用時に公式の安定版を照合。新しい版は SHA-256 と起動を確認してから `current` リンクを切り替える |
| Node.js、Rust、AI エージェント | 選択したツールの導入状況を毎回確認。未導入ならインストールを試みる |

macOS では Homebrew を使う。Linux では apt または pacman にパッケージの有無を問い合わせ、一括導入に失敗すると個別に再試行する。Debian 系で実行ファイル名が異なる場合は、`batcat` と `fdfind` に対して `bat` と `fd` のリンクを作る。

Arch で chezmoi パッケージが見つかれば pacman を使う。それ以外の Linux では必要に応じて実行中のバイナリを `~/.local/bin` に複製する。初回導入後は `command -v chezmoi` で実体を確認できる。

### Arch の全システム更新

パッケージ一覧だけを更新して一部のパッケージを導入すると、既存のライブラリと版が合わなくなることがある。スクリプト 10 は `pacman -Syu --noconfirm` でシステム全体を更新する。設定ファイルだけを反映したいときは `chezmoi apply ~/.config/zsh/.zshrc` のように対象を指定する。

### 古いディストリでも動く形で配る

Linux 向けの配布物には、ビルド環境の glibc より古い環境で起動できないものがある。外部アセットを追加するときは対応する CPU と libc を確認し、必要に応じて musl 版を選ぶ。ダウンロードに成功しても、起動できるかは対象環境で確かめる。

## AI エージェントの入れ方

[スクリプト 60](../.chezmoiscripts/run_after_60-install-ai-agents.sh.tmpl) は、選択済みで PATH から見つからないツールを公式インストーラで導入する。初回適用では新しい PATH がまだ反映されていないため、以下の対策を取る。

- Claude Code、Codex CLI、GitHub Copilot CLI の導入前に `~/.local/bin` を PATH に加える。Codex は `CODEX_NON_INTERACTIVE=1` で起動確認を省く。
- OpenCode は `~/.opencode/bin/opencode` も直接確認する。`--no-modify-path` でシェル設定への自動追記を止める。
- 導入後は実行ファイルを確認する。失敗時は警告を出し、次の全体適用で再試行する。

### Linux で Codex のサンドボックスを確認する

Codex CLI を選ぶと Linux のパッケージ一覧に `bubblewrap` が加わる。`bwrap: loopback: Failed RTM_NEWADDR` が出たら、Codex の外で次を実行する。

```sh
command -v bwrap
bwrap --ro-bind / / --unshare-net -- /bin/echo OK
```

`OK` が出たら Codex を再起動する。失敗する場合は OS のユーザー名前空間と AppArmor の設定を確認する。このリポジトリは OS 標準のプロファイルを使う。[Codex のサンドボックス要件](https://developers.openai.com/codex/concepts/sandboxing#prerequisites)

## Node.js を fnm で入れる

非対話シェルでは固定パスから既定版を使う。対話シェルでは `fnm env --use-on-cd` がシェルごとのリンクを作り、プロジェクトの版に切り替える。`XDG_RUNTIME_DIR` が設定済みで書き込めない場合は初期化を省く。

## Rust を rustup で入れる

`RUSTUP_HOME` と `CARGO_HOME` はそれぞれ `~/.local/share/rustup` と `~/.local/share/cargo` を指す。以前の `~/.cargo/bin` が PATH に残っていれば、`type -a cargo` と `rustup show` で使用中のツールチェーンを確認する。

## 旧構成からの移行

| 確認箇所 | 移行方法 |
| --- | --- |
| `~/.gitconfig` | `git config --show-origin --list` で設定元を確認。後から読まれる旧設定の必要な行を移して退避 |
| `~/.zprofile` | 必要な設定を `~/.config/zsh/` に移す。`ZDOTDIR` 設定後はホーム直下のファイルを読まない |
| pyenv / miniforge | `DRY_RUN=1 ~/.local/bin/cleanup-python.sh` で削除予定を確認。撤去を決めた場合のみ手動で実行 |

**Linux では初回適用の前に `~/.local/bin` を確認する。** [移行スクリプト](../.chezmoiscripts/run_after_25-migrate-local-bin.sh.tmpl) は `btm`、`ghq`、`uv`、`uvx`、`procs`、`ouch`、`yazi`、`ya` を対象にする。移行先の `~/.local/share/dotfiles/bin` に同名ファイルがあれば、元の通常ファイルを削除する。シンボリックリンクは対象外。導入元を判別しないため、手動で入れた版を残す場合は先に退避する。
