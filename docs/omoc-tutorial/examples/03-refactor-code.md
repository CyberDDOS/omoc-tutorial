# Contoh 3: Refactor Code - Callback Hell ke Async/Await

Contoh ini menunjukkan bagaimana OMOC menangani refactoring kompleks dengan **Sisyphus** (atau **Hephaestus** untuk refactoring besar).

## 🎯 Scenario

Anda punya legacy code dengan **callback hell** yang sulit dibaca dan di-maintain:
- **Problem:** Nested callbacks (pyramid of doom)
- **Goal:** Refactor ke modern async/await
- **Benefits:** Lebih readable, easier error handling, maintainable

## 📁 Project Structure

```
my-app/
├── src/
│   ├── services/
│   │   └── orderService.js  (callback hell)
│   └── utils/
│       └── database.js
├── tests/
│   └── order.test.js
└── package.json
```

## 😱 Callback Hell Code (Before)

### `src/services/orderService.js`
```javascript
const db = require('../utils/database');
const emailService = require('./emailService');
const inventoryService = require('./inventoryService');
const paymentService = require('./paymentService');

// Callback hell - hard to read and maintain!
exports.createOrder = (userId, items, callback) => {
  // Step 1: Get user
  db.getUser(userId, (err, user) => {
    if (err) {
      return callback(err);
    }

    // Step 2: Check inventory
    inventoryService.checkStock(items, (err, stockAvailable) => {
      if (err) {
        return callback(err);
      }

      if (!stockAvailable) {
        return callback(new Error('Items out of stock'));
      }

      // Step 3: Calculate total
      db.calculateTotal(items, (err, total) => {
        if (err) {
          return callback(err);
        }

        // Step 4: Process payment
        paymentService.charge(user.paymentMethod, total, (err, paymentResult) => {
          if (err) {
            return callback(err);
          }

          // Step 5: Create order in database
          db.createOrder({
            userId: userId,
            items: items,
            total: total,
            paymentId: paymentResult.id
          }, (err, order) => {
            if (err) {
              // Rollback payment
              paymentService.refund(paymentResult.id, (refundErr) => {
                if (refundErr) {
                  console.error('Refund failed:', refundErr);
                }
                return callback(err);
              });
              return;
            }

            // Step 6: Update inventory
            inventoryService.decrementStock(items, (err) => {
              if (err) {
                // Rollback order and payment
                db.deleteOrder(order.id, (deleteErr) => {
                  paymentService.refund(paymentResult.id, (refundErr) => {
                    return callback(err);
                  });
                });
                return;
              }

              // Step 7: Send confirmation email
              emailService.sendOrderConfirmation(user.email, order, (err) => {
                if (err) {
                  // Log error but don't fail the order
                  console.error('Email failed:', err);
                }

                // Finally, return the order
                callback(null, order);
              });
            });
          });
        });
      });
    });
  });
};
```

**Problems:**
- 🔴 7 levels of nesting (pyramid of doom)
- 🔴 Error handling duplicated everywhere
- 🔴 Hard to read and understand flow
- 🔴 Difficult to add new steps
- 🔴 Rollback logic is messy

## 🚀 Using OMOC to Refactor

### Step 1: Describe Refactoring to LuckyCat

```
Anda: "Refactor src/services/orderService.js from callback hell to async/await.
       Keep the same functionality but make it more readable."
```

### Step 2: LuckyCat Analyzes

```
LuckyCat:
📊 Task Analysis:
- Type: Refactoring
- Complexity: Medium (single file, clear pattern)
- Risk: Medium (need to preserve behavior)
- Tests: Will verify behavior unchanged

⚡ Delegating to Sisyphus (implementation worker)...
```

### Step 3: Sisyphus Works

```
Sisyphus:
🔍 Reading src/services/orderService.js...
📊 Analysis:
- 7 levels of callback nesting
- Multiple error handling paths
- Rollback logic present

🔧 Refactoring strategy:
1. Convert callbacks to Promises
2. Use async/await
3. Simplify error handling with try/catch
4. Extract rollback logic to helper function

✍️ Refactoring...
✅ Converted to async/await
✅ Simplified error handling
✅ Extracted rollback helper

🧪 Running tests...
✅ All tests passed (12/12)
✅ Behavior unchanged

📝 Changes:
- Reduced nesting from 7 to 1 level
- Lines of code: 95 → 68 (28% reduction)
- Cyclomatic complexity: 15 → 8
```

