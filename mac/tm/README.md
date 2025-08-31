# tm タスクタイマー — 最新スクリプト＋使い方＋設定一覧（v11.2）

このドキュメントは、ターミナル上で動く 1 日のタスク計測スクリプト **tm** の最新版（v11.2）と、その使い方・設定一覧・トラブルシュートをまとめたものです。

---

## 1. クイックスタート

1. 任意のディレクトリ（推奨: `~/bin/`）に保存し、実行権限を付与:
   ```bash
   chmod +x tm
   ```
2. タスクリスト `tasks.txt` を `tm` と同じフォルダに用意（例）:
   ```
   応用情報技術者
   shellscript
   kubernetes
   ```
3. 計測の開始/終了/ウォッチ:
   ```bash
   ./tm -s      # タスク一覧から開始 → 自動でウォッチへ
   ./tm -e      # 現在タスクを終了
   ./tm -w      # 当日の状況をウォッチ（e=終了&退出 / q=退出）
   ```
4. 集計:
   ```bash
   ./tm -m              # 今月のタスク別合計
   ./tm -m 2025-08      # 指定月のタスク別合計
   ./tm -y              # 今年度のタスク別合計（FYは設定で可変）
   ./tm -y 2024         # 指定年度（例: 2024年度）のタスク別合計
   ```

> **ヒント**: `~/bin` を PATH に入れていれば `tm` だけで実行できます。

---

## 2. ログ仕様

- 保存場所: `./log/YYYY-MM/YYYY-MM-DD.log`
- 形式: `epoch,iso,START|END,id,name`
- 例:
  ```
  1756608556,2025-08-31T11:49:16+0900,START,1,応用情報技術者
  1756608575,2025-08-31T11:49:35+0900,END,1,応用情報技術者
  ```
- `epoch` は UNIX エポック秒（機械向け、差分計算に使用）
- `iso` は人間可読用タイムスタンプ

---

## 3. キーバインド（ウォッチ中）

- `e` : 現在タスクを終了してウォッチを退出
- `q` : ウォッチを退出

---

## 4. 設定（環境変数）

環境変数で挙動をカスタマイズできます。未設定時は既定値が使われます。

| 変数 | 既定 | 説明 |
|---|---:|---|
| `TM_WATCH_INTERVAL` | `1` | ウォッチ更新間隔（秒） |
| `TM_BAR_WIDTH` | `30` | 集計時の割合バー幅（`-m`, `-y`） |
| `TM_BIG_TASK` | `1` | 進行中タスク名を大きく表示（`figlet` 前提、0でOFF） |
| `TM_FIGLET_FONT_NAME` | `standard` | タスク名の figlet フォント |
| `TM_FIGLET_FONT_TIME` | `big` | 時刻の figlet フォント |
| `TM_TIME_GAP` | `1` | 大きい時刻の桁間スペース（可読性向上） |
| `TM_FIGLET_KERNING` | `1` | figlet の `-k`（字詰め）使用可否 |
| `TM_FY_START_MONTH` | `4` | 年度の開始月（1〜12） |
| `TM_TASKS_FILE` | *(未設定)* | タスクリストのパス（未設定時は `./tasks.txt`） |
| `TM_CONFIG` | *(未設定)* | 追加設定ファイル（`source` されます） |

> **メモ**: `~/.config/tm/config` または `~/.tmrc` に設定を書いておくと自動読み込みされます。

---

## 5. 依存・推奨ツール

- 必須: `awk`, `tput`, `date`（ほぼ全環境に標準搭載）
- 任意: `figlet`（大きい文字装飾）、`column`（表整形）
- macOS 例（Homebrew）:
  ```bash
  brew install figlet
  ```
  フォント例: `/opt/homebrew/Cellar/figlet/*/share/figlet/fonts/`

---

## 6. トラブルシュート

