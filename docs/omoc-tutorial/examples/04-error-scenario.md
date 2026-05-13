# Contoh 4: Error Scenario - OMOC Error Recovery & Retry

Contoh ini menunjukkan bagaimana OMOC menangani error dan melakukan **automatic retry** dengan session resume.

## 🎯 Scenario

Anda meminta OMOC untuk menambahkan fitur, tapi terjadi error di tengah jalan:
- **Task:** Add authentication middleware
- **Error:** Test fails karena typo di code
- **OMOC Response:** Analyze error, fix, retry automatically
- **Result:** Task completed without starting from scratch

## 📁 Project Structure

```
my-app/
├── src/
│   ├── middleware/
│   │   └── auth.js  (will be created)
│   ├── routes/
│   │   └── users.js
│   └── app.js
├── tests/
│   └── auth.test.js
└── package.json
```

## 🚀 Task Execution with Error

### Step 1: Initial Request

```
Anda: "Add JWT authentication middleware to protect /api/users routes"
```

### Step 2: LuckyCat Delegates to Prometheus

```
LuckyCat:
📊 Task Analysis:
- Type: Feature addition
- Complexity: Medium (multiple files)
- Requires: Planning

⚡ Delegating to Prometheus...
```

### Step 3: Prometheus Creates Plan

```
Prometheus:
📋 Feature Plan: Add JWT Authentication

Step 1: Create auth middleware (Sisyphus)
Step 2: Add JWT verification logic (Sisyphus)
Step 3: Protect /api/users routes (Sisyphus)
Step 4: Add tests (Sisyphus)

🔄 Executing plan...
```

### Step 4: Sisyphus Executes - First Attempt (ERROR!)

```
Prometheus → Sisyphus (Step 1):
"Create src/middleware/auth.js with JWT verification"

Sisyphus:
✍️ Creating src/middleware/auth.js...
✅ File created

🧪 Running tests...
❌ Test failed!

Error:
  TypeError: Cannot read property 'split' of undefined
  at auth.js:12:35
  
  Expected: req.headers.authorization
  Actual: req.headers.authorisation (typo!)

🔍 Analyzing error...
📊 Root cause: Typo in header name (authorisation vs authorization)
```

### Step 5: OMOC Session Resume (Automatic Retry)

```
Sisyphus:
🔄 Session Resume: Fixing error and retrying...

🔧 Fix applied:
- Changed: req.headers.authorisation
- To: req.headers.authorization

🧪 Running tests again...
✅ All tests passed!

✅ Step 1 complete: auth.js created and verified
```

### Step 6: Continue Execution

```
Prometheus → Sisyphus (Step 2):
"Add token verification logic"

Sisyphus:
✅ Added JWT verification
✅ Tests passed

Prometheus → Sisyphus (Step 3):
"Protect /api/users routes"

Sisyphus:
✅ Routes protected
✅ Tests passed

Prometheus → Sisyphus (Step 4):
"Add integration tests"

Sisyphus:
✅ Tests added
✅ All tests passed (8/8)
```

### Step 7: Final Result

```
Prometheus:
✅ Feature Complete!

JWT authentication added:
- ✅ src/middleware/auth.js created
- ✅ /api/users routes protected
- ✅ Tests added and passing
- ✅ Error fixed automatically (typo in header name)

Token usage:
- Initial attempt: 800 tokens
- Retry (resume): 200 tokens
- Total: 1,000 tokens (vs 1,600 if restarted from scratch)
- Savings: 37.5%
```

## 📝 Code Created (with Error Fixed)

### `src/middleware/auth.js` (Final Version)
```javascript
const jwt = require('jsonwebtoken');

// JWT secret (should be in env variable in production)
const JWT_SECRET = process.env.JWT_SECRET || 'your-secret-key';

/**
 * Authentication middleware
 * Verifies JWT token from Authorization header
 */
const auth = async (req, res, next) => {
  try {
    // Get token from header
    // Fixed: Was 'authorisation' (British spelling), now 'authorization' (standard)
    const authHeader = req.headers.authorization;

    if (!authHeader) {
      return res.status(401).json({ 
        error: 'No authorization header provided' 
      });
    }

    // Extract token from "Bearer <token>"
    const parts = authHeader.split(' ');
    
    if (parts.length !== 2 || parts[0] !== 'Bearer') {
      return res.status(401).json({ 
        error: 'Invalid authorization header format. Expected: Bearer <token>' 
      });
    }

    const token = parts[1];

    // Verify token
    const decoded = jwt.verify(token, JWT_SECRET);

    // Attach user info to request
    req.user = decoded;

    next();
  } catch (error) {
    if (error.name === 'JsonWebTokenError') {
      return res.status(401).json({ error: 'Invalid token' });
    }
    if (error.name === 'TokenExpiredError') {
      return res.status(401).json({ error: 'Token expired' });
    }
    return res.status(500).json({ error: 'Authentication failed' });
  }
};

module.exports = auth;
```

