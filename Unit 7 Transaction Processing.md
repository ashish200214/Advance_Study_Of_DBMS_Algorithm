**What is transaction processing ?**
Transaction processing is a database feature in which multiple database operations are performed as a single logical unit. If any operation fails, the entire transaction is considered unsuccessful and the changes can be rolled back. Only when all operations are completed successfully is the transaction committed permanently to the database. Transaction processing ensures that the database remains consistent, correct, and reliable.

### Important Transaction operations
1. read(X) : Copy the value of the X data item from database into the transactions buffer/ memory.
	Ex.
	e
```
Database
   ↓
X=5000 Rs.
   ↓
read(X)
   ↓
Transaction Memory
X=5000 Rs.

```

2. write(X) : means copy the modified value of X from transactions memory back to the database.
```
Transaction Memory
X = 4000
   ↓
write(X)
   ↓
Database
X = 4000
```

3. begin_transaction
	It indicates the start of the transactions.
4. commit
	 Indicates that all operations were successful and the changes should be permanently saved.
5. rollback /abort
	If something fails, the transaction can be cancelled and its changes undone.

### State of transaction
```
              ┌──────────────┐
              │    Active    │
              └──────┬───────┘
                     ↓
              ┌──────────────┐
              │ Partially    │
              │  Committed   │
              └──────┬───────┘
                     ↓
              ┌──────────────┐
              │   Committed  │
              └──────────────┘

Active ──────→ Failed
                 ↓
              Aborted
              ↙    ↘
          Restart   Stop
```

1. Active state 
	Transaction is currently executing.
	The transaction performs operations such as :
```
read
write

```

2. Partially committed state 
	 when the transaction has completed its final operations, but the changes are not yet guaranteed to be permanently stored, it enters the partially committed state.
	> All operations are completed, but permanent commit is not yet guaranteed.
	
3. Committed state
	when the transaction successfully completes and the changes are permanently saved, it enters the committed state.
	> Transaction completed successfully and its changes are permanent.
	
4. failed state
	If a transaction cannot continue because of an error or failure, it enters the failed state.

### ACID Properties
1. Atomicity - "All or Nothing"
	Atomicity means a transaction is treated as single unit.
	either all operations will be completed or none of the are applied.
	Ex.
	Suppose A is send money to B, the amount is deducted from the A but not received in B due to some hardware failure then whatever changes made is rollbacked to its previous state.

2. Consistency - "valid state to valid state"
	Consistency means a transaction must take the database from one valid state to another valid state.
	Ex. 
	Before transaction 
```
A = 5000
B = 3000
```
A transfer 1000 to B.

after transaction
```
A = 4000
B = 4000
Total balance = 8000
```
total balance remains 8000.

3. Isolation - "Transactions don't interfere"
	Isolation means when multiple transactions execute at the same time, each transaction should behave as if it is executing independently.

4. Durability - "Permanent After Commit"
	Durability means once transaction is committed all the changes are permanently stored.

## Transaction processing architecture
```
Unit of Work
     ↓
Capture
     ↓
Order
     ↓
Execute
     ↓
Commit / Rollback
```

1. Unit of work
	A unit of work is a collection of database operations that together perform one logical task.
	 For example, transferring ₹1000:
```
Debit ₹1000 from A
Credit ₹1000 to B
```
These two operations together form **one unit of work**.

2. Capture
	capture means identifying and recording the operations/ actions that are part of the transaction.
```
Transaction T1

read(A)
write(A)
read(B)
write(B)
```
The system captures these operations so that they can be processed correctly.

  3. Order
	  order means determining the sequence in which the captured operations should be executed.
```
read(A)
   ↓
write(A)
   ↓
read(B)
   ↓
write(B)
```

4. Execute
	After determining the appropriate order, the database executes the operations.
```
Capture
   ↓
Order
   ↓
Execute
   ↓
Result
```

5. Commit /rollback
	if everything succeeds : changes become permanent.


## Advantages of transaction processing
### 1. **Fast Processing**

