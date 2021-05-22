<div align="center">

# SQLite3xTable

</div><br>

# About

```python
class SQLite3xTable:
    """
    Sub-class of SQLite3x contains one table of Database
    Have same methods but without table name argument
    """
```

# How to get

```python
db: SQLite3x = SQLite3x(path='database.db')

db.create_table(
    'users',
    {
        'id': [INTEGER, UNIQUE],
        'username': TEXT
    },
    IF_NOT_EXIST=True
)

users: SQLite3xTable = db['users']
```

# About methods
Have almost same methods as SQLite3x, but all methods doesn't have TABLE or FORM args (Set by default as name of selected table)

# Examples

```python
from sqllex import *

db = SQLite3x(path='database.db')

db.connect()

db.create_table(
    'users',
    {
        'id': [INTEGER, UNIQUE],
        'username': TEXT
    },
    IF_NOT_EXIST=True
)

print(db.tables_names)
# ['users']

users = db['users']

users.insert(1, "User_1")
users.insert([2, "User_2"])
users.insert(id=3, username="User_3")

print(
    users.select_all()
)  # [[1, 'User_1'], [2, 'User_2'], [3, 'User_3']]

print(
    users.find(id=1)
)  # [1, 'User_1']

print(
    users.select_all(id=1)
)  # [1, 'User_1']

print(
    users.select('username', id=3)
)  # ['User_3']


users.update(
    SET={
        'username': 'NEW_User_3'
    },
    WHERE={
        'id': 3
    }
)

users.update(
    SET=['username', 'NEW_User_2'],
    WHERE=['id', 2]
)

users.update(
    ['username', 'NEW_User_1'],
    ['id', 1]
)

print(
    users['username']
)

users.delete(id=['<', 4])

print(
    users['username']
)
```
