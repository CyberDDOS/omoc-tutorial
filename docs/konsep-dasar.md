# Part 1: Konsep Dasar

Bagian ini akan menjelaskan apa itu OMOC, mengapa Anda perlu menggunakannya, dan kapan waktu yang tepat untuk menggunakannya.

## 🤔 Apa itu OMOC?

**OMOC (OhMyOpenCode)** adalah sistem orkestrasi agent AI untuk menyelesaikan task coding kompleks secara otomatis.

### Analogi: Tim Developer Virtual

Bayangkan OMOC seperti memiliki **tim developer virtual** yang siap membantu Anda:

- **Project Manager** (Prometheus) - Membuat rencana kerja
- **Tech Lead** (Atlas) - Mengkoordinasi pekerjaan
- **Senior Developer** (Sisyphus) - Menulis kode
- **Researcher** (Librarian) - Mencari dokumentasi
- **Code Reviewer** (Momus) - Mereview kode
- **Architect** (Oracle) - Memberi saran arsitektur

**Tanpa OMOC:** Anda sendirian mengerjakan semua hal.
**Dengan OMOC:** Anda punya tim spesialis yang membantu.

## 🎯 Mengapa Pakai OMOC?

### 1. **Token Savings (Penghematan Token)**
OMOC menggunakan **session resume** - jika task gagal, agent melanjutkan dari titik gagal (tidak mulai dari awal).

**Contoh:**
```
Task: Fix bug di auth module (1000 tokens)
- Attempt 1: Gagal di test (gunakan 800 tokens)
- Attempt 2: Resume session (hanya 200 token tambahan)
- Total: 1000 token (bukan 1600 token!)
```

**Penghematan:** 70%+ token untuk task kompleks!

### 2. **Automatic Verification**
Setiap perubahan otomatis diverifikasi:
- ✅ Tests dijalankan
- ✅ Linter dijalankan
- ✅ Build dijalankan
- ✅ Type checking

**Tanpa OMOC:** Anda manual run test, linter, dll.
**Dengan OMOC:** Semua otomatis!

### 3. **Specialist Expertise**
Setiap agent ahli di bidangnya:
- **Sisyphus** → Coding cepat
- **Oracle** → Arsitektur kompleks
- **Explore** → Mencari di codebase
- **Librarian** → Riset dokumentasi

### 4. **Error Recovery**
Jika ada error, OMOC:
1. Menganalisis error
2. Mencari solusi
3. Mencoba lagi
4. Melaporkan hasil

**Contoh Nyata:**

| Scenario | Tanpa OMOC | Dengan OMOC |
|----------|------------|-------------|
| Fix bug | Coba sendiri, debug manual | Agent debug otomatis |
| Add feature | Tulis semua kode manual | Agent generate kode |
| Refactor | Risiko tinggi, manual test | Agent test otomatis |
| Research docs | Google manual, baca | Agent cari dan rangkum |

## 📊 When to Use OMOC? (Decision Framework)

### ✅ **Gunakan OMOC Ketika:**
- **Task kompleks** (multi-file, multi-step)
- **Perlu verifikasi** (tests, linting, build)
- **Ingin hemat token** (resume on failure)
- **Butuh expertise spesialis** (architecture, refactoring)
- **Perlu research** (docs, codebase exploration)

### ❌ **Jangan Gunakan OMOC Ketika:**
- **Task trivial** (1-line fix yang bisa dilakukan dalam 10 detik)
- **Hanya exploring/learning** (tidak ada deliverable)
- **Butuh real-time interaction** (debugging session)

### Framework Keputusan:

**Tanyakan pada diri sendiri:**
1. **Kompleksitas:** Lebih dari 1 file? → Gunakan OMOC
2. **Risiko:** Perlu verifikasi? → Gunakan OMOC
3. **Waktu:** Akan mengambil >5 menit? → Gunakan OMOC
4. **Expertise:** Butuh pengetahuan spesialis? → Gunakan OMOC

### Contoh Scenarios:

| Task | Gunakan OMOC? | Mengapa? |
|------|---------------|----------|
| Fix typo di 1 file | ❌ Tidak | Terlalu simple, lakukan sendiri |
| Add new API endpoint | ✅ Ya | Multi-file, perlu tests |
| Refactor auth module | ✅ Ya | Kompleks, perlu verifikasi |
| Read a file | ❌ Tidak | Trivial, cukup `cat file.txt` |
| Build full feature | ✅ Ya | Multi-step, perlu planning |
| Debug runtime error | ❌ Tidak | Butuh interaksi real-time |
| Research library API | ✅ Ya | Agent bisa cari dan rangkum |

