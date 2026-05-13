# 📖 Glossary - Istilah Penting OMOC

Panduan referensi cepat untuk memahami terminologi OMOC.

---

## A

### Agent
**Definisi:** Program AI spesialis yang menangani task tertentu dalam OMOC.

**Contoh:** Sisyphus (coding), Oracle (architecture), Explore (search)

**Analogi:** Seperti anggota tim developer dengan keahlian berbeda.

---

### Atlas
**Definisi:** Agent orchestrator yang mengkoordinasi multiple agents untuk task sangat kompleks.

**Kapan Digunakan:** Task dengan 10+ steps atau butuh koordinasi banyak agent.

---

## C

### Context Window
**Definisi:** Jumlah maksimum token (kata/karakter) yang bisa "diingat" agent dalam satu session.

**Default:** 200,000 tokens (~150,000 kata)

**Analogi:** Seperti short-term memory - ada batasnya.

---

## D

### Delegate / Delegation
**Definisi:** Proses LuckyCat memberikan task ke agent spesialis.

**Contoh:** LuckyCat delegate task "fix bug" ke Sisyphus.

**Internal Tool:** `omoc_delegate()` (Anda tidak perlu memanggil ini)

---

## E

### Explore
**Definisi:** Agent yang mencari dan menganalisis kode di codebase.

**Kapan Digunakan:** "Find all places where X is used"

---

## H

### Hephaestus
**Definisi:** Agent untuk deep refactoring dan perubahan arsitektur besar.

**Kapan Digunakan:** Refactor entire module, migrate framework, dll.

---

## L

### LuckyCat 🐱
**Definisi:** AI assistant yang menjadi interface Anda ke OMOC. Anda bicara ke LuckyCat, bukan langsung ke agent.

**Peran:** Menganalisis request, memilih agent terbaik, mendelegasikan task, melaporkan hasil.

**Cara Interaksi:**
- **Telegram:** Send message ke bot LuckyCat
- **Discord:** Mention @LuckyCat
- **CLI:** `openclaw agent --message "..."`

**Penting:** LuckyCat adalah entry point - selalu mulai dari sini!

---

### Librarian
**Definisi:** Agent yang mencari dan merangkum dokumentasi eksternal.

**Kapan Digunakan:** "How to use library X?", "Find docs for API Y"

---

## M

### Metis
**Definisi:** Agent pre-planning analyst yang menganalisis sebelum planning.

**Kapan Digunakan:** Otomatis dipanggil sebelum Prometheus untuk task sangat kompleks.

---

### Momus
**Definisi:** Agent plan reviewer yang mengkritik dan memperbaiki rencana.

**Kapan Digunakan:** Otomatis dipanggil untuk review plan dari Prometheus.

---

## N

### Notepad System
**Definisi:** Sistem penyimpanan learnings dan decisions dari agent.

**Lokasi:** `.sisyphus/notepads/`

**Isi:**
- `learnings.md` - Technical discoveries
- `decisions.md` - Architecture choices
- `issues.md` - Known problems
- `preferences.md` - User preferences

**Manfaat:** Agent belajar dari pengalaman, tidak ulangi kesalahan.

---

## O

### OMOC (OhMyOpenCode)
**Definisi:** Sistem orkestrasi agent AI untuk menyelesaikan task coding kompleks secara otomatis.

**Komponen:** 10+ specialized agents yang bekerja sama.

**Tujuan:** Hemat token, automatic verification, specialist expertise.

---

### Oracle
**Definisi:** Agent architecture advisor yang memberikan saran desain sistem.

**Kapan Digunakan:** "Should we use X or Y?", "How to design Z?"

**Karakteristik:** Lambat tapi deep thinking.

---

## P

### Prometheus
**Definisi:** Agent strategic planner yang membuat rencana kerja untuk task kompleks.

**Kapan Digunakan:** Multi-step features, unclear requirements.

**Output:** Step-by-step plan yang kemudian dieksekusi Sisyphus.