### `src/routes/users.js` (Protected)
```javascript
const express = require('express');
const router = express.Router();
const userController = require('../controllers/userController');
const auth = require('../middleware/auth'); // Added

// Protected routes - require authentication
router.get('/', auth, userController.getAllUsers);
router.get('/:id', auth, userController.getUserById);
router.put('/:id', auth, userController.updateUser);
router.delete('/:id', auth, userController.deleteUser);

// Public route - no auth required
router.post('/register', userController.register);
router.post('/login', userController.login);

module.exports = router;
```

### `tests/auth.test.js`
```javascript
const request = require('supertest');
const jwt = require('jsonwebtoken');
const app = require('../src/app');

const JWT_SECRET = process.env.JWT_SECRET || 'your-secret-key';

describe('Authentication Middleware', () => {
  let validToken;

  beforeAll(() => {
    // Create a valid token for testing
    validToken = jwt.sign(
      { userId: 'user123', email: 'test@example.com' },
      JWT_SECRET,
      { expiresIn: '1h' }
    );
  });

  test('should allow access with valid token', async () => {
    const res = await request(app)
      .get('/api/users')
      .set('Authorization', `Bearer ${validToken}`);

    expect(res.status).toBe(200);
  });

  test('should reject request without token', async () => {
    const res = await request(app).get('/api/users');

    expect(res.status).toBe(401);
    expect(res.body.error).toBe('No authorization header provided');
  });

  test('should reject request with invalid token format', async () => {
    const res = await request(app)
      .get('/api/users')
      .set('Authorization', 'InvalidFormat');

    expect(res.status).toBe(401);
    expect(res.body.error).toContain('Invalid authorization header format');
  });

  test('should reject request with invalid token', async () => {
    const res = await request(app)
      .get('/api/users')
      .set('Authorization', 'Bearer invalid-token');

    expect(res.status).toBe(401);
    expect(res.body.error).toBe('Invalid token');
  });

  test('should reject request with expired token', async () => {
    const expiredToken = jwt.sign(
      { userId: 'user123' },
      JWT_SECRET,
      { expiresIn: '-1h' } // Already expired
    );

    const res = await request(app)
      .get('/api/users')
      .set('Authorization', `Bearer ${expiredToken}`);

    expect(res.status).toBe(401);
    expect(res.body.error).toBe('Token expired');
  });

  test('should attach user info to request', async () => {
    // This test requires a custom endpoint that returns req.user
    const res = await request(app)
      .get('/api/users/me')
      .set('Authorization', `Bearer ${validToken}`);

    expect(res.status).toBe(200);
    expect(res.body.userId).toBe('user123');
    expect(res.body.email).toBe('test@example.com');
  });
});
```

## 🔄 Error Recovery Flow

### What Happened Behind the Scenes:

```
1. Initial Attempt:
   ├─ Create auth.js
   ├─ Run tests
   └─ ❌ Test fails (typo: authorisation)

2. OMOC Analysis:
   ├─ Read error message
   ├─ Identify root cause (typo in header name)
   └─ Determine fix needed

3. Session Resume:
   ├─ Load previous context (no need to re-read files)
   ├─ Apply fix (authorisation → authorization)
   ├─ Run tests again
   └─ ✅ Tests pass

4. Continue Execution:
   └─ Proceed to next steps (no restart needed)
```

### Token Savings Breakdown:

| Scenario | Tokens Used | Explanation |
|----------|-------------|-------------|
| **Without Resume** | 1,600 | Restart from scratch, re-read all files |
| **With Resume** | 1,000 | Continue from error point, only fix needed |
| **Savings** | 600 (37.5%) | Context preserved, no redundant work |

## 🎓 Key Learnings

### 1. **OMOC Session Resume Benefits**

✅ **Automatic Error Recovery:**
- Detects test failures
- Analyzes error messages
- Applies fixes
- Retries automatically

✅ **Token Savings:**
- No need to restart from scratch
- Context is preserved
- Only failed step is retried

✅ **Time Savings:**
- No manual intervention needed
- Faster than manual debugging

### 2. **Types of Errors OMOC Can Handle**

