<div align="center">

# SQLite3x.connect

</div><br>

## About

```python
def connect( ):
```

Method to create connection with database, by default (if connection is not exist) temporary connection will be automatically created with try to interact with the database and destroyed after. Without creating persistent connection interacting with database might be slower than with it. Highly recommend to use all the time.

For example, inserting 1000 values by SQLite3x.insert() method:

    sqllex with connection:	0.231s
    sqllex without connection:	5.3s
    just sqlite3:	0.101s


## Examples

```python
import sqllex

db = sqllex.SQLite3x('db-1')

db.connect()

db.create_table("numbers", {"value": [sqllex.INTEGER]}, IF_NOT_EXIST=True)

for i in range(1000):
    db.insert("numbers", i, execute=False)

db.disconnect()

```

Read also:
- SQLite3x.create_table