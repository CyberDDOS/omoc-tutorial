# 🌳 Decision Tree: Pilih Agen yang Tepat

Pohon keputusan visual untuk membantu Anda memilih agen yang tepat.

---

## 🎯 Mulai Di Sini

```
                    ┌─────────────────────────┐
                    │  Apa yang ingin Anda    │
                    │  lakukan?               │
                    └───────────┬─────────────┘
                                │
                ┌───────────────┼───────────────┐
                │               │               │
                ▼               ▼               ▼
        ┌───────────┐   ┌───────────┐   ┌───────────┐
        │  CODING   │   │  ANALISIS │   │   CARI    │
        └─────┬─────┘   └─────┬─────┘   └─────┬─────┘
              │               │               │
              │               │               │
    ┌─────────┴─────────┐     │     ┌─────────┴─────────┐
    │                   │     │     │                   │
    ▼                   ▼     │     ▼                   ▼
┌────────┐         ┌────────┐ │ ┌────────┐         ┌────────┐
│ Tulis  │         │ Debug/ │ │ │ Dalam  │         │ Docs/  │
│ Kode   │         │ Fix    │ │ │ Code   │         │ Web    │
└───┬────┘         └───┬────┘ │ └───┬────┘         └───┬────┘
    │                  │      │     │                  │
    ▼                  ▼      │     ▼                  ▼
  OmO              OmO +      │  @explore         @librarian
                   @oracle    │
                              │
                    ┌─────────┴─────────┐
                    │                   │
                    ▼                   ▼
                ┌────────┐         ┌────────┐
                │ Simple │         │ Deep   │
                └───┬────┘         └───┬────┘
                    │                  │
                    ▼                  ▼
                 quick            @oracle
                category          atau deep
```

---

## 📋 Skenario Umum → Agen

### 💻 Coding & Development

```
Saya ingin...                          → Gunakan
─────────────────────────────────────────────────────────
Implementasi fitur baru                → omo_delegate()
Fix bug sederhana                      → omo_delegate()
Refactor kode                          → omo_delegate()
Debug masalah kompleks                 → omo_delegate() + @oracle
Setup testing                          → omo_delegate()
Code review                            → @explore + @oracle
```

### 🔍 Pencarian & Eksplorasi

```
Saya ingin...                          → Gunakan
─────────────────────────────────────────────────────────
Cari fungsi di codebase                → @explore
Pahami struktur project                → @explore
Cari dokumentasi API                   → @librarian
Cari tutorial/guide                    → @librarian
Cari solusi di web                     → omoc_web_search()
Lihat implementasi library             → @explore + @librarian
```

### 🧠 Analisis & Problem Solving

```
Saya ingin...                          → Gunakan
─────────────────────────────────────────────────────────
Debug error kompleks                   → @oracle
Analisis arsitektur                    → @oracle
Design system baru                     → @oracle + deep category
Optimasi performa                      → @oracle + @explore
Security audit                         → @oracle + deep category
Troubleshoot production issue          → @oracle + @explore
```

### 📝 Manajemen & Koordinasi

```
Saya ingin...                          → Gunakan
─────────────────────────────────────────────────────────
Koordinasi multiple tasks              → @sisyphus
Manajemen todo list                    → @sisyphus
Heartbeat checks                       → @sisyphus
Organize workspace                     → @sisyphus
Daily summaries                        → @sisyphus
```

### 🎨 Kreatif & Eksperimental

```
Saya ingin...                          → Gunakan
─────────────────────────────────────────────────────────
Solusi out-of-the-box                  → artistry category
Eksperimen dengan approach baru        → artistry category
Brainstorm ide                         → artistry category
Prototype cepat                        → artistry + OmO
```

---

## 🚦 Flowchart: Tingkat Kompleksitas

```
┌─────────────────────────────────────────────────────────┐
│ Seberapa kompleks masalahnya?                           │
└────────────────────┬────────────────────────────────────┘
                     │
        ┌────────────┼────────────┐
        │            │            │
        ▼            ▼            ▼
    ┌───────┐   ┌───────┐   ┌───────┐
    │ SIMPLE│   │MEDIUM │   │COMPLEX│
    └───┬───┘   └───┬───┘   └───┬───┘
        │           │           │
        ▼           ▼           ▼
    ┌───────┐   ┌───────┐   ┌───────┐
    │ quick │   │ deep  │   │oracle │
    │   +   │   │   +   │   │   +   │
    │  OmO  │   │  OmO  │   │ ultra │
    └───────┘   └───────┘   └───────┘
        │           │           │
        ▼           ▼           ▼
    5-10 min    30-60 min    Hours
```

---

## 🎯 Quick Decision Matrix

| Kriteria | quick | deep | oracle | ultrabrain |
|----------|-------|------|--------|------------|
| **Waktu** | < 10 min | 30-60 min | 1-2 jam | 2+ jam |
| **Kompleksitas** | Rendah | Sedang | Tinggi | Sangat Tinggi |
| **Token Budget** | < 10K | 10-50K | 50-100K | 100K+ |
| **Thinking Depth** | Minimal | Moderate | Deep | Maximum |
| **Use Case** | Lookup, simple tasks | Research, analysis | Debug, architecture | Hardest problems |

---

## 💡 Tips Memilih Agen

### ✅ DO:
- Mulai dengan agen paling sederhana yang bisa menyelesaikan tugas
- Escalate ke agen lebih powerful jika stuck
- Gunakan multiple subagents untuk tugas parallel
- Beri context yang jelas di task description

### ❌ DON'T:
- Jangan langsung pakai ultrabrain untuk tugas sederhana
- Jangan spawn terlalu banyak subagents sekaligus
- Jangan lupa set label untuk tracking
- Jangan override model tanpa alasan jelas

---

## 🔄 Escalation Path

```
1. Coba sendiri (quick lookup/simple fix)
   ↓ (jika gagal)
2. Delegate ke quick category
   ↓ (jika masih stuck)
3. Delegate ke deep category atau @oracle
   ↓ (jika masih stuck)
4. Combine @oracle + @explore + @librarian
   ↓ (jika masih stuck)
5. Escalate ke ultrabrain (last resort)
```

---

## 📚 Lihat Juga

- [Agent Cheat Sheet](./agent-cheat-sheet.md) - Referensi lengkap semua agen
- [FAQ](../troubleshooting/faq.md) - Pertanyaan umum
- [Common Errors](../troubleshooting/common-errors.md) - Error yang sering terjadi

---

**💡 Tip**: Print decision tree ini dan tempel di dinding! 🖨️
