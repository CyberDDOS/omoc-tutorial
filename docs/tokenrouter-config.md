# TokenRouter Configuration for AIProxy

## Provider Info
- **Name**: TokenRouter
- **API Endpoint**: `https://api.tokenrouter.com/v1`
- **API Key**: `sk-dbmmKN0clp4IvCB7mhFIA8Oxv3CKa6gUB4iG9NNRfShmrzpD`
- **Total Models**: 18 models
- **Providers**: DeepSeek, Qwen, MiniMax, Xiaomi, X-AI, Z-AI, MoonshotAI

## Available Models

### DeepSeek (2 models)
- `deepseek/deepseek-v4-flash`
- `deepseek/deepseek-v4-pro`

### Qwen (6 models)
- `qwen/qwen3.5-9b`
- `qwen/qwen3.5-35b-a3b`
- `qwen/qwen3.5-122b-a10b`
- `qwen/qwen3.5-397b-a17b`
- `qwen/qwen3.5-plus-02-15`
- `qwen/qwen3.6-flash`

### MiniMax (2 models)
- `minimax/minimax-m2.7`
- `minimax/minimax-m2.7-highspeed`

### Xiaomi (2 models)
- `xiaomi/mimo-v2.5`
- `xiaomi/mimo-v2-omni`

### X-AI (1 model)
- `x-ai/grok-4.3`

### Z-AI (2 models)
- `z-ai/glm-5-turbo`
- `z-ai/glm-5.1`

### MoonshotAI (1 model)
- `moonshotai/kimi-k2.6`

### Other (2 models)
- `deepseek-v4-flash`
- `deepseek-v4-pro`

---

## AIProxy Configuration

### Manual Setup

1. **Login to VPS**
```bash
ssh root@209.74.82.11 -p 22022
```

2. **Backup Config**
```bash
cd /opt/aiproxy/configs
cp config.json config.json.backup-$(date +%Y%m%d-%H%M%S)
```

3. **Edit Config**
```bash
nano config.json
```

4. **Add TokenRouter Provider**

Add this to the `providers` array:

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

**Complete example:**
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

5. **Save and Restart**
```bash
# Save: Ctrl+O, Enter, Ctrl+X

# Restart AIProxy
pkill aiproxy
cd /opt/aiproxy
nohup ./aiproxy --expose --config configs/config.json > /tmp/aiproxy.log 2>&1 &
```

6. **Verify**
```bash
# Check if running
ps aux | grep aiproxy

# Test models endpoint
curl http://localhost:3106/v1/models \
  -H "Authorization: Bearer sk-proxy-3037e7969b7fccf67aed52dc6d7268f304c05c9c2493f648" \
  | grep tokenrouter

# Test chat completion
curl http://localhost:3106/v1/chat/completions \
  -H "Authorization: Bearer sk-proxy-3037e7969b7fccf67aed52dc6d7268f304c05c9c2493f648" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "tokenrouter/qwen3.5-9b",
    "messages": [{"role": "user", "content": "hi"}],
    "max_tokens": 10
  }'
```

---

## Usage in OpenClaw

After configuration, use models with `luckycat/tokenrouter/` prefix:

```bash
# Qwen 3.5 9B
/model luckycat/tokenrouter/qwen3.5-9b

# DeepSeek V4 Pro
/model luckycat/tokenrouter/deepseek-v4-pro

# Grok 4.3
/model luckycat/tokenrouter/grok-4.3
```

---

## Model Recommendations

### For General Chat
- **Best**: `qwen/qwen3.5-397b-a17b` (largest)
- **Fast**: `qwen/qwen3.5-9b`

### For Coding
- **Best**: `deepseek/deepseek-v4-pro`
- **Fast**: `deepseek/deepseek-v4-flash`

### For Long Context
- **Best**: `moonshotai/kimi-k2.6`

### For Speed
- **Best**: `minimax/minimax-m2.7-highspeed`

---

## API Test Results

✅ **API Key**: Valid  
✅ **Endpoint**: Working  
✅ **Models**: 18 available  
✅ **Chat Completion**: Tested successfully  

**Test Response:**
```json
{
  "model": "qwen/qwen3.5-9b-20260310",
  "provider": "DeepInfra",
  "usage": {
    "prompt_tokens": 15,
    "completion_tokens": 5,
    "total_tokens": 20,
    "cost": 0.00000135
  }
}
```

---

## Notes

- TokenRouter routes to multiple providers (DeepInfra, etc.)
- All models support OpenAI-compatible API
- Cost tracking included in responses
- Reasoning support available on some models
