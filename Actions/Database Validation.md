# Database Validation 

## Database

### initDBConnection


**Description**: This function will initialize the database connection



**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Database   |              |           |



### closeDBConnection


**Description**: This function will close the database connection

 

**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Database   |              |           |



### assertDBResult

**Description**: This function will assert if the SQL result contains a particular data in a specific column after the execution of a SQL select statement.

**Input Format** : @ExpectedValue

**Condition** : Name of the column in which result is expected

**Example:**

| ObjectName | Input              | Condition    |
|------------|--------------------|--------------|
| Database   | @value             | produceName  |
| Database	 | Sheet:Column       | produceName	 |  
| Database   | %dynamicVar%       | produceName  |



### executeSelectQuery

**Description**: This function will execute the given select query on the database

**Input Format** : @sqlQuery


**Example:**

| ObjectName | Input                            | Condition |
|------------|----------------------------------|-----------|
| Database   | @select * from public."Employee" |           |



### executeDMLQuery


**Description**:  This query will execute an SQL DML statement on the database and will commit the results back to the database

**Input Format** : @sqlQuer


**Example:**

| ObjectName | Input                                                     | Condition    |
|------------|-----------------------------------------------------------|--------------|
| Database   | @UPDATE public."Employee" SET "Age"=27 WHERE id = 123456; |              |
| Database	 | Sheet:Column                                              |          	|  
| Database   | %dynamicVar%                                              |              |


### storeDBValueinDataSheet


**Description**: This action will store the value of a specific cell(from specific row and column) from the result of an SQL select statement in the data sheet

**Input Format** : @DatasheetName:ColumnName , Condition : DatabaseColumnName,
ResultSetRowNumber


**Example:**

| ObjectName | Input          | Condition        |
|------------|----------------|------------------|
| Database   | @Table:Column  | productName, 1   |



### storeValueInVariable


**Description**: This action will store the value of a specific cell(from specific row and column) from the result of an SQL select statement in a user defined variable

**Input Format** : %variableName% , Condition : DatabaseColumnName,
ResultSetRowNumber


**Example:**

| ObjectName | Input        | Condition          |
|------------|--------------|--------------------|
| Database   | %var%        | productName, 1     |



### storeValueInGlobalVariable


**Description**: This action will store the value of a specific cell(from specific row and column) from the result of an SQL select statement in global variable

**Input Format** : %variableName% , Condition : DatabaseColumnName,
ResultSetRowNumber


**Example:**

| ObjectName | Input        | Condition       |
|------------|--------------|-----------------|
| Database   | %var%        | productName, 1  |



### storeResultInDataSheet


**Description**:  This action will store the result of an SQL select statement in the test data sheet in Cognizant Intelligent Test Scripter

**Input Format** : @sqlQuery , Condition : DatasheetName


**Example:**

| ObjectName | Input                            | Condition |
|------------|----------------------------------|-----------|
| Database   | select * from public."Employee"  | Datasheet |



### storeResultInVariable


**Description**: This action will store the result of an SQL select statement in a user defined variable. The select query in this case should return a single column, the query may return multiple rows. In case the query returns a single value, the value will be stored in the variable name given (for eg:- var), In case if the select query returns multiple rows, multiple variables will be created by adding indexes to the variable name given and the value will be stored in these variables(for eg:- var1, var2, var3.....)

**Input Format** : @sqlQuery , Condition : %VariableName% 


**Example:**

| ObjectName | Input                             | Condition |
|------------|-----------------------------------|-----------|
| Database   | select * from public."Employee"   | %var%     |
















