## Database Creation
The beginning of the code in CNDBL contains _two dictionaries and a list_. These are used for storing the database structure and refreshing that structure whenever certain functions are called.

SETUP CODE:
```python
# contains databases and their tables.
db_and_table_list = [('database.db', ['table'])]

# tables and their variable keys.
table_variable_keys = {'table1': [0, 0, 0]}

# contained is variables and their data type in accordance with sqlite3 datatype format. these can be called in creation of tables as references for their variables

table_variables_dict = {1: ["name", "datatype"]}

```
## Adding custom components
To create the database(s), you need variables, tables to store those variables, and databases to store those tables. The following section will show you how to make a database called "general" with two tables, "tdata" and "Tdata2". The variables in both are |name|place|timestamp| and the tables would look like this:

**Tdata**
|(rowid)|name|place|timestamp|
| --- | --- | --- | --- | 
|0|||| 

**Tdata2**
|(rowid)|name|place|timestamp|
| --- | --- | --- | --- | 
|0|||| 

**Define Variable**
```python
table_variables_dict = {1: ["name", "TEXT"],
                  	2: ["place", "TEXT"],
		        3: ["timestamp", "REAL"]}
```

**Define Table**
```python
table_variable_keys = {'tdata': [1, 2, 3],
		       'tdata2': [1, 2, 3]}
```

**Define Databases**
```python
db_and_table_list = [('general.db', ['tdata', 'tdata2'])]
```