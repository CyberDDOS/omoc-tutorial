# Kiro Models - Complete List

**Provider**: Kiro  
**Total Models**: 9  
**Source**: AIProxy (http://209.74.82.11:3106)  
**Generated**: 2026-05-09

---

## Model List

### 1. auto
- **ID**: `auto`
- **Category**: chat
- **Context Window**: 1,000,000 tokens
- **Max Output**: 64,000 tokens
- **Reasoning Support**: ✅ Yes
- **Tier**: Standard
- **Description**: Auto-routing model that selects the best available model

### 2. claude-sonnet-4.5
- **ID**: `claude-sonnet-4.5`
- **Category**: chat
- **Context Window**: 200,000 tokens
- **Max Output**: 64,000 tokens
- **Reasoning Support**: ✅ Yes
- **Tier**: Standard
- **Description**: Latest Claude Sonnet model

### 3. claude-sonnet-4
- **ID**: `claude-sonnet-4`
- **Category**: chat
- **Context Window**: 200,000 tokens
- **Max Output**: 64,000 tokens
- **Reasoning Support**: ✅ Yes
- **Tier**: Standard
- **Description**: Claude Sonnet 4

### 4. claude-haiku-4.5
- **ID**: `claude-haiku-4.5`
- **Category**: chat
- **Context Window**: 200,000 tokens
- **Max Output**: 64,000 tokens
- **Reasoning Support**: ✅ Yes
- **Tier**: Standard
- **Description**: Fast and efficient Claude model

### 5. deepseek-3.2
- **ID**: `deepseek-3.2`
- **Category**: chat
- **Context Window**: 164,000 tokens
- **Max Output**: 64,000 tokens
- **Reasoning Support**: ❌ No
- **Tier**: Standard
- **Description**: DeepSeek v3.2

### 6. minimax-m2.5
- **ID**: `minimax-m2.5`
- **Category**: chat
- **Context Window**: 196,000 tokens
- **Max Output**: 64,000 tokens
- **Reasoning Support**: ❌ No
- **Tier**: Standard
- **Description**: MiniMax M2.5

### 7. minimax-m2.1
- **ID**: `minimax-m2.1`
- **Category**: chat
- **Context Window**: 196,000 tokens
- **Max Output**: 64,000 tokens
- **Reasoning Support**: ❌ No
- **Tier**: Standard
- **Description**: MiniMax M2.1

### 8. glm-5
- **ID**: `glm-5`
- **Category**: chat
- **Context Window**: 200,000 tokens
- **Max Output**: 64,000 tokens
- **Reasoning Support**: ❌ No
- **Tier**: Standard
- **Description**: GLM-5 model

### 9. qwen3-coder-next
- **ID**: `qwen3-coder-next`
- **Category**: chat
- **Context Window**: 256,000 tokens (LARGEST)
- **Max Output**: 64,000 tokens
- **Reasoning Support**: ❌ No
- **Tier**: Standard
- **Description**: Qwen3 Coder specialized for coding tasks

---

## Usage in OpenClaw

To use these models in OpenClaw, use the format:
```
luckycat/<model-id>
```

Examples:
```bash
# Auto-routing (recommended)
/model luckycat/auto

# Claude Sonnet 4.5
/model luckycat/claude-sonnet-4.5

# Qwen3 Coder (best for coding)
/model luckycat/qwen3-coder-next
```

---

## Model Recommendations

### For General Chat
- **Best**: `auto` (auto-selects best model)
- **Alternative**: `claude-sonnet-4.5`

### For Coding
- **Best**: `qwen3-coder-next` (256K context)
- **Alternative**: `claude-sonnet-4.5`

### For Fast Responses
- **Best**: `claude-haiku-4.5`

### For Long Context
- **Best**: `auto` (1M tokens)
- **Alternative**: `qwen3-coder-next` (256K tokens)

### With Reasoning Support
- `auto`
- `claude-sonnet-4.5`
- `claude-sonnet-4`
- `claude-haiku-4.5`

---

## API Endpoint

**Base URL**: `http://209.74.82.11:3106/v1`  
**API Key**: `sk-proxy-3037e7969b7fccf67aed52dc6d7268f304c05c9c2493f648`

### Example Request
```bash
curl http://209.74.82.11:3106/v1/chat/completions \
  -H "Authorization: Bearer sk-proxy-3037e7969b7fccf67aed52dc6d7268f304c05c9c2493f648" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-sonnet-4.5",
    "messages": [{"role": "user", "content": "Hello"}],
    "max_tokens": 100
  }'
```

---

## Notes

- All models are in **Standard** tier
- All models support **chat** category
- Models with reasoning support can handle complex logical tasks
- `auto` model has the largest context window (1M tokens)
- `qwen3-coder-next` is optimized for coding tasks