- **ウォッチ時に右側にゴミが残る/行が崩れる**  
  端末の等幅フォント設定、画面幅、`figlet` の字詰めの影響があります。  
  `TM_FIGLET_KERNING=0` で字詰めを緩めると改善する場合があります。  
  画面が狭い場合はウィンドウ幅を広げるか、`TM_BIG_TASK=0` で大字表示を無効化。
- **figlet のフォントエラー**（例: `error: could not load font big`）  
  `figlet` がインストールされているか確認。フォントパスに `big.flf` があるか確認。
- **`tasks.txt` が見つからない**  
  `tm` と同じフォルダに `tasks.txt` を置くか、`TM_TASKS_FILE` で指定。
- **`set -euo pipefail` でスクリプトが途中終了**  
  手動編集時の構文エラー・未定義変数に注意。ShellCheck の警告も参考に。

---

## 7. 変更履歴（抜粋）

- **v11.2**: ウォッチ中のヒント文言を簡略化（`[e] タスク終了して退出 / [q] ウォッチ終了`）。ウォッチの1行整列と空行圧縮を調整。
- **v11.1**: ウォッチの「今日の合計」直前の余白を削減。カラム崩れの抑制。
- **v11.0**: 文字崩れ対策、年度集計（`-y`）の終了月表示修正、1行整列表示。

---

## 8. 最新スクリプト（v11.2）

> 下記を **`tm`** として保存して実行権限を付与してください。

