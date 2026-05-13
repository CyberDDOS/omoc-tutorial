# Contoh 2: Add Feature - Pagination untuk API

Contoh ini menunjukkan bagaimana OMOC menangani penambahan fitur dengan **Prometheus → Sisyphus workflow**.

## 🎯 Scenario

Anda ingin menambahkan pagination ke API endpoint `/api/users`:
- **Current:** Returns all users (bisa ratusan/ribuan)
- **Goal:** Return paginated results (10 users per page)
- **Requirements:**
  - Query params: `page` dan `limit`
  - Response includes: `data`, `page`, `limit`, `total`, `totalPages`
  - Default: page=1, limit=10

## 📁 Project Structure

```
my-app/
├── src/
│   ├── routes/
│   │   └── users.js
│   ├── controllers/
│   │   └── userController.js
│   ├── services/
│   │   └── userService.js
│   └── models/
│       └── User.js
├── tests/
│   └── users.test.js
└── package.json
```

## 📝 Current Code (Before)

### `src/routes/users.js`
```javascript
const express = require('express');
const router = express.Router();
const userController = require('../controllers/userController');

// Current: No pagination
router.get('/', userController.getAllUsers);

module.exports = router;
```

### `src/controllers/userController.js`
```javascript
const userService = require('../services/userService');

exports.getAllUsers = async (req, res) => {
  try {
    // Returns ALL users
    const users = await userService.getAllUsers();
    res.json(users);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
};
```

### `src/services/userService.js`
```javascript
const User = require('../models/User');

exports.getAllUsers = async () => {
  // Returns all users from database
  return await User.find();
};
```

### `src/models/User.js`
```javascript
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  firstName: String,
  lastName: String,
  email: String,
  createdAt: { type: Date, default: Date.now }
});

module.exports = mongoose.model('User', userSchema);
```

## 🚀 Using OMOC to Add Pagination

### Step 1: Describe Feature to LuckyCat

```
Anda: "Add pagination to /api/users endpoint. 
       Support page and limit query params.
       Return data with pagination metadata (page, limit, total, totalPages)."
```

### Step 2: LuckyCat Analyzes

```
LuckyCat:
📊 Task Analysis:
- Type: Feature addition
- Complexity: Medium (3 files, needs planning)
- Files affected: 
  - src/controllers/userController.js
  - src/services/userService.js
  - tests/users.test.js
- Requires: Multi-step implementation

⚡ Delegating to Prometheus (strategic planner)...
```

### Step 3: Prometheus Creates Plan

```
Prometheus:
📋 Feature Plan: Add Pagination to /api/users

Step 1: Update userService.js
- Add pagination logic (skip, limit)
- Add count query for total
- Return { data, total }

Step 2: Update userController.js
- Parse page & limit from query params
- Calculate pagination metadata
- Return formatted response

Step 3: Add tests
- Test default pagination
- Test custom page/limit
- Test edge cases (page=0, limit=0)

Step 4: Verify
- Run all tests
- Test API manually

🔄 Executing plan...
```

### Step 4: Prometheus Delegates to Sisyphus

```
Prometheus → Sisyphus (Step 1):
"Update userService.js to support pagination with skip and limit"

Sisyphus:
✅ Updated userService.js
- Added getPaginatedUsers(page, limit)
- Added getUserCount()

Prometheus → Sisyphus (Step 2):
"Update userController.js to handle pagination params and return metadata"

Sisyphus:
✅ Updated userController.js
- Parse page/limit from query
- Calculate totalPages
- Return formatted response

Prometheus → Sisyphus (Step 3):
"Add tests for pagination in tests/users.test.js"

Sisyphus:
✅ Added tests
- Test default pagination
- Test custom page/limit
- Test edge cases

Prometheus → Sisyphus (Step 4):
"Run all tests and verify"

Sisyphus:
✅ All tests passed (8/8)
```

### Step 5: Result

```
Prometheus:
✅ Feature Complete!

Added pagination to /api/users:
- ✅ userService.js: Pagination logic
- ✅ userController.js: Query param handling
- ✅ tests/users.test.js: Full test coverage
- ✅ All tests passing

API now supports:
- GET /api/users?page=1&limit=10
- Default: page=1, limit=10
- Response includes pagination metadata

Ready to test!
```

## ✅ New Code (After)

