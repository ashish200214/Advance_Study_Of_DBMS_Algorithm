### Adaptive Query Processing
It is a technique in which a database system dynamically modifies the query execution plan during execution based on the actual runtime information.

### Normally in static query processing :
Query -> Optimizer -> Execution plan -> Execute

Optimizer decide the execution plan using estimates such as :
1. no. of rows
2. available memory
3. cost of operation , etc.
before executing the query.
and based on that execution plan the query will be executed.



For ex. 
Suppose the database estimates : 
Table A -> 1000 rows.

but during execution it discovers :
Table A -> 100000 rows.

The original execution plan is inefficient.
Here adaptive query processing allows a database to change the execution plan.

Ex.
SELECT * 
FROM STUDENT S 
JOIN Department D
on S. dept_id=D.dept_id

Suppose database initially chooses :
```
Nested Loop Join 

```
because it estimated that Student table contains only few no. of rows.
but while executing it discovers Student table is actually very large.

So adaptive query processing will change the execution plan from nested loop join to hash join.

## Eddy Query Processing
Eddy query processing is an adaptive query processing technique in which a component called eddy routes tuples through query operators during query execution.

For ex.
Suppose we have three tables
e
```
Customer
Order
Product
```

And now we write the query to get the customer name who purchased mobile.
```
Product

Eddy 

Filter: Mobile

Orders

Eddy

Customers

Result

```
**Like if eddy encounter product = mobile then first it will filter out and send further for processing.**

**but if eddy encounters product = shoes it will not consider such tuple for further processing.**


### Key Concept of Eddy

1. Dynamic Routing
	Eddy can route each tuple dynamically and send it to the appropriate operator.
```
Tuple
  ↓
Eddy
  ↓
Operator 1 / Operator 2 / Operator 3
```

2. Tuple-by-Tuple Processing
	Eddy handles each tuple separately.
```
Tuple A → Eddy → Filter → Join

Tuple B → Eddy → Join → Filter
```

3. Operator Selection 
	Eddy decides which operator will be executed next.

4. Runtime Adaption
	While executing query actual information of the system will get.
	For ex.
	Expected :
		join 1 -> fast
	 Actually :
		join 1-> slow
	so eddy can change the route based on the runtime situation.

5. No fixed operator order
	  In traditional query processing which operator will be executed is decided before execution of the query.
	  But Eddy can change the operator at a runtime.
	
 6. Feedback / Runtime Information
     Eddy uses information which is gathered during runtime.
     ex. 
     1. which operator is faster ?
     2. which operator is slow ?
     3. how many tuples are processed
     4. how many tuples are filtered ?


![[Pasted image 20260818144257.png]]

### How eddy allows flexibility through rivers
River -> River is basically a stream or path through which tuples move between operators.

Eddy provides flexibility through "rivers" because it can dynamically change the order in which tuple flow through query operator during execution.



## Properties of Query processing algorithms

### 1. Reorderability of plans & synchronization barriers
Reorderability means whether the oprators in a query plan can be rearranged into a different order without changing the final result.

A synchronization barrier is a point where processing must wait unit some required work is completed before continuing.

```
Scan
 ↓
Sort  ← Synchronization barrier
 ↓
Join
```

> **Reorderability tells us what can be rearranged, while synchronization barriers tell us where execution must wait.**

## Moments of symmetry, Physical Properties, predicates and commutativity

1. Moments of symmetry
    A moment of symmetry is a point during execution where different execution orders produces equivalent results.

2. Physical properties
	Physical properties describes how data is physically represented or organized during execution.
	**Simple meaning:** The physical organization of intermediate data can affect which execution plan is best.

3. Predicates
	 A predicate is a condition used to filter the data.
	 Example:

```
WHERE age > 20
```

Here:

```
age > 20
```

is the predicate.

4. commutativity
    Two operations are commutative if changing their order produces same result.
    Ex.
```
Filter A -> Filter B
```

can generally become:
```
Filter B -> Filter A
```

3. join algorithm and reordering
   Joins are particularly important because different join algorithms have different performance characteristics.
4. Choose different join methods/order to improve performance.


### Adaptive query processing in web-based data
**Adaptive Query Processing (AQP)** is a technique in which the query execution plan can **change dynamically during query execution** based on the information collected at runtime.

In **web-based data**, this is useful because web data is often:

- Large in size
- Continuously changing
- Distributed across different sources
- Unpredictable in structure and availability
- Different in response time

Ex.
Supose we want to search web data from three sources :

```
Web source 1-> products
Web source 2 -> reviews
Web source 3 -> prices

```

Initially, system may execute
e
```
products

reviews

prices
```

but during execution, it discovers that the price source is very fast and reviews source is very slow.
so it can change the execution order 

```

products

prices

reviews
```
### Why AQP is useful for web data

**1. Changing data**  
Web data changes frequently, so a plan decided beforehand may become inefficient.

**2. Variable response time**  
Different web sources may respond at different speeds.

**3. Data source failures**  
If one web source becomes unavailable, the system can adapt its execution strategy.

**4. Unknown data characteristics**  
The system may not know beforehand how many records a web source will return.

**5. Dynamic optimization**  
The system uses runtime feedback to choose a better execution path.