```bash
#!/usr/bin/env bash
# tm v11.2 — 1日のタスクタイマー（bash）
# ------------------------------------------------------
#  tm -w              当日ウォッチ表示（e=現在タスク終了して退出 / q=ウォッチ終了）
#  tm -s [番号]       タスク開始（番号省略時は一覧から選択）。開始後は自動で -w
#  tm -e              現在のタスクを終了
#  tm -m [YYYY-MM]    指定月の月次集計（未指定は今月）
#  tm -y [YYYY]       指定年度の年度集計（未指定は今年度）※年度開始月は TM_FY_START_MONTH
#
# ログ: ./log/YYYY-MM/YYYY-MM-DD.log
#       (epoch,iso,START|END,id,name)
#
# 依存: awk, tput, date
# 任意: figlet（大きい文字の装飾に使用）/ column（表の整形）
# ------------------------------------------------------
set -euo pipefail

# =========================
# 設定値（環境変数で上書き可）
# =========================
if [[ -n "${BASH_SOURCE[0]+x}" ]]; then SCRIPT_PATH="${BASH_SOURCE[0]}"; else SCRIPT_PATH="$0"; fi
SCRIPT_DIR="$(cd "$(dirname "$SCRIPT_PATH")" && pwd)"

LOG_ROOT="$SCRIPT_DIR/log"
TASKS_FILE="${TM_TASKS_FILE:-$SCRIPT_DIR/tasks.txt}"

: "${TM_WATCH_INTERVAL:=1}"         # ウォッチ更新間隔（秒）
: "${TM_BAR_WIDTH:=30}"             # 集計時のインジケータ幅
: "${TM_BIG_TASK:=1}"               # 進行中タスク名を大きく表示（figlet）
: "${TM_FIGLET_FONT_NAME:=standard}"
: "${TM_FIGLET_FONT_TIME:=big}"
: "${TM_TIME_GAP:=1}"               # 時刻の桁間スペース（figlet表示時）
: "${TM_FIGLET_KERNING:=1}"         # figlet の -k（字詰め）
: "${TM_CONFIG:=}"                  # 追加設定ファイル（任意）
: "${TM_FY_START_MONTH:=4}"         # 年度の開始月（1〜12、デフォルト=4）

# 設定ファイル読み込み
load_config() {
  local candidates=()
  [[ -n "${TM_CONFIG:-}" ]] && candidates+=("$TM_CONFIG")
  candidates+=("$HOME/.config/tm/config" "$HOME/.tmrc")
  local f
  for f in "${candidates[@]}"; do
    [[ -f "$f" ]] || continue
    # shellcheck disable=SC1090
    source "$f"
  done
}
load_config

# =========================
# 端末ユーティリティ
# =========================
if tput colors >/dev/null 2>&1; then
  BOLD="$(tput bold)"; RESET="$(tput sgr0)"
  C1="$(tput setaf 6)"; C2="$(tput setaf 2)"; C3="$(tput setaf 3)"; C4="$(tput setaf 5)"; CERR="$(tput setaf 1)"
else
  BOLD=""; RESET=""; C1=""; C2=""; C3=""; C4=""; CERR=""
fi

have_figlet() { command -v figlet >/dev/null 2>&1; }
have_column() { command -v column >/dev/null 2>&1; }
term_cols()   { tput cols 2>/dev/null || echo 120; }

now_epoch()   { date +%s; }
now_iso()     { date '+%Y-%m-%dT%H:%M:%S%z'; }

month_dir_for(){ printf '%s\n' "$LOG_ROOT/$1"; }
format_hms(){ local s=$1; ((s<0)) && s=0; printf '%02d:%02d:%02d' $((s/3600)) $(((s%3600)/60)) $((s%60)); }

# ASCII判定（figletはASCII前提なので日本語名は素のまま）
ascii_only(){
  LC_ALL=C
  local non; non=$(printf '%s' "$1" | tr -d '\040-\176' 2>/dev/null || true)
  [[ -z "$non" ]]
}

# 文字間に等幅スペースを入れる（デジタル時計の可読性向上）
space_chars(){
  local s="$1" gap="${2:-0}"
  ((gap<=0)) && { printf '%s' "$s"; return; }
  local i len=${#s} pad out=""
  printf -v pad '%*s' "$gap" ''
  for ((i=0;i<len;i++)); do
    out+="${s:i:1}"
    ((i<len-1)) && out+="$pad"
  done
  printf '%s' "$out"
}

# figlet描画（安全にフォント指定）
figlet_text(){ # $1=font $2=text
  local font="$1" txt="$2" out
  local opts=(-w "$(term_cols)")
  [[ "${TM_FIGLET_KERNING}" == "1" ]] && opts+=(-k)
  if [[ -n "$font" ]]; then
    out=$(figlet "${opts[@]}" -f "$font" "$txt" 2>/dev/null) && { printf '%s\n' "$out"; return; }
  fi
  out=$(figlet "${opts[@]}" "$txt" 2>/dev/null) && { printf '%s\n' "$out"; return; }
  printf '%s\n' "$txt"
}

# 指定カラムへ移動（1始まり）
goto_col(){ printf '\033[%dG' "$1"; }

# 幅に収める（超過時は…）
fit_to_width(){ local s="$1" w="${2:-40}"
  awk -v s="$s" -v w="$w" 'BEGIN{if(w<4)w=4; if(length(s)<=w){print s; exit} print substr(s,1,w-1)"…"}'
}

# フレームを画面に反映（ちらつき最小化）
screen_present(){
  local frame="$1" IFS=
  tput cup 0 0 2>/dev/null || printf '\033[H'
  while IFS= read -r line; do
    printf '\r%s\033[K\n' "$line"
  done <<< "$frame"
  tput ed 2>/dev/null || printf '\033[J'
}

err(){  printf '%s[ERROR]%s %s\n' "$CERR" "$RESET" "$*" >&2; }
info(){ printf '%s%s%s\n' "$C3" "$*" "$RESET"; }

# =========================
# ログ I/O
# =========================
today_log_path(){
  local ym ymd dir
  ym="$(date +%Y-%m)"
  ymd="$(date +%Y-%m-%d)"
  dir="$(month_dir_for "$ym")"
  mkdir -p "$dir"
  printf '%s\n' "$dir/$ymd.log"
}

append_log(){ # $1=START|END $2=id $3=name
  local f epoch iso
  f="$(today_log_path)"
  epoch="$(now_epoch)"
  iso="$(now_iso)"
  printf '%s,%s,%s,%s,%s\n' "$epoch" "$iso" "$1" "$2" "$3" >> "$f"
}

# 進行中タスク（当日）の取得（1件のみ）
current_running_today(){
  local f; f="$(today_log_path)"; [[ -f "$f" ]] || return 0
  awk -F, '{e=$1;a=$3;i=$4;n=$5}
           a=="START"{st[i]=e;nm[i]=n}
           a=="END"  && (i in st){delete st[i]}
           END{for(i in st){printf "%s|%s|%s\n",i,nm[i],st[i];break}}' "$f"
}

# 当日合計（進行中を含めて集計）
summary_today(){
  local f now; f="$(today_log_path)"; now="$(now_epoch)"; [[ -f "$f" ]] || return 0
  awk -F, -v now="$now" '{
    e=$1;a=$3;i=$4;n=$5
    if(a=="START"){st[i]=e;nm[i]=n}
    else if(a=="END" && (i in st)){sum[i]+=e-st[i];nm[i]=n;delete st[i]}
  }
  END{
    for(i in st){run=now-st[i];if(run<0)run=0;sum[i]+=run;printf "RUNNING|%s|%s|%d\n",i,nm[i],run}
    for(i in sum){printf "TOTAL|%d|%s|%s\n",sum[i],i,nm[i]}
  }' "$f"
}

# 月次集計（YYYY-MMディレクトリの *.log 合算）
aggregate_month(){
  local ym="$1" dir files
  dir="$(month_dir_for "$ym")"; [[ -d "$dir" ]] || return 0
  shopt -s nullglob 2>/dev/null || true
  files=("$dir"/*.log)
  shopt -u nullglob 2>/dev/null || true
  (( ${#files[@]} )) || return 0
  awk -F, 'FNR==1{delete st}{
    e=$1; a=$3; i=$4; nm=$5
    if(a=="START"){st[i]=e; name[i]=nm}
    else if(a=="END" && (i in st)){
      dlt=e-st[i]; if(dlt<0)dlt=0; sum[i]+=dlt; name[i]=nm; delete st[i]
    }
  } END{
    for(i in sum)print "TASK|"sum[i]"|"i"|"name[i]
  }' "${files[@]}"
}

# 年度集計（FY=TM_FY_START_MONTH〜翌年の前月）
aggregate_year_fy(){
  local fy="$1" sm="$2" months=() i m y ym
  for ((i=0;i<12;i++)); do
    m=$(( (sm-1+i)%12 + 1 ))
    y=$fy; (( m<sm )) && y=$((fy+1))
    printf -v ym '%04d-%02d' "$y" "$m"
    months+=("$ym")
  done

  shopt -s nullglob 2>/dev/null || true
  local files=() md
  for ym in "${months[@]}"; do
    md="$LOG_ROOT/$ym"
    [[ -d "$md" ]] || continue
    files+=("$md"/*.log)
  done
  shopt -u nullglob 2>/dev/null || true
  (( ${#files[@]} )) || return 0

  awk -F, 'FNR==1{delete st}{
    e=$1; a=$3; i=$4; nm=$5
    if(a=="START"){st[i]=e; name[i]=nm}
    else if(a=="END" && (i in st)){
      dlt=e-st[i]; if(dlt<0)dlt=0; sum[i]+=dlt; name[i]=nm; delete st[i]
    }
  } END{
    for(i in sum)print "TASK|"sum[i]"|"i"|"name[i]
  }' "${files[@]}"
}

# =========================
# 表示（ウォッチ）
# =========================
__LAST_NAME=""; __LAST_NAME_ASCII=""

render_header(){
  printf '%s%sTASK TIMER  %s   %s%s\n' \
    "$BOLD" "$C1" "$(date +%Y-%m-%d)" "$(date '+%H:%M:%S')" "$RESET"
}

render_big_task_name(){
  local name="$1" art
  if [[ "$TM_BIG_TASK" != "0" ]] && have_figlet && ascii_only "$name"; then
    if [[ "$__LAST_NAME" != "$name" || -z "$__LAST_NAME_ASCII" ]]; then
      __LAST_NAME="$name"
      __LAST_NAME_ASCII="$(figlet_text "$TM_FIGLET_FONT_NAME" "$name")"
    fi
    art="$(printf '%s\n' "$__LAST_NAME_ASCII" | awk '{print $0 "\033[K"}')"
    printf '%s%s\n%s' "$C1" "$art" "$RESET"
  fi
}

render_big_time(){
  local sec="$1" hms txt art
  hms="$(format_hms "$sec")"
  if have_figlet; then
    txt="$hms"
    if [[ "${TM_TIME_GAP:-0}" =~ ^[0-9]+$ ]] && (( TM_TIME_GAP>0 )); then
      txt="$(space_chars "$hms" "$TM_TIME_GAP")"
    fi
    art="$(figlet_text "$TM_FIGLET_FONT_TIME" "$txt")"
    art="$(printf '%s\n' "$art" | awk '{print $0 "\033[K"}')"
    printf '%s%s\n%s' "$C2" "$art" "$RESET"
  else
    printf '%s%s%s\n' "$C2" "$hms" "$RESET"
  fi
}

# 1行で「タスク名   累計」を整列表示（右列が端に寄りすぎない）
render_today_totals(){
  local lines sorted total=0
  lines="$(summary_today || true)"

  # 余白を詰める（先頭改行なし）
  printf '%s今日の合計(タスク別)%s\n' "$BOLD$C4" "$RESET"

  # 列位置の算出
  local cols left gap time_w time_col name_w
  cols=$(term_cols)
  left=2         # 左マージン
  gap=2          # 名称と時間の最低ギャップ
  time_w=8       # HH:MM:SS 幅
  time_col=$(( cols - time_w - 2 ))   # デフォルトは右から2桁手前
  (( time_col > 40 )) && time_col=40  # 右寄りになりすぎないよう最大40桁目
  (( time_col < left + gap + 10 )) && time_col=$((left + gap + 10))  # 狭い端末対策
  name_w=$(( time_col - left - gap ))
  (( name_w < 10 )) && name_w=10

  # 見出し（行クリアで残像排除）
  printf '\033[2K'
  printf '%*s%sタスク名%s' "$left" '' "$C4" "$RESET"
  goto_col "$time_col"
  printf '%s%*s%s\n' "$C4" "$time_w" '累計' "$RESET"

  [[ -z "$lines" ]] && { printf ' (なし)\n'; return; }
  sorted="$(
    while IFS='|' read -r tag sec _id name; do
      [[ "$tag" == "TOTAL" ]] || continue
      printf '%010d\t%s\n' "$sec" "$name"
    done <<< "$lines" | sort -nr
  )"
  [[ -z "$sorted" ]] && { printf ' (なし)\n'; return; }

  while IFS=$'\t' read -r sp nm; do
    [[ -n "$sp" ]] || continue
    local s=$((10#$sp)); total=$((total+s))
    local nm_fit; nm_fit="$(fit_to_width "$nm" "$name_w")"
    printf '\033[2K'
    printf '%*s%s' "$left" '' "$nm_fit"
    goto_col "$time_col"
    printf "%*s\n" "$time_w" "$(format_hms "$s")"
  done <<< "$sorted"

  printf '\n 合計: %s\n' "$(format_hms "$total")"
}

render_help(){
  # ウォッチ中ヒントはシンプルに
  printf '\n%sヒント:%s [e] タスク終了して退出 / [q] ウォッチ終了\n' "$C3" "$RESET"
}

render_watch_frame(){
  local lines runline id nm run
  lines="$(summary_today || true)"
  printf '%s' "$(render_header)"

  runline="$(printf '%s\n' "$lines" | awk -F'|' '$1=="RUNNING"{print; exit}')"
  if [[ -n "$runline" ]]; then
    IFS='|' read -r _ id nm run <<< "$runline"
    printf '\n%s進行中:%s %s\n' "$C3" "$RESET" "$nm"
    printf '%s' "$(render_big_task_name "$nm")"
    printf '%s' "$(render_big_time "$run")"
  else
    printf '\n%s進行中のタスクはありません%s\n' "$C3" "$RESET"
    printf '%s' "$(render_big_time 0)"
  fi

  printf '%s' "$(render_today_totals)"
  printf '%s' "$(render_help)"
}

# =========================
# 操作（開始/終了/集計）
# =========================
load_tasks_file(){
  if [[ ! -f "$TASKS_FILE" ]]; then err "タスクリストが見つかりません: $TASKS_FILE"; exit 1; fi
  mapfile -t TASKS < <(awk 'BEGIN{FS="\n"} !/^\s*$/ && $0!~/^\s*#/ {print}' "$TASKS_FILE")
  (( ${#TASKS[@]} )) || { err "tasks.txt に有効なタスクがありません"; exit 1; }
}

start_task(){
  load_tasks_file
  local choice="${1:-}"
  if [[ -z "$choice" ]]; then
    printf '%s%sタスク一覧（番号で選択）%s\n' "$BOLD" "$C1" "$RESET"
    local i; for i in "${!TASKS[@]}"; do printf ' %2d) %s\n' "$((i+1))" "${TASKS[$i]}"; done
    printf '\n番号を選択 (qで中止): '
    read -r choice || exit 1
    [[ "$choice" == q || "$choice" == Q ]] && exit 0
  fi
  [[ "$choice" =~ ^[0-9]+$ ]] || { err "番号を入力してください"; exit 1; }
  local idx=$((choice-1)); (( idx>=0 && idx<${#TASKS[@]} )) || { err "範囲外の番号です"; exit 1; }
  local id="$choice" name="${TASKS[$idx]}"

  local cur; cur="$(current_running_today || true)"
  if [[ -n "$cur" ]]; then
    local cid cname _st; IFS='|' read -r cid cname _st <<< "$cur"
    if [[ "$cid" != "$id" ]]; then
      printf '%s他に進行中のタスクがあります:%s %s (ID:%s)\n' "$CERR" "$RESET" "$cname" "$cid"
      read -r -p "終了して切り替えますか? [y/N]: " ans
      if [[ "$ans" =~ ^[Yy]$ ]]; then
        append_log "END" "$cid" "$cname"
      else
        printf '中止しました\n'; exit 1
      fi
    else
      info "同じタスク(ID:$id)が進行中です。開始はスキップします。"
      exec "$0" -w
    fi
  fi

  append_log "START" "$id" "$name"
  printf '%s開始: %s%s\n' "$C2" "$name" "$RESET"
  exec "$0" -w
}

end_task(){
  local cur; cur="$(current_running_today || true)"
  [[ -z "$cur" ]] && { info "進行中のタスクはありません"; exit 0; }
  local id name st; IFS='|' read -r id name st <<< "$cur"
  append_log "END" "$id" "$name"
  local el=$(( $(now_epoch) - st ))
  printf '%s終了: %s （%s）%s\n' "$C2" "$name" "$(format_hms "$el")" "$RESET"
}

watch_loop(){
  set +e
  tput smcup 2>/dev/null || true
  tput civis 2>/dev/null || true

  local STTY_ORIG; STTY_ORIG="$(stty -g 2>/dev/null || true)"
  stty -echo -icanon time 0 min 0 2>/dev/null || true

  cleanup(){
    tput rmcup 2>/dev/null || true
    tput cnorm 2>/dev/null || true
    [[ -n "${STTY_ORIG:-}" ]] && stty "$STTY_ORIG" 2>/dev/null || true
  }
  trap 'cleanup; exit 0' INT TERM

  tput clear 2>/dev/null || printf '\033[H\033[2J'
  while :; do
    local frame; frame="$(render_watch_frame)"
    screen_present "$frame"

    local key
    if read -rsn1 -t "${TM_WATCH_INTERVAL}" key; then
      case "$key" in
        e|E)
          local cur2; cur2="$(current_running_today || true)"
          if [[ -n "$cur2" ]]; then
            local id name st; IFS='|' read -r id name st <<< "$cur2"
            append_log "END" "$id" "$name"
            local el=$(( $(now_epoch) - st ))
            cleanup
            printf '\n%s終了: %s （%s）%s\n' "$C2" "$name" "$(format_hms "$el")" "$RESET"
          else
            cleanup
          fi
          return ;;
        q|Q)
          cleanup; return ;;
      esac
    fi
  done
}

# -------- 月次集計（タスク別のみ表示） --------
monthly_report(){
  local ym="${1:-$(date +%Y-%m)}"
  if [[ ! "$ym" =~ ^[0-9]{4}-[0-9]{2}$ ]]; then
    err "月の指定は YYYY-MM 形式で入力してください（例: tm -m 2025-08）"; exit 1
  fi
  local mdir; mdir="$(month_dir_for "$ym")"
  if [[ ! -d "$mdir" ]]; then info "集計対象がありません: $mdir"; exit 0; fi

  printf '%s%s %s%s\n' "$BOLD$C1" "$ym" "MONTHLY REPORT" "$RESET"
  local lines; lines="$(aggregate_month "$ym" || true)"
  [[ -z "$lines" ]] && { info "集計対象がありません"; exit 0; }

  printf '\n%sタスク別合計%s\n' "$BOLD$C4" "$RESET"

  local sorted total=0
  sorted="$(
    while IFS='|' read -r t s _i n; do
      [[ "$t" == TASK ]] || continue
      printf '%010d\t%s\n' "$s" "$n"
    done <<< "$lines" | sort -nr
  )"
  [[ -z "$sorted" ]] && { info "集計対象がありません"; exit 0; }

  declare -a TASKS_SUM=()
  while IFS=$'\t' read -r sp nm; do
    [[ -n "$sp" ]] || continue
    local s=$((10#$sp)); total=$((total+s))
    TASKS_SUM+=("$s|$nm")
  done <<< "$sorted"

  local table="タスク名\t累計\t割合\tIndicator\n"
  if (( total>0 )); then
    local _bar="$TM_BAR_WIDTH" entry
    for entry in "${TASKS_SUM[@]}"; do
      IFS='|' read -r s nm <<< "$entry"
      local perc=$(( s*100/total ))
      local fill=$(( s*_bar/total ))
      local bar space
      printf -v bar '%*s' "$fill" ''; bar=${bar// /#}
      printf -v space '%*s' "$((_bar-fill))" ''
      table+="${nm}\t$(format_hms "$s")\t${perc}%\t[${bar}${space}]\n"
    done
  fi

  if have_column; then
    printf '%b' "$table" | column -t -s $'\t'
  else
    printf '%b' "$table"
  fi
  printf '\n 合計: %s\n' "$(format_hms "$total")"
}

# -------- 年度集計（タスク別のみ表示） --------
yearly_report(){
  local fy="${1:-}" sm="$TM_FY_START_MONTH"
  # デフォルトFY決定（今月が開始月以上なら今年、それ以外は前年）
  if [[ -z "$fy" ]]; then
    local curY curM; curY=$(date +%Y); curM=$(date +%m)
    if (( 10#$curM >= 10#$sm )); then fy="$curY"; else fy=$((curY-1)); fi
  fi
  if [[ ! "$fy" =~ ^[0-9]{4}$ ]]; then
    err "年度の指定は YYYY 形式で入力してください（例: tm -y 2024）"; exit 1
  fi
  if (( sm < 1 || sm > 12 )); then
    err "TM_FY_START_MONTH は 1〜12 を指定してください（現在: $sm）"; exit 1
  fi

  # 表示用の期間（YYYY-MM 〜 翌年の前月）
  local startYM endY endM endYM
  printf -v startYM '%04d-%02d' "$fy" "$sm"
  if (( sm == 1 )); then endY=$fy; endM=12; else endY=$((fy+1)); endM=$((sm-1)); fi
  printf -v endYM '%04d-%02d' "$endY" "$endM"

  printf '%s%s 年度 REPORT%s\n' "$BOLD$C1" "$fy" "$RESET"
  printf '%s期間:%s %s 〜 %s\n' "$C3" "$RESET" "$startYM" "$endYM"

  local lines; lines="$(aggregate_year_fy "$fy" "$sm" || true)"
  [[ -z "$lines" ]] && { info "集計対象がありません"; exit 0; }

  printf '\n%sタスク別合計%s\n' "$BOLD$C4" "$RESET"

  # 名前で合算（IDを跨いでも同名は束ねる）
  local merged total=0
  merged="$(
    printf '%s\n' "$lines" \
      | awk -F'|' '$1=="TASK"{s[$4]+=$2} END{for(n in s)printf "%010d\t%s\n",s[n],n}' \
      | sort -nr
  )"
  [[ -z "$merged" ]] && { info "集計対象がありません"; exit 0; }

  declare -a TASKS_SUM=()
  while IFS=$'\t' read -r sp nm; do
    [[ -n "$sp" ]] || continue
    local s=$((10#$sp)); total=$((total+s))
    TASKS_SUM+=("$s|$nm")
  done <<< "$merged"

  local table="タスク名\t累計\t割合\tIndicator\n"
  if (( total>0 )); then
    local _bar="$TM_BAR_WIDTH" entry
    for entry in "${TASKS_SUM[@]}"; do
      IFS='|' read -r s nm <<< "$entry"
      local perc=$(( s*100/total ))
      local fill=$(( s*_bar/total ))
      local bar space
      printf -v bar '%*s' "$fill" ''; bar=${bar// /#}
      printf -v space '%*s' "$((_bar-fill))" ''
      table+="${nm}\t$(format_hms "$s")\t${perc}%\t[${bar}${space}]\n"
    done
  fi

  if have_column; then
    printf '%b' "$table" | column -t -s $'\t'
  else
    printf '%b' "$table"
  fi
  printf '\n 合計: %s\n' "$(format_hms "$total")"
}

# -------- ヘルプ --------
usage(){
  cat <<USAGE
${BOLD}tm - タスクタイマー${RESET}
  tm -w              当日の進行状況をウォッチ表示（[e] 現在タスク終了 / [q] ウォッチ終了）
  tm -s [番号]       タスク開始（番号選択可）。開始後は自動でウォッチ。
  tm -e              現在進行中のタスクを終了
  tm -m [YYYY-MM]    指定月の月次集計（例: tm -m 2025-08）。未指定は今月
  tm -y [YYYY]       指定年度の年度集計（例: tm -y 2024）。未指定は今年度
環境変数:
  TM_FY_START_MONTH  年度の開始月（1〜12、既定=4）
  TM_BAR_WIDTH       割合バー幅（既定=30）
  TM_BIG_TASK        進行中タスク名の大文字装飾（1=有効, 0=無効）
USAGE
}

# -------- エントリポイント --------
main(){
  local opt="${1:-}"; [[ -n "${opt:-}" ]] && shift || true
  case "${opt:-}" in
    -w|--watch) watch_loop ;;
    -s|--start) start_task "${1:-}" ;;
    -e|--end)   end_task ;;
    -m|--month) monthly_report "${1:-}" ;;
    -y|--year)  yearly_report "${1:-}" ;;
    -h|--help|*) usage ;;
  esac
}
main "$@"
```
