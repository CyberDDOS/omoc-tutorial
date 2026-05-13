# Part 0: Prerequisites & Setup

Sebelum mulai menggunakan OMOC, kita perlu memastikan setup Anda sudah benar. Bagian ini akan memandu Anda melalui verifikasi dan test pertama.

## ✅ System Requirements

Untuk menggunakan OMOC, Anda perlu:

1. **OpenClaw** - Terinstal dan berjalan
2. **OMOC Agents** - 11 agent sudah dikonfigurasi
3. **Terminal Access** - Akses ke command line
4. **AI Assistant** - LuckyCat (interface ke OMOC)

## 🔍 Verify Your Setup

### Step 1: Check OpenClaw Status

Buka terminal dan jalankan:

```bash
openclaw status
```

**Expected Output:**
```
✅ OpenClaw Gateway: Running (PID 12345)
✅ Agents: 11 configured
✅ Model: claude-sonnet-4.5-thinking
```

**Jika Anda melihat error:**
- `command not found: openclaw` → OpenClaw belum terinstal
- `Gateway not running` → Jalankan `openclaw gateway start`

### Step 2: Check OMOC Agents

```bash
openclaw agents list
```

**Expected Output:**
```
Available agents:
  omoc_prometheus - Strategic Planner
  omoc_atlas - Task Orchestrator
  omoc_sisyphus - Implementation Worker
  omoc_explore - Codebase Explorer
  omoc_librarian - Documentation Researcher
  omoc_oracle - Architecture Advisor
  omoc_hephaestus - Deep Refactoring
  omoc_momus - Plan Reviewer
  omoc_metis - Pre-planning Analyst
  omoc_looker - Visual Analyst
```

**Catatan:** Output format mungkin berbeda tergantung versi OpenClaw. Yang penting Anda melihat agent-agent dengan prefix `omoc_`.

**Alternatif (jika ingin filter):**
```bash
openclaw agents list | grep omoc
```

### Step 3: Test Basic Interaction

## 🤔 Understanding the Interface

**PENTING:** Anda berinteraksi dengan **LuckyCat**, BUKAN langsung dengan agent!

### Apa itu LuckyCat?

**LuckyCat** adalah AI assistant Anda yang menjadi interface ke OMOC. Bayangkan LuckyCat seperti project manager yang:
1. Mendengarkan request Anda
2. Memilih agent terbaik untuk task
3. Mendelegasikan pekerjaan
4. Melaporkan hasil kembali ke Anda

**Arsitektur:**
```
Anda → LuckyCat → omoc_delegate → Agent → Hasil → LuckyCat → Anda
```

**Contoh Interaksi:**
```
Anda: "Fix typo di README.md"
LuckyCat: [Menganalisis task]
LuckyCat: [Memanggil omoc_delegate secara internal]
LuckyCat: [Sisyphus mengeksekusi]
LuckyCat: [Melaporkan hasil ke Anda]
```

### Cara Berinteraksi dengan LuckyCat

**Platform yang Didukung:**

#### 1. **Telegram** (Paling Umum)
```
1. Buka chat dengan bot LuckyCat
2. Ketik pesan: "Fix bug in auth.ts"
3. Tunggu response dari LuckyCat
```

**Contoh:**
```
Anda: Fix bug where login returns undefined
LuckyCat: 📊 Analyzing task...
LuckyCat: ⚡ Delegating to Sisyphus...
LuckyCat: ✅ Task complete!
```

#### 2. **Discord**
```
1. Mention @LuckyCat di channel
2. Ketik: @LuckyCat fix bug in auth.ts
3. LuckyCat akan reply di thread
```

#### 3. **CLI (Command Line)**
```bash
openclaw agent --message "Fix bug in auth.ts"
```

**Catatan:** CLI mode tidak interactive - Anda kirim message, tunggu hasil.

#### 4. **Web Interface** (Jika Tersedia)
```
1. Buka dashboard OpenClaw
2. Pilih agent LuckyCat
3. Ketik message di chat box
```

### Penting: Internal Tools vs User Commands

**❌ JANGAN Ketik Ini (Internal Tools):**
```
omoc_delegate(...)
omoc_checkpoint(...)
omoc_todo_create(...)
```

**✅ Ketik Ini (Natural Language):**
```
"Fix bug in auth.ts"
"Add new endpoint /api/users"
"Refactor user module"
```

**Anda TIDAK mengetik `omoc_delegate` sendiri** - itu adalah tool internal yang digunakan LuckyCat.

**Analogi:** Seperti Anda tidak perlu tahu SQL untuk menggunakan aplikasi - Anda cukup klik button, aplikasi yang handle SQL.

## 🧪 First Test

Coba berinteraksi dengan LuckyCat:

```
Katakan ke LuckyCat: "Test OMOC dengan membaca file AGENTS.md"
```

**Expected Response dari LuckyCat:**
```
📊 Task Analysis:
  - Type: File reading
  - Complexity: Low
  - Agent: Sisyphus (quick task)

⚡ Delegating to Sisyphus...

🔄 Sisyphus working:
  - Reading file: AGENTS.md
  - Extracting content...

✅ Task Complete:
  - File read: AGENTS.md
  - Content: [isi file akan ditampilkan di sini]
```

**Jika berhasil:** OMOC bekerja dengan baik! ✅

**Jika gagal:** Periksa:
1. Apakah LuckyCat merespons?
2. Apakah ada error message?
3. Apakah file AGENTS.md ada?

## 📋 Checklist Setup

- [ ] `openclaw status` menunjukkan "Running"
- [ ] `openclaw agents list | grep omoc` menunjukkan agent-agent OMOC
- [ ] LuckyCat merespons pesan Anda
- [ ] Test "read AGENTS.md" berhasil

## 🚨 Common Setup Issues

### Issue 1: "Command not found: openclaw"
**Solution:** Install OpenClaw terlebih dahulu.

### Issue 2: "Gateway not running"
**Solution:**
```bash
openclaw gateway start
```

### Issue 3: LuckyCat tidak merespons
**Solution:**
- Pastikan Anda di channel yang benar (Telegram/Discord)
- Coba restart LuckyCat
- Periksa koneksi internet

### Issue 4: "No OMOC agents found"
**Solution:**
```bash
openclaw agents sync
```

## 🎯 What's Next?

Setelah setup diverifikasi, Anda siap untuk:
1. **Part 1: Konsep Dasar** - Memahami apa itu OMOC
2. **Part 2: Quick Start** - Task pertama dengan OMOC

## 💡 Tips

- **Simpan output** dari command di atas - berguna untuk troubleshooting
- **Jangan khawatir** jika ada sedikit perbedaan - yang penting OMOC bekerja
- **Tanyakan** jika ada yang tidak jelas - LuckyCat akan membantu

---

**Setup selesai?** Lanjut ke [Part 1: Konsep Dasar](konsep-dasar.md) →