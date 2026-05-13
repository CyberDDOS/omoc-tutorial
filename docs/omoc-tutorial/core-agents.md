# Part 3: Core Agents - 4 Agent yang Paling Sering Digunakan

Setelah memahami konsep dasar, sekarang kita akan fokus pada **4 agent yang paling sering Anda gunakan** dalam pekerjaan sehari-hari.

## 🎯 Overview: 4 Agent Inti

Dari 10+ agent yang tersedia, **4 agent ini** menangani 90% task coding Anda:

| Agent | Peran | Kapan Digunakan | Kecepatan |
|-------|-------|-----------------|-----------|
| **LuckyCat** 🐱 | Interface & Router | Selalu (entry point) | Instant |
| **Sisyphus** 💪 | Implementation Worker | Task coding standar | Cepat |
| **Prometheus** 🔥 | Strategic Planner | Task kompleks/multi-step | Sedang |
| **Oracle** 🔮 | Architecture Advisor | Keputusan arsitektur | Lambat |

### Bonus Agent (Sering Digunakan):
- **Atlas** 🌍 - Task orchestrator (untuk task sangat kompleks)
- **Explore** 🔍 - Codebase explorer (untuk mencari kode)

## 🐱 LuckyCat - Your Interface

**Peran:** Entry point dan router - agent yang Anda ajak bicara.

### Apa yang Dilakukan LuckyCat?
1. **Menerima request** dari Anda
2. **Menganalisis kompleksitas** task
3. **Memilih agent terbaik** untuk task
4. **Mendelegasikan** ke agent tersebut
5. **Melaporkan hasil** kembali ke Anda

### Kapan Menggunakan?
**Selalu!** LuckyCat adalah interface Anda ke OMOC.

### Contoh Interaksi:
```
Anda: "Fix bug in auth.ts where login returns undefined"

LuckyCat:
📊 Task Analysis: Bug fix - Low complexity
⚡ Delegating to Sisyphus (implementation worker)...
🔄 Sisyphus working...
✅ Task Complete: Bug fixed in auth.ts
```

### Decision Logic LuckyCat:
```
Task Complexity Analysis:
├─ Simple (1 file, clear fix) → Sisyphus
├─ Medium (2-3 files, needs planning) → Prometheus → Sisyphus
├─ Complex (multi-module, architecture) → Oracle → Prometheus → Sisyphus
└─ Research (find code/docs) → Explore/Librarian
```

**Key Point:** Anda tidak perlu memilih agent - LuckyCat yang memilih!

## 💪 Sisyphus - Implementation Worker

**Peran:** Coding worker - menulis, mengedit, dan memverifikasi kode.

### Kapan Menggunakan Sisyphus?
- ✅ **Bug fixes** (1-2 file)
- ✅ **Add simple features** (endpoint, function, component)
- ✅ **Update existing code** (modify logic, add validation)
- ✅ **Write tests** (unit tests, integration tests)

### Kapan TIDAK Menggunakan Sisyphus?
- ❌ **Complex refactoring** (gunakan Hephaestus)
- ❌ **Multi-step features** (gunakan Prometheus dulu)
- ❌ **Architecture decisions** (gunakan Oracle dulu)

### Workflow Sisyphus:
```
1. Terima task dari LuckyCat/Prometheus
2. Baca file yang relevan
3. Buat perubahan
4. Run tests
5. Run linter
6. Verifikasi build
7. Laporkan hasil
```

### Contoh Task untuk Sisyphus:
```
✅ "Fix bug where getUserName returns undefined"
✅ "Add validation to email field"
✅ "Write unit tests for auth module"
✅ "Update API endpoint to return user role"
✅ "Add error handling to login function"
```

### Contoh Task BUKAN untuk Sisyphus:
```
❌ "Refactor entire auth system" → Gunakan Prometheus + Hephaestus
❌ "Design new microservice architecture" → Gunakan Oracle
❌ "Find all places where user data is accessed" → Gunakan Explore
```

### Kelebihan Sisyphus:
- ⚡ **Cepat** - Langsung coding tanpa planning overhead
- 🎯 **Fokus** - Satu task, satu tujuan
- ✅ **Reliable** - Selalu verifikasi dengan tests

### Keterbatasan Sisyphus:
- 🚫 **Tidak untuk planning** - Butuh instruksi jelas
- 🚫 **Tidak untuk research** - Butuh tahu file mana yang diubah
- 🚫 **Tidak untuk architecture** - Butuh keputusan sudah dibuat

## 🔥 Prometheus - Strategic Planner

**Peran:** Membuat rencana kerja untuk task kompleks, lalu mendelegasikan ke Sisyphus.

### Kapan Menggunakan Prometheus?
- ✅ **Multi-step features** (login system, payment flow)
- ✅ **Multi-file changes** (3+ files)
- ✅ **Unclear requirements** (butuh breakdown)
- ✅ **Complex features** (butuh planning)

### Workflow Prometheus:
```
1. Terima task dari LuckyCat
2. Analisis requirements
3. Buat step-by-step plan
4. Delegate setiap step ke Sisyphus
5. Monitor progress
6. Laporkan hasil
```

