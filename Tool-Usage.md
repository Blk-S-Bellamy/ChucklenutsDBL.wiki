# Functions
All of the current functions will be listed here. Any other not listed are not made for use by a user but instead secondary functions to accomplish important specific tasks.

### 🔻program_info()
Print to the console the program information.

RETURNS: None

### 🔻setup()
Print setup information to the console screen.

RETURNS: None

### 🔻refresh_database_structures()
All database structures defined in the setup will be created if they do not already exist.

RETURNS: None

### 🔻db_pathfinder(name)

### 🔻find_database_structure()
Return all database, tables, variables, and their data types in the form of a nested list.

RETURNS: structure_string

### 🔻generate_db_visualizer()
Return a printable variable showing a flow chart of all programmed databases, their tables, variables, and data types.

RETURNS: bool, printable_string

### 🔻poke_dbs(database_name, table)
Search for a all databases, tables in a database, or variable-type sets in a table by leaving the table, or table and database_name variables in the function call as an empty string.

RETURNS: bool, results

### 🔻poke_dbs_ui()
Call a terminal based tool which enables easy searching without repeated function calls. Also provides additional information regarding table variables.

RETURNS: None

### 🔻database_terminal(database_name)
Call a terminal based tool which allows the entering of SQL commands individually or in succession using a command queue. Other uses are for fetching and exporting database information without writing and running code.

RETURNS: None

### 🔻terminal_manager()
Call a terminal based tool which allows opening and closing database SQL terminals in all the CNDBL databases with a UI. a database selector menu for database_terminal().