| Error Type | OMOC Can Fix? | Example |
|------------|---------------|---------|
| **Syntax errors** | ✅ Yes | Missing semicolon, typo |
| **Test failures** | ✅ Yes | Logic error, wrong assertion |
| **Linting errors** | ✅ Yes | Unused variable, formatting |
| **Type errors** | ✅ Yes | Wrong type passed to function |
| **Logic errors** | ✅ Yes | Wrong condition, off-by-one |
| **Missing dependencies** | ✅ Yes | Import not found |
| **Runtime errors** | ⚠️ Sometimes | Depends on error message clarity |
| **Architecture issues** | ❌ No | Needs human decision |

### 3. **When OMOC Asks for Help**

OMOC will ask you when:
- ❓ Error message is unclear
- ❓ Multiple possible fixes
- ❓ Needs architectural decision
- ❓ Requires external resource (API key, etc.)

Example:
```
Sisyphus:
❌ Test failed: Database connection error

🤔 Multiple possible causes:
1. Database not running
2. Wrong connection string
3. Missing credentials

Which should I fix?
```

## 🔄 More Error Scenarios

### Scenario 1: Missing Dependency

```
Sisyphus:
❌ Error: Cannot find module 'jsonwebtoken'

🔧 Auto-fix: Installing missing dependency...
$ npm install jsonwebtoken

✅ Dependency installed
🔄 Retrying...
✅ Tests passed
```

### Scenario 2: Linting Error

```
Sisyphus:
❌ Linting failed:
  - Unused variable 'result' at line 45
  - Missing semicolon at line 67

🔧 Auto-fix: Applying linting fixes...
✅ Linting passed
✅ Tests passed
```

### Scenario 3: Multiple Attempts

```
Attempt 1:
❌ Test failed: Expected 200, got 401

Attempt 2:
🔧 Fixed: Added auth header
❌ Test failed: Expected 200, got 500

Attempt 3:
🔧 Fixed: Added error handling
✅ Tests passed

Total attempts: 3
Total tokens: 1,200 (vs 2,400 without resume)
Savings: 50%
```

### Scenario 4: OMOC Asks for Help

```
Sisyphus:
❌ Test failed: Database connection timeout

🤔 I've tried:
1. Checking connection string ✅
2. Verifying credentials ✅
3. Testing network connectivity ❌ Failed

Possible issues:
- Database server is down
- Firewall blocking connection
- Wrong database host

Can you help? What should I check next?
```

## 📊 Session Resume vs Restart Comparison

### Without Session Resume (Old Way):
```
Attempt 1: [Plan → Code → Test] → ❌ Error
Attempt 2: [Plan → Code → Test] → ❌ Error
Attempt 3: [Plan → Code → Test] → ✅ Success

Total: 3 full cycles
Tokens: ~2,400
Time: ~15 minutes
```

### With Session Resume (OMOC Way):
```
Attempt 1: [Plan → Code → Test] → ❌ Error
Attempt 2: [Fix → Test] → ❌ Error
Attempt 3: [Fix → Test] → ✅ Success

Total: 1 full cycle + 2 fixes
Tokens: ~1,200
Time: ~7 minutes
```

**Savings:** 50% tokens, 53% time

## 🚀 Try It Yourself

### Exercise 1: Intentional Error
```
Anda: "Add a function that calculates average of an array"

# OMOC will create code, but let's say it has a bug
# OMOC will detect, fix, and retry automatically
```

### Exercise 2: Missing Dependency
```
Anda: "Add bcrypt password hashing to user registration"

# If bcrypt is not installed, OMOC will:
# 1. Detect missing dependency
# 2. Install it
# 3. Retry
```

### Exercise 3: Complex Error
```
Anda: "Add rate limiting middleware using express-rate-limit"

# OMOC might encounter:
# - Missing dependency (auto-fix)
# - Configuration error (auto-fix)
# - Test failure (auto-fix)
# All handled automatically!
```

## 🎯 Best Practices

### 1. **Let OMOC Try First**
Don't interrupt when you see an error - OMOC will try to fix it.

### 2. **Review After Success**
Even if OMOC fixed the error, review the final code.

### 3. **Provide Context When Asked**
If OMOC asks for help, provide specific information.

### 4. **Trust the Process**
Session resume saves tokens and time - let it work.

## 📚 What's Next?

Sekarang Anda paham error recovery di OMOC. Selanjutnya:
- [Advanced: Session Management](../advanced/session-management.md)
- [Troubleshooting: Common Errors](../troubleshooting/common-errors.md)
- [Cheat Sheet: Agent Decision Tree](../cheat-sheets/decision-tree.md)

**Pertanyaan?** Lihat [FAQ](../troubleshooting/faq.md) atau tanya LuckyCat!

---

**Selesai!** Anda sudah mempelajari 4 contoh praktis OMOC. Sekarang Anda siap menggunakan OMOC untuk task coding sehari-hari! 🎉

**Kembali ke:** [Tutorial Home](../README.md)
