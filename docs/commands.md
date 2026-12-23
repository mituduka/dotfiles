# コマンド早見表

[ファイル操作](#ファイル操作) · [Git](#git-と-github) · [direnv](#direnv) · [開発環境](#開発環境) · [AI エージェント](#ai-コーディングエージェント)

どの実行ファイルを使っているかは `type -a コマンド名` で調べる。複数の候補が出たら [PATH の順序](design.md#ファイルの置き場と-path-の順序) を確認する。

## ファイル操作

| 目的 | 例 |
| --- | --- |
| 隠しファイルも含めて一覧表示 | `eza -la` |
| 2 階層までツリー表示 | `eza --tree --level=2` |
| 行番号を付けて一部を読む | `bat -n -r 20:40 file.py` |
| ファイル名で探す | `fd -H config` |
| 拡張子で絞り、行数を集計する | `fd -e py -X wc -l` |
| Python コードから前後 3 行付きで検索 | `rg -n -C 3 TODO -t py` |
| 隠しファイルも含めて固定文字列を探す | `rg --hidden -F '.zshrc' -g '!.git'` |
| 置換結果をプレビュー | `sd -p 'before' 'after' file.txt`。確認後に `-p` を外すと上書き |
| ディレクトリ別の容量を調べる | `dust -d 2` |
| 言語別の行数を調べる | `tokei src/` |
| JSON の配列から ID を取り出す | `jq -r '.items[].id' file.json` |
| 圧縮する | `ouch compress src/ src.tar.gz` |
| 中身を確認してから展開する | `ouch list archive.zip`、`ouch decompress archive.zip -d out/` |

`fd` と `rg` は通常、隠しファイルや Git の除外対象を省く。除外ルールも無視して探す場合は `fd -HI` または `rg --hidden --no-ignore` を使う。

### Yazi

`yazi` で起動する。終了時にシェルの作業ディレクトリも移したい場合は [関数 `y`](shell.md#自作の関数) を使う。

| キー | 動作 |
| --- | --- |
| h / l | 親へ戻る / 開く |
| j / k | 下 / 上へ移動 |
| Space | 選択を切り替える |
| y / x / p | コピー / 切り取り / 貼り付け |
| a / r | 新規作成 / 名前を変更 |
| . | 隠しファイルの表示を切り替える。初期状態は表示 |
| / | 現在の一覧を検索 |
| s / S | ファイル名 / 内容で検索 |
| q / Q | 終了 / 作業ディレクトリを移さず終了 |
| F1 | ヘルプ |

### プロセスと性能

```sh
btm                          # CPU、メモリ、ディスクの使用状況
procs zsh                    # 名前でプロセスを検索
procs --tree                 # 親子関係を表示
hyperfine -w 3 'zsh -ic exit' # 3 回の予備実行後に起動時間を測定
```

## Git と GitHub

`ghq get github.com/mituduka/dotfiles` で取得すると、`~/src/github.com/mituduka/dotfiles` に配置される。`ghq list -p` で一覧を表示し、対話シェルでは `gcd` と Space で移動先を選べる。chezmoi が使う作業ツリーは [別の場所にある場合がある](chezmoi.md#他のマシンへ配る)。

| コマンド | 用途 |
| --- | --- |
| `git st` / `git br` | 短い状態表示 / ブランチ一覧 |
| `git sw main` / `git co main` | ブランチを切り替える |
| `git lg` / `git last` | 履歴をグラフで表示 / 直近のコミットと変更量を確認 |
| `git unstage README.md` | 編集内容を残してステージから外す |
| `git diff` / `git diff --cached` | 未ステージ / ステージ済みの差分を表示 |
| `gh auth login` | GitHub にログイン |
| `gh pr list` / `gh issue list` | プルリクエスト / Issue を一覧表示 |
| `gh run watch` | GitHub Actions の実行を追う |

[Git 設定](../dot_config/git/config.tmpl) は `pull.ff=only`。履歴が分岐すると pull は止まる。`git status -sb` と `git lg --all` で分岐を確認する。delta を検出した環境では差分に行番号が付く。

## direnv

プロジェクトに入ったときだけ必要な変数は、ルートの `.envrc` に書く。例えば、個別の値を `.env` から読み、既存の仮想環境を有効にする場合は次のようにする。

```sh
dotenv
export VIRTUAL_ENV="$PWD/.venv"
PATH_add "$VIRTUAL_ENV/bin"
```

`.envrc` はシェルコードとして実行される。内容を確認して `direnv allow` で許可する。編集後は再度許可が必要。ディレクトリから出ると変数は元に戻る。

[共通の Git 除外設定](../dot_config/git/ignore) は `.env`、`.env.*`、`.venv/` を除外する。`.env.example` と `.envrc` は共有できるため、実際の秘密情報は書かない。

## 開発環境

### Python と uv

既存プロジェクトでは `uv sync` で依存をそろえ、`uv run pytest` などを実行する。新しく始める場合の例を示す。

```sh
uv init myproject
cd myproject
uv python pin 3.13
uv add requests
uv add --dev pytest
uv run python -c 'import requests'
```

`uv tree` で依存関係を表示し、`uv remove requests` で依存を外す。CLI を一度だけ使うなら `uvx ruff check .`、継続して使うなら `uv tool install ruff` を使う。

### Node.js と fnm

有効にすると、全体の `chezmoi apply` で既定版を 24 系にそろえる。プロジェクトごとに版を変える場合は、そのディレクトリで次のように指定する。

```sh
fnm list
fnm install 22
fnm use 22
node -v
```

この版を固定する場合は `.node-version` に版番号を書く。対話シェルではディレクトリ移動時に fnm が版を切り替える。非対話シェルでは `$FNM_DIR/aliases/default/bin` の既定版を使う。

### Rust と rustup

```sh
rustup show
rustup update
rustup component add rust-analyzer
cargo check
cargo test
cargo install --list
```

プロジェクトで使う版は `rust-toolchain.toml` の `[toolchain]` に `channel = "stable"` などと書く。リンクエラーが出たら `command -v cc` でコンパイラを確認する。

### Go

`go version` と `go env GOROOT GOPATH` で実際の版と配置先を確認する。モジュールのルートで `go test ./...` を実行すると配下のパッケージをテストできる。更新は [Go の導入スクリプト](../.chezmoiscripts/run_after_57-install-go.sh.tmpl) が担当する。

## AI コーディングエージェント

各ツールの導入は [初回設定](../README.md#取得と確認) で選ぶ。認証は新しい端末で行う。

| ツール | 動作確認 | 初回の操作 |
| --- | --- | --- |
| Claude Code | `claude --version` | `claude` を起動して認証 |
| Codex CLI | `codex --version` | `codex login` |
| GitHub Copilot CLI | `copilot --version` | `copilot` を起動し `/login` |
| OpenCode | `opencode --version` | `opencode` を起動してプロバイダーを設定 |

Linux で Codex が起動してもコマンドを実行できない場合は、通常の端末で `command -v bwrap` を確認する。[サンドボックスの確認手順](design.md#ai-エージェントの入れ方)
