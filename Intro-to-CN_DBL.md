# Welcome
Thanks for using CNDBL, the following are the basics of using the program. Sticking to common sense is all that is needed to utilize the useful functions and for that reason, A lot of errors can be avoided simply by thinking about what one is doing.

## Function Usage
The CNDBL the source code are always one of three types:
1. Core Function
These are the heart of CNDBL capabilities and are called by a user for everything from database creation to inputting information to a file. All of the core function can be found in the wiki.

2. Secondary Function
Although these can serve important roles, they are designed as small functions to outsource tasks off a core function. Most of these are specialized to helping a function to such a degree that their use case is limited and for this reason, secondary functions are not included in the user guide as callable functions.

3. Tool Functions
Small console programs launched with a single function. This allows remote access and data analysis through a fast method.

## Functions
All of the current functions will be listed here. Any other not listed are not made for use by a user but instead secondary functions to accomplish important specific tasks.

### 🔻program_info()
Print to the console the program information.

🔁RETURNS: None

### 🔻setup()
Print setup information to the console screen.

🔁RETURNS: None

### 🔻refresh_database_structures()
All database structures defined in the setup will be created if they do not already exist.

🔁RETURNS: None

### 🔻input_one(db_name, table, insert_tuple)
input one tuple into a database table, tuple should contain an input for every variable in the database table.
EXAMPLE: if inputting into a table with variables 'e1|e2|e3|e4' the tuple would be (str, str, str, str).

🔁RETURNS: boolean

### 🔻input_mult(db_name, table, list_of_tuples)
insert a list of tuples into a database table. Tuples should contain an input for every variable in the database table.
EXAMPLE: if inputting into a table with variables '|e1|e2|e3|e4|' the tuple would be (str, str, str, str). After constructing all tuples, simply put them into a list like so: [(),(),()] and pass to the function.

🔁RETURNS: boolean

### 🔻db_pathfinder(database_name)
return the path to a database if it exists.  the database name returned is the name with '.db' attached. like: example > example.db.
the function will work without '.db' at the end of the database_name.

🔁RETURNS: database_name, database_path

### 🔻find_database_structure(database_name, table_name)
Return all database, tables, variables, and their data types in the form of a nested list.

🔁RETURNS: structure_string

### 🔻generate_db_visualizer()
Return a printable variable showing a flow chart of all programmed databases, their tables, variables, and data types.

🔁RETURNS: boolean, printable_string

### 🔻poke_dbs(database_name, table)
Search for a all databases, tables in a database, or variable-type sets in a table by leaving the table, or table and database_name variables in the function call as an empty string.

🔁RETURNS: boolean, results

### 🔻poke_dbs_ui()
Call a terminal based tool which enables easy searching without repeated function calls. Also provides additional information regarding table variables.

🔁RETURNS: None

### 🔻database_terminal(database_name)
Call a terminal based tool which allows the entering of SQL commands individually or in succession using a command queue. Other uses are for fetching and exporting database information without writing and running code.

🔁RETURNS: None

### 🔻terminal_manager()
Call a terminal based tool which allows opening and closing database SQL terminals in all the CNDBL databases with a UI. a database selector menu for database_terminal().

🔁RETURNS: None

