## Database Creation
The beginning of the code in CNDBL contains _two dictionaries and a list_. These are used for storing the database structure and refreshing that structure whenever certain functions are called.

SETUP CODE:
```python
# contains databases and their tables in a dictionary
custom_databases = {'general.db': ['tdata', 'adata']}

# tables and their variable names in a dictionary
custom_tables = {'tdata': ["name", "place", "timestamp"]}

# contained is variables and their data type in accordance with sqlite3 datatype format. these can be called in creation of tables as references for their variables
custom_vars = {"name": "str",
               "place": "str",
               "timestamp": "int"}

```
## Adding database components
To create the database(s), you need variables, tables to store those variables, and databases to store those tables. The following section will show you how to make a database called "general" with two tables, "tdata" and "tdata2". The variables in both are |name|place|timestamp| and the tables would look like this:

**tdata**
|(rowid)|name|place|timestamp|
| --- | --- | --- | --- | 
|0|||| 

**tdata2**
|(rowid)|name|place|timestamp|
| --- | --- | --- | --- | 
|0|||| 

### ➕**Define Variable**

The key should be numbers counting up, the value of the key_value pair is a list with the variable name, and datatype as defined by [Sqlite](https://www.sqlite.org/datatype3.html)
```python
custom_vars = {"name": "str",
               "place": "str",
               "timestamp": "int"}
```

### ➕**Define Table**

Next, we use the key to the variables in creating our tables. each number in the key-value pair is a variable to put into the table.
```python
custom_tables = {'tdata': ["name", "place", "timestamp"],
                 'adata': ["name", "place", "timestamp"]}
```
❗If there is an error with a table being created and syntax is not the issue, try changing the name. Some table names cannot be used when defining a table in Sqlite3

### ➕**Define Databases**

The databases are the easiest to create. once we have made variables and put them in the tables as number lists, we simply put whatever name we want for out database (followed by ".db") and insert the tables for said database in a list. If you would like more databases, simple create another tuple with a database and table list.
```python
# create one database
custom_databases = {'general.db': ['tdata', 'adata']}

# create two databases
custom_databases = {'general.db': ['tdata', 'adata'],
                    'general2.db': ['tdata', 'adata']}
```
❗If there is an error with a table being created and syntax is not the issue, try changing the name. Some table names cannot be used when defining a table in Sqlite3

### ➕**Deploy Database**
To deploy the database simply call the function "refresh_database_structure()" like so:
```
refresh_database_structure()
# OR use function alias like so:
rds()
```
This will create tables, and databases if they do not already exist but will not overwrite or lose any data if the structures are already there. This means you have created your database! now would be a good time to look over the 'functions' wiki page to learn what already exists to help you. REMEMBER: All databases created can be interacted with normally using sqlite3 for python. This means if you want to use or program your own functions it is easy!