### Step 4: Result

```
LuckyCat:
✅ Refactoring Complete!

orderService.js refactored:
- ✅ Converted callback hell to async/await
- ✅ Simplified error handling
- ✅ Extracted rollback helper
- ✅ All tests passing (behavior unchanged)
- ✅ Code is now 28% shorter and more readable

Ready to review!
```

## ✅ Refactored Code (After)

### `src/services/orderService.js`
```javascript
const db = require('../utils/database');
const emailService = require('./emailService');
const inventoryService = require('./inventoryService');
const paymentService = require('./paymentService');

// Helper function for rollback
async function rollbackOrder(orderId, paymentId) {
  const errors = [];
  
  try {
    if (orderId) {
      await db.deleteOrder(orderId);
    }
  } catch (err) {
    errors.push(`Order rollback failed: ${err.message}`);
  }

  try {
    if (paymentId) {
      await paymentService.refund(paymentId);
    }
  } catch (err) {
    errors.push(`Payment rollback failed: ${err.message}`);
  }

  if (errors.length > 0) {
    console.error('Rollback errors:', errors);
  }
}

// Refactored: Clean async/await with proper error handling
exports.createOrder = async (userId, items) => {
  let paymentResult = null;
  let order = null;

  try {
    // Step 1: Get user
    const user = await db.getUser(userId);

    // Step 2: Check inventory
    const stockAvailable = await inventoryService.checkStock(items);
    if (!stockAvailable) {
      throw new Error('Items out of stock');
    }

    // Step 3: Calculate total
    const total = await db.calculateTotal(items);

    // Step 4: Process payment
    paymentResult = await paymentService.charge(user.paymentMethod, total);

    // Step 5: Create order in database
    order = await db.createOrder({
      userId: userId,
      items: items,
      total: total,
      paymentId: paymentResult.id
    });

    // Step 6: Update inventory
    await inventoryService.decrementStock(items);

    // Step 7: Send confirmation email (non-blocking)
    emailService.sendOrderConfirmation(user.email, order)
      .catch(err => console.error('Email failed:', err));

    return order;

  } catch (error) {
    // Rollback on any error
    await rollbackOrder(order?.id, paymentResult?.id);
    throw error;
  }
};
```

## 📊 Before vs After Comparison

### Code Metrics:

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| **Lines of code** | 95 | 68 | 28% reduction |
| **Nesting levels** | 7 | 1 | 86% reduction |
| **Cyclomatic complexity** | 15 | 8 | 47% reduction |
| **Error handlers** | 8 | 1 | 88% reduction |
| **Readability score** | 3/10 | 9/10 | 200% improvement |

### Visual Comparison:

**Before (Callback Hell):**
```javascript
function createOrder(userId, items, callback) {
  step1((err, result1) => {
    if (err) return callback(err);
    step2(result1, (err, result2) => {
      if (err) return callback(err);
      step3(result2, (err, result3) => {
        if (err) return callback(err);
        // ... 4 more levels
      });
    });
  });
}
```

**After (Async/Await):**
```javascript
async function createOrder(userId, items) {
  try {
    const result1 = await step1();
    const result2 = await step2(result1);
    const result3 = await step3(result2);
    // ... clean and linear
    return result;
  } catch (error) {
    await rollback();
    throw error;
  }
}
```

## 🧪 Verification Steps

### 1. Run Tests
```bash
npm test

# Output:
# PASS  tests/order.test.js
#   Order Service
#     ✓ should create order successfully (125 ms)
#     ✓ should handle out of stock (45 ms)
#     ✓ should rollback on payment failure (89 ms)
#     ✓ should rollback on order creation failure (76 ms)
#     ✓ should rollback on inventory update failure (82 ms)
#     ✓ should handle email failure gracefully (34 ms)
#     ... 6 more tests
# 
# Test Suites: 1 passed, 1 total
# Tests:       12 passed, 12 total
```

### 2. Manual Test
```javascript
const orderService = require('./src/services/orderService');

// Test successful order
const order = await orderService.createOrder('user123', [
  { productId: 'prod1', quantity: 2 },
  { productId: 'prod2', quantity: 1 }
]);

console.log('Order created:', order);
// Output: Order created: { id: 'order123', userId: 'user123', ... }
```