## 🏗️ Arsitektur 3-layer

```
Layer 1: Planning (Perencanaan)
    └─ Prometheus, Metis, Momus
        ↓
Layer 2: Orchestration (Orkestrasi)
    └─ Atlas, LuckyCat
        ↓
Layer 3: Execution (Eksekusi)
    └─ Sisyphus, Hephaestus, Explore, Librarian
```

### 1. **Planning Layer**
Agent yang membuat dan mereview rencana:
- **Prometheus** - Strategic planner
- **Metis** - Pre-planning analyst
- **Momus** - Plan reviewer

### 2. **Orchestration Layer**
Agent yang mengkoordinasi:
- **Atlas** - Task orchestrator
- **LuckyCat** - Your interface (yang Anda ajak bicara)

### 3. **Execution Layer**
Agent yang mengeksekusi:
- **Sisyphus** - Implementation worker
- **Hephaestus** - Deep refactoring
- **Explore** - Codebase explorer
- **Librarian** - Documentation researcher

## 👥 User Interaction Model

**Cara kerja:**
```
Anda → LuckyCat → omoc_delegate → Agent → Hasil → Anda
```

**Contoh Lengkap:**
```
1. Anda: "Add login feature"
2. LuckyCat: [Menganalisis, pilih agent]
3. LuckyCat: [Panggil omoc_delegate(Sisyphus)]
4. Sisyphus: [Kerjakan task]
5. Sisyphus: [Kembalikan hasil ke LuckyCat]
6. LuckyCat: [Laporkan ke Anda]
```

**Yang Anda lihat:**
```
📊 Task Analysis: Login feature - Medium complexity
⚡ Delegating to Sisyphus...
🔄 Sisyphus working: Creating files...
✅ Task Complete: Login feature added!
```

**Yang terjadi di belakang:**
- LuckyCat analisis kompleksitas
- Pilih agent terbaik (Sisyphus untuk coding)
- Buat session baru
- Delegate task
- Monitor progress
- Laporkan hasil

## 🔧 Internal Tools vs User Commands

**User Commands (Yang Anda gunakan):**
- `"Fix bug in auth.ts"`
- `"Add new endpoint"`
- `"Refactor user module"`

**Internal Tools (Yang digunakan LuckyCat):**
- `omoc_delegate()` - Mendelegasikan ke agent
- `omoc_checkpoint()` - Menyimpan progress
- `omoc_todo_create()` - Membuat todo item

**Anda TIDAK perlu memanggil internal tools** - LuckyCat yang menangani.

## 💰 Cost-Benefit Analysis

### Before OMOC:
```
Task: Add API endpoint
- Anda: Write code (30 menit)
- Anda: Run tests (5 menit)
- Anda: Fix errors (15 menit)
- Anda: Deploy (10 menit)
Total: 60 menit, full mental load
```

### After OMOC:
```
Task: Add API endpoint
- Anda: "Add API endpoint" (10 detik)
- OMOC: [Kerjakan semua] (5 menit)
- Anda: Verify (2 menit)
Total: 7 menit, minimal mental load
```

**Benefit:** 88% waktu lebih hemat, 90% mental load berkurang.

## 🎯 Key Takeaways

1. **OMOC = tim developer virtual** dengan spesialisasi berbeda
2. **Token savings** besar melalui session resume
3. **Automatic verification** mengurangi risiko error
4. **Gunakan ketika** task kompleks, butuh verifikasi, atau butuh expertise
5. **Jangan gunakan ketika** task trivial atau butuh interaksi real-time
6. **Anda bicara ke LuckyCat**, bukan langsung ke agent

## 📚 What's Next?

Sekarang Anda paham konsep dasar OMOC. Selanjutnya:
1. **Part 2: Quick Start** - Coba task pertama
2. **Part 3: Core Agents** - Pelajari 4 agent utama

**Pertanyaan?** Tanyakan ke LuckyCat atau lihat [FAQ](../troubleshooting/faq.md).

---

**Paham konsep?** Lanjut ke [Part 2: Quick Start](quick-start.md) →