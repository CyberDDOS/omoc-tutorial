# Contoh 1: Fix Bug - Function Returns Undefined

Contoh ini menunjukkan bagaimana OMOC menangani bug fix sederhana dengan **Sisyphus**.

## 🎯 Scenario

Anda punya bug di aplikasi Node.js/Express:
- **Problem:** Function `getUserName()` returns `undefined`
- **Expected:** Should return user's full name
- **Impact:** Profile page shows "undefined" instead of name

## 📁 Project Structure

```
my-app/
├── src/
│   ├── models/
│   │   └── User.js
│   ├── controllers/
│   │   └── userController.js
│   └── utils/
│       └── formatters.js
├── tests/
│   └── user.test.js
└── package.json
```

## 🐛 Bug Code (Before)

### `src/models/User.js`
```javascript
class User {
  constructor(firstName, lastName, email) {
    this.firstName = firstName;
    this.lastName = lastName;
    this.email = email;
  }

  // Bug: Method name typo
  getFullName() {
    return `${this.firstName} ${this.lastName}`;
  }

  getUserName() {
    // Bug: Calling wrong method name
    return this.getFullname(); // lowercase 'n' - method doesn't exist!
  }

  getEmail() {
    return this.email;
  }
}

module.exports = User;
```

### `src/controllers/userController.js`
```javascript
const User = require('../models/User');

exports.getProfile = (req, res) => {
  const user = new User('John', 'Doe', 'john@example.com');
  
  // This returns undefined because getUserName() has a bug
  const userName = user.getUserName();
  
  res.json({
    name: userName,  // undefined!
    email: user.getEmail()
  });
};
```

### `tests/user.test.js`
```javascript
const User = require('../src/models/User');

describe('User Model', () => {
  test('getUserName should return full name', () => {
    const user = new User('John', 'Doe', 'john@example.com');
    expect(user.getUserName()).toBe('John Doe');
  });

  test('getEmail should return email', () => {
    const user = new User('John', 'Doe', 'john@example.com');
    expect(user.getEmail()).toBe('john@example.com');
  });
});
```

## 🚀 Using OMOC to Fix

### Step 1: Describe the Bug to LuckyCat

```
Anda: "Fix bug in src/models/User.js where getUserName() returns undefined. 
       It should return the user's full name."
```

### Step 2: LuckyCat Analyzes

```
LuckyCat:
📊 Task Analysis:
- Type: Bug fix
- Complexity: Low (single file, clear issue)
- Files affected: 1 (src/models/User.js)
- Tests available: Yes (tests/user.test.js)

⚡ Delegating to Sisyphus (implementation worker)...
```

### Step 3: Sisyphus Works

```
Sisyphus:
🔍 Reading src/models/User.js...
🐛 Bug found: getUserName() calls this.getFullname() (lowercase 'n')
   but method is named getFullName() (uppercase 'N')

🔧 Fixing...
✅ Fixed: Changed this.getFullname() → this.getFullName()

🧪 Running tests...
✅ All tests passed (2/2)

📝 Changes:
- src/models/User.js: Fixed method call typo
```

### Step 4: Result

```
LuckyCat:
✅ Task Complete!

Bug fixed in src/models/User.js:
- getUserName() now correctly calls getFullName()
- All tests passing
- No other changes needed

Ready to commit!
```

## ✅ Fixed Code (After)

### `src/models/User.js`
```javascript
class User {
  constructor(firstName, lastName, email) {
    this.firstName = firstName;
    this.lastName = lastName;
    this.email = email;
  }

  getFullName() {
    return `${this.firstName} ${this.lastName}`;
  }

  getUserName() {
    // Fixed: Correct method name with uppercase 'N'
    return this.getFullName(); // ✅ Now works!
  }

  getEmail() {
    return this.email;
  }
}

module.exports = User;
```

## 🧪 Verification Steps

### 1. Run Tests
```bash
npm test

# Output:
# PASS  tests/user.test.js
#   User Model
#     ✓ getUserName should return full name (3 ms)
#     ✓ getEmail should return email (1 ms)
# 
# Test Suites: 1 passed, 1 total
# Tests:       2 passed, 2 total
```

### 2. Manual Test
```javascript
const User = require('./src/models/User');

const user = new User('John', 'Doe', 'john@example.com');
console.log(user.getUserName()); // Output: "John Doe" ✅
```

