# ONE-LINER COMMANDS untuk Setup TokenRouter

## CARA TERCEPAT (Copy-Paste Langsung)

### 1. Login ke VPS
```bash
ssh root@209.74.82.11 -p 22022
```

### 2. Run One-Liner Setup
```bash
cd /opt/aiproxy/configs && \
cp config.json config.json.backup-$(date +%Y%m%d-%H%M%S) && \
python3 << 'EOF'
import json
with open('/opt/aiproxy/configs/config.json', 'r') as f:
    config = json.load(f)
if 'providers' not in config:
    config['providers'] = []
tokenrouter = {
    "name": "tokenrouter",
    "type": "openai",
    "base_url": "https://api.tokenrouter.com/v1",
    "api_key": "sk-dbmmKN0clp4IvCB7mhFIA8Oxv3CKa6gUB4iG9NNRfShmrzpD",
    "enabled": True,
    "models": ["*"]
}
exists = False
for i, p in enumerate(config['providers']):
    if p.get('name') == 'tokenrouter':
        config['providers'][i] = tokenrouter
        exists = True
        break
if not exists:
    config['providers'].append(tokenrouter)
with open('/opt/aiproxy/configs/config.json', 'w') as f:
    json.dump(config, f, indent=2)
print("✅ TokenRouter added")
EOF
```

### 3. Restart AIProxy
```bash
pkill aiproxy && sleep 2 && cd /opt/aiproxy && nohup ./aiproxy --expose --config configs/config.json > /tmp/aiproxy.log 2>&1 & sleep 3 && ps aux | grep aiproxy | grep -v grep && echo "✅ AIProxy running"
```

### 4. Verify
```bash
curl -s http://localhost:3106/v1/models -H "Authorization: Bearer sk-proxy-3037e7969b7fccf67aed52dc6d7268f304c05c9c2493f648" | grep -c tokenrouter && echo "✅ TokenRouter configured"
```

---

## ATAU: All-in-One Command (Semua Step Sekaligus)

```bash
ssh root@209.74.82.11 -p 22022 << 'ENDSSH'
cd /opt/aiproxy/configs
cp config.json config.json.backup-$(date +%Y%m%d-%H%M%S)
python3 << 'EOF'
import json
with open('/opt/aiproxy/configs/config.json', 'r') as f:
    config = json.load(f)
if 'providers' not in config:
    config['providers'] = []
tokenrouter = {
    "name": "tokenrouter",
    "type": "openai",
    "base_url": "https://api.tokenrouter.com/v1",
    "api_key": "sk-dbmmKN0clp4IvCB7mhFIA8Oxv3CKa6gUB4iG9NNRfShmrzpD",
    "enabled": True,
    "models": ["*"]
}
exists = False
for i, p in enumerate(config['providers']):
    if p.get('name') == 'tokenrouter':
        config['providers'][i] = tokenrouter
        exists = True
        break
if not exists:
    config['providers'].append(tokenrouter)
with open('/opt/aiproxy/configs/config.json', 'w') as f:
    json.dump(config, f, indent=2)
print("✅ Config updated")
EOF
pkill aiproxy
sleep 2
cd /opt/aiproxy
nohup ./aiproxy --expose --config configs/config.json > /tmp/aiproxy.log 2>&1 &
sleep 5
echo "✅ Setup complete"
ps aux | grep aiproxy | grep -v grep
ENDSSH
```

---

## Test dari Local (Setelah Setup)

```bash
# Test models
curl -s http://209.74.82.11:3106/v1/models \
  -H "Authorization: Bearer sk-proxy-3037e7969b7fccf67aed52dc6d7268f304c05c9c2493f648" \
  | grep tokenrouter | head -3

# Test chat
curl -s http://209.74.82.11:3106/v1/chat/completions \
  -H "Authorization: Bearer sk-proxy-3037e7969b7fccf67aed52dc6d7268f304c05c9c2493f648" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen/qwen3.5-9b",
    "messages": [{"role": "user", "content": "hi"}],
    "max_tokens": 10
  }'
```