### Contoh Task untuk Prometheus:
```
✅ "Add login feature with JWT authentication"
✅ "Implement pagination for all API endpoints"
✅ "Add role-based access control"
✅ "Refactor user module to use TypeScript"
```

### Prometheus vs Sisyphus:

| Aspek | Sisyphus | Prometheus |
|-------|----------|------------|
| **Kompleksitas** | Simple (1-2 file) | Complex (3+ file) |
| **Planning** | Tidak perlu | Perlu breakdown |
| **Steps** | Single step | Multi-step |
| **Waktu** | Cepat (2-5 menit) | Sedang (5-15 menit) |
| **Contoh** | Fix bug | Add feature |

### Contoh Output Prometheus:
```
📋 Plan Created:
Step 1: Create auth middleware (Sisyphus)
Step 2: Add JWT token generation (Sisyphus)
Step 3: Update login endpoint (Sisyphus)
Step 4: Add tests (Sisyphus)

🔄 Executing plan...
✅ Step 1 complete
✅ Step 2 complete
✅ Step 3 complete
✅ Step 4 complete

✅ Feature Complete: Login with JWT added!
```

### Kelebihan Prometheus:
- 📋 **Structured approach** - Task kompleks jadi manageable
- 🎯 **Clear breakdown** - Setiap step jelas
- 🔄 **Progress tracking** - Tahu progress real-time

### Keterbatasan Prometheus:
- ⏱️ **Lebih lambat** - Ada overhead planning
- 💰 **Lebih mahal** - Lebih banyak token
- 🎯 **Overkill untuk simple task** - Gunakan Sisyphus langsung

## 🔮 Oracle - Architecture Advisor

**Peran:** Memberikan saran arsitektur dan keputusan desain untuk sistem kompleks.

### Kapan Menggunakan Oracle?
- ✅ **Architecture decisions** (microservices vs monolith)
- ✅ **Design patterns** (mana pattern yang tepat?)
- ✅ **Technology choices** (library/framework mana?)
- ✅ **Refactoring strategy** (bagaimana refactor sistem besar?)

### Kapan TIDAK Menggunakan Oracle?
- ❌ **Simple coding** (gunakan Sisyphus)
- ❌ **Sudah tahu solusinya** (langsung ke Prometheus/Sisyphus)
- ❌ **Butuh cepat** (Oracle lambat karena deep thinking)

### Workflow Oracle:
```
1. Terima pertanyaan arsitektur
2. Analisis mendalam (context, tradeoffs, best practices)
3. Berikan rekomendasi dengan reasoning
4. (Optional) Delegate implementation ke Prometheus
```

### Contoh Task untuk Oracle:
```
✅ "Should we use REST or GraphQL for our API?"
✅ "How to structure a multi-tenant SaaS application?"
✅ "Best way to handle real-time notifications?"
✅ "Refactoring strategy for legacy monolith?"
```

### Contoh Output Oracle:
```
🔮 Architecture Analysis:

Question: Should we use REST or GraphQL?

Context:
- Current: REST API with 20+ endpoints
- Team: 3 developers, familiar with REST
- Clients: Web app + mobile app

Recommendation: Stick with REST

Reasoning:
1. Team expertise: Already familiar with REST
2. Complexity: GraphQL adds learning curve
3. Use case: Simple CRUD, no complex queries
4. Migration cost: High (rewrite all endpoints)

Alternative: Consider GraphQL if:
- Complex nested queries needed
- Multiple clients with different data needs
- Team willing to invest in learning

Next Steps:
1. Optimize current REST API
2. Add API documentation (OpenAPI)
3. Consider GraphQL for future projects
```

### Oracle vs Prometheus vs Sisyphus:

| Aspek | Sisyphus | Prometheus | Oracle |
|-------|----------|------------|--------|
| **Fokus** | Implementation | Planning | Architecture |
| **Output** | Code | Plan | Recommendation |
| **Waktu** | Cepat | Sedang | Lambat |
| **Thinking** | Minimal | Medium | Deep |
| **Contoh** | Fix bug | Add feature | Design system |

### Kelebihan Oracle:
- 🧠 **Deep thinking** - Analisis mendalam
- 🎯 **Best practices** - Rekomendasi berdasarkan industry standards
- ⚖️ **Tradeoff analysis** - Jelaskan pro/cons setiap pilihan

### Keterbatasan Oracle:
- ⏱️ **Lambat** - Deep thinking butuh waktu
- 💰 **Mahal** - Banyak token untuk reasoning
- 🎯 **Tidak untuk coding** - Hanya advisory, bukan implementation

## 🌍 Atlas - Task Orchestrator (Bonus)

**Peran:** Mengkoordinasi multiple agents untuk task sangat kompleks.

### Kapan Menggunakan Atlas?
- ✅ **Task sangat kompleks** (10+ steps)
- ✅ **Multiple agents needed** (Explore + Prometheus + Sisyphus)
- ✅ **Long-running tasks** (1+ jam)

