# Part 2: Quick Start

Task pertama Anda dengan OMOC dalam 15 menit! Bagian ini akan memandu Anda melalui contoh nyata: menambahkan endpoint API baru.

## 🎯 Scenario: Add New API Endpoint

**Konteks:** Anda punya REST API dan perlu menambahkan endpoint baru `/api/users/:id` yang mengembalikan detail user dari database.

**Struktur proyek saat ini:**
```
my-api/
├── src/
│   ├── routes/
│   │   └── api.ts      # Existing routes
│   ├── controllers/
│   │   └── userController.ts
│   └── models/
│       └── User.ts
├── package.json
└── README.md
```

## 🚀 Step 1: Tell LuckyCat What You Want

**Anda katakan ke LuckyCat:**
```
Add a new GET endpoint /api/users/:id to the API that returns user details from the database
```

**Atau dalam Bahasa Indonesia:**
```
Tambah endpoint GET baru /api/users/:id di API yang mengembalikan detail user dari database
```

## 📊 Step 2: LuckyCat Analyzes

**LuckyCat akan merespons:**
```
📊 Task Analysis:
  - Type: Feature addition
  - Complexity: Medium
  - Files affected: routes/, controllers/, possibly models/
  - Agent: Sisyphus (implementation worker)
  
⚡ Delegating to Sisyphus...
```

**Apa artinya:**
- `📊 Task Analysis` - LuckyCat menganalisis permintaan Anda
- `Type: Feature addition` - Ini adalah penambahan fitur baru
- `Complexity: Medium` - Kompleksitas sedang (bukan trivial)
- `Agent: Sisyphus` - Dipilih Sisyphus karena cocok untuk implementasi

## 🔧 Step 3: Sisyphus Works

**Anda akan melihat progress real-time:**
```
🔄 Sisyphus working:
  ✓ Exploring codebase structure
  ✓ Found existing route patterns in src/routes/api.ts
  ✓ Creating new route: GET /api/users/:id
  ✓ Adding controller: getUserById()
  ✓ Connecting to User model
  ✓ Adding error handling (404 if user not found)
  ✓ Running tests...
  ✓ All tests pass (15/15)
  ✓ Running linter...
  ✓ Linter: Clean
  ✓ TypeScript compilation...
  ✓ TypeScript: No errors
```

**Apa yang dilakukan Sisyphus:**
1. **Explore** - Memahami struktur proyek
2. **Pattern matching** - Mencari pola yang ada
3. **Create route** - Menambahkan route baru
4. **Create controller** - Membuat fungsi controller
5. **Connect model** - Menghubungkan ke database
6. **Error handling** - Menambahkan error handling
7. **Verification** - Run tests, linter, TypeScript

## ✅ Step 4: Task Complete

**LuckyCat melaporkan hasil:**
```
✅ Task Complete!

📁 Files modified:
  - src/routes/api.ts (added route)
  - src/controllers/userController.ts (added getUserById)

🔍 Verification Results:
  ✅ Linter: Clean (no warnings)
  ✅ TypeScript: No errors
  ✅ Tests: 15/15 passed
  ✅ Build: Success

📝 Summary:
  - New endpoint: GET /api/users/:id
  - Returns: User details JSON
  - Error handling: 404 if user not found
  - Database: Connected to User model

🎯 You can now test:
  curl http://localhost:3000/api/users/123
```

## 🔍 Step 5: Verify the Code

**Mari kita lihat kode yang dibuat:**

### File 1: `src/routes/api.ts` (Before)
```typescript
import { Router } from 'express';
import { getUsers, createUser } from '../controllers/userController';

const router = Router();

router.get('/users', getUsers);
router.post('/users', createUser);

export default router;
```

### File 1: `src/routes/api.ts` (After)
```typescript
import { Router } from 'express';
import { getUsers, createUser, getUserById } from '../controllers/userController';

const router = Router();

router.get('/users', getUsers);
router.get('/users/:id', getUserById);  // ✅ NEW ENDPOINT
router.post('/users', createUser);

export default router;
```

### File 2: `src/controllers/userController.ts` (Before)
```typescript
import { Request, Response } from 'express';
import User from '../models/User';

export const getUsers = async (req: Request, res: Response) => {
  const users = await User.find();
  res.json(users);
};

export const createUser = async (req: Request, res: Response) => {
  const user = new User(req.body);
  await user.save();
  res.status(201).json(user);
};
```

### File 2: `src/controllers/userController.ts` (After)
```typescript
import { Request, Response } from 'express';
import User from '../models/User';

export const getUsers = async (req: Request, res: Response) => {
  const users = await User.find();
  res.json(users);
};

export const getUserById = async (req: Request, res: Response) => {  // ✅ NEW FUNCTION
  try {
    const user = await User.findById(req.params.id);
    if (!user) {
      return res.status(404).json({ error: 'User not found' });
    }
    res.json(user);
  } catch (error) {
    res.status(500).json({ error: 'Server error' });
  }
};

export const createUser = async (req: Request, res: Response) => {
  const user = new User(req.body);
  await user.save();
  res.status(201).json(user);
};
```