TPS मोठ्या प्रमाणात transactions **जलद आणि efficiently process** करते.

**Example:** Online shopping मध्ये हजारो orders एकाच वेळी process होऊ शकतात.

---

### 2. **Accuracy**

Transactions predefined rules नुसार process होत असल्यामुळे **errors कमी होतात**.

**Example:** Order मध्ये product price आणि quantity automatically calculate होतात.

---

### 3. **Data Consistency**

Transaction पूर्णपणे successful झाला तरच changes database मध्ये apply होतात. Failure झाल्यास **rollback** करता येतो.

> त्यामुळे database consistent राहतो.

---

### 4. **Reliability**

TPS **ACID properties** वापरते, त्यामुळे system reliable राहते.

Atomicity

Consistency

Isolation

Durability

---

### 5. **Concurrent Processing**

एकाच वेळी अनेक users transactions perform करू शकतात.

Customer 1 → Order

Customer 2 → Payment

Customer 3 → Order

Customer 4 → Inventory

System हे transactions properly manage करते.

---

### 6. **Data Security**

फक्त authorized users/processes ना transactions perform करण्याची permission दिली जाऊ शकते.

---

### 7. **Failure Recovery**

System failure झाल्यास TPS **rollback आणि recovery mechanisms** वापरून database ला consistent state मध्ये आणू शकते.

---

### 8. **Real-Time Information**

TPS मुळे database मधील information quickly update होते.


## Disadvantages of transaction processing
### 1. **High Cost**

TPS तयार करण्यासाठी आणि maintain करण्यासाठी **hardware, software आणि skilled people** लागतात, त्यामुळे cost जास्त असू शकतो.

### 2. **Complexity**

मोठ्या TPS मध्ये अनेक transactions एकाच वेळी चालतात, त्यामुळे system **complex** होतो.

### 3. **Security Risk**

जर system properly secure नसेल तर sensitive transaction data ला **unauthorized access** मिळू शकतो.

### 4. **System Failure Impact**

TPS वर organization heavily dependent असते. System down झाल्यास:

System Failure

      ↓

Transactions stop

      ↓

Business operations affected

### 5. **Maintenance Required**

System ला नियमितपणे **maintenance, updates आणि monitoring** करावी लागते.

### 6. **Data Overload**

मोठ्या प्रमाणात transactions मुळे database मध्ये **huge amount of data** जमा होतो. त्यामुळे storage आणि management ची गरज वाढते.

### 7. **Concurrency Problems**

एकाच वेळी अनेक transactions चालल्यामुळे **deadlock, conflicts किंवा consistency problems** होऊ शकतात. DBMS ला हे properly manage करावे लागते.

### 8. **Recovery Complexity**

Failure झाल्यानंतर मोठ्या प्रमाणातील transactions recover करणे **complex आणि time-consuming** असू शकते.

## Online transaction processing system (OLTP)
OLTP is a system used to process transaction immediately, as they occur, usually in real time.

For example, when you purchase something online:

e
```

Customer

   ↓

Place Order

   ↓

OLTP System

   ↓

Check Catalog

   ↓

Check Inventory

   ↓

Create Order

   ↓

Process Payment

   ↓

Update Database

   ↓

Order Confirmed
```
The transaction is processed **immediately**, rather than collecting transactions and processing them later.

## Key Characteristics of OLTP

### 1. **Real-Time Processing**

Transactions are processed immediately.

### 2. **High Transaction Volume**

It can handle a **large number of transactions**.

Example:

Thousands of customers

        ↓

Thousands of transactions

        ↓

OLTP System

### 3. **Short Transactions**

Transactions are usually small and complete quickly.

Examples:

- ATM withdrawal
- Online purchase
- Ticket booking
- Bank transfer

### 4. **High Concurrency**

Many users can perform transactions **at the same time**.

### 5. **Data Consistency**

OLTP maintains database consistency using **transaction management and ACID properties**.

### 6. **Quick Response**

Users expect the system to respond quickly after performing an operation.


## Schedule
A schedule is the order / sequence in which operations of multiple transactions are executed.

