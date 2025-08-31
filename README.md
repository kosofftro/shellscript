<div align="center">

# <!-- REPO_NAME --> Utility Shell Scripts

<!-- Optional banner -->

<!-- <img src=".github/assets/banner.png" alt="Utility scripts banner" width="800" /> -->

[![CI](https://img.shields.io/github/actions/workflow/status/OWNER/REPO/ci.yml?label=CI)](https://github.com/OWNER/REPO/actions)
[![Release](https://img.shields.io/github/v/release/OWNER/REPO)](https://github.com/OWNER/REPO/releases)
![Shell](https://img.shields.io/badge/shell-bash%20%2F%20POSIX-121011?logo=gnu-bash\&logoColor=white)
![Lint](https://img.shields.io/badge/lint-shellcheck-blue)
![Format](https://img.shields.io/badge/format-shfmt-informational)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Tiny, fast, and safe command‑line helpers** · **便利なシェルスクリプト集（安全・軽量）**

</div>

---

## 🔗 Quick Links / クイックリンク

* [Features / 特長](#-features--特長)
* [Install / インストール](#-install--インストール)
* [Usage / 使い方](#-usage--使い方)
* [Script Index / スクリプト一覧](#-script-index--スクリプト一覧)
* [Configuration / 設定](#-configuration--設定)
* [Project Layout / 構成](#-project-layout--構成)
* [Quality / 品質と開発運用](#-quality--品質と開発運用)
* [Contributing / 開発に参加](#-contributing--開発に参加)
* [License / ライセンス](#-license--ライセンス)

---

## ✨ Features / 特長

* ✅ **POSIX準拠**（Bashでも動作）
* 🧰 **単体で使える**：依存は極力ゼロ（標準UNIXユーティリティ中心）
* 🦺 **安全デフォルト**：`set -Eeuo pipefail`、厳格IFS、`trap`でクリーンアップ
* 🧪 **自動テスト**：bats-core で動作検証
* 🔍 **静的解析**：shellcheck、コード整形は shfmt
* 📦 **容易な導入**：curl/pipelike、Homebrew、手動コピー対応

---

## 📦 Install / インストール

### 1) Homebrew（推奨 / macOS, Linux）

```bash
brew tap OWNER/tap
brew install utility-scripts
# アップデート
brew upgrade utility-scripts
```

### 2) curl | bash（最短）

```bash
curl -fsSL https://raw.githubusercontent.com/OWNER/REPO/main/install.sh | bash
# デフォルトは /usr/local/bin または ~/.local/bin に配置
```

### 3) 手動（Makefile）

```bash
git clone https://github.com/OWNER/REPO.git && cd REPO
make install PREFIX=/usr/local
# アンインストール
make uninstall PREFIX=/usr/local
```

> **PATH**: `~/.local/bin` を使う場合は `~/.zshrc` や `~/.bashrc` に `export PATH="$HOME/.local/bin:$PATH"` を追加してください。

---

## ▶️ Usage / 使い方

インストール後、コマンド名で実行できます。

```bash
# 例: 大きいファイルを検索
find-large --min 500M ~/Downloads

# 例: ネットワーク疎通チェック
net-check --host example.com --count 5

# 例: 画像一括最適化
img-opt --dir ./assets
```

**ヘルプ**は各スクリプトで `-h` / `--help` を参照：

```bash
net-check --help
```

---

## 📑 Script Index / スクリプト一覧

> ※ プロジェクトに合わせて削除・追加してください（テンプレ）

| Name               | 1‑liner                      | Example                               |
| ------------------ | ---------------------------- | ------------------------------------- |
| `tm`               | タイムトラッキング（開始/停止/集計）          | `tm start kubernetes && tm stop`      |
| `find-large`       | ディレクトリ内の大容量ファイルを列挙           | `find-large --min 1G ~/Movies`        |
| `net-check`        | ping/curl を使った疎通とレイテンシ簡易測定   | `net-check --host github.com --https` |
| `git-branch-clean` | マージ済みローカルブランチの整理             | `git-branch-clean --dry-run`          |
| `json2yaml`        | JSON ⇄ YAML 変換（yq/jq があれば利用） | `json2yaml < cfg.json > cfg.yaml`     |
| `img-opt`          | 画像の無劣化最適化（png/jpg/webp）      | `img-opt --dir ./public`              |

---

## 🧰 Script Skeleton / スクリプト雛形

新規スクリプトは以下の雛形をベースに作成します。

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
IFS=$'\n\t'

SCRIPT_NAME=${0##*/}
VERSION="0.1.0"

cleanup() { :; }
on_err() { echo "[ERROR] ${SCRIPT_NAME}: line ${BASH_LINENO[0]}" >&2; }
trap cleanup EXIT
trap on_err ERR

usage() {
  cat <<'USAGE'
Usage:
  my-script [options]

Options:
  -h, --help      Show help
  -v, --version   Show version
USAGE
}

main() {
  local show_version=false
  while [[ ${1-} ]]; do
    case "$1" in
      -h|--help) usage; return 0 ;;
      -v|--version) echo "$SCRIPT_NAME $VERSION"; return 0 ;;
      *) echo "Unknown arg: $1" >&2; usage; return 1 ;;
    esac
    shift || true
  done
  # TODO: implement
}

main "$@"
```

---

## 🔧 Configuration / 設定

* **XDG Base Dir**: 可能であれば `~/.config/utility-scripts/`、`~/.cache/utility-scripts/` を使用
* **環境変数**: 例）`NETCHECK_TIMEOUT=2`、`IMGOPT_QUALITY=85`
* **補完**: zsh/bash の補完スクリプトは `completions/` 配下（`compinit`/`complete`）

---

## 🗂 Project Layout / 構成

```text
REPO/
├─ scripts/            # メイン実行ファイル（実体）
│  ├─ tm
│  ├─ find-large
│  ├─ net-check
│  └─ ...
├─ lib/                # 共有関数（ログ/色/引数パース等）
│  └─ utils.sh
├─ completions/        # シェル補完（bash/zsh）
├─ tests/              # bats テスト
├─ .github/workflows/  # CI（shellcheck, shfmt, bats）
├─ install.sh          # インストーラ
├─ Makefile
├─ README.md
└─ LICENSE
```

---

## ✅ Quality / 品質と開発運用

* **Lint**: shellcheck（SC系診断を抑止せず修正を優先）
* **Format**: shfmt（`-i 2 -ci -bn` 推奨）
* **Test**: bats-core（ユニット/統合）
* **Git**: Conventional Commits（`feat:`/`fix:`/`chore:`）
* **Release**: semantic-release（自動CHANGELOG）

### GitHub Actions（例）

```yaml
name: ci
on: [push, pull_request]
jobs:
  lint-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install tools
        run: |
          sudo apt-get update -y
          sudo apt-get install -y shellcheck
          curl -sSLo /usr/local/bin/shfmt https://github.com/mvdan/sh/releases/latest/download/shfmt_linux_amd64
          chmod +x /usr/local/bin/shfmt
          git clone https://github.com/bats-core/bats-core.git && sudo ./bats-core/install.sh /usr/local
      - name: Lint
        run: shellcheck $(git ls-files '*.sh' scripts/* lib/* || true)
      - name: Format check
        run: |
          files=$(git ls-files '*.sh' scripts/* lib/* || true)
          test -z "$files" || shfmt -d $files
      - name: Tests
        run: bats tests
```

### pre-commit（任意）

```yaml
repos:
  - repo: https://github.com/shellcheck-py/shellcheck-py
    rev: v0.10.0.1
    hooks: [{ id: shellcheck }]
  - repo: https://github.com/scop/pre-commit-shfmt
    rev: v3.10.0-1
    hooks: [{ id: shfmt, args: ["-i", "2", "-ci", "-bn"] }]
```

---

## 🤝 Contributing / 開発に参加

1. Issue を立てて方針合意
2. ブランチ作成：`feat/find-large-threshold` など
3. テスト追加 & 変更
4. CI を通して PR を作成（スクリーンショットやログを添付）

コーディング規約：

* 冒頭に雛形の **安全フラグ**（`set -Eeuo pipefail`）を必ず記述
* `mktemp` の一時ファイルは `trap` で確実に削除
* 外部コマンド存在確認：`command -v jq >/dev/null || { echo "jq required"; exit 1; }`

---

## 🧾 License / ライセンス

MIT © YOUR\_NAME — See [`LICENSE`](LICENSE)

---

## 🧰 Copy‑paste Blocks / よく使う断片

### ログと色ユーティリティ（lib/utils.sh）

```bash
log()  { printf '[%s] %s\n' "$SCRIPT_NAME" "$*"; }
info() { printf '\033[1;34m[i]\033[0m %s\n' "$*"; }
warn() { printf '\033[1;33m[!]\033[0m %s\n' "$*" >&2; }
err()  { printf '\033[1;31m[x]\033[0m %s\n' "$*" >&2; }
```

### 依存確認スニペット

```bash
need() { command -v "$1" >/dev/null || { err "$1 is required"; exit 127; }; }
```

### zsh 補完（例：completions/\_net-check）

```zsh
#compdef net-check
_arguments \
  '(-h --help)'{-h,--help}'[show help]' \
  '(-)–host+[target host]' \
  '(-)–count+[ping count]'
```

