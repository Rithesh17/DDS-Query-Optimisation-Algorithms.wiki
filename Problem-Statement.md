# Query Optimisation

Consider a database _**D**_ which is a set of relations {_**R<sub>1</sub>**_, _**R<sub>2</sub>**_, ..., _**R<sub>m</sub>**_}, each relation defined on a set of attributes. Also consider that we have a set of queries _Q_ = {Q<sub>1</sub>, Q<sub>2</sub>, ..., Q<sub>n</sub>} to be processed on the database _**D**_.  
  
We define **access plan** for a query Q<sub>i</sub> as a sequence of tasks (basic operations) that produces the answer to Q<sub>i</sub>.  
  
For example, consider _**D**_ = {**EMP**(name, dept_name), **DEPT**(dept_name, floor_no)} and _Q<sub>1</sub>_ = retrieve names of all the employees who work on the first floor, i.e.,  
_Q<sub>1</sub>_ = retrieve(**EMP**.name) where **DEPT**.floor_no = 1 and **DEPT**.dept_name = **EMP**.dept_name  
Then one of the action plans for _Q<sub>1</sub>_ would be: _P_ = {T<sub>1</sub>, T<sub>2</sub>, T<sub>3</sub>} where  T<sub>1</sub> = **DEPT** where floor_no = 1  
T<sub>2</sub> = **EMP** join T<sub>1</sub> on dept_name  
T<sub>3</sub> = T<sub>2</sub>[name]  
  
We can notice that there could be many access paths for a given query, and that given a set of queries processing the same database, there could be a few basic operations that are present in many access plans (identical tasks in a few access plans).  
  
Each of the tasks (basic operations) have a cost associated to them (based on CPU and I/O costs for those tasks). The main aim of the problem is to minimise the total cost of processing all the queries on the database.

For a set of queries _Q_ = {Q<sub>1</sub>, Q<sub>2</sub>, ..., Q<sub>n</sub>}, a _locally optimal plan_ for each query Q<sub>i</sub> would be that access plan that would minimise the cost of Q<sub>i</sub>. A _globally optimal plan_ for the set _Q_ would be a set of all the access plans _P_ = {_P<sub>1</sub>_, _P<sub>2</sub>_, ..., _P<sub>n</sub>_} with  total minimum cost.  
**Note:** Due to the presence of identical tasks between access plans of different queries, the globally optimum plan need not always be the union of locally optimum plans.

## Formal definition of the problem
Given a database _**D**_, a set of queries _Q_ = {Q<sub>1</sub>, Q<sub>2</sub>, ..., Q<sub>n</sub>} to be processed on the database _**D**_ and a set _**P**_ = {_**P<sub>1</sub>**_, _**P<sub>2</sub>**_, ..., _**P<sub>n</sub>**_} where each _**P<sub>i</sub>**_ = {_P<sub>i1</sub>_, _P<sub>i2</sub>_, ..., _P<sub>ik</sub>_} is a set of all possible action plans for query Q<sub>i</sub> (1 <= i <= n),  
  
Find a global access plan **GP** by selecting one access plan from each _**P<sub>i</sub>**_ such that the cost of the **GP** is minimal.