Suppose we have two transactions:
```
T1: Read(A) → Write(A)

T2: Read(A) → Write(A)
```
when both execute concurrently, the DBMS creates a schedule.
Ex. 
```

T1: R(A)
T2: R(A)
T1: W(A)
T2: W(A)
```
this is a schedule because it specifies the order in which operations from T1 and T2 occur.


### Types of schedule
A. Serial Schedule
In a serial schedule, one transaction completes completely before another transaction start.

B. Non- Serial Schedule
In a non-serial schedule, operations of different transactions are interleaved.

```
T1: R(A)
T2: R(B)
T1: W(A)
T2: W(B)
```
This can improve performance because transactions can execute concurrently.
But there is a risk of getting an **incorrect database state**.


### Serializability
Non-serial schedule whose result is equivalent to a serial schedule.

**Serializability means that a non-serial/concurrent schedule produces the same result as some serial schedule.**


### Easy example

Think of two people using an ATM/database:

T1 = Person A

T2 = Person B

**Serial:**
```

```

**Non-serial:**

```

A operation

B operation

A operation

B operation
```
**Serializable:**

Even though A and B's operations are mixed, the **final result is the same as if A and B had been processed one after another**.


## 🔥 Main Difference

|Serial Schedule|Serializable Schedule|
|---|---|
|Transactions execute one after another|Transactions may execute concurrently|
|No interleaving|Interleaving is allowed|
|Always serial|May be non-serial|
|Simple but less concurrency|Provides concurrency|
|Result is naturally consistent|Result must be equivalent to a serial schedule|

### Types of serialization
## 1. Conflict Serializability

A schedule is **conflict serializable** if it can be transformed into a **serial schedule by swapping non-conflicting operations**.

Two operations are said to **conflict** when:

- They belong to different transactions
- They operate on the same data item
- At least one of them is a `write`

### Example

T1: R(A) → W(A)

T2:       R(A) → W(A)

The operations on `A` may conflict.

We can use a **precedence graph** to check conflict serializability.

T1 ─────→ T2

If the graph has **no cycle**, the schedule is conflict serializable.

> **Simple meaning:** Check conflicting operations and see whether they can be reordered into a serial schedule.

## 2. View Serializability

A schedule is **view serializable** if it is **view equivalent to a serial schedule**.

**Condition of view equivalent**

1. Initial Read :
	An initial read of both schedules must be the same.
	suppose two schedule, s1 and s2.
In schedule s1, if a transaction t1 is reading the data item A, then in S2, transaction T1 should also read A.

```
┌───────────┬───────────┐        ┌───────────┬───────────┐
│    T1     │    T2     │        │    T1     │    T2     │
├───────────┼───────────┤        ├───────────┼───────────┤
│ Read(A)   │ Write(A)  │        │ Read(A)   │ Write(A)  │
└───────────┴───────────┘        └───────────┴───────────┘
   Schedule S1                       Schedule S2
```

2. Updated Read
	  In schedule S1, if Ti is reading A which is updated by Tj then in S2 also,  Ti should read A which is updated by Tj.
```
┌───────────┬───────────┬───────────┐        ┌───────────┬───────────┬───────────┐
│    T1     │    T2     │    T3     │        │    T1     │    T2     │    T3     │
├───────────┼───────────┼───────────┤        ├───────────┼───────────┼───────────┤
│ Write(A)  │           │           │        │ Write(A)  │           │           │
│           │ Write(A)  │           │        │           │ Write(A)  │           │
│           │           │ Read(A)   │        │           │           │ Read(A)   │
└───────────┴───────────┴───────────┘        └───────────┴───────────┴───────────┘
       Schedule S1                                Schedule S2
```

3. Final Write
	A final write must be the same between both the schedules. 
	 In schedule S1, if a transaction T1 updates A at last then in S2, final writes operation should also be done by T1.
