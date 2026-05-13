# 🔧 Common Errors & Solutions

Panduan troubleshooting untuk error yang paling sering terjadi di OMOC.

---

## 1. ❌ "Session not found" / "Session expired"

### Error Message:
```
Error: Session agent:omoc_oracle:subagent:abc123 not found
```

### Penyebab:
- Session sudah selesai atau di-kill
- Session timeout karena idle terlalu lama
- Context compaction menghapus session reference

### Solusi:
```bash
# Cek session yang masih aktif
/sessions list

# Jika perlu, spawn session baru
omoc_delegate(agent_id="omoc_oracle", task_description="...")
```

### Pencegahan:
- Gunakan `thread=true` untuk sesi yang perlu persist
- Jangan biarkan session idle > 30 menit
- Save state penting ke file, bukan hanya di session memory

---

## 2. ❌ "Tool output compacted/truncated"

### Error Message:
```
[compacted: tool output removed to free context]
[truncated: output exceeded context limit]
```

### Penyebab:
- Output terlalu besar untuk context window
- Context budget habis
- Automatic compaction untuk free memory

### Solusi:
```bash
# Re-read dengan chunk lebih kecil
read(file_path="large_file.txt", offset=1, limit=100)

# Atau gunakan grep untuk filter
exec(command="grep 'specific_pattern' large_file.txt")

# Atau head/tail untuk bagian tertentu
exec(command="head -n 50 large_file.txt")
```

### Pencegahan:
- Jangan `cat` file besar (> 1000 baris)
- Gunakan `read` dengan limit
- Filter output dengan grep/awk sebelum read
- Split tugas besar jadi beberapa subtask

---

## 3. ❌ "Approval required" / "Elevated command blocked"

### Error Message:
```
⚠️ Approval required for elevated command
Use: /approve allow-once abc123
```

### Penyebab:
- Command memerlukan elevated permissions
- Security policy memblok command berbahaya
- Destructive operation tanpa konfirmasi

### Solusi:
```bash
# Approve sekali saja
/approve allow-once abc123

# Approve untuk semua command serupa (hati-hati!)
/approve allow-always abc123

# Tolak
/approve deny abc123
```

### Pencegahan:
- Gunakan `trash` instead of `rm`
- Hindari `rm -rf` tanpa konfirmasi
- Review command sebelum approve
- Jangan `allow-always` untuk destructive commands

---

## 4. ❌ "Model not found" / "Model override failed"

### Error Message:
```
Error: Model 'gpt-5-turbo' not found
```

### Penyebab:
- Typo di model name
- Model tidak tersedia di provider
- Model name sudah deprecated

### Solusi:
```bash
# Jangan override model, biarkan default
omo_delegate(task="...")  # Tanpa parameter model

# Atau gunakan model yang valid
omo_delegate(task="...", model="claude-sonnet-4")
```

### Pencegahan:
- **Jangan override model kecuali benar-benar perlu**
- Biarkan OpenCode pakai configured default
- Cek model availability sebelum override

---

## 5. ❌ "Task description too vague"

### Error Message:
```
Error: Cannot determine appropriate agent for vague task
```

### Penyebab:
- Task description tidak jelas
- Missing context
- Ambiguous requirements

### Solusi:
```bash
# ❌ BAD
omoc_delegate(task_description="fix it")

# ✅ GOOD
omoc_delegate(
  agent_id="omoc_oracle",
  task_description="Debug memory leak in user authentication service. 
  Symptoms: memory usage grows 10MB/hour. 
  Started after commit abc123."
)
```

### Pencegahan:
- Berikan context yang cukup
- Spesifik tentang apa yang diinginkan
- Include symptoms, error messages, atau logs
- Mention file/function names jika relevan

---

## 6. ❌ "Subagent spawn failed"

### Error Message:
```
Error: Failed to spawn subagent: resource limit exceeded
```

### Penyebab:
- Terlalu banyak subagents aktif
- Resource limit tercapai
- Parent session sudah terminated

### Solusi:
```bash
# Cek berapa subagents yang aktif
/subagents

# Kill subagents yang tidak perlu
/sessions kill <session_id>

# Tunggu subagents selesai sebelum spawn baru
sessions_yield()
```

### Pencegahan:
- Jangan spawn > 5 subagents sekaligus
- Kill subagents yang sudah selesai
- Gunakan sequential execution untuk tugas dependent
- Monitor dengan `/subagents` secara berkala

---

## 7. ❌ "File not found" saat read/edit

### Error Message:
```
Error: ENOENT: no such file or directory, open '/path/to/file.txt'
```

### Penyebab:
- Path salah
- File belum dibuat
- Working directory berbeda

### Solusi:
```bash
# Cek apakah file ada
exec(command="ls -la /path/to/file.txt")

# Cek working directory
exec(command="pwd")

# Gunakan absolute path
read(file_path="/root/.openclaw/workspace/file.txt")
```

### Pencegahan:
- Selalu gunakan absolute path untuk file penting
- Cek file existence sebelum read/edit
- Gunakan `exec(command="find ...")` untuk locate files

---

## 8. ❌ "Context budget exceeded"

### Error Message:
```
Warning: Context budget exceeded, compaction triggered
```

### Penyebab:
- Terlalu banyak tool calls
- Output terlalu besar
- Session terlalu panjang

