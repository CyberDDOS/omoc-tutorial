# 📚 Tutorial OMOC untuk Pemula

**Selamat datang!** Tutorial ini akan memandu Anda dari nol hingga mahir menggunakan OMOC (OhMyOpenCode) - sistem orkestrasi agent AI untuk coding.

**Versi:** 1.0  
**Terakhir Diupdate:** 13 Mei 2026  
**Bahasa:** Bahasa Indonesia  
**Level:** Pemula (tidak perlu pengalaman OMOC sebelumnya)

---

## 🎯 Apa yang Akan Anda Pelajari?

Setelah menyelesaikan tutorial ini, Anda akan bisa:

- ✅ Memahami konsep dasar OMOC dan kapan menggunakannya
- ✅ Berinteraksi dengan LuckyCat untuk mendelegasikan task
- ✅ Memilih agent yang tepat untuk task Anda
- ✅ Membaca dan memahami output OMOC
- ✅ Mengelola sessions dan token budget
- ✅ Troubleshoot error umum

**Estimasi Waktu:** 1-2 jam untuk membaca, 2-3 jam untuk praktek

---

## 📖 Daftar Isi

### 🚀 Getting Started (Mulai Di Sini!)

1. **[Prerequisites & Setup](prerequisites.md)** ⭐ MULAI DI SINI
   - System requirements
   - Verify installation
   - Test your setup
   - How to interact with LuckyCat

2. **[Konsep Dasar](konsep-dasar.md)**
   - Apa itu OMOC?
   - Mengapa pakai OMOC?
   - When to use OMOC (decision framework)
   - Arsitektur 3-layer
   - User interaction model

3. **[Quick Start](quick-start.md)**
   - First task dalam 15 menit
   - Add API endpoint (realistic example)
   - Reading OMOC output
   - Troubleshooting basics

### 🤖 Core Concepts

4. **[Core Agents](core-agents.md)**
   - LuckyCat (interface)
   - Sisyphus (implementation worker)
   - Prometheus (strategic planner)
   - Oracle (architecture advisor)
   - Decision tree: Which agent to use?

### 💡 Practical Examples

5. **[Example 1: Fix Bug](examples/01-fix-bug.md)**
   - Debug function returning undefined
   - Step-by-step walkthrough
   - Before/after code comparison

6. **[Example 2: Add Feature](examples/02-add-feature.md)**
   - Add new API endpoint with tests
   - Multi-file changes
   - Verification process

7. **[Example 3: Refactor Code](examples/03-refactor-code.md)**
   - Refactor auth module
   - Maintain backward compatibility
   - Test-driven refactoring

8. **[Example 4: Error Scenario](examples/04-error-scenario.md)**
   - What happens when verification fails?
   - Session resume in action
   - Token savings demonstration

### 🔧 Advanced Topics

9. **[Session Management](advanced/session-management.md)**
   - What is a session?
   - Session lifecycle
   - Resume & recovery
   - Notepad system
   - Token budget management

### 📋 Reference Materials

10. **[Glossary](glossary.md)** 📖
    - Key terms explained
    - Agent roles
    - Internal tools vs user commands

11. **[Agent Cheat Sheet](cheat-sheets/agent-cheat-sheet.md)** 🎯
    - Quick reference table
    - One-liner descriptions
    - Common commands

12. **[Decision Tree](cheat-sheets/decision-tree.md)** 🌳
    - Visual decision guide
    - "I want to..." → "Use this agent"
    - Scenario mapping

### 🚨 Troubleshooting

13. **[Common Errors](troubleshooting/common-errors.md)**
    - 15 most common errors
    - Root causes & solutions
    - Prevention tips

14. **[FAQ](troubleshooting/faq.md)**
    - 30 frequently asked questions
    - Organized by category
    - Cross-referenced to tutorial sections

---

## 🎓 Learning Paths

### Path 1: Quick Start (30 menit)
**Untuk:** Anda ingin langsung praktek

1. [Prerequisites](prerequisites.md) - Verify setup (5 min)
2. [Quick Start](quick-start.md) - First task (15 min)
3. [Agent Cheat Sheet](cheat-sheets/agent-cheat-sheet.md) - Reference (5 min)
4. [Example 1: Fix Bug](examples/01-fix-bug.md) - Praktek (5 min)

**Hasil:** Anda bisa menggunakan OMOC untuk task sederhana.

---

### Path 2: Comprehensive (2 jam)
**Untuk:** Anda ingin memahami mendalam

1. [Prerequisites](prerequisites.md) (10 min)
2. [Konsep Dasar](konsep-dasar.md) (15 min)
3. [Quick Start](quick-start.md) (20 min)
4. [Core Agents](core-agents.md) (15 min)
5. [All Examples](examples/) (40 min)
6. [Session Management](advanced/session-management.md) (20 min)

**Hasil:** Anda memahami OMOC secara menyeluruh dan bisa handle task kompleks.

---

### Path 3: Reference Only (5 menit)
**Untuk:** Anda sudah familiar, butuh quick reference

