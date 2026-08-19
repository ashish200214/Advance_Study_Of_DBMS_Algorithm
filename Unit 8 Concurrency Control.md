Absolutely. This screenshot is **Unit 08: Concurrency Control** in DBMS. There are **8 main topics**. I’ll explain each in **simple exam-oriented language**, with examples and important points you can write in an answer.

## First: What is Concurrency Control?

**Concurrency control** means managing multiple transactions running at the same time so that the database remains **correct and consistent**.

### Simple example

Suppose your bank account has ₹10,000.

Two transactions execute at the same time:

```text
T1: Withdraw ₹3,000
T2: Withdraw ₹5,000
```

If both transactions read ₹10,000 before either updates it, they may produce an incorrect result.

Concurrency control prevents such problems.

### Main goals

- Maintain **database consistency**
    
- Ensure **serializability**
    
- Prevent problems such as:
    
    - Lost Update
        
    - Dirty Read
        
    - Unrepeatable Read
        
    - Incorrect data
        

---

# 1. Enforcing Serializability by Locks

### What is a lock?

A **lock** is a mechanism used to control access to a database item.

Before a transaction reads or writes data, it may need to obtain a lock.

There are mainly two basic locks:

### Shared Lock (S-lock)

Used for **reading**.

```text
T1 → S-lock(A) → Read(A)
```

Multiple transactions can have a shared lock on the same item because multiple transactions can read simultaneously.

```text
T1 → S-lock(A) → Read(A)
T2 → S-lock(A) → Read(A)
```

Both are allowed.

### Exclusive Lock (X-lock)

Used for **writing**.

```text
T1 → X-lock(A) → Write(A)
```

Only one transaction can have an exclusive lock on an item.

---

### Example

Suppose:

```text
A = ₹10,000
```

Transaction T1 wants to withdraw ₹2,000.

```text
T1:
X-lock(A)
A = A - 2000
Unlock(A)
```

While T1 has the X-lock, another transaction cannot modify A.

### Two-Phase Locking (2PL)

A very important exam topic.

A transaction has two phases:

```text
        TWO-PHASE LOCKING
              |
       ----------------
       |              |
 Growing Phase    Shrinking Phase
       |              |
 Acquire locks    Release locks
       |              |
       └──── No new locks ────
```

**Growing phase:** Transaction can acquire locks but cannot release them.

**Shrinking phase:** Transaction can release locks but cannot acquire new locks.

### Key point

> **2PL guarantees conflict serializability.**

---

# 2. Locking System with Several Lock Modes

Sometimes simple S-lock and X-lock are not enough.

A database may use different **lock modes**.

The most important ones are:

```text
S → Shared Lock → Read
X → Exclusive Lock → Write
```

### Compatibility

|Lock requested|Existing S|Existing X|
|---|--:|--:|
|S|✅ Allowed|❌ Not allowed|
|X|❌ Not allowed|❌ Not allowed|

### Example

```text
T1: S-lock(A)
T2: S-lock(A)
```

Allowed because both are only reading.

But:

```text
T1: S-lock(A)
T2: X-lock(A)
```

Not allowed because T2 wants to modify A.

---

### Intention Locks

When databases contain **hierarchies**, intention locks are useful.

Common types:

```text
IS → Intention Shared
IX → Intention Exclusive
SIX → Shared + Intention Exclusive
```

For example:

```text
Database
   ↓
Table
   ↓
Row
```

If T1 wants to lock a row exclusively, the DBMS can place intention locks on the higher-level objects.

```text
Database → IX
   ↓
Table    → IX
   ↓
Row      → X
```

This tells the DBMS:

> "I intend to take an exclusive lock on something below this level."

---

# 3. Architecture for a Locking Scheduler

This topic explains **how a DBMS actually manages locks**.

Think of it like a **traffic police system**.

Transactions are vehicles and the lock manager is the traffic police.

```text
Transaction
     ↓
Transaction Manager
     ↓
Lock Manager
     ↓
Lock Table
     ↓
Database
```

### Lock Manager

The **lock manager** is responsible for:

- Granting locks
    
- Checking whether a lock can be granted
    
- Maintaining the lock table
    
