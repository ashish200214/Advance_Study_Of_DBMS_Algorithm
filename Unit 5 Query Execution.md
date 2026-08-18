### What is Query Execution ?
Process of executing the SQL query provided by the user and returning the required result this process is called query execution.

Query Evaluation steps :
![[Pasted image 20260817142937.png]]

1. Parse & Rewrite Query
	It will check the syntax of the SQL, whether table and columns mentioned in the query exists or not.
	 It can rewrite the query to more efficient way.
 
 2. Select Logical Plan 
	 1. In these step, DBMS understand which logical operations have to perform.
	Ex. SELECT name
	    From Employee
	    where salary > 50000;
    Logical plan 

   Projection (name)
          ↓
 Selection (salary > 50000)
          ↓
      Employee


3. Select Physical Plan 
    DBMS decide which method will be used to decide the logical operation efficiently.
	उदा. `Employee` table मधून `salary > 50000` शोधण्यासाठी:

- Full Table Scan करायचा?
- Index Scan करायचा?

जर `salary` वर index असेल तर:
Index Scan
    ↓
salary > 50000
    ↓
Projection

👉 **Logical plan = What to do**  
👉 **Physical plan = How to do it**


4. Query Execution
	In query execution actual physical plan will be executed to get the result.
		DBMS :
		- Disk मधून required data वाचतो
- Scan/Index वापरतो
- Selection करतो
- Join/Sort इत्यादी operations करतो
- Final result तयार करतो

4. Disk 
	At time of query execution required data from the data disk into memory.

### Physical Query Plan 
Logical plan decides what logical opeartions we have to perform.
Physical plan decides which algorithms / operator are used to perform the logical operation.

**Physical query plan operators**
1. Table scan / sequential scan
2. Index scan
3. selection /filter
4. Projection (selecting only required columns)
5. Sort ( sort the columns )
6. Join Operator ( two or more tables are combined to fetch data from it based on common attribute)
	1. Nested Loop join
	2. hash Join
	3. sort- merge join.
7. Aggregation (SUM, COUNT, MIN, MAX, AVG)

# One-pass algorithms for Database Operations
The one-pass algorithm is a database processing technique which is used when entire relation (table) fits into main memory. It requires only one pass over the data to compute the result.

### Classification Of operator.
1. Tuple at a time, Unary Operator :
	Operators that do not require the whole relation into the main memory 
	Ex. Selection, Projection

2. Full Relation, unary operator :
		Operator which requires entire relation into the main memory.
		Ex. Aggregation, removing duplicates 
3. Full Relation, binary Operator :
		Operator which requires at least one of the relation into the main memory.
		Ex. two or more tables involved which performing join operations, union, etc.

### Nested Loop Join
Nested loop join is an algorithm which is used to combine two relations based on a join condition.
In nested loop join, every tuple in the outer relation, scans all the tuples in inner relation to find the match.

Basic Algorithm :
for each tuple r in Relation R:
	for each tuple s in Relation S:
			if r and s match found
					output(r,s)


### Iterator Loop Join  (Optimized version of Nested Loop Join)
> **Iterator-Based Nested Loop Join is a join algorithm in which the outer and inner relations are accessed through iterators, which provide tuples one at a time. For each tuple from the outer relation, the inner iterator produces tuples one by one, and they are compared to find matching tuples.**

### Easy to memorize:

> **Outer iterator gives one tuple → Inner iterator gives tuples one by one → Compare → Repeat for the next outer tuple.**


## Two pass algorithms based on sorting
It is used to join and merge large relation using limited memory.
It works in two main phases and it is often used when the relation is too large to handle in one pass.

Pass 1: Create Sorted Runs
entire relations are divided into multiple runs that can fit into main memory.
one by one runs are sorted.

Pass 2: Merge Runs
Finally It merge into one single file in merge phase.

So for your exam, remember:

> **Pass 1 = Sort**  
> **Pass 2 = Merge + perform the join**


## Buffer Management
Buffer is a temporary area in the main memory which holds the data that being transferred between **disk and memory.**
Ex. 
```
Disk -> Buffer (RAM) -> Database Operations

```

Why we need Buffer management ?
The main reason is disk is much slower than RAM. If any data required by the database and if it  keeps reading from the disk again and again, the operation become slow.

So database tries to keep frequently needed pages in RAM and reuse them.

### What does Buffer Management do ?
Buffer management is responsible for managing these buffers in RAM.
It decides things like :
Which disk page should be brought into RAM ?
where should that page be placed into the buffer ?
If the buffer is full, which page should be removed ?
when should a modified page be written back to disk ?

## Parallel Algorithm
In parallel algorithm, large database tasks are divided into smaller one and given to the different processor/thread so that they can work at a same time.

Instead of:

**One processor → does the whole work → finishes**

we do:

**Multiple processors → do different parts simultaneously → combine the results**

**Why is parallel processing useful in DBMS**
Database Operations can involved huge amount of data, so they can take a lot of time.
For ex. suppose a table has 10 million records and we want to perform a selection:

with one processor:
```
Processor
   ↓
Process all 10 million records
   ↓
Result

```

with parallel processing, we can divide the records:
```
             10 million records
                    ↓
        ┌───────────┼───────────┐
        ↓           ↓           ↓
    Processor 1  Processor 2  Processor 3
    1–3.3 million 3.3–6.6 M   6.6–10 M
        ↓           ↓           ↓
       Result      Result      Result
        └───────────┼───────────┘
                    ↓
              Final Result
```

**Operation which uses parallel processing**
1. selection
2. projection
3. join

**Parallel algorithms divide a large relational database operation into smaller parts and execute those parts simultaneously using multiple processors or threads, thereby reducing execution time.**
### Types of parallel machine classification 
### 1. Shared Memory
In shared memory, all processors can directly access one common memory.
```
             SHARED MEMORY
        ┌─────────────────────┐
        │     Common RAM      │
        └─────────────────────┘
             ↑    ↑    ↑
             │    │    │
            P1   P2   P3
```

### 2. Shared Disk
In shared disk, each processor have its own private memory.
but all the processor can access the same disks.

| Feature                             | Shared Memory                      | Shared Disk               |
| ----------------------------------- | ---------------------------------- | ------------------------- |
| Processor memory                    | Common/shared                      | Private to each processor |
| Disk                                | Usually associated with processors | Shared                    |
| Can P1 directly access P2's memory? | **Yes**                            | **No**                    |
| Can P1 access a disk used by P2?    | Depends on architecture            | **Yes**                   |
| Main thing shared                   | **Memory**                         | **Disk**                  |