1. [Glossary](glossary.md) - Terms
2. [Agent Cheat Sheet](cheat-sheets/agent-cheat-sheet.md) - Quick ref
3. [Decision Tree](cheat-sheets/decision-tree.md) - Which agent?
4. [FAQ](troubleshooting/faq.md) - Common questions

**Hasil:** Anda punya reference materials untuk daily use.

---

## 🚀 Quick Start Guide (TL;DR)

**Tidak punya waktu baca semua? Ikuti ini:**

### 1. Verify Setup (2 menit)
```bash
openclaw status
openclaw agents list
```

### 2. Understand Interface (1 menit)
- Anda bicara ke **LuckyCat** (via Telegram/Discord/CLI)
- LuckyCat pilih agent terbaik
- Agent kerjakan task
- LuckyCat laporkan hasil

### 3. Try First Task (5 menit)
```
Katakan ke LuckyCat: "Fix typo in README.md, change 'Bahsa' to 'Bahasa'"
```

### 4. Understand Output (2 menit)
```
📊 Task Analysis    ← LuckyCat analyzing
⚡ Delegating       ← Choosing agent
🔄 Agent working    ← Executing
✅ Task Complete    ← Done!
```

### 5. Keep Cheat Sheet Handy
- [Agent Cheat Sheet](cheat-sheets/agent-cheat-sheet.md)
- [Decision Tree](cheat-sheets/decision-tree.md)

**Done!** Anda siap menggunakan OMOC.

---

## 💡 Tips untuk Pemula

### ✅ Do's (Lakukan)
- **Start simple** - Mulai dari task sederhana (fix typo, add function)
- **Be specific** - "Fix bug where login returns undefined" > "Fix login"
- **Trust the process** - Biarkan agent bekerja, jangan interupsi
- **Read output** - Perhatikan apa yang agent lakukan
- **Verify results** - Selalu test kode yang dibuat
- **Use glossary** - Jika ada istilah tidak jelas, cek [Glossary](glossary.md)

### ❌ Don'ts (Jangan)
- **Don't call internal tools** - Jangan ketik `omoc_delegate()`, bicara natural ke LuckyCat
- **Don't interrupt** - Tunggu agent selesai sebelum kirim request baru
- **Don't skip verification** - Jangan langsung deploy tanpa test
- **Don't use for trivial tasks** - 1-line fix lebih cepat manual
- **Don't expect perfection** - Agent bisa salah, always verify

---

## 🆘 Butuh Bantuan?

### Jika Anda Stuck:

1. **Check FAQ** - [FAQ](troubleshooting/faq.md) punya 30 pertanyaan umum
2. **Check Common Errors** - [Common Errors](troubleshooting/common-errors.md) punya 15 error + solutions
3. **Check Glossary** - [Glossary](glossary.md) untuk istilah yang tidak jelas
4. **Ask LuckyCat** - Tanyakan langsung ke LuckyCat!

### Error Messages:

| Error | Lihat |
|-------|-------|
| "Command not found" | [Prerequisites](prerequisites.md) |
| "Agent not found" | [Common Errors](troubleshooting/common-errors.md) |
| "Session failed" | [Session Management](advanced/session-management.md) |
| "Verification failed" | [Example 4: Error Scenario](examples/04-error-scenario.md) |

---

## 📊 Tutorial Structure

```
docs/omoc-tutorial/
├── README.md (YOU ARE HERE)
├── prerequisites.md
├── konsep-dasar.md
├── quick-start.md
├── core-agents.md
├── glossary.md
├── examples/
│   ├── 01-fix-bug.md
│   ├── 02-add-feature.md
│   ├── 03-refactor-code.md
│   └── 04-error-scenario.md
├── advanced/
│   └── session-management.md
├── cheat-sheets/
│   ├── agent-cheat-sheet.md
│   └── decision-tree.md
└── troubleshooting/
    ├── common-errors.md
    └── faq.md
```

---

## 🎯 What's Next?

**Siap mulai?** Pilih learning path Anda:

- **Baru pertama kali?** → [Prerequisites & Setup](prerequisites.md)
- **Ingin cepat?** → [Quick Start](quick-start.md)
- **Butuh reference?** → [Agent Cheat Sheet](cheat-sheets/agent-cheat-sheet.md)
- **Ada pertanyaan?** → [FAQ](troubleshooting/faq.md)

---

## 📝 Feedback & Contributions

Tutorial ini dibuat untuk pemula. Jika ada yang:
- Tidak jelas
- Salah
- Kurang lengkap
- Bisa diperbaiki

Silakan beri feedback atau contribute!

---

## 📜 License & Credits

**Created by:** OMOC Team  
**Version:** 1.0 (May 2026)  
**License:** MIT

**Contributors:**
- Prometheus (Planning)
- Sisyphus (Content Creation)
- Momus (Review)
- Oracle (Technical Verification)

---

**Selamat belajar! 🚀**

**Mulai sekarang:** [Prerequisites & Setup](prerequisites.md) →
