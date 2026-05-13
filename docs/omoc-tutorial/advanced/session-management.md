# 🔄 Session Management - Panduan Lanjutan

Memahami dan mengelola sessions adalah kunci untuk menggunakan OMOC secara efektif.

---

## 📖 Daftar Isi

1. [Apa itu Session?](#apa-itu-session)
2. [Session Lifecycle](#session-lifecycle)
3. [Tipe-Tipe Session](#tipe-tipe-session)
4. [Thread vs Non-Thread Sessions](#thread-vs-non-thread-sessions)
5. [Resume & Recovery](#resume--recovery)
6. [Notepad System](#notepad-system)
7. [Token Budget Management](#token-budget-management)
8. [Best Practices](#best-practices)

---

## Apa itu Session?

**Session** adalah instance dari agen yang sedang berjalan. Setiap kali Anda:
- Spawn subagent
- Delegate task
- Start conversation dengan agen

...sebuah session baru dibuat.

### Anatomy of a Session

```
Session ID: agent:omoc_sisyphus:subagent:96396008-a2f3-4ac2-a97a-f62334c3e357
            └─┬──┘ └─────┬─────┘ └───┬───┘ └──────────┬──────────┘
              │          │           │                 │
           Agent      Agent       Session          Unique ID
           Type       Name         Type            (UUID v4)
```

**Contoh Session IDs:**
```
agent:omoc_prometheus:main
agent:omoc_sisyphus:subagent:f47ac10b-58cc-4372-a567-0e02b2c3d479
agent:omoc_oracle:subagent:7c9e6679-7425-40de-944b-e07fc1f90ae7
```

### Session Components

- **Session ID**: Unique identifier (menggunakan UUID untuk subagents)
- **Agent**: Agen yang menjalankan session
- **Context**: Memory/state dari conversation
- **Token Budget**: Limit untuk context window
- **Status**: active, completed, failed, killed

---

## Session Lifecycle

```
┌─────────┐
│ CREATED │ ← spawn/delegate
└────┬────┘
     │
     ▼
┌─────────┐
│ RUNNING │ ← processing task
└────┬────┘
     │
     ├─────────┐
     │         │
     ▼         ▼
┌──────────┐ ┌─────────┐
│COMPLETED │ │ FAILED  │
└──────────┘ └─────────┘
     │         │
     ▼         ▼
┌─────────┐
│ CLEANED │ ← auto cleanup after N minutes
└─────────┘
```

### Lifecycle Stages

1. **Created**: Session spawned, belum mulai processing
2. **Running**: Actively processing task
3. **Completed**: Task selesai, hasil available
4. **Failed**: Error occurred, check logs
5. **Cleaned**: Session removed dari memory (auto after ~30 min idle)

---

## Tipe-Tipe Session

### 1. Main Session

Session utama Anda dengan agen (e.g., chat dengan @prometheus).

**Karakteristik:**
- Persistent selama conversation
- Punya access ke MEMORY.md
- Bisa spawn subagents
- Context window: 200K tokens (default)

### 2. Subagent Session

Session yang di-spawn dari main session atau session lain.

**Karakteristik:**
- Ephemeral (temporary)
- Focused pada specific task
- Auto-report hasil ke parent
- Bisa spawn sub-subagents (nested)

### 3. Background Session

Session yang berjalan di background.

**Karakteristik:**
- Non-blocking
- Untuk long-running tasks
- Hasil di-push saat selesai
- Bisa di-poll untuk progress

---

## Thread vs Non-Thread Sessions

### Non-Thread Session (Default)

```bash
omo_delegate(task="Fix bug in login.js")
```

**Karakteristik:**
- One-shot execution
- Session selesai setelah task complete
- Tidak bisa continue conversation
- Lebih efficient untuk simple tasks

**Gunakan untuk:**
- Independent tasks
- One-time fixes
- Simple implementations

### Thread Session

```bash
omo_delegate(task="Implement auth system", thread=true)
```

**Karakteristik:**
- Multi-turn conversation
- Session persist setelah task
- Bisa continue dengan follow-up
- Context preserved across turns

**Gunakan untuk:**
- Iterative development
- Complex debugging
- Back-and-forth refinement
- Learning/exploration

### Comparison

| Aspek | Non-Thread | Thread |
|-------|------------|--------|
| **Duration** | Single turn | Multi-turn |
| **Context** | Task only | Full conversation |
| **Token Usage** | Lower | Higher |
| **Use Case** | Simple tasks | Complex work |
| **Cleanup** | Auto after completion | Manual or timeout |

---

## Resume & Recovery

### Checking Active Sessions

```bash
# Lihat semua sessions
/sessions list

# Lihat subagents saja
/subagents

# Lihat session details
/sessions info <session_id>
```

### Resuming a Session

**Scenario 1: Session masih aktif**

```bash
# Continue conversation (untuk thread sessions)
# Just send message dengan context ke session

# Atau poll untuk hasil
process(action="poll", sessionId="<session_id>")
```

**Scenario 2: Session terminated**

```bash
# Load checkpoint jika ada
omoc_checkpoint(action="load")

# Atau spawn baru dengan context
omoc_delegate(
  agent_id="omoc_oracle",
  task_description="Continue from where we left off: [context]"
)
```

### Checkpoint System

Save progress untuk recovery:

```bash
# Save checkpoint
omoc_checkpoint(
  action="save",
  task="implement_auth",
  step="completed_login",
  next_action="implement_logout",
  changed_files=["src/auth/login.js", "src/auth/session.js"]
)

# List checkpoints
omoc_checkpoint(action="list")

# Load checkpoint
omoc_checkpoint(action="load")
```

**Best practices:**
- Checkpoint sebelum risky operations
- Checkpoint setelah major milestones
- Include enough context untuk resume
- List changed files untuk tracking

---

## Notepad System

Notepad adalah persistent storage untuk session state.

### What is Notepad?

Notepad = file-based memory untuk sessions.

**Location**: `workspace/memory/session-<id>.json`

### Using Notepad

```bash
# Write to notepad
write(
  file_path="workspace/memory/session-state.json",
  content='{"progress": "step_3", "files_modified": [...]}'
)

# Read from notepad
read(file_path="workspace/memory/session-state.json")
```

### Notepad vs Session Memory

| Aspek | Session Memory | Notepad |
|-------|----------------|---------|
| **Persistence** | Session lifetime | Permanent |
| **Scope** | Single session | Cross-session |
| **Size** | Limited by context | Limited by disk |
| **Access** | Auto-loaded | Manual read/write |

### When to Use Notepad

✅ **Use notepad for:**
- State yang perlu survive session restart
- Data yang perlu di-share antar sessions
- Progress tracking untuk long tasks
- Checkpoint data

❌ **Don't use notepad for:**
- Temporary variables
- Data yang hanya perlu dalam satu turn
- Sensitive information (use encrypted storage)

---

## Token Budget Management

### Understanding Token Budget

**Default budget**: 200,000 tokens per session

**Token consumption:**
- Input messages: ~1 token per 4 chars
- Output messages: ~1 token per 4 chars
- Tool calls: ~100-500 tokens each
- Tool outputs: varies (bisa sangat besar!)

### Monitoring Token Usage

```bash
# Check current usage
/status

# Or via tool
📊 session_status
```

Output:
```
Token usage: 45000/200000 (22.5%)
Context: 150 messages, 23 tool calls
```

### What Happens When Budget Exceeded?

**Automatic Context Compaction:**

1. Old tool outputs removed
2. Summarization of old messages
3. Important state preserved
4. Session continues

**You'll see:**
```
[compacted: tool output removed to free context]
```

### Strategies to Manage Token Budget

#### 1. Split Large Tasks

```bash
# ❌ BAD: One huge task
omo_delegate(task="Implement entire auth system with tests and docs")

# ✅ GOOD: Split into subtasks
omo_delegate(task="Implement login endpoint")
omo_delegate(task="Implement logout endpoint")
omo_delegate(task="Write tests for auth")
```

#### 2. Use Subagents

```bash
# Spawn fresh subagent untuk free up context
omoc_delegate(
  agent_id="omoc_oracle",
  task_description="Analyze architecture"
)
```

#### 3. Save State to Files

```bash
# Instead of keeping everything in context
write(file_path="analysis-results.md", content="...")
```

#### 4. Limit Tool Output

```bash
# ❌ BAD: Read entire large file
read(file_path="huge-log.txt")

# ✅ GOOD: Read with limit
read(file_path="huge-log.txt", limit=100)

# ✅ GOOD: Filter first
exec(command="grep ERROR huge-log.txt | head -50")
```

#### 5. Clean Up Old Sessions

```bash
# Kill sessions yang tidak perlu
/sessions kill <session_id>
```

### Token Budget by Agent Type

| Agent | Typical Budget | Use Case |
|-------|----------------|----------|
| **quick** | 10K tokens | Simple lookups |
| **deep** | 50K tokens | Analysis |
| **oracle** | 100K tokens | Complex debugging |
| **ultrabrain** | 200K+ tokens | Hardest problems |

---

## Best Practices

### 1. Session Hygiene

✅ **DO:**
- Kill sessions setelah selesai
- Monitor active sessions dengan `/subagents`
- Use labels untuk easy identification
- Checkpoint long-running tasks

❌ **DON'T:**
- Leave idle sessions running
- Spawn unlimited subagents
- Forget to clean up after errors

### 2. Context Management

✅ **DO:**
- Save important state to files
- Use checkpoints for recovery
- Split large tasks into subtasks
- Limit tool output size

❌ **DON'T:**
- Keep everything in session memory
- Read entire large files
- Accumulate unnecessary context

### 3. Thread Usage

✅ **DO:**
- Use threads for iterative work
- Close threads when done
- Provide clear context in each turn

❌ **DON'T:**
- Use threads for one-shot tasks
- Keep threads open indefinitely
- Assume thread remembers everything

### 4. Error Recovery

✅ **DO:**
- Checkpoint before risky operations
- Save state frequently
- Document what went wrong
- Retry with adjusted approach

❌ **DON'T:**
- Retry same approach repeatedly
- Lose progress due to no checkpoints
- Give up after first failure

### 5. Monitoring

✅ **DO:**
- Check `/subagents` regularly
- Monitor token usage
- Review session logs
- Track progress in notepad

❌ **DON'T:**
- Assume sessions are running fine
- Ignore token budget warnings
- Forget about background sessions

---

## Advanced Patterns

### Pattern 1: Parallel Execution

```bash
# Spawn multiple independent subagents
omoc_delegate(agent_id="omoc_explore", task_description="Find auth code")
omoc_delegate(agent_id="omoc_librarian", task_description="Find auth docs")
omoc_delegate(agent_id="omoc_oracle", task_description="Analyze security")

# Wait for all to complete
sessions_yield()
```

### Pattern 2: Sequential Pipeline

```bash
# Step 1: Explore
omoc_delegate(agent_id="omoc_explore", task_description="Find bug location")
sessions_yield()

# Step 2: Analyze (uses results from step 1)
omoc_delegate(agent_id="omoc_oracle", task_description="Debug the issue")
sessions_yield()

# Step 3: Fix (uses results from step 2)
omo_delegate(task="Implement the fix")
```

### Pattern 3: Iterative Refinement

```bash
# Initial implementation
omo_delegate(task="Implement feature X", thread=true)

# Review and refine (same thread)
# [provide feedback]

# Continue iteration until satisfied
```

### Pattern 4: Checkpoint & Resume

```bash
# Long task with checkpoints
omoc_checkpoint(action="save", task="migration", step="backup_complete")
# ... do risky operation ...
omoc_checkpoint(action="save", task="migration", step="migration_complete")

# If something fails:
omoc_checkpoint(action="load")  # Resume from last checkpoint
```

---

## Troubleshooting Sessions

### Session Not Responding

**Symptoms**: Subagent tidak memberikan output

**Diagnosis**:
```bash
/subagents  # Check if still running
/sessions info <session_id>  # Check details
```

**Solutions**:
1. Wait (might still be processing)
2. Poll for progress: `process(action="poll", sessionId="...")`
3. Kill and restart: `/sessions kill <session_id>`

### Session Failed

**Symptoms**: Session status = failed

**Diagnosis**:
```bash
/sessions info <session_id>  # Check error message
```

**Solutions**:
1. Read error message carefully
2. Check [Common Errors](../troubleshooting/common-errors.md)
3. Retry with adjusted parameters
4. Escalate to more powerful agent

### Context Budget Exceeded

**Symptoms**: `[compacted: ...]` messages

**Solutions**:
1. Save state to files
2. Spawn fresh subagent
3. Split task into smaller pieces
4. Use checkpoints

**See**: [Token Budget Management](#token-budget-management)

---

## 📚 Lihat Juga

- [Core Concepts](../02-core-concepts.md)
- [Basic Delegation](../03-basic-delegation.md)
- [Common Errors](../troubleshooting/common-errors.md)
- [FAQ](../troubleshooting/faq.md)
- [Best Practices](../05-best-practices.md)

---

**💡 Pro Tip**: Master session management = Master OMOC! 🎯