### Contoh:
```
Task: "Migrate entire codebase from JavaScript to TypeScript"

Atlas workflow:
1. Explore: Find all JS files
2. Oracle: Recommend migration strategy
3. Prometheus: Create migration plan
4. Sisyphus: Migrate files (batch by batch)
5. Sisyphus: Fix type errors
6. Sisyphus: Update tests
```

**Note:** LuckyCat akan otomatis pilih Atlas jika task sangat kompleks.

## 🔍 Explore - Codebase Explorer (Bonus)

**Peran:** Mencari dan menganalisis kode di codebase.

### Kapan Menggunakan Explore?
- ✅ **Find code** ("Where is user authentication handled?")
- ✅ **Understand codebase** ("How does payment flow work?")
- ✅ **Impact analysis** ("What will break if I change this?")

### Contoh:
```
Anda: "Find all places where user.email is accessed"

Explore:
🔍 Searching codebase...
Found 12 occurrences:
1. src/auth/login.ts:45
2. src/api/users.ts:78
3. src/components/Profile.tsx:23
...
```

## 🎯 Decision Tree: Agent Mana yang Digunakan?

```
Mulai: Anda punya task
    ↓
Tanya: Apakah ini pertanyaan arsitektur?
    ├─ Ya → Oracle
    └─ Tidak
        ↓
    Tanya: Apakah perlu cari kode dulu?
        ├─ Ya → Explore
        └─ Tidak
            ↓
        Tanya: Berapa file yang diubah?
            ├─ 1-2 file → Sisyphus
            ├─ 3-5 file → Prometheus → Sisyphus
            └─ 6+ file → Atlas → Prometheus → Sisyphus
```

### Simplified Decision:

| Jika Task Anda... | Gunakan Agent |
|-------------------|---------------|
| "Should we use X or Y?" | Oracle |
| "Where is X in codebase?" | Explore |
| "Fix bug in file.ts" | Sisyphus |
| "Add simple feature" | Sisyphus |
| "Add complex feature" | Prometheus |
| "Migrate entire system" | Atlas |

## 📊 Comparison Table: 4 Agent Inti

| Kriteria | LuckyCat | Sisyphus | Prometheus | Oracle |
|----------|----------|----------|------------|--------|
| **Peran** | Router | Worker | Planner | Advisor |
| **Kompleksitas** | Any | Low-Medium | Medium-High | High |
| **Kecepatan** | Instant | Cepat | Sedang | Lambat |
| **Token Cost** | Minimal | Low | Medium | High |
| **Output** | Delegation | Code | Plan | Advice |
| **Thinking** | Quick | Minimal | Medium | Deep |
| **Verifikasi** | No | Yes | Yes | No |
| **Contoh Task** | Interface | Fix bug | Add feature | Design system |

## 🎓 Best Practices

### 1. **Mulai dari LuckyCat**
Selalu bicara ke LuckyCat - biarkan dia yang pilih agent.

```
✅ Good: "Fix bug in auth.ts"
❌ Bad: "Call Sisyphus to fix bug in auth.ts"
```

### 2. **Trust the Router**
LuckyCat tahu agent mana yang terbaik untuk task Anda.

### 3. **Be Specific**
Semakin spesifik request, semakin baik hasil.

```
✅ Good: "Fix bug where login returns undefined when email is invalid"
❌ Bad: "Fix login"
```

### 4. **Use Oracle Sparingly**
Oracle lambat dan mahal - gunakan hanya untuk keputusan penting.

```
✅ Good: "Should we use microservices or monolith?"
❌ Bad: "Should I use const or let?" (terlalu trivial)
```

### 5. **Let Prometheus Plan**
Untuk task kompleks, biarkan Prometheus buat plan dulu.

```
✅ Good: "Add login feature" (Prometheus akan breakdown)
❌ Bad: "Create auth.ts, add JWT, update routes..." (terlalu detail)
```

## 🚀 Quick Reference

### Cheat Sheet:

```
Simple bug fix → Sisyphus
Add feature → Prometheus → Sisyphus
Architecture question → Oracle
Find code → Explore
Complex migration → Atlas → Prometheus → Sisyphus
```

### Command Examples:

```bash
# Simple task (Sisyphus)
"Fix bug in auth.ts where login returns undefined"

# Medium task (Prometheus)
"Add pagination to /api/users endpoint"

# Complex task (Oracle + Prometheus)
"Design and implement role-based access control"

# Research task (Explore)
"Find all places where user.email is accessed"
```

## 📚 What's Next?

Sekarang Anda paham 4 agent inti. Selanjutnya:
1. **Part 4: Contoh Praktis** - Lihat contoh nyata dengan kode lengkap
2. **Cheat Sheet** - Referensi cepat untuk decision making

**Siap praktek?** Lanjut ke [Contoh 1: Fix Bug](examples/01-fix-bug.md) →

---

**Pertanyaan?** Tanyakan ke LuckyCat atau lihat [FAQ](troubleshooting/faq.md).
