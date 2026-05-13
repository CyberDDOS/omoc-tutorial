# 📋 Cheat Sheet: Agen OMOC

Referensi cepat untuk semua agen yang tersedia di OpenClaw.

---

## 🎯 Agen Utama

| Agen | Deskripsi | Perintah | Kapan Digunakan |
|------|-----------|----------|-----------------|
| **omoc_sisyphus** | Asisten personal serba bisa | `@sisyphus [tugas]` | Tugas umum, koordinasi, manajemen harian |
| **omoc_prometheus** | Agen utama untuk chat langsung | Otomatis aktif | Chat interaktif dengan user |
| **omoc_oracle** | Pemikir mendalam untuk masalah kompleks | `@oracle [masalah]` | Debugging rumit, arsitektur, analisis mendalam |
| **omoc_explore** | Penjelajah codebase | `@explore [query]` | Memahami struktur kode, mencari implementasi |
| **omoc_librarian** | Pencari dokumentasi eksternal | `@librarian [topik]` | Mencari docs API, tutorial, referensi teknis |

---

## 🛠️ Agen Spesialis

| Agen | Deskripsi | Perintah | Kapan Digunakan |
|------|-----------|----------|-----------------|
| **OmO (OpenCode)** | Coding agent via ACP | `omo_delegate(task="...")` | Implementasi kode, refactoring, bug fixes |
| **omoc_artistry** | Pendekatan kreatif & unconventional | `omoc_delegate(category="artistry")` | Solusi out-of-the-box, eksperimen |
| **omoc_quick** | Respons cepat untuk tugas sederhana | `omoc_delegate(category="quick")` | Tugas ringan, lookup cepat |
| **omoc_deep** | Analisis mendalam | `omoc_delegate(category="deep")` | Research, analisis komprehensif |
| **omoc_ultrabrain** | Model terkuat untuk masalah tersulit | `omoc_delegate(category="ultrabrain")` | Masalah sangat kompleks (jarang digunakan) |

---

## 🚀 Perintah Cepat

### Delegasi Tugas
```bash
# Ke agen spesifik
omoc_delegate(agent_id="omoc_oracle", task_description="Debug memory leak")

# Berdasarkan kategori
omoc_delegate(category="deep", task_description="Analyze architecture")

# Coding task ke OmO
omo_delegate(task="Implement user authentication")
```

### Manajemen Session
```bash
# Lihat session aktif
/sessions list

# Lihat subagent
/subagents

# Kill session
/sessions kill <session_id>
```

### Todo Management
```bash
# Buat todo
omoc_todo_create(content="Fix login bug", priority="high")

# Lihat todos
omoc_todo_list()

# Update status
omoc_todo_update(id="todo-1", status="completed")
```

---

## 🎯 Decision Guide: Pilih Agen yang Tepat

**Butuh kode ditulis?** → `omo_delegate()` (OmO)

**Butuh analisis mendalam?** → `@oracle` atau `omoc_delegate(category="deep")`

**Butuh cari di codebase?** → `@explore`

**Butuh dokumentasi eksternal?** → `@librarian`

**Tugas umum/koordinasi?** → `@sisyphus`

**Tugas cepat & sederhana?** → `omoc_delegate(category="quick")`

**Masalah sangat kompleks?** → `@oracle` + `omoc_delegate(category="ultrabrain")`

**Butuh solusi kreatif?** → `omoc_delegate(category="artistry")`

---

## 💡 Tips Pro

1. **Parallel execution**: Spawn multiple subagents untuk tugas independen
2. **Background mode**: Gunakan `background=true` untuk tugas lama
3. **Thread binding**: Gunakan `thread=true` untuk sesi multi-turn dengan OmO
4. **Model override**: Hanya override model jika benar-benar perlu
5. **Label sessions**: Beri label jelas untuk tracking mudah

---

## 📚 Lihat Juga

- [Decision Tree](./decision-tree.md) - Pohon keputusan visual
- [FAQ](../troubleshooting/faq.md) - Pertanyaan umum
- [Session Management](../advanced/session-management.md) - Manajemen sesi lanjutan

---

**💡 Tip**: Simpan cheat sheet ini sebagai bookmark untuk akses cepat!