### 3. Error Handling Test
```javascript
// Test rollback on payment failure
try {
  await orderService.createOrder('user123', items);
} catch (error) {
  console.log('Order failed:', error.message);
  // Verify rollback happened (check logs)
}
```

## 🎓 Key Learnings

### 1. **Benefits of Async/Await**
✅ **Readability:** Linear flow, easy to understand
✅ **Error handling:** Single try/catch instead of multiple if(err)
✅ **Maintainability:** Easy to add/remove steps
✅ **Debugging:** Stack traces are clearer

### 2. **When to Refactor**
✅ **Refactor when:**
- Code has 3+ levels of nesting
- Error handling is duplicated
- Hard to understand flow
- Difficult to add new features

❌ **Don't refactor when:**
- Code works and is readable
- No tests exist (write tests first!)
- Under tight deadline (refactor later)

### 3. **Refactoring Best Practices**
1. **Write tests first** (or verify existing tests)
2. **Refactor in small steps**
3. **Run tests after each step**
4. **Keep behavior unchanged**
5. **Review before committing**

### 4. **OMOC Refactoring Safety**
OMOC automatically:
- ✅ Runs tests after refactoring
- ✅ Verifies behavior unchanged
- ✅ Checks linting
- ✅ Reports any issues

## 🔄 Variations of This Pattern

### Variation 1: Larger Refactoring (Use Hephaestus)
```
Anda: "Refactor entire src/services/ directory from callbacks to async/await"

LuckyCat:
📊 Large refactoring → Delegating to Hephaestus

Hephaestus:
📋 Plan:
1. Analyze all files in src/services/
2. Refactor orderService.js
3. Refactor userService.js
4. Refactor paymentService.js
5. Update all tests
6. Verify integration
```

### Variation 2: Refactor with Additional Improvements
```
Anda: "Refactor orderService.js to async/await and add input validation"

Sisyphus:
✅ Refactored to async/await
✅ Added input validation (userId, items)
✅ Added JSDoc comments
✅ All tests passing
```

### Variation 3: Refactor with Performance Optimization
```
Anda: "Refactor orderService.js and optimize by running independent steps in parallel"

Sisyphus:
✅ Refactored to async/await
✅ Optimized: getUser and checkStock now run in parallel
✅ Performance: 30% faster
✅ All tests passing
```

## 🚀 Try It Yourself

### Exercise 1: Simple Callback to Async/Await
Refactor this code:
```javascript
function getUserProfile(userId, callback) {
  db.getUser(userId, (err, user) => {
    if (err) return callback(err);
    db.getUserPosts(userId, (err, posts) => {
      if (err) return callback(err);
      callback(null, { user, posts });
    });
  });
}
```

**Command:**
```
"Refactor getUserProfile to async/await"
```

### Exercise 2: Add Parallel Execution
```
"Refactor getUserProfile to async/await and run getUser and getUserPosts in parallel"
```

Expected result:
```javascript
async function getUserProfile(userId) {
  const [user, posts] = await Promise.all([
    db.getUser(userId),
    db.getUserPosts(userId)
  ]);
  return { user, posts };
}
```

### Exercise 3: Complex Refactoring
```javascript
// Multiple nested callbacks with error handling
function processPayment(orderId, callback) {
  getOrder(orderId, (err, order) => {
    if (err) return callback(err);
    validateOrder(order, (err, valid) => {
      if (err) return callback(err);
      if (!valid) return callback(new Error('Invalid order'));
      chargeCard(order.total, (err, charge) => {
        if (err) return callback(err);
        updateOrder(orderId, charge.id, (err, updated) => {
          if (err) {
            refundCharge(charge.id, (refundErr) => {
              callback(err);
            });
            return;
          }
          callback(null, updated);
        });
      });
    });
  });
}
```

**Command:**
```
"Refactor processPayment to async/await with proper error handling and rollback"
```

## 📚 What's Next?

Sekarang Anda tahu cara refactor code dengan OMOC. Selanjutnya:
- [Contoh 4: Error Scenario](04-error-scenario.md) - Handling errors dan retry
- [Advanced: Session Management](../advanced/session-management.md)
- [Cheat Sheet: Decision Tree](../cheat-sheets/decision-tree.md)

**Pertanyaan?** Lihat [FAQ](../troubleshooting/faq.md) atau tanya LuckyCat!

---

**Paham cara refactor?** Lanjut ke [Contoh 4: Error Scenario](04-error-scenario.md) →
