Variable Creation
```python
table_variables_dict = {1: ["data", "TEXT"],
                  	2: ["active", "TEXT"],
		        3: ["unix", "INTEGER"],
		        4: ["event", "TEXT"]}
```

Table Creation
```python
table_variable_keys = {'runtime_log': [1, 2, 3],
		       'sessions': [2, 1],
		       'crash_logs': [4, 1]}
```

Database Creation
```python
db_and_table_list = [('general.db', ['sessions', 'runtime_log', 'crash_logs'])]
```