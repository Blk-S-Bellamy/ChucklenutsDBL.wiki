# Welcome
Thanks for using CNDBL, the following are the basics of using the program. Sticking to common sense is all that is needed to utilize the useful functions and for that reason, A lot of errors can be avoided simply by thinking about what one is doing.

## Function Types
The CNDBL source code functions are always one of three types:

1. **Core Function**
These are the heart of CNDBL capabilities and are called by a user for everything from database creation to inputting information to a file. All of the core function can be found in the wiki.

2. __**Secondary Function**__
Although these can serve important roles, they are designed as small functions to outsource tasks off a core function. Most of these are specialized to helping a function to such a degree that their use case is limited and for this reason, secondary functions are not included in the user guide as callable functions.

3. __**Tool Functions**__
Small console programs launched with a single function. This allows remote access and data analysis through a fast, efficient method. Tools use core functions to operate but provide a UI with which to use them.

## __Functions__
All of the current functions will be listed here. Any other not listed are not made for use by a user but instead secondary functions to accomplish important specific tasks.
```python
# when using CN_DBL as an import, it is advisable to redefine the library as something simple. like so:

cn = cndbl

```


### 🔻program_info
Print to the CN_DBL the program information to the console/terminal

EXAMPLE:
```python
program_info()
```
🔠SYNTAX:` program_info()`

🔁RETURNS:` None`

### 🔻setup
Print setup information to the console screen.

EXAMPLE:
```python
setup()
```
🔠SYNTAX:` setup()`

🔁RETURNS:` None`

### 🔻refresh_database_structures
All database structures defined in the setup will be created if they do not already exist.

EXAMPLE:
```python
refresh_database_structures()
```
🔠SYNTAX:` refresh_database_structures()`

🔁RETURNS:` None`

### 🔻input_one
input one tuple into a database table, tuple should contain an input for every variable in the database table.
EXAMPLE: if inputting into a table with variables 'e1|e2|e3|e4' the tuple would be (str, str, str, str).

EXAMPLE:
```python
# a database named general has been created with a table called tdata. 
# the variables in tdata are, `|name, TEXT|place, TEXT|timestamp, REAL|`

tuple_ = ('bob', 'US', 1670650011)

insert_one('general', 'tdata', tuple_)
```
TABLE:
|(rowid)|name|place|timestamp|
| --- | --- | --- | --- |
|0|bob|US|1670650011|
|1||||

🔠SYNTAX:` input_one(db_name, table, insert_tuple) `

🔁RETURNS:` boolean`

### 🔻input_mult
insert a list of tuples into a database table. Tuples should contain an input for every variable in the database table. if inputting into a table with variables '|v1|v2|v3|v4|' the tuple would be (str, str, str, str). After constructing all tuples, simply put them into a list like so: [(),(),()] and pass to the function.

EXAMPLE: 
```python
# a database named general has been created with a table called tdata. 
# the variables in tdata are, `|name, TEXT|place, TEXT|timestamp, REAL|`

tuple_list = [('bob', 'US', 1670650011), ('steve', 'UK', 1670650011)]

insert_mult('database_name', 'table', tuple_list)
```

TABLE:
|(rowid)|name|place|timestamp|
| --- | --- | --- | --- |
|0|bob|US|1670650011|
|1|steve|UK|1670650011|
|2||||

🔠SYNTAX:` input_mult(db_name, table, list_of_tuples)`

🔁RETURNS:` boolean`

### 🔻db_pathfinder
return the path to a database if it exists.  the database name returned is the name with '.db' attached. like: example > example.db.
the function will work without '.db' at the end of the database_name.

🔠SYNTAX:` db_pathfinder(database_name)`

🔁RETURNS:` database_name, database_path`

### 🔻find_database_structure
Return all database, tables, variables, and their data types in the form of a nested list.

🔠SYNTAX:` find_database_structure(database_name, table_name)`

🔁RETURNS:` structure_string`

### 🔻generate_db_visualizer
Return a printable variable showing a flow chart of all programmed databases, their tables, variables, and data types.

🔠SYNTAX:` generate_db_visualizer()`

🔁RETURNS:` boolean, printable_string`

### 🔻poke_dbs
Search for a all databases, tables in a database, or variable-type sets in a table by leaving the table, or table and database_name variables in the function call as an empty string.

🔠SYNTAX:` poke_dbs(database_name, table)`

🔁RETURNS:` boolean, results`

### 🔻poke_dbs_ui
Call a terminal based tool which enables easy searching without repeated function calls. Also provides additional information regarding table variables.

🔠SYNTAX:` poke_dbs_ui()`

🔁RETURNS:` None`

### 🔻database_terminal
Call a terminal based tool which allows the entering of SQL commands individually or in succession using a command queue. Other uses are for fetching and exporting database information without writing and running code.

🔠SYNTAX:` database_terminal(database_name)`

🔁RETURNS:` None`

### 🔻terminal_manager
Call a terminal based tool which allows opening and closing database SQL terminals in all the CNDBL databases with a UI. a database selector menu for database_terminal().

🔠SYNTAX:` terminal_manager()`

🔁RETURNS:` None`