- Making transactions wait when necessary
    
- Releasing locks
    

### Example

T1 requests:

```text
X-lock(A)
```

Lock manager checks:

```text
Is A already locked?
       |
   ----------
   |        |
  No       Yes
   |        |
Grant     Wait
```

Suppose:

```text
T1 → X-lock(A)
T2 → X-lock(A)
```

Since T1 already has the X-lock:

```text
T2 → WAIT
```

After T1 releases the lock:

```text
T1 → Unlock(A)

T2 → X-lock(A)
```

So the locking scheduler controls the order in which transactions access data.

---

# 4. Managing Hierarchies of Database Elements

A database has a **hierarchy of data items**.

For example:

```text
Database
   |
   +---- Student Table
   |       |
   |       +---- Row 1
   |       +---- Row 2
   |
   +---- Course Table
           |
           +---- Row 1
           +---- Row 2
```

If we lock every row individually, it can become expensive.

So DBMS supports **multiple levels of locking**.

### Example

Suppose you want to update many rows in the Student table.

Instead of:

```text
X-lock(Row1)
X-lock(Row2)
X-lock(Row3)
X-lock(Row4)
...
```

you can lock the whole table:

```text
X-lock(Student Table)
```

Now other transactions know that the table is being modified.

### Why hierarchy?

It provides:

- Better performance
    
- Less lock-management overhead
    
- Flexibility
    

### Important concept: Intention Locks

At higher levels, intention locks tell the DBMS that lower-level locks are going to be taken.

Example:

```text
Database
   ↓
Table
   ↓
Row
```

If T1 wants:

```text
X-lock(Row 5)
```

it may use:

```text
Database → IX
Table    → IX
Row 5    → X
```

---

# 5. Concurrency Control by Timestamps

Instead of using locks, another technique is **timestamp ordering**.

Every transaction gets a unique timestamp when it starts.

For example:

```text
T1 → Timestamp = 10
T2 → Timestamp = 20
```

Therefore:

```text
T1 is older
T2 is younger
```

The DBMS uses timestamps to determine whether an operation is allowed.

### Each data item maintains:

```text
Read_TS(X)
Write_TS(X)
```

Where:

- **Read_TS(X)** = largest timestamp of a transaction that successfully read X
    
- **Write_TS(X)** = largest timestamp of a transaction that successfully wrote X
    

---

### Simple example

Suppose:

```text
T1 → TS = 10
T2 → TS = 20
```

T1 is older than T2.

If T2 writes some data first:

```text
T2 → Write(A)
```

and later T1 tries to write A:

```text
T1 → Write(A)
```

The DBMS checks timestamps.

Because T1 is older but is trying to perform an operation that conflicts with a newer transaction, the timestamp protocol may **reject/rollback T1** depending on the exact timestamp-ordering rule.

### Main idea

> Transactions are executed according to their timestamp order.

### Advantage

No deadlock because transactions **do not wait for locks**.

### Disadvantage

Transactions may be rolled back frequently.

---

# 6. Concurrency Control by Validation

This is also called:

> **Optimistic Concurrency Control**

The main idea is:

> "Assume conflicts are rare. Let transactions execute, then check for conflicts before committing."

There are usually **three phases**.

```text
       Validation-based Protocol
               |
      ---------------------
      |         |         |
   Read      Validation  Write
   Phase       Phase      Phase
```

### 1. Read Phase

Transaction reads data and performs calculations.

```text
T1:
Read(A)
Read(B)
Calculate
```

It does not immediately write the final values to the database.

### 2. Validation Phase

Before committing, the DBMS checks:

> Did this transaction conflict with another transaction?

If no conflict:

```text
Validation → SUCCESS
```

If conflict:

```text
Validation → FAILURE
             ↓
          Rollback
```

### 3. Write Phase

If validation succeeds:

```text
Temporary values
       ↓
Database
```

---

### Real-world example

Imagine two students editing the same Google-like document.

```text
T1 → reads document
T2 → reads document

T1 → makes changes
T2 → makes changes

T1 → validates → OK → writes

T2 → validates → Conflict detected → rollback/retry
```

### When useful?

Validation is useful when:

