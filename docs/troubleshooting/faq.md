# ❓ FAQ - Frequently Asked Questions

Jawaban untuk pertanyaan yang paling sering ditanyakan tentang OMOC.

---

## 📚 Kategori

- [Dasar-Dasar](#dasar-dasar)
- [Agen & Delegasi](#agen--delegasi)
- [Session Management](#session-management)
- [Coding dengan OmO](#coding-dengan-omo)
- [Troubleshooting](#troubleshooting)
- [Best Practices](#best-practices)

---

## Dasar-Dasar

### 1. Apa itu OMOC?

OMOC (OpenClaw Multi-Agent Orchestration Core) adalah sistem multi-agent yang memungkinkan Anda mendelegasikan tugas ke berbagai agen spesialis. Setiap agen punya keahlian berbeda dan bisa bekerja secara parallel atau sequential.

**Lihat:** [Tutorial Intro](../01-intro.md)

---

### 2. Apa bedanya OMOC dengan chatbot biasa?

Chatbot biasa = satu model untuk semua tugas.
OMOC = multiple specialized agents yang bisa:
- Bekerja parallel
- Punya expertise berbeda
- Menggunakan model yang berbeda
- Persist state across sessions

**Lihat:** [Konsep Inti](../02-core-concepts.md)

---

### 3. Agen mana yang harus saya pakai?

Gunakan decision tree! Tapi secara umum:
- **Coding** → OmO
- **Analisis mendalam** → @oracle
- **Cari di codebase** → @explore
- **Cari docs** → @librarian
- **Koordinasi** → @sisyphus

**Lihat:** [Decision Tree](../cheat-sheets/decision-tree.md)

---

### 4. Apakah saya harus bayar untuk setiap agen?

Tidak. Anda bayar untuk token usage, bukan per-agen. Tapi agen yang lebih powerful (ultrabrain) consume lebih banyak tokens.

---

### 5. Berapa lama waktu yang dibutuhkan untuk belajar OMOC?

- **Basic usage**: 30 menit
- **Comfortable**: 2-3 jam praktek
- **Advanced**: 1-2 minggu regular usage

**Lihat:** [Tutorial lengkap](../README.md)

---

## Agen & Delegasi

### 6. Bagaimana cara spawn subagent?

```bash
# Cara 1: Delegate ke agen spesifik
omoc_delegate(
  agent_id="omoc_oracle",
  task_description="Debug memory leak"
)

# Cara 2: Delegate berdasarkan kategori
omoc_delegate(
  category="deep",
  task_description="Analyze architecture"
)

# Cara 3: Coding task ke OmO
omo_delegate(task="Implement login feature")
```

**Lihat:** [Delegasi Tugas](../03-basic-delegation.md)

---

### 7. Kapan saya harus pakai `background=true`?

Gunakan `background=true` untuk:
- Tugas yang butuh > 5 menit
- Tugas yang tidak blocking tugas lain
- Monitoring/periodic checks

Jangan gunakan untuk:
- Tugas yang hasilnya dibutuhkan immediately
- Tugas yang dependent satu sama lain

---

### 8. Apa bedanya `agent_id` vs `category`?

- **`agent_id`**: Pilih agen spesifik (e.g., `omoc_oracle`)
- **`category`**: Biarkan sistem pilih model berdasarkan kompleksitas (e.g., `deep`, `quick`)

Gunakan `agent_id` jika tahu persis agen mana yang dibutuhkan.
Gunakan `category` jika fokus pada level kompleksitas.

---

### 9. Berapa banyak subagents yang bisa saya spawn sekaligus?

**Rekomendasi**: Max 5 subagents parallel.

Lebih dari itu:
- Resource usage tinggi
- Sulit di-track
- Risk of rate limiting

**Lihat:** [Common Errors](./common-errors.md#6--subagent-spawn-failed)

---

### 10. Bagaimana cara kill subagent yang stuck?

```bash
# Lihat subagents aktif
/subagents

# Kill specific session
/sessions kill <session_id>

# Atau via tool
process(action="kill", sessionId="<session_id>")
```

---

## Session Management

### 11. Apa itu session?

Session adalah instance dari agen yang sedang berjalan. Setiap kali Anda spawn subagent, session baru dibuat.

**Lihat:** [Session Management](../advanced/session-management.md)

---

### 12. Bagaimana cara resume session yang terputus?

```bash
# Cek session yang masih aktif
/sessions list

# Jika session masih ada, lanjutkan dengan context
# Jika session sudah mati, spawn baru dengan context yang sama
```

**Best practice**: Save state penting ke file, bukan hanya di session memory.

---

### 13. Apa itu `thread=true` dan kapan saya harus pakainya?

`thread=true` membuat session persist untuk multi-turn conversation.

Gunakan untuk:
- Iterative development dengan OmO
- Debugging yang butuh multiple rounds
- Conversation yang butuh context

Jangan gunakan untuk:
- One-shot tasks
- Independent subtasks

**Lihat:** [Session Management](../advanced/session-management.md)

---

### 14. Bagaimana cara cek token usage?

```bash
# Lihat session status
/status

# Atau via tool
📊 session_status
```

Token budget: 200K tokens per session (default).

---

### 15. Apa yang terjadi jika context budget habis?

Context akan di-compact secara otomatis:
- Old tool outputs dihapus
- Important state dipertahankan
- Session tetap berjalan

**Prevention**: Save state penting ke file secara berkala.

**Lihat:** [Common Errors](./common-errors.md#2--tool-output-compactedtruncated)

---

## Coding dengan OmO

### 16. Apa bedanya OmO dengan agen lain?

OmO (OpenCode) adalah specialized coding agent yang:
- Bisa edit multiple files
- Punya context tentang codebase
- Support multi-turn iterative development
- Bisa run tests dan verify changes

**Lihat:** [Coding dengan OmO](../04-coding-with-omo.md)

---

### 17. Haruskah saya override model untuk OmO?

**Tidak, kecuali benar-benar perlu.**

OmO sudah configured dengan model terbaik untuk coding. Override hanya jika:
- Butuh model spesifik untuk task tertentu
- Testing dengan model berbeda
- Budget constraints

**Lihat:** [Common Errors](./common-errors.md#4--model-not-found--model-override-failed)

---

### 18. Bagaimana cara memberikan context yang baik ke OmO?

```bash
# ❌ BAD
omo_delegate(task="fix the bug")

# ✅ GOOD
omo_delegate(task="""
Fix authentication bug in src/auth/login.js

Symptoms:
- Users can't login after password reset
- Error: 'Invalid token' in console
- Started after commit abc123

Expected:
- Users should be able to login with new password
- Token should be validated correctly

Files to check:
- src/auth/login.js
- src/auth/token-validator.js
""")
```

**Lihat:** [Coding dengan OmO](../04-coding-with-omo.md)

---

### 19. Apakah OmO bisa run tests?

Ya! OmO akan automatically run tests setelah code changes (jika test framework tersedia).

Anda juga bisa explicitly minta:
```bash
omo_delegate(task="Implement feature X and write tests for it")
```

---

### 20. Bagaimana cara review code yang dibuat OmO?

```bash
# Lihat changes
exec(command="git diff")

# Atau baca file yang diubah
read(file_path="src/modified-file.js")

# Atau delegate ke @oracle untuk review
omoc_delegate(
  agent_id="omoc_oracle",
  task_description="Review code changes in commit abc123"
)
```

---

## Troubleshooting

### 21. Kenapa subagent saya tidak respond?

Kemungkinan:
1. Masih processing (tunggu atau cek dengan `/subagents`)
2. Stuck (kill dan spawn ulang)
3. Error (cek logs dengan `/sessions list`)

**Lihat:** [Common Errors](./common-errors.md)

---

### 22. Kenapa saya dapat "approval required"?

Command Anda memerlukan elevated permissions (e.g., `sudo`, `rm -rf`).

Approve dengan:
```bash
/approve allow-once <code>
```

**Lihat:** [Common Errors](./common-errors.md#3--approval-required--elevated-command-blocked)

---

### 23. Bagaimana cara debug jika agen memberikan hasil yang salah?

1. **Verify input**: Apakah task description jelas?
2. **Check context**: Apakah agen punya context yang cukup?
3. **Read files**: Verify agen actually read files yang relevan
4. **Escalate**: Delegate ke agen lebih powerful (@oracle)
5. **Ask for reasoning**: Minta agen explain approach-nya

---

### 24. Kenapa file saya tidak ditemukan?

Kemungkinan:
- Path salah (gunakan absolute path)
- File belum dibuat
- Working directory berbeda

**Lihat:** [Common Errors](./common-errors.md#7--file-not-found-saat-readedit)

---

### 25. Bagaimana cara recover dari error?

1. **Read error message** carefully
2. **Check common errors**: [Common Errors](./common-errors.md)
3. **Retry dengan fix**: Adjust parameters dan retry
4. **Ask for help**: Delegate ke @oracle untuk debug
5. **Save state**: Checkpoint progress sebelum retry

---

## Best Practices

### 26. Apa best practices untuk delegasi tugas?

1. **Be specific**: Berikan context yang jelas
2. **Right agent**: Pilih agen yang tepat untuk tugas
3. **Label sessions**: Beri label untuk tracking
4. **Save state**: Checkpoint progress secara berkala
5. **Monitor**: Cek `/subagents` secara berkala

**Lihat:** [Best Practices](../05-best-practices.md)

---

### 27. Bagaimana cara organize workspace saya?

```
workspace/
├── projects/          # Project-specific work
├── docs/              # Documentation
├── scripts/           # Utility scripts
├── memory/            # Daily logs
├── MEMORY.md          # Long-term memory
├── AGENTS.md          # Agent guidelines
└── TOOLS.md           # Local tool notes
```

---

### 28. Kapan saya harus save checkpoint?

Save checkpoint untuk:
- Long-running tasks (> 30 min)
- Before risky operations
- After completing major steps
- Before context compaction

```bash
omoc_checkpoint(
  action="save",
  task="current_task",
  step="completed_step_3"
)
```

**Lihat:** [Session Management](../advanced/session-management.md)

---

### 29. Bagaimana cara avoid rate limiting?

1. **Batch requests**: Combine multiple calls jadi satu
2. **Add delays**: Jangan burst requests
3. **Cache results**: Avoid duplicate calls
4. **Respect Retry-After**: Tunggu sesuai header

**Lihat:** [Common Errors](./common-errors.md#13--rate-limit-exceeded)

---

### 30. Apa yang harus saya lakukan setelah selesai dengan subagent?

1. **Verify results**: Cek output/changes
2. **Kill session**: Jika tidak perlu lagi
3. **Document**: Update memory/notes
4. **Commit changes**: Jika ada code changes
5. **Clean up**: Hapus temporary files

---

## 📚 Lihat Juga

- [Tutorial Lengkap](../README.md)
- [Agent Cheat Sheet](../cheat-sheets/agent-cheat-sheet.md)
- [Decision Tree](../cheat-sheets/decision-tree.md)
- [Common Errors](./common-errors.md)
- [Session Management](../advanced/session-management.md)

---

**💡 Masih ada pertanyaan?** Tanya @sisyphus atau @oracle! 🤖