```

┌───────────┬───────────┬───────────┐        ┌───────────┬───────────┬───────────┐
│    T1     │    T2     │    T3     │        │    T1     │    T2     │    T3     │
├───────────┼───────────┼───────────┤        ├───────────┼───────────┼───────────┤
│ Write(A)  │           │           │        │           │ Read(A)   │           │
│           │ Read(A)   │           │        │ Write(A)  │           │           │
│           │           │ Write(A)  │        │           │           │ Write(A)  │
└───────────┴───────────┴───────────┘        └───────────┴───────────┴───────────┘
       Schedule S1                                Schedule S2
       
```
If these relationships are the same as some serial schedule, the schedule is **view serializable**.

> **Simple meaning:** Check whether the transactions see the same values and produce the same final writes as a serial schedule.


| Conflict Serializability                                  | View Serializability                                          |
| --------------------------------------------------------- | ------------------------------------------------------------- |
| Based on **conflicting operations**                       | Based on **read/write relationships**                         |
| Uses **precedence graph**                                 | Uses **view equivalence**                                     |
| Easier to test                                            | More difficult to test                                        |
| More restrictive                                          | Less restrictive                                              |
| Every conflict-serializable schedule is view-serializable | Not every view-serializable schedule is conflict-serializable |


R(A) + W(A) → 🔴 Conflict
W(A) + R(A) → 🔴 Conflict
W(A) + W(A) → 🔴 Conflict

R(A) + R(A) → 🟢 Non-conflict

R(A) + W(B) → 🟢 Non-conflict
W(A) + W(B) → 🟢 Non-conflict

## Recoverability of schedule
Sometimes a transaction may not execute completely due to a software issue, system crash or hardware failure.
In that case, the failed transaction has to be rollback. But some other transaction may also have used value produced by the failed transaction. so we also have to rollback those transactions.

### Types of recoverability schedule
1. Irrecoverable 
	**Irrecoverable Schedule:** Suppose we have two transactions, T1 and T2. If T2 reads a value produced by T1, but **T2 commits before T1 commits**, then the schedule is called an **irrecoverable schedule**.
```
┌────────────────┬──────────────────┬────────────────┬──────────────────┬──────────────┐
│       T1       │ T1's buffer     │       T2       │ T2's buffer     │   Database   │
│                │      space      │                │      space      │              │
├────────────────┼──────────────────┼────────────────┼──────────────────┼──────────────┤
│ Read(A);       │ A = 6500        │                │                  │ A = 6500     │
│ A = A - 500;   │ A = 6000        │                │                  │ A = 6500     │
│ Write(A);      │ A = 6000        │                │                  │ A = 6000     │
│                │                  │ Read(A);       │ A = 6000        │ A = 6000     │
│                │                  │ A = A + 1000;  │ A = 7000        │ A = 6000     │
│                │                  │ Write(A);      │ A = 7000        │ A = 7000     │
│                │                  │ Commit;        │ A = 7000        │ A = 7000     │
│ Failure Point  │                  │                │                  │              │
│ Commit;        │                  │                │                  │              │
└────────────────┴──────────────────┴────────────────┴──────────────────┴──────────────┘
```

2. Recoverable with cascading rollback
	If **T2 reads a value written by T1**, then **T2 must commit only after T1 commits**. If T1 fails/aborts, T2 must also be rolled back because it used T1's uncommitted value. This is called **cascading rollback**.

## What is Deadlock ?
A **deadlock** in transaction processing is a situation where **two or more transactions are waiting indefinitely for each other to release resources (such as locks), so none of them can proceed**.

Suppose there are two transactions:

- **Transaction T1**
    - Locks Resource A
    - Tries to lock Resource B (but B is already locked by T2)
- **Transaction T2**
    - Locks Resource B
    - Tries to lock Resource A (but A is already locked by T1)
Now:

- T1 is waiting for T2 to release Resource B.
- T2 is waiting for T1 to release Resource A.

Since each transaction is waiting for the other, **neither can continue**, creating a deadlock.


## Deadlock resolution
These three techniques are used for **deadlock handling/prevention**. The main idea is to decide **which transaction should wait and which should be aborted** when a transaction requests a resource currently held by another transaction.

Assume:

