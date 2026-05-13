# PANDUAN KONFIGURASI TOKENROUTER KE AIPROXY
# Ikuti langkah-langkah ini di VPS

## LANGKAH 1: Login ke VPS
```bash
ssh root@209.74.82.11 -p 22022
# Password: Gwsultan0!
```

## LANGKAH 2: Backup Config
```bash
cd /opt/aiproxy/configs
cp config.json config.json.backup-$(date +%Y%m%d-%H%M%S)
ls -lh config.json*
```

## LANGKAH 3: Edit Config

### Opsi A: Menggunakan Script Otomatis (RECOMMENDED)
```bash
# Copy script ke VPS
cat > /tmp/add_tokenrouter.py << 'EOFPYTHON'
import json

CONFIG_FILE = "/opt/aiproxy/configs/config.json"

# Read
with open(CONFIG_FILE, 'r') as f:
    config = json.load(f)

# Ensure providers exists
if 'providers' not in config:
    config['providers'] = []

# TokenRouter config
tokenrouter = {
    "name": "tokenrouter",
    "type": "openai",
    "base_url": "https://api.tokenrouter.com/v1",
    "api_key": "sk-dbmmKN0clp4IvCB7mhFIA8Oxv3CKa6gUB4iG9NNRfShmrzpD",
    "enabled": True,
    "models": ["*"]
}

# Add or update
exists = False
for i, p in enumerate(config['providers']):
    if p.get('name') == 'tokenrouter':
        config['providers'][i] = tokenrouter
        exists = True
        break

if not exists:
    config['providers'].append(tokenrouter)

# Save
with open(CONFIG_FILE, 'w') as f:
    json.dump(config, f, indent=2)

print("✅ TokenRouter added to config")
EOFPYTHON

# Run script
python3 /tmp/add_tokenrouter.py
```

### Opsi B: Edit Manual dengan Nano
```bash
nano /opt/aiproxy/configs/config.json
```

Tambahkan ini di dalam array `"providers"`:
```json
{
  "name": "tokenrouter",
  "type": "openai",
  "base_url": "https://api.tokenrouter.com/v1",
  "api_key": "sk-dbmmKN0clp4IvCB7mhFIA8Oxv3CKa6gUB4iG9NNRfShmrzpD",
  "enabled": true,
  "models": ["*"]
}
```

**Contoh lengkap:**
```json
{
  "proxy_port": 3106,
  "dashboard_port": 3105,
  "api_key": "sk-proxy-3037e7969b7fccf67aed52dc6d7268f304c05c9c2493f648",
  "providers": [
    {
      "name": "tokenrouter",
      "type": "openai",
      "base_url": "https://api.tokenrouter.com/v1",
      "api_key": "sk-dbmmKN0clp4IvCB7mhFIA8Oxv3CKa6gUB4iG9NNRfShmrzpD",
      "enabled": true,
      "models": ["*"]
    }
  ],
  "central_api": {
    "enabled": true,
    "url": "http://acc.luckycat.my.id",
    "api_key": "lc-101dda8b-c6f7-4b11-abf2-cb9b87496535",
    "sync_interval_seconds": 60
  }
}
```

Save: `Ctrl+O`, `Enter`, `Ctrl+X`

## LANGKAH 4: Validasi Config
```bash
# Cek apakah JSON valid
python3 -m json.tool /opt/aiproxy/configs/config.json > /dev/null && echo "✅ Valid JSON" || echo "❌ Invalid JSON"
```

## LANGKAH 5: Restart AIProxy
```bash
# Stop AIProxy
pkill aiproxy

# Start AIProxy
cd /opt/aiproxy
nohup ./aiproxy --expose --config configs/config.json > /tmp/aiproxy.log 2>&1 &

# Check if running
sleep 3
ps aux | grep aiproxy | grep -v grep
```

## LANGKAH 6: Verify
```bash
# Check logs
tail -30 /tmp/aiproxy.log

# Test models endpoint
curl -s http://localhost:3106/v1/models \
  -H "Authorization: Bearer sk-proxy-3037e7969b7fccf67aed52dc6d7268f304c05c9c2493f648" \
  | grep -i tokenrouter | head -5

# Test chat completion
curl -s http://localhost:3106/v1/chat/completions \
  -H "Authorization: Bearer sk-proxy-3037e7969b7fccf67aed52dc6d7268f304c05c9c2493f648" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen/qwen3.5-9b",
    "messages": [{"role": "user", "content": "test"}],
    "max_tokens": 10
  }' | python3 -m json.tool
```

## LANGKAH 7: Test dari Luar VPS
```bash
# Dari komputer lokal
curl -s http://209.74.82.11:3106/v1/models \
  -H "Authorization: Bearer sk-proxy-3037e7969b7fccf67aed52dc6d7268f304c05c9c2493f648" \
  | grep tokenrouter | wc -l
```

---

## TROUBLESHOOTING

### Jika AIProxy tidak start:
```bash
# Cek error di log
tail -50 /tmp/aiproxy.log

# Cek syntax JSON
python3 -m json.tool /opt/aiproxy/configs/config.json

# Restore backup jika perlu
cp /opt/aiproxy/configs/config.json.backup-* /opt/aiproxy/configs/config.json
```

### Jika model tidak muncul:
```bash
# Tunggu beberapa detik untuk sync
sleep 10

# Cek log untuk error
grep -i error /tmp/aiproxy.log | tail -10

# Restart sekali lagi
pkill aiproxy && sleep 2
cd /opt/aiproxy && nohup ./aiproxy --expose --config configs/config.json > /tmp/aiproxy.log 2>&1 &
```

---

## SETELAH BERHASIL

Model TokenRouter bisa digunakan di OpenClaw dengan format:
```
luckycat/<model-name>
```

Contoh:
```bash
/model luckycat/qwen3.5-9b
/model luckycat/deepseek-v4-pro
/model luckycat/grok-4.3
```

---

## QUICK REFERENCE

**18 Model Available:**
- qwen/qwen3.5-9b (fast)
- qwen/qwen3.5-397b-a17b (largest)
- deepseek/deepseek-v4-pro (coding)
- deepseek/deepseek-v4-flash (fast)
- x-ai/grok-4.3 (reasoning)
- minimax/minimax-m2.7
- minimax/minimax-m2.7-highspeed
- xiaomi/mimo-v2.5
- xiaomi/mimo-v2-omni
- z-ai/glm-5-turbo
- z-ai/glm-5.1
- moonshotai/kimi-k2.6
- ... and more

**API Endpoint:** https://api.tokenrouter.com/v1
**API Key:** sk-dbmmKN0clp4IvCB7mhFIA8Oxv3CKa6gUB4iG9NNRfShmrzpD