## 🧪 Step 6: Test It Yourself

**Jalankan server (jika belum running):**
```bash
npm run dev
```

**Test endpoint baru:**
```bash
curl http://localhost:3000/api/users/123
```

**Expected Response (jika user ada):**
```json
{
  "id": "123",
  "name": "John Doe",
  "email": "john@example.com",
  "createdAt": "2026-05-13T01:43:00.000Z"
}
```

**Expected Response (jika user tidak ada):**
```json
{
  "error": "User not found"
}
```

## 🎉 Success! 🎉

**Anda baru saja menyelesaikan task pertama dengan OMOC!**

### Apa yang Baru Terjadi?

1. **Anda** memberi instruksi tingkat tinggi
2. **LuckyCat** menganalisis dan memilih agent terbaik
3. **Sisyphus** mengimplementasikan fitur
4. **Verification** berjalan otomatis
5. **Anda** mendapat kode yang bekerja

### Perbandingan: Dengan vs Tanpa OMOC

**Tanpa OMOC:**
- Anda tulis semua kode manual
- Anda run tests manual
- Anda cek error manual
- Anda fix issues manual
- **Total: 30-60 menit**

**Dengan OMOC:**
- Anda beri 1 instruksi
- Implementasi otomatis
- Verification otomatis
- Kode bekerja langsung
- **Total: 5-7 menit**

**Penghematan:** 80%+ waktu, 90%+ mental load!

## 📖 Reading OMOC Output

### Understanding Status Messages:

| Message | Artinya |
|---------|---------|
| `📊 Task Analysis` | LuckyCat sedang menganalisis task |
| `⚡ Delegating` | LuckyCat mendelegasikan ke agent |
| `🔄 [Agent] working` | Agent sedang bekerja |
| `✅ Task Complete` | Task selesai dengan sukses |
| `❌ Error` | Ada error, agent akan coba perbaiki |
| `🔄 Session resumed` | Melanjutkan dari sebelumnya (hemat token!) |

### Contoh Output Lengkap dengan Penjelasan:

```
📊 Task Analysis:                    ← LuckyCat analisis
  - Type: Feature addition
  - Complexity: Medium
  - Agent: Sisyphus

⚡ Delegating to Sisyphus...         ← LuckyCat delegate

🔄 Sisyphus working:                 ← Sisyphus mulai kerja
  ✓ Reading file: src/routes/api.ts
  ✓ Adding route...
  ✓ Creating controller...

✅ Task Complete:                    ← Selesai!
  - Files modified: 2
  - Verification: ✅ Clean
```

## 🚨 What If It Fails? (Troubleshooting)

### Scenario 1: Tests Fail
```
🔄 Sisyphus working:
  ✓ Creating files...
  ✓ Running tests...
  ❌ Tests failed: 12/15 passed
  🔄 Analyzing failures...
  ✓ Fixing test issues...
  ✓ Tests pass: 15/15
```

**Apa terjadi:** Sisyphus otomatis fix test yang gagal!

### Scenario 2: File Not Found
```
❌ Error: File not found: src/routes/api.ts
🔄 Sisyphus: Looking for alternative...
✓ Found: routes/index.ts
🔄 Adjusting approach...
✅ Task Complete!
```

**Apa terjadi:** Sisyphus cari file alternatif dan adjust!

### Scenario 3: TypeScript Error
```
❌ TypeScript error: Property 'findById' does not exist on type 'User'
🔄 Sisyphus: Checking User model...
✓ Found: Need to add findById method
✓ Adding method to User model...
✅ Task Complete!
```

**Apa terjadi:** Sisyphus fix TypeScript error otomatis!

## 💡 Tips untuk Quick Start

1. **Be specific** - "Add GET /api/users/:id" lebih baik dari "Add user endpoint"
2. **Include context** - "In the existing API" membantu agent memahami
3. **Trust the process** - Biarkan agent bekerja, jangan interupsi
4. **Verify results** - Selalu test kode yang dibuat
5. **Learn from output** - Perhatikan apa yang agent lakukan

## 🎯 What's Next?

Sekarang Anda sudah:
- ✅ Memahami cara kerja OMOC
- ✅ Menyelesaikan task pertama
- ✅ Membaca output OMOC

Selanjutnya:
1. **Part 3: Core Agents** - Pelajari 4 agent utama
2. **Examples** - Lihat contoh-contoh lain
3. **Advanced Topics** - Session management, notepad system

**Pertanyaan?** Test endpoint Anda atau tanyakan ke LuckyCat!

---

**Task pertama selesai?** Lanjut ke [Part 3: Core Agents](core-agents.md) →