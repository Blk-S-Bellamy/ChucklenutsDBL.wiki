## 🔹**What is Sqlite3?**

NOTE: This wiki page is composed mostly of segments from [Sqlite3 documentation](https://docs.python.org/3/library/sqlite3.html) and all paragraphs containing quoted content will be sourced at the end of the paragraph. All credit for these goes to the respective authors. For help with queries, read through the documentation [here](https://www.tutorialspoint.com/sqlite/index.htm)

SQLite is a C library that provides a lightweight disk-based database that doesn’t require a separate server process and allows accessing the database using a nonstandard variant of the SQL query language. Some applications can use SQLite for internal data storage. It’s also possible to prototype an application using SQLite and then port the code to a larger database such as PostgreSQL or Oracle.[[0]](https://docs.python.org/3/library/sqlite3.html)

### 🔹**Pros of Sqlite3?**
* fast and easy database creation and modification
* in Python3 standard
* lightweight SQL databases
* easy to read structure
* fast database interactions

### 🔹**Cons of Sqlite3**
* single query at a time, not multiple
* less features than DBMS like MySQL

## 🔹**Creating Databases**

First, we need to create a new database and open a database connection to allow sqlite3 to work with it. Call [sqlite3.connect()](https://docs.python.org/3/library/sqlite3.html#sqlite3.connect) to to create a connection to the database tutorial.db in the current working directory, implicitly creating it if it does not exist:[[0]](https://docs.python.org/3/library/sqlite3.html)

```python
import sqlite3
con = sqlite3.connect("tutorial.db")
```

The returned [Connection](https://docs.python.org/3/library/sqlite3.html#sqlite3.Connection) object con represents the connection to the on-disk database.[[0]](https://docs.python.org/3/library/sqlite3.html)

In order to execute SQL statements and fetch results from SQL queries, we will need to use a database cursor. Call [con.cursor()](https://docs.python.org/3/library/sqlite3.html#sqlite3.Connection.cursor) to create the [Cursor](https://docs.python.org/3/library/sqlite3.html#sqlite3.Cursor):[[0]](https://docs.python.org/3/library/sqlite3.html)

```python
cur = con.cursor()
```

## 🔹**Create Tables**
Now that we have created a database and started a cursor in that database, the next step is to create a table in that db. We can do this using the `CREATE TABLE` command like so:

```python
cur.execute("CREATE TABLE testing(data1 TEXT, data2 TEXT, timestamp REAL)")
```

Our table would look like this:

|(rowid)|data1|data2|timestamp|
| --- | --- | --- | --- |
|0|   |   |   |
|1|   |   |   |
|2|   |   |   |

The `testing` is the table name and the tuple `(data1 TEXT, data1 TEXT, timestamp REAL)` contains sets consisting of a variable to put in the table, and that variables datatype. It is of note that you ___can___ leave out the datatype ("TEXT" and "REAL" in this case) due to Sqlite's "flexible type" feature ___however, it is good practice to include these___,

## 🔹**Insert Data**
A simple insert statement requires a connection to a database be made and a cursor opened before using the following:

**1. Non-Dynamic** (one)
```Python
cur.execute('''
    INSERT INTO testing VALUES('bob', 'US', 1670650011),
""")
```

**2. Dynamic Data (one)**
```python
input1 = 'bob'
input2 = 'US'
time =  1670650011
cur.execute('INSERT INTO testing(data1, data2, timestamp) VALUES(?, ?, ?)' (input1, input2, time) 
```

**3. Dynamic Data (all)**
```python
tuple_list = [('bob', 'US', 1670650011), ('steve', 'UK', 1670650011)]

cur.executemany('INSERT INTO testing(data1, data2, timestamp) VALUES(?, ?, ?)', tuple_list

# commit changes to the database
conn.commit()
```

**After of of the first two functions, the table would look like this:**
|(rowid)|data1|data2|timestamp|
| --- | --- | --- | --- |
|0|bob|US|1670650011|
|1|   |   |   |
|2|   |   |   |

**After the third method, we dynamically inserted a list of variables so the table appears like this:**
|(rowid)|data1|data2|timestamp|
| --- | --- | --- | --- |
|0|bob|US|1670650011|
|1|steve|UK|1670650011|
|2|   |   |   |

## 🔹**Select Data**
Once we have inserted data into our created database, we can fetch it using a query and then define the results as a variable using `res.fetchall`. Now we assign the result to res, and call res.fetchall to fetch the resulting rows

```python
res = cur.execute("SELECT * FROM testing")
res.fetchall()
print(res)
```

Assuming we input both data tuples from the previous section, the `SELECT *` simple means `SELECT ALL` and will return everything in that table. the printed result would look like this:
```python
[('bob', 'US', 1670650011), ('steve', 'UK', 1670650011)]
```

## 🔹**Deleting Data**
Deleting data in a table is a similar statement to selecting. To delete the 'bob' row using rowid, the command would be:

```python
cur.execute('DELETE FROM testing WHERE ROWID=0')
```
BEFORE
|(rowid)|data1|data2|timestamp|
| --- | --- | --- | --- |
|0|bob|US|1670650011|
|1|steve|UK|1670650011|
|2|   |   |   |

AFTER
|(rowid)|data1|data2|timestamp|
| --- | --- | --- | --- |
|0||||
|1|steve|UK|1670650011|
|2|   |   |   |

This is just an example of the most basic Sqlite and it is important to research the other syntax useful to managing a database. One good source for queries is [here](https://www.tutorialspoint.com/sqlite/index.htm)

## 🔹**Conclusion**
This was a very basic tutorial on the simplest of tasks in Sqlite, in order to use CNDBL, simply use this basic knowledge and apply it to functions, for example: 

```python
# A command to input a list of tuples into a database table

# normal way 
import sqlite3 
conn = sqlite3.connect(Pathway)
c = conn.cursor()

tuple_list = [('bob', 'US', 1670650011), ('steve', 'UK', 1670650011)]
c.executemany('INSERT INTO testing(data1, data2, timestamp) VALUES(?, ?, ?)', tuple_list
conn.commit()

# Using CNDBL insert_mult function:
tuple_list = [('bob', 'US', 1670650011), ('steve', 'UK', 1670650011)]

insert_mult('database_name', 'testing', tuple_list)
```

