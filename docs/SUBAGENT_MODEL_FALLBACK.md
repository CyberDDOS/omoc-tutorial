# Subagent Model Fallback Policy

Lokasi konfigurasi: `configs/subagent_model_policy.json`

## Default aktif
- Primary: `google-antigravity/gemini-3-flash`
- Fallback berurutan:
  1. `google-antigravity/claude-opus-4-6-thinking`
  2. `openai-codex/gpt-5.1-codex-max`
  3. `openai-codex/gpt-5.3-codex`
- Retry: maksimal 4 percobaan (timeout/provider error)

## Kapan dipakai
- Analisis shock IHSG
- Weekly review / quant review
- Riset ad-hoc yang butuh subagent

## Praktik eksekusi
1. Spawn subagent pakai `primary_model`.
2. Jika gagal timeout/provider error, lanjut fallback sesuai urutan list.
3. Tetap catat `run_id`, model terpakai, dan hasil akhir untuk audit.