- Conflicts are rare
    
- Many transactions are reading
    
- Waiting for locks would be expensive
    

---

# 7. Database Recovery Management

This is one of the **most important topics**.

Recovery means:

> Restoring the database to a correct and consistent state after a failure.

Failures can occur because of:

```text
Power failure
System crash
Transaction failure
Disk failure
```

### Example

Suppose:

```text
A = ₹10,000
B = ₹5,000
```

Transaction T1 transfers ₹2,000 from A to B.

```text
T1:
A = A - 2000
B = B + 2000
```

Suppose the system crashes after:

```text
A = ₹8,000
B = ₹5,000
```

The transaction was incomplete.

The database is inconsistent.

Recovery management will undo the incomplete transaction.

```text
Before:
A = 10000
B = 5000

T1:
A = 8000
CRASH!

Recovery:
UNDO T1

After:
A = 10000
B = 5000
```

---

## Important Recovery Terms

### UNDO

Remove the changes made by an incomplete/failed transaction.

```text
T1 changes A
T1 fails
   ↓
UNDO
   ↓
Restore old value
```

### REDO

Repeat the changes of a committed transaction if those changes were not yet permanently stored.

```text
T1 commits
System crashes
   ↓
REDO T1
   ↓
Apply changes again
```

### Log

DBMS maintains a **log** to help with recovery.

Example:

```text
<T1, START>

<T1, A, 10000, 8000>

<T1, B, 5000, 7000>

<T1, COMMIT>
```

This tells the DBMS:

```text
Transaction = T1
Old A = 10000
New A = 8000

Old B = 5000
New B = 7000
```

---

# 8. Introduction

The first topic is basically the foundation of the entire unit.

### Why do we need concurrency control?

Suppose:

```text
Initial balance = ₹10,000
```

Two transactions run simultaneously:

```text
T1: Withdraw ₹2,000
T2: Withdraw ₹3,000
```

Ideally:

```text
Final balance = ₹5,000
```

But without proper concurrency control:

```text
T1 reads 10000
T2 reads 10000

T1 calculates 8000
T2 calculates 7000

T1 writes 8000
T2 writes 7000
```

Final result:

```text
₹7,000 ❌
```

T1's update has been lost.

This is called the **Lost Update Problem**.

Concurrency control prevents this type of problem.

---

# ⭐ Complete Unit in One Diagram

For exam revision, remember the unit like this:

```text
                 CONCURRENCY CONTROL
                         |
       -----------------------------------------
       |                    |                  |
    LOCKING             TIMESTAMP          VALIDATION
       |                    |                  |
       |                    |                  |
  --------------      Timestamp order     Optimistic
  |            |                             approach
Locks       2PL
  |
  ├── Shared Lock (S)
  ├── Exclusive Lock (X)
  └── Intention Locks
          |
          ↓
   Locking Scheduler
          |
          ↓
   Lock Hierarchy
```

And after concurrency control:

```text
Concurrency Control
        ↓
Database Recovery
        ↓
   Failure occurs
        ↓
   ---------------
   |             |
  UNDO          REDO
   |             |
Failed        Committed
transaction   transaction
```

---

# ⭐ Most Important Exam Points

If you're preparing for an exam, focus especially on these:

|Topic|What you should remember|
|---|---|
|Concurrency Control|Controls simultaneous transactions|
|Serializability|Ensures concurrent execution behaves like a serial schedule|
|S-Lock|Used for reading|
|X-Lock|Used for writing|
|2PL|Growing + Shrinking phase|
|Lock Manager|Grants/releases locks and manages waiting|
|Lock Hierarchy|Database → Table → Page → Row|
|Intention Locks|IS, IX, SIX|
|Timestamp Ordering|Uses transaction timestamps|
|Validation|Read → Validate → Write|
|Recovery|Restores database after failure|
|UNDO|Removes failed transaction's changes|
|REDO|Reapplies committed transaction's changes|
|Log|Records transaction operations for recovery|

### One-line memory trick

```text
LOCK → control access
TIMESTAMP → control order
VALIDATION → check conflicts
RECOVERY → fix failures
```

This gives you the **big picture of the whole Unit 08**.