### 3. API Test
```bash
curl http://localhost:3000/api/profile

# Output:
# {
#   "name": "John Doe",  ✅ Fixed!
#   "email": "john@example.com"
# }
```

## 📊 What Happened Behind the Scenes?

### Sisyphus Workflow:
```
1. Read src/models/User.js
2. Analyze code
3. Identify bug: this.getFullname() vs this.getFullName()
4. Fix typo
5. Run tests (npm test)
6. Verify all tests pass
7. Report success
```

### Time Comparison:

| Method | Time | Steps |
|--------|------|-------|
| **Manual** | 5-10 min | Find bug, fix, test, verify |
| **OMOC** | 30 sec | Describe bug, wait for fix |

### Token Usage:
- **Total:** ~500 tokens
- **Breakdown:**
  - Read file: 100 tokens
  - Analysis: 150 tokens
  - Fix: 50 tokens
  - Test: 100 tokens
  - Report: 100 tokens

## 🎓 Key Learnings

### 1. **When to Use Sisyphus for Bug Fixes**
✅ **Use Sisyphus when:**
- Bug is in 1-2 files
- Fix is straightforward
- Tests exist to verify

❌ **Don't use for:**
- Complex bugs spanning many files (use Prometheus)
- Bugs requiring architecture changes (use Oracle first)

### 2. **Be Specific in Bug Description**
```
✅ Good: "Fix bug in src/models/User.js where getUserName() returns undefined"
❌ Bad: "Fix the user bug"
```

### 3. **Trust Automatic Verification**
Sisyphus automatically:
- Runs tests
- Checks linting
- Verifies build

You don't need to ask!

### 4. **Review Before Commit**
Always review the changes:
```bash
git diff src/models/User.js
```

## 🔄 Variations of This Pattern

### Variation 1: Bug with Missing Tests
```
Anda: "Fix bug in getUserName() and add test for it"

Sisyphus:
1. Fix the bug
2. Add test case
3. Run all tests
4. Report success
```

### Variation 2: Bug in Multiple Files
```
Anda: "Fix bug where getUserName() returns undefined - 
       it's used in userController.js and profileService.js"

LuckyCat:
📊 Multiple files affected → Delegating to Prometheus

Prometheus:
📋 Plan:
1. Fix User.js (Sisyphus)
2. Verify userController.js (Sisyphus)
3. Verify profileService.js (Sisyphus)
4. Run integration tests (Sisyphus)
```

### Variation 3: Bug Needs Research
```
Anda: "getUserName() returns undefined but I don't know where it's defined"

LuckyCat:
📊 Need to find code first → Delegating to Explore

Explore:
🔍 Found getUserName() in:
- src/models/User.js:15
- src/models/Admin.js:23

LuckyCat:
Found 2 occurrences. Which one has the bug?

Anda: "User.js"

LuckyCat:
⚡ Delegating to Sisyphus...
```

## 🚀 Try It Yourself

### Exercise 1: Similar Bug
Fix this bug:
```javascript
class Product {
  constructor(name, price) {
    this.name = name;
    this.price = price;
  }

  getPrice() {
    return this.price;
  }

  getFormattedPrice() {
    return `$${this.getprice()}`; // Bug: lowercase 'p'
  }
}
```

**Command:**
```
"Fix bug in Product.js where getFormattedPrice() returns undefined"
```

### Exercise 2: Add Test
```
"Fix bug in Product.js and add test to prevent regression"
```

### Exercise 3: Multiple Bugs
```javascript
class Order {
  constructor(items) {
    this.items = items;
  }

  getTotalPrice() {
    return this.items.reduce((sum, item) => sum + item.getprice(), 0); // Bug 1
  }

  getItemCount() {
    return this.Items.length; // Bug 2: capital 'I'
  }
}
```

**Command:**
```
"Fix all bugs in Order.js where methods return undefined"
```

## 📚 What's Next?

Sekarang Anda tahu cara fix bug dengan OMOC. Selanjutnya:
- [Contoh 2: Add Feature](02-add-feature.md) - Menambah fitur baru
- [Contoh 3: Refactor Code](03-refactor-code.md) - Refactoring kode
- [Contoh 4: Error Scenario](04-error-scenario.md) - Handling errors

**Pertanyaan?** Lihat [FAQ](../troubleshooting/faq.md) atau tanya LuckyCat!

---

**Paham cara fix bug?** Lanjut ke [Contoh 2: Add Feature](02-add-feature.md) →
