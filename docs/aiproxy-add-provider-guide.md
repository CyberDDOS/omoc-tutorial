# Panduan Menambahkan Provider di AIProxy

## Cara Manual (Recommended)

### 1. Login ke VPS
```bash
ssh root@209.74.82.11 -p 22022
# Password: Gwsultan0!
```

### 2. Backup Config
```bash
cd /opt/aiproxy/configs
cp config.json config.json.backup-$(date +%Y%m%d-%H%M%S)
```

### 3. Edit Config
```bash
nano config.json
```

### 4. Tambahkan Provider UAI

Cari bagian `"providers": []` dan tambahkan:

```json
{
  "proxy_port": 3106,
  "dashboard_port": 3105,
  "api_key": "sk-proxy-3037e7969b7fccf67aed52dc6d7268f304c05c9c2493f648",
  "log_level": "info",
  "dashboard_password_hash": "$2b$10$k/X9GVI6KdRAyxWtxxUFDuhxmisqxNy8WzzCgMX1IO6Zo9HApHcgC",
  "providers": [
    {
      "name": "uai",
      "type": "openai",
      "base_url": "https://uai.sh/v1",
      "enabled": true,
      "models": ["*"]
    }
  ],
  "central_api": {
    "enabled": true,
    "url": "http://acc.luckycat.my.id",
    "api_key": "lc-101dda8b-c6f7-4b11-abf2-cb9b87496535",
    "sync_interval_seconds": 60
  },
  "register_settings": {
    "enabled": true,
    "default_provider": "kiro",
    "max_parallel": 2,
    "headless": true,
    "auto_verify": true
  }
}
```

**PENTING**: Jika sudah ada array `providers`, tambahkan object UAI di dalamnya:

```json
"providers": [
  {
    "name": "uai",
    "type": "openai",
    "base_url": "https://uai.sh/v1",
    "enabled": true,
    "models": ["*"]
  }
]
```

### 5. Save & Exit
- Tekan `Ctrl+O` untuk save
- Tekan `Enter` untuk confirm
- Tekan `Ctrl+X` untuk exit

### 6. Restart AIProxy
```bash
# Stop AIProxy
pkill aiproxy

# Start AIProxy
cd /opt/aiproxy
nohup ./aiproxy --expose --config configs/config.json > /tmp/aiproxy.log 2>&1 &

# Check if running
ps aux | grep aiproxy
```

### 7. Verify
```bash
# Check logs
tail -f /tmp/aiproxy.log

# Test endpoint
curl http://localhost:3106/v1/models \
  -H "Authorization: Bearer sk-proxy-3037e7969b7fccf67aed52dc6d7268f304c05c9c2493f648"
```

---

## Cara Otomatis (Jika SSH Lancar)

Jalankan script yang sudah dibuat:

```bash
python3 /root/.openclaw/workspace/scripts/add_uai_provider.py
```

---

## Provider Config Template

### UAI Provider
```json
{
  "name": "uai",
  "type": "openai",
  "base_url": "https://uai.sh/v1",
  "enabled": true,
  "models": ["*"]
}
```

### Custom Provider (Contoh)
```json
{
  "name": "custom-provider",
  "type": "openai",
  "base_url": "https://api.example.com/v1",
  "api_key": "your-api-key-here",
  "enabled": true,
  "models": ["gpt-4", "claude-3"]
}
```

---

## Troubleshooting

### Provider tidak muncul
1. Cek syntax JSON (gunakan `python3 -m json.tool config.json`)
2. Restart AIProxy
3. Cek log: `tail -100 /tmp/aiproxy.log`

### Models tidak tersedia
1. Pastikan `"enabled": true`
2. Pastikan `"models": ["*"]` atau list model spesifik
3. Test endpoint langsung dengan curl

### Connection timeout
1. Cek firewall: `ufw status`
2. Cek port listening: `ss -tlnp | grep 3106`
3. Cek AIProxy running: `ps aux | grep aiproxy`

---

## Verifikasi Setelah Restart

```bash
# 1. Cek AIProxy running
ps aux | grep aiproxy

# 2. Cek port listening
ss -tlnp | grep -E "3105|3106"

# 3. Test models endpoint
curl -s http://localhost:3106/v1/models \
  -H "Authorization: Bearer sk-proxy-3037e7969b7fccf67aed52dc6d7268f304c05c9c2493f648" \
  | python3 -m json.tool | head -50

# 4. Test chat completion dengan UAI
curl -s http://localhost:3106/v1/chat/completions \
  -H "Authorization: Bearer sk-proxy-3037e7969b7fccf67aed52dc6d7268f304c05c9c2493f648" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "uai/qwen3-coder",
    "messages": [{"role": "user", "content": "hi"}],
    "max_tokens": 10
  }' | python3 -m json.tool
```

---

## Notes

- **Base URL UAI yang benar**: `https://uai.sh/v1` (BUKAN `api.uai.io`)
- **Model prefix**: Gunakan `uai/` untuk model UAI (contoh: `uai/qwen3-coder`)
- **API Keys**: UAI accounts dari Central API perlu di-sync ke AIProxy
- **Restart required**: Setiap perubahan config perlu restart AIProxy