```text
T1 = Older transaction
T2 = Younger transaction
```

Older means the transaction **started earlier**. Younger means it **started later**.

---

# 1. Timeout Technique

In the **timeout technique**, a transaction is allowed to wait for a lock only for a **limited amount of time**.

If it cannot obtain the required resource within that time, the DBMS assumes that the transaction may be involved in a deadlock and **aborts/rolls it back**.

### Example

```text
T1 → holds Resource A

T2 → requests Resource A
     ↓
   T2 waits
     ↓
   Timeout occurs
     ↓
   T2 is aborted
```

After aborting T2:

```text
T2 releases its locks
        ↓
T1 can continue
```

### Simple definition

**Timeout technique is a deadlock handling technique in which a transaction is aborted if it waits for a resource longer than a predefined time limit.**

### Advantage

- Simple to implement.
    
- Does not require maintaining a wait-for graph.
    

### Disadvantage

- A transaction may be aborted even when there is **no actual deadlock**.
    

---

# 2. Wait-Die Scheme

**Wait-Die** is a **timestamp-based deadlock prevention scheme**.

The important rule is:

> **Older transaction waits, younger transaction dies.**

Here, **die = abort/rollback**.

Suppose T1 is older and T2 is younger.

### Case 1: Older needs a resource held by younger

```text
T1 (Older) → needs Resource A
             Resource A is held by
T2 (Younger)

Result:
T1 WAITS
```

So:

```text
Older → Waits
Younger → continues
```

### Case 2: Younger needs a resource held by older

```text
T2 (Younger) → needs Resource A
               Resource A is held by
T1 (Older)

Result:
T2 DIES
```

So:

```text
Younger → Dies (aborts)
Older → continues
```

### Easy way to remember

```text
WAIT-DIE

Older  → WAIT
Younger → DIE
```

This matches your image:

```text
                    Wait-Die
                       |
        ┌──────────────┴──────────────┐
        ↓                             ↓
Older needs resource            Younger needs resource
held by Younger                  held by Older
        ↓                             ↓
Older WAITS                     Younger DIES
```

---

# 3. Wound-Wait Scheme

**Wound-Wait** is also a **timestamp-based deadlock prevention scheme**, but its rule is almost the opposite of Wait-Die.

The important rule is:

> **Older transaction wounds younger transaction; younger transaction waits for older transaction.**

Here, **wound = abort/rollback** the younger transaction.

### Case 1: Older needs a resource held by younger

```text
T1 (Older) → needs Resource A
             Resource A is held by
T2 (Younger)

Result:
T1 WOUNDS T2
```

Therefore:

```text
T2 → Dies/aborts
T1 → gets Resource A
```

### Case 2: Younger needs a resource held by older

```text
T2 (Younger) → needs Resource A
               Resource A is held by
T1 (Older)

Result:
T2 WAITS
```

Therefore:

```text
Younger → Waits
Older → continues
```

### Easy way to remember

```text
WOUND-WAIT

Older  → WOUND (Younger dies)
Younger → WAIT
```

This matches your image:

```text
                    Wound-Wait
                       |
        ┌──────────────┴──────────────┐
        ↓                             ↓
Older needs resource            Younger needs resource
held by Younger                  held by Older
        ↓                             ↓
Older WOUNDS                     Younger WAITS
Younger DIES
```

---

# Wait-Die vs Wound-Wait

|Situation|Wait-Die|Wound-Wait|
|---|---|---|
|Older needs resource held by Younger|**Older waits**|**Older wounds Younger**|
|Younger needs resource held by Older|**Younger dies**|**Younger waits**|
|Older transaction|Waits|Aborts younger transaction|
|Younger transaction|May be aborted|May have to wait|

### 🧠 Best trick to remember

```text
WAIT-DIE
Older  → WAIT
Younger → DIE
```

```text
WOUND-WAIT
Older  → WOUND
Younger → WAIT
```

So the key difference is:

**Wait-Die:** Older waits, Younger dies.  
**Wound-Wait:** Older wounds, Younger waits.