### `src/services/userService.js`
```javascript
const User = require('../models/User');

// New: Paginated query
exports.getPaginatedUsers = async (page = 1, limit = 10) => {
  const skip = (page - 1) * limit;
  
  const [users, total] = await Promise.all([
    User.find()
      .skip(skip)
      .limit(limit)
      .sort({ createdAt: -1 }),
    User.countDocuments()
  ]);

  return { users, total };
};

// Keep old method for backward compatibility
exports.getAllUsers = async () => {
  return await User.find();
};
```

### `src/controllers/userController.js`
```javascript
const userService = require('../services/userService');

exports.getAllUsers = async (req, res) => {
  try {
    // Parse pagination params
    const page = parseInt(req.query.page) || 1;
    const limit = parseInt(req.query.limit) || 10;

    // Validate params
    if (page < 1 || limit < 1) {
      return res.status(400).json({ 
        error: 'Page and limit must be positive numbers' 
      });
    }

    // Get paginated data
    const { users, total } = await userService.getPaginatedUsers(page, limit);

    // Calculate metadata
    const totalPages = Math.ceil(total / limit);

    // Return formatted response
    res.json({
      data: users,
      pagination: {
        page,
        limit,
        total,
        totalPages,
        hasNextPage: page < totalPages,
        hasPrevPage: page > 1
      }
    });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
};
```

### `tests/users.test.js`
```javascript
const request = require('supertest');
const app = require('../src/app');
const User = require('../src/models/User');

describe('GET /api/users - Pagination', () => {
  beforeAll(async () => {
    // Create 25 test users
    const users = Array.from({ length: 25 }, (_, i) => ({
      firstName: `User${i}`,
      lastName: `Test${i}`,
      email: `user${i}@test.com`
    }));
    await User.insertMany(users);
  });

  afterAll(async () => {
    await User.deleteMany({});
  });

  test('should return first page with default limit (10)', async () => {
    const res = await request(app).get('/api/users');
    
    expect(res.status).toBe(200);
    expect(res.body.data).toHaveLength(10);
    expect(res.body.pagination).toEqual({
      page: 1,
      limit: 10,
      total: 25,
      totalPages: 3,
      hasNextPage: true,
      hasPrevPage: false
    });
  });

  test('should return second page', async () => {
    const res = await request(app).get('/api/users?page=2');
    
    expect(res.status).toBe(200);
    expect(res.body.data).toHaveLength(10);
    expect(res.body.pagination.page).toBe(2);
    expect(res.body.pagination.hasNextPage).toBe(true);
    expect(res.body.pagination.hasPrevPage).toBe(true);
  });

  test('should return last page with remaining items', async () => {
    const res = await request(app).get('/api/users?page=3');
    
    expect(res.status).toBe(200);
    expect(res.body.data).toHaveLength(5); // 25 total, 10+10+5
    expect(res.body.pagination.hasNextPage).toBe(false);
  });

  test('should support custom limit', async () => {
    const res = await request(app).get('/api/users?page=1&limit=5');
    
    expect(res.status).toBe(200);
    expect(res.body.data).toHaveLength(5);
    expect(res.body.pagination.limit).toBe(5);
    expect(res.body.pagination.totalPages).toBe(5); // 25/5
  });

  test('should return 400 for invalid page', async () => {
    const res = await request(app).get('/api/users?page=0');
    expect(res.status).toBe(400);
  });

  test('should return 400 for invalid limit', async () => {
    const res = await request(app).get('/api/users?limit=-1');
    expect(res.status).toBe(400);
  });

  test('should return empty array for page beyond total', async () => {
    const res = await request(app).get('/api/users?page=999');
    
    expect(res.status).toBe(200);
    expect(res.body.data).toHaveLength(0);
    expect(res.body.pagination.hasNextPage).toBe(false);
  });
});
```

## 🧪 Verification Steps

### 1. Run Tests
```bash
npm test

# Output:
# PASS  tests/users.test.js
#   GET /api/users - Pagination
#     ✓ should return first page with default limit (10) (45 ms)
#     ✓ should return second page (32 ms)
#     ✓ should return last page with remaining items (28 ms)
#     ✓ should support custom limit (25 ms)
#     ✓ should return 400 for invalid page (15 ms)
#     ✓ should return 400 for invalid limit (12 ms)
#     ✓ should return empty array for page beyond total (18 ms)
# 
# Test Suites: 1 passed, 1 total
# Tests:       7 passed, 7 total
```

### 2. Manual API Tests

#### Default pagination:
```bash
curl http://localhost:3000/api/users

# Response:
{
  "data": [
    { "firstName": "User24", "lastName": "Test24", "email": "user24@test.com" },
    { "firstName": "User23", "lastName": "Test23", "email": "user23@test.com" },
    ...
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 25,
    "totalPages": 3,
    "hasNextPage": true,
    "hasPrevPage": false
  }
}
```