### Solusi:
```bash
# Save state penting ke file
write(file_path="state.json", content="{...}")

# Checkpoint progress
omoc_checkpoint(action="save", task="current_task", step="step_3")

# Spawn fresh subagent untuk subtask
omoc_delegate(...)
```

### Pencegahan:
- Split tugas besar jadi subtasks
- Save progress ke files secara berkala
- Gunakan checkpoints untuk long-running tasks
- Delegate ke subagents untuk free up context

---

## 9. ❌ "Git operation failed"

### Error Message:
```
Error: fatal: not a git repository
Error: Your branch is behind 'origin/main'
```

### Penyebab:
- Bukan git repository
- Branch out of sync
- Merge conflicts

### Solusi:
```bash
# Cek git status
exec(command="git status")

# Pull latest changes
exec(command="git pull origin main")

# Resolve conflicts
exec(command="git diff")
# Edit files, then:
exec(command="git add . && git commit -m 'Resolve conflicts'")
```

### Pencegahan:
- Selalu pull sebelum mulai kerja
- Commit frequently dengan message jelas
- Push ke branch baru, bukan langsung ke main
- Gunakan `gh pr create` untuk pull requests

---

## 10. ❌ "Tool call timeout"

### Error Message:
```
Error: Tool call timed out after 30000ms
```

### Penyebab:
- Command terlalu lama
- Network issue
- Infinite loop

### Solusi:
```bash
# Gunakan background execution
exec(command="long_running_command", background=true, yieldMs=5000)

# Atau increase timeout
exec(command="...", timeout=60)

# Monitor dengan process tool
process(action="poll", sessionId="...")
```

### Pencegahan:
- Gunakan `background=true` untuk long-running commands
- Set timeout yang realistis
- Monitor progress dengan `process(action="poll")`
- Kill jika stuck: `process(action="kill", sessionId="...")`

---

## 11. ❌ "Permission denied"

### Error Message:
```
Error: EACCES: permission denied, open '/etc/config.conf'
```

### Penyebab:
- File/directory tidak punya write permission
- Butuh sudo/elevated access
- SELinux/AppArmor blocking

### Solusi:
```bash
# Cek permissions
exec(command="ls -la /path/to/file")

# Gunakan sudo jika perlu (akan trigger approval)
exec(command="sudo chmod +w /path/to/file")

# Atau kerja di workspace yang punya permission
cd /root/.openclaw/workspace
```

### Pencegahan:
- Kerja di workspace directory
- Jangan edit system files tanpa konfirmasi
- Gunakan `trash` untuk file operations

---

## 12. ❌ "Dependency not found"

### Error Message:
```
Error: Cannot find module 'some-package'
Error: command not found: some-cli
```

### Penyebab:
- Package belum diinstall
- PATH tidak configured
- Wrong package manager

### Solusi:
```bash
# Install npm package
exec(command="npm install some-package")

# Install global CLI
exec(command="npm install -g some-cli")

# Install system package
exec(command="sudo apt install some-tool")

# Cek PATH
exec(command="echo $PATH")
```

### Pencegahan:
- Cek dependencies sebelum run
- Install di project root, bukan global
- Document dependencies di README

---

## 13. ❌ "Rate limit exceeded"

### Error Message:
```
Error: API rate limit exceeded, retry after 60s
```

### Penyebab:
- Terlalu banyak API calls
- Burst requests
- Shared rate limit

### Solusi:
```bash
# Tunggu sesuai Retry-After header
# Lalu retry

# Atau batch requests
# Instead of 10 separate calls, combine into 1
```

### Pencegahan:
- Batch API calls jika memungkinkan
- Add delay between requests
- Cache results untuk avoid duplicate calls
- Respect Retry-After headers

---

## 14. ❌ "Merge conflict"

### Error Message:
```
CONFLICT (content): Merge conflict in src/file.js
```

### Penyebab:
- Multiple people editing same file
- Branch diverged
- Rebase conflicts

### Solusi:
```bash
# Lihat conflicts
exec(command="git diff")

# Edit file untuk resolve
edit(file_path="src/file.js", ...)

# Mark as resolved
exec(command="git add src/file.js")
exec(command="git commit -m 'Resolve merge conflict'")
```

### Pencegahan:
- Pull frequently
- Communicate dengan team
- Use feature branches
- Small, focused commits

---

## 15. ❌ "Hallucinated tool call"

### Error Message:
```
(No error, tapi agen claim sudah baca file padahal tidak ada tool call)
```

### Penyebab:
- Agen lupa call tool
- Agen assume dari context
- Anti-hallucination rules dilanggar

### Solusi:
```bash
# Jika agen bilang "I checked the file" tapi tidak ada tool call:
# → Minta agen untuk actually read the file

# Jika agen bilang "I confirmed in the code":
# → Verify dengan read() atau exec()
```

### Pencegahan:
- **ALWAYS call tool jika claim melakukan action**
- Jangan assume dari memory/context
- Distinguish "based on prior context" vs "I just verified"
- Follow anti-hallucination rules strictly

---

## 📚 Lihat Juga

- [FAQ](./faq.md) - Pertanyaan yang sering ditanyakan
- [Agent Cheat Sheet](../cheat-sheets/agent-cheat-sheet.md) - Referensi agen
- [Session Management](../advanced/session-management.md) - Manajemen sesi lanjutan

---

**💡 Tip**: Bookmark halaman ini untuk troubleshooting cepat!
