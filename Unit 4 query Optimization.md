
![[Pasted image 20260816234434.png]]
# Query Optimization

1. Parser and translator
		1. It checks the syntax of the query.
		2. It check whether table and column given in query is exist or not.
		3. Translator convert the query into relational algebra expression.
		Ex.  
		SELECT name
		FROM Student
		WHERE marks > 60;
	
	algebric expression : π name (σ marks > 60 (Student))
		 π (PROJECTION)-> selecting only required columns.
		 σ (SELECTION) -> required rows select.
		
2. relational algebra expression 
	1. It is mathematical representation of the query.
	2. How to identify the data from the database is represented by using relational algebra operation.
	3. - **Selection (σ)** → काही specific rows निवडणे
	- **Projection (π)** → काही specific columns निवडणे
	- **Join (⋈)** → दोन tables जोडणे
	- **Union (∪)** → दोन results एकत्र करणे
	- **Difference (−)** → एका result मधून दुसरा result वजा करणे
	-Ex. σ marks > 60 (Student)
3. Optimizer : It search efficient execution method to execute the query.
	  Ex. suppose I want to get the ID of the person whose id=4334 from 1 lakh record then we have two execution plan 
	1. search row by row. (time taking process)
	2. or use indexes to directly get result.
4. statistics about data : It will store all the statistical information for ex. 
	1. how many rows in table. 
	2. how many columns
	3. frequency of values.
	4. how many record will be selected for specific query.
		Ex. suppose in student table we have 1 lakh records but we required only rows of student whose city="pune" and 10 k records are present whose city is pune these all statistical information is provided to the optimizer to find best way.
5. execution plan :
	1. Execution plan decides how to fetch the data from the database, what are the steps required to complete the query.
	2. Student table
	        ↓
		marks > 60 filter
            ↓
	    name column select
            ↓
	     Result
6. Evaulation engine : It read the execution plan and perform operation such as selecting, join, projection etc.
**Optimizer = काय करायचे आणि कोणत्या पद्धतीने करायचे ते ठरवतो.**

**Evaluation Engine = ते प्रत्यक्षात करून दाखवतो.**

**Query**  
↓  
**Parser & Translator**  
↓  
**Relational Algebra Expression**  
↓  
**Optimizer** ← **Statistics about Data**  
↓  
**Execution Plan**  
↓  
**Evaluation Engine**  
↓  
**Actual Data**  
↓  
**Query Output**

## Query representation 
query representation means representing SQL query in an internal form so that DBMS can understand and process query easily.
1. relational algebra expression
	1.  It is mathematical representation of query.
	  Ex.
		SELECT name from Student WHERE course="BCA" ;
		relational algebra form : π name(σ course="BCA"(Student))
2. query tree
	Tree like representation of an SQL query in which 
	 1. leaf node : represents tables.
	 2. internal nodes : represnt operations like selection, projections, join, etc.
	 3. root node represent the final result.
	 4. it helps DBMS to understand and execute queries systematically.
3. query graph 
this helps in query optimization and execution.

π Name      (root node)
│ 
σ Course='BCA'         (internal node)
│
Student  (leaf node)


4. Query graph
    It is a graphical representation of an SQL query that shows :
     1. relations (tables)
     2. attributes
     3. conditions
     4. relationships between two tables.
    Components
	    1. relation / table : rectangle or circle
	    2. attribute : inside relation
	    3. join condition : line connecting circle
	    4. selection condition : attached to relation
	ex. SELECT name, courseName FROM Student, course where Student.CID = course.CID;


# Query Execution algorithms
![[Pasted image 20260817003431.png]]

1. **Sorting** 
	Arranging the data in specific order like ascending or descending order.
    
    **1. Internal sorting :**
	 If the entire file fits into RAM , then sorting is done in memory.
	**2. External Sorting :** 
		
	 If file is too large to fit into RAM that time we use external sorting.

	  ### External sorting is done by using Sort Merge strategy
	  This is divided into two phases :
	  2. sorting phase
		In sorting phase, First DBMS convert that large file into small files (called runs) and executes each runs in memory to perform internal sort and sort each runs.

	  3. merging phase
		Now each runs are sorted but it is not stored in one single file.
		In merging phase all the sorted runs combines into one single file.
		It merging phase first it will compare first element of the every run and then soo on .	


### Implementing the SELECT Operation
SELECT (represented by σ) Operation which performs the task of retrieving the desired records from the database.

Example : let's generate a query for selecting all the records of EMPNO 3276 from table EMP.
-> σ EMPNO='3276' (EMP)

Ex 2. 
retrieve all the records with DNO more than 4 from table DEPT
-> σ DNO>4 (EMP)

Ex 3. 
If you want to select all the records from table EMP where DNO field is 2, then it can be written as -> σ DNO=2 (EMP)


### Searching Methods used for select Operation
1. Linear search
	also called as brute force method.
      In linear search DBMS search every row to find the desired record. (not efficient)
2. Binary search
     In binary search, data is divided into two halves in each comparision. Data must be in sorted order.
3. Using primary index (Hash Key)
		In a primary index, the data file is divided into blocks, and an index entry is maintained for each block. Using the index, we can identify the appropriate block and then search for the desired record within that block.
     
 
### Implementing the JOIN Operation 
In join operation, It combines records from two or more tables based on a common attribute.

