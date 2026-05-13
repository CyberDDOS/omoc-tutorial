# TokenRouter Models - Complete List

**Provider**: TokenRouter  
**API Endpoint**: https://api.tokenrouter.com/v1  
**API Key**: sk-dbmmKN0clp4IvCB7mhFIA8Oxv3CKa6gUB4iG9NNRfShmrzpD  
**Total Models**: 18  
**Status**: ✅ Tested & Working  

---

## All Available Models

### 1. DeepSeek Models (2)
| Model ID | Description |
|----------|-------------|
| `deepseek/deepseek-v4-flash` | Fast DeepSeek V4 |
| `deepseek/deepseek-v4-pro` | Pro DeepSeek V4 |
| `deepseek-v4-flash` | Alias without prefix |
| `deepseek-v4-pro` | Alias without prefix |

### 2. Qwen Models (6)
| Model ID | Description |
|----------|-------------|
| `qwen/qwen3.5-9b` | Qwen 3.5 9B |
| `qwen/qwen3.5-35b-a3b` | Qwen 3.5 35B |
| `qwen/qwen3.5-122b-a10b` | Qwen 3.5 122B |
| `qwen/qwen3.5-397b-a17b` | Qwen 3.5 397B (Largest) |
| `qwen/qwen3.5-plus-02-15` | Qwen 3.5 Plus |
| `qwen/qwen3.6-flash` | Qwen 3.6 Flash |

### 3. MiniMax Models (2)
| Model ID | Description |
|----------|-------------|
| `minimax/minimax-m2.7` | MiniMax M2.7 |
| `minimax/minimax-m2.7-highspeed` | MiniMax M2.7 High Speed |

### 4. Xiaomi Models (2)
| Model ID | Description |
|----------|-------------|
| `xiaomi/mimo-v2.5` | Mimo V2.5 |
| `xiaomi/mimo-v2-omni` | Mimo V2 Omni |

### 5. X-AI Models (1)
| Model ID | Description |
|----------|-------------|
| `x-ai/grok-4.3` | Grok 4.3 |

### 6. Z-AI Models (2)
| Model ID | Description |
|----------|-------------|
| `z-ai/glm-5-turbo` | GLM-5 Turbo |
| `z-ai/glm-5.1` | GLM-5.1 |

### 7. MoonshotAI Models (1)
| Model ID | Description |
|----------|-------------|
| `moonshotai/kimi-k2.6` | Kimi K2.6 |

---

## Model Recommendations

### 🏆 Best Overall
- **`qwen/qwen3.5-397b-a17b`** - Largest model (397B parameters)

### ⚡ Fastest
- **`qwen/qwen3.5-9b`** - Small and fast
- **`minimax/minimax-m2.7-highspeed`** - Optimized for speed
- **`deepseek/deepseek-v4-flash`** - Fast DeepSeek

### 💻 Best for Coding
- **`deepseek/deepseek-v4-pro`** - Specialized for code
- **`qwen/qwen3.5-122b-a10b`** - Good balance

### 🧠 Best for Reasoning
- **`x-ai/grok-4.3`** - Advanced reasoning
- **`qwen/qwen3.5-397b-a17b`** - Large context

### 📝 Best for Long Context
- **`moonshotai/kimi-k2.6`** - Optimized for long context
- **`qwen/qwen3.5-plus-02-15`** - Plus version

---

## Usage Examples

### Via AIProxy (After Configuration)
```bash
# Using Qwen 3.5 9B
curl http://209.74.82.11:3106/v1/chat/completions \
  -H "Authorization: Bearer sk-proxy-3037e7969b7fccf67aed52dc6d7268f304c05c9c2493f648" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "tokenrouter/qwen3.5-9b",
    "messages": [{"role": "user", "content": "Hello"}],
    "max_tokens": 100
  }'
```

### In OpenClaw
```bash
# Qwen 3.5 9B
/model luckycat/tokenrouter/qwen3.5-9b

# DeepSeek V4 Pro
/model luckycat/tokenrouter/deepseek-v4-pro

# Grok 4.3
/model luckycat/tokenrouter/grok-4.3
```

### Direct API Call
```bash
curl https://api.tokenrouter.com/v1/chat/completions \
  -H "Authorization: Bearer sk-dbmmKN0clp4IvCB7mhFIA8Oxv3CKa6gUB4iG9NNRfShmrzpD" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen/qwen3.5-9b",
    "messages": [{"role": "user", "content": "Hello"}],
    "max_tokens": 100
  }'
```

---

## Configuration Steps

### 1. Manual Configuration (Recommended)
See: `/root/.openclaw/workspace/docs/tokenrouter-config.md`

### 2. Automated Script
```bash
# On VPS
ssh root@209.74.82.11 -p 22022
bash /root/.openclaw/workspace/scripts/add_tokenrouter_aiproxy.sh
```

---

## Test Results

✅ **API Key**: Valid  
✅ **Endpoint**: https://api.tokenrouter.com/v1  
✅ **Models**: 18 available  
✅ **Chat Completion**: Working  

**Sample Response:**
```json
{
  "id": "gen-1778339031-0ETZ2KAAsUe8O9Uza1bc",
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

## Provider Details

- **Routing**: TokenRouter routes to multiple upstream providers
- **Providers**: DeepInfra, and others
- **Cost Tracking**: Included in API responses
- **Reasoning**: Supported on select models
- **API Format**: OpenAI-compatible

---

## Files Created

1. **Model Data**: `/root/.openclaw/workspace/tokenrouter_models.json`
2. **Documentation**: `/root/.openclaw/workspace/docs/tokenrouter-config.md`
3. **Setup Script**: `/root/.openclaw/workspace/scripts/add_tokenrouter_aiproxy.sh`
4. **Model List**: `/root/.openclaw/workspace/docs/tokenrouter-models-list.md` (this file)