#### Custom page and limit:
```bash
curl http://localhost:3000/api/users?page=2&limit=5

# Response:
{
  "data": [ /* 5 users */ ],
  "pagination": {
    "page": 2,
    "limit": 5,
    "total": 25,
    "totalPages": 5,
    "hasNextPage": true,
    "hasPrevPage": true
  }
}
```

#### Edge case - invalid params:
```bash
curl http://localhost:3000/api/users?page=0

# Response:
{
  "error": "Page and limit must be positive numbers"
}
```

## 📊 What Happened Behind the Scenes?

### Prometheus → Sisyphus Workflow:

```
Prometheus (Planner):
├─ Step 1: Update service layer
│   └─ Sisyphus: Add pagination logic
├─ Step 2: Update controller
│   └─ Sisyphus: Handle query params
├─ Step 3: Add tests
│   └─ Sisyphus: Write test cases
└─ Step 4: Verify
    └─ Sisyphus: Run tests
```

### Time Comparison:

| Method | Time | Steps |
|--------|------|-------|
| **Manual** | 30-45 min | Plan, code service, code controller, write tests, debug |
| **OMOC** | 3-5 min | Describe feature, wait for completion |

### Token Usage:
- **Total:** ~2,500 tokens
- **Breakdown:**
  - Prometheus planning: 500 tokens
  - Sisyphus (Step 1): 400 tokens
  - Sisyphus (Step 2): 500 tokens
  - Sisyphus (Step 3): 800 tokens
  - Sisyphus (Step 4): 300 tokens

## 🎓 Key Learnings

### 1. **When to Use Prometheus**
✅ **Use Prometheus when:**
- Feature spans multiple files
- Needs step-by-step implementation
- Requires planning and coordination

❌ **Don't use for:**
- Single-file changes (use Sisyphus directly)
- Trivial updates

### 2. **Prometheus Breaks Down Complexity**
```
Complex Feature → Prometheus → Multiple Simple Steps → Sisyphus
```

### 3. **Automatic Test Generation**
Prometheus knows to add tests - you don't need to ask!

### 4. **Backward Compatibility**
Notice how old `getAllUsers()` method is kept for backward compatibility.

## 🔄 Variations of This Pattern

### Variation 1: Add Sorting
```
Anda: "Add pagination and sorting to /api/users. 
       Support sort by createdAt, firstName, lastName."

Prometheus:
📋 Plan:
1. Add pagination (Sisyphus)
2. Add sorting logic (Sisyphus)
3. Update tests (Sisyphus)
```

### Variation 2: Add Filtering
```
Anda: "Add pagination with filtering by email domain to /api/users"

Prometheus:
📋 Plan:
1. Add pagination (Sisyphus)
2. Add filter logic (Sisyphus)
3. Update tests for filtering (Sisyphus)
```

### Variation 3: Apply to Multiple Endpoints
```
Anda: "Add pagination to /api/users, /api/products, and /api/orders"

Prometheus:
📋 Plan:
1. Create reusable pagination helper (Sisyphus)
2. Apply to /api/users (Sisyphus)
3. Apply to /api/products (Sisyphus)
4. Apply to /api/orders (Sisyphus)
5. Add tests for all (Sisyphus)
```

## 🚀 Try It Yourself

### Exercise 1: Add Sorting
```
"Add sorting to /api/users pagination. 
 Support sortBy (createdAt, firstName, lastName) and order (asc, desc)."
```

Expected result:
```bash
GET /api/users?page=1&limit=10&sortBy=firstName&order=asc
```

### Exercise 2: Add Search
```
"Add search to /api/users pagination. 
 Support searching by firstName, lastName, or email."
```

Expected result:
```bash
GET /api/users?page=1&limit=10&search=john
```

### Exercise 3: Apply to Another Endpoint
```
"Add the same pagination to /api/products endpoint"
```

## 📚 What's Next?

Sekarang Anda tahu cara menambah fitur dengan Prometheus. Selanjutnya:
- [Contoh 3: Refactor Code](03-refactor-code.md) - Refactoring callback hell
- [Contoh 4: Error Scenario](04-error-scenario.md) - Handling errors
- [Advanced: Session Management](../advanced/session-management.md)

**Pertanyaan?** Lihat [FAQ](../troubleshooting/faq.md) atau tanya LuckyCat!

---

**Paham cara add feature?** Lanjut ke [Contoh 3: Refactor Code](03-refactor-code.md) →