### Join Algorithm
1. Nested Loop JOIN
		In nested merge join, It takes first row from first table.
		 and compares with all other rows in second table.
2. Sort Merge JOIN :
	1. It sort the both tables in the join column.
	2. If match found it write in output result.
3. ** Hash Join: ** It creates a hash table on one of the tables using the join key. Then, it uses the join key from the second table to find matching rows in the hash table.

### Project Operation Implementation 
Project operation means selecting only required columns from the table.
In relational algebra it is represented as π (pi).

In project operation implementation if table have primary key then all the tuples or rows are in original relation. 
If primary key is not then table may contain the duplicate records.

> **If the primary key (or any key) is included in the PROJECT operation, the number of tuples remains the same as the original relation.**

कारण key unique असल्यामुळे duplicate tuples तयार होऊ शकत नाहीत.

### जर Primary Key project केला नाही:

> **If the primary key is not included in the PROJECT operation, duplicate tuples may be produced, and duplicate tuples are eliminated. Therefore, the number of tuples may decrease.**

### Set difference Implementation
In two tables, lets take R and S, the record which are present in R but not in S are considered as set difference implementation.

### 1. Sorting-based approach

दोन्ही relations sort करा:

R → Sort

S → Sort

नंतर दोन्ही relations एकत्र compare करा.

R = 101, 102, 103, 104

S =     102,     104

Comparison:

101 → S मध्ये नाही → OUTPUT

102 → S मध्ये आहे → IGNORE

103 → S मध्ये नाही → OUTPUT

104 → S मध्ये आहे → IGNORE

Final:

101

103


## 2. Hashing-based approach

समजा:

R − S

### Step 1

`S` relation च्या tuples ची **hash table** तयार करा.

S

 ↓

Hash Table

102 → Rahul

104 → Priya

### Step 2

आता `R` मधील प्रत्येक tuple hash table मध्ये search करा.

101 → S मध्ये नाही → OUTPUT

102 → S मध्ये आहे → IGNORE

103 → S मध्ये नाही → OUTPUT

104 → S मध्ये आहे → IGNORE

Result:

101, Amit

103, Sneha


### When Union compatibility
1. when the no. of attributes are same.
2. corresponding attribute must belong to same data type.
### Example

समजा दोन relations आहेत:

**Student**

|RollNo|Name|
|---|---|
|101|Amit|
|102|Rahul|

**Employee**

|EmpID|EmpName|
|---|---|
|201|Sneha|
|202|Priya|

आपण:

Student ∪ Employee

करू शकतो कारण:

1. दोन्ही tables मध्ये **2 attributes** आहेत.
2. Corresponding attributes चे data types same आहेत:
    - `RollNo` ↔ `EmpID` → **Integer**
    - `Name` ↔ `EmpName` → **String**

म्हणून हे **Union Compatible** आहेत.

### Aggerate operation implementation
Operation which works on multiple rows and return single result. 
Ex.
1. AVG() 
2. COUNT()
3. MAX()
4. MIN()
5. SUM()


### Heuristics
Instead of trying every possible execution plan, the DBMS follows some smart rules to quickly choose efficient execution plan.
1. It convert the query into internal representation query tree and query graph.
Imp rules :
2. before applying join, apply SELECT and PROJECT operation first to reduce the no. of records and the columns.


![[Pasted image 20260817022552.png]]

### Query tree execution plan
A query tree execution plan is a representation of how a database will execute a SQL query.
Ex.
SELECT name 
FROM Employee
WHERE department = "IT";

Simplified query tree
        SELECT name
           |
      WHERE department='IT'
           |
        Employee


### Semantic query Optimization
Semantic query optimization is a technique in which the **DBMS rewrites** the **SQL query into a more efficient form** by using 
1. semantic information
2. business rules
3. constraints
4. and relationships defined in the database.

Ex. Suppose we have a constraints
Employee.age >=18

and the query written by user :
SELECT name 
FROM Employee
WHERE age>=18

so it rewrite the query as :
select name from Employee; (because the age of the every employee is greater than or equal to 18)


### Multi Query Optimization
Muti-query optimization is the technique optimizes multiple queries together and identifies the common operations so that they can be executed once and their results can be shared.

Ex. Suppose we have two queries :
SELECT name
FROM Employee
where salary > 50000,

AND 
SELECT department
FROM Employee 
where salary > 50000.

	Here in both the QUERY where salary>50000 is common so instead of executing these query 2 times it will executes these query once by just adding name, department in the query.

SELECT name, department 
FROM Employee
WHERE salary > 50000;

### Advantages of Multi Query Optimization 
1. reduces duplicate work
2. reduce CPU usage
3. reduces I/O
4. reduce execution time
5. Overall system performance will be improved.

**MQO = Multiple Queries + Common Work + Share Result**.


### Classification of Operator
1. tuple at a time , unary operators :
	  Operators that do not require whole relation in the main memory. 
	1. Ex. Selection , Projection (doesn't require whole table in memory)/
2. Full Relation, unary Operators :
		Operators that require whole relation in main memory.
		 Ex. - **γ (Gamma) → Aggregation**
			- **δ (Delta) → Duplicate elimination** _(notation तुमच्या course/notes नुसार असू शकते)_
3. Full Relation, binary Operators :
		Here operation such as JOIN, SET operation requires both the table.
		while performing such operation at least one of the relation must be available in main memory for efficiency. 