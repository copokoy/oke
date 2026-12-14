#!/usr/bin/env bash
# Installer systemd service untuk project Python + venv
# Pemakaian: sudo bash install-service.sh

set -euo pipefail

if [[ $EUID -ne 0 ]]; then
  echo "Jalankan sebagai root: sudo bash $0"
  exit 1
fi

ask() {
  # ask "Pertanyaan" "default" -> hasil di $REPLY_VAL
  local prompt="$1" default="${2:-}" input
  if [[ -n "$default" ]]; then
    read -rp "$prompt [$default]: " input
    REPLY_VAL="${input:-$default}"
  else
    while true; do
      read -rp "$prompt: " input
      [[ -n "$input" ]] && break
      echo "  Wajib diisi."
    done
    REPLY_VAL="$input"
  fi
}

echo "=== Installer Systemd Service (Python + venv) ==="
echo
START_DIR="$(pwd)"
ask "Nama service" "$(basename "$START_DIR")"; SERVICE_NAME="$REPLY_VAL"
ask "Deskripsi" "$SERVICE_NAME Bot";           DESCRIPTION="$REPLY_VAL"
ask "Path folder project (Enter = folder saat ini)" "$START_DIR"; WORKDIR="$REPLY_VAL"
ask "File utama atau modul (contoh: main.py atau -m bot)" "main.py"; MAIN_FILE="$REPLY_VAL"
ask "Nama folder venv" "venv";                 VENV_NAME="$REPLY_VAL"
ask "User yang menjalankan" "root";            RUN_USER="$REPLY_VAL"
ask "Argumen tambahan (kosongkan jika tidak ada)" "-"; EXTRA_ARGS="$REPLY_VAL"
[[ "$EXTRA_ARGS" == "-" ]] && EXTRA_ARGS=""

WORKDIR="${WORKDIR/#\~/$HOME}"
WORKDIR="${WORKDIR%/}"
VENV_PATH="$WORKDIR/$VENV_NAME"
UNIT_FILE="/etc/systemd/system/${SERVICE_NAME}.service"

if [[ ! -d "$WORKDIR" ]]; then
  echo "Folder $WORKDIR tidak ditemukan."
  exit 1
fi

if [[ "$MAIN_FILE" != -m* && ! -f "$WORKDIR/$MAIN_FILE" ]]; then
  echo "Peringatan: $WORKDIR/$MAIN_FILE tidak ditemukan."
  read -rp "Lanjut tetap? [y/N]: " yn
  [[ "${yn,,}" == "y" ]] || exit 1
fi

# --- Venv ---
if [[ ! -x "$VENV_PATH/bin/python" ]]; then
  echo
  echo ">> Venv belum ada, membuat di $VENV_PATH ..."
  command -v python3 >/dev/null || { echo "python3 belum terpasang."; exit 1; }
  python3 -m venv "$VENV_PATH" || {
    echo "Gagal membuat venv. Coba: apt install python3-venv"
    exit 1
  }
fi

if [[ -f "$WORKDIR/requirements.txt" ]]; then
  read -rp "Install requirements.txt sekarang? [Y/n]: " yn
  if [[ "${yn,,}" != "n" ]]; then
    "$VENV_PATH/bin/pip" install --upgrade pip
    "$VENV_PATH/bin/pip" install -r "$WORKDIR/requirements.txt"
  fi
fi

# --- Timpa service lama? ---
if [[ -f "$UNIT_FILE" ]]; then
  read -rp "Service $SERVICE_NAME sudah ada. Timpa? [y/N]: " yn
  [[ "${yn,,}" == "y" ]] || exit 1
fi

# --- Tulis unit file ---
cat > "$UNIT_FILE" <<EOF
[Unit]
Description=$DESCRIPTION
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=$RUN_USER
WorkingDirectory=$WORKDIR
ExecStart=$VENV_PATH/bin/python $MAIN_FILE $EXTRA_ARGS
Restart=always
RestartSec=5
Environment=PYTHONUNBUFFERED=1

[Install]
WantedBy=multi-user.target
EOF

echo
echo ">> Unit file dibuat: $UNIT_FILE"

systemctl daemon-reload
systemctl enable --now "$SERVICE_NAME"

sleep 2
echo
systemctl --no-pager status "$SERVICE_NAME" || true

echo
echo "=== Selesai ==="
echo "Status  : systemctl status $SERVICE_NAME"
echo "Log     : journalctl -u $SERVICE_NAME -f"
echo "Restart : systemctl restart $SERVICE_NAME"
echo "Hapus   : systemctl disable --now $SERVICE_NAME && rm $UNIT_FILE && systemctl daemon-reload"