---

## S

### Session
**Definisi:** Instance dari agent yang sedang berjalan. Setiap task menciptakan session baru.

**Komponen:**
- Session ID (unique identifier)
- Context (memory/state)
- Token budget (limit)
- Status (active/completed/failed)

**Contoh Session ID:**
```
agent:omoc_sisyphus:subagent:96396008-a2f3-4ac2-a97a-f62334c3e357
```

**Manfaat:** Session bisa di-resume jika gagal (hemat token!).

---

### Session Resume
**Definisi:** Kemampuan melanjutkan session dari titik gagal, bukan mulai dari awal.

**Manfaat:** Hemat 70%+ token untuk task yang gagal dan perlu retry.

**Contoh:**
```
Attempt 1: Gagal di test (800 tokens)
Attempt 2: Resume session (200 tokens tambahan)
Total: 1000 tokens (bukan 1600!)
```

---

### Sisyphus
**Definisi:** Agent implementation worker yang menulis, mengedit, dan memverifikasi kode.

**Kapan Digunakan:** Bug fixes, simple features, tests (80% task coding).

**Karakteristik:** Cepat, fokus, reliable.

---

## T

### Token
**Definisi:** Unit pengukuran untuk text yang diproses AI. 1 token ≈ 0.75 kata.

**Contoh:** "Hello world" = 2 tokens

**Biaya:** Setiap API call ke AI dikenakan biaya per token.

**Mengapa Penting:** OMOC menghemat token melalui session resume.

---

### Token Budget
**Definisi:** Limit jumlah token yang bisa digunakan dalam satu session.

**Default:** 200,000 tokens

**Apa yang Terjadi Jika Habis:** Session di-compact (old messages dihapus) atau di-restart.

---

## V

### Verification
**Definisi:** Proses otomatis untuk memastikan kode bekerja dengan benar.

**Tahapan:**
1. **Tests** - Run unit tests, integration tests
2. **Linter** - Check code style, potential bugs
3. **Type Check** - Verify TypeScript types (jika applicable)
4. **Build** - Compile/bundle code

**Manfaat:** Catch errors sebelum deploy, confidence code bekerja.

---

## Istilah Internal vs User Commands

### ❌ Internal Tools (Jangan Dipanggil Langsung)
- `omoc_delegate()` - LuckyCat yang panggil
- `omoc_checkpoint()` - Agent yang panggil
- `omoc_todo_create()` - Agent yang panggil

### ✅ User Commands (Yang Anda Gunakan)
- "Fix bug in auth.ts"
- "Add new endpoint"
- "Refactor user module"

**Penting:** Anda bicara ke LuckyCat dalam bahasa natural, bukan memanggil function!

---

## Quick Reference: Agent Roles

| Agent | Peran | Kapan Digunakan |
|-------|-------|-----------------|
| **LuckyCat** | Interface & Router | Selalu (entry point) |
| **Sisyphus** | Implementation Worker | Bug fixes, simple features |
| **Prometheus** | Strategic Planner | Complex features, multi-step |
| **Oracle** | Architecture Advisor | Design decisions |
| **Atlas** | Task Orchestrator | Very complex tasks |
| **Explore** | Codebase Explorer | Find code |
| **Librarian** | Documentation Researcher | Find docs |
| **Hephaestus** | Deep Refactoring | Major rewrites |
| **Momus** | Plan Reviewer | Auto-review plans |
| **Metis** | Pre-planning Analyst | Auto-analyze before planning |

---

## Lihat Juga

- [Konsep Dasar](konsep-dasar.md) - Penjelasan lengkap konsep OMOC
- [Core Agents](core-agents.md) - Detail 4 agent utama
- [Session Management](advanced/session-management.md) - Deep dive sessions
- [FAQ](troubleshooting/faq.md) - Pertanyaan umum

---

**Pertanyaan tentang istilah lain?** Tanyakan ke LuckyCat atau buka [FAQ](troubleshooting/faq.md).
