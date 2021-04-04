<div align="center">


# Welcome to the Sqllex Wiki! 👋



<br>
Here you can find some explanations and examples for Sqllex lib. <br>
</div><br>

## Chapters
- [About](#About)
- ### [Examples](#Examples)
- [SQLite3x Methods](#SQLite3x)

---

# About

### What the heck is Sqllex? 🤔

Squllex it's python library created to make it easier for developers to interact with databases.
Currently it supports only SQLite databases but we plan to expand this list soon. SQLite is a nice and simple tool for
admining databases and Sqllex make it even more easier and comfortable.

It'll be a lot easier to show then explain.



# Examples
Imagine you need create some database, with structure like:


<table>
    <thead>
        <tr>
            <th colspan=3>Your awesome database</th>
        </tr>
        <tr>
            <th colspan=1>Table</th>
            <th colspan=1>Columns</th>
            <th colspan=1>Column params</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=2>Groups</td>
            <td rowspan=1>id</td>
            <td><code>INTEGER PRIMARY_KEY UNIQUE</code></td>
        </tr>
        <tr>
            <td>name</td>
            <td><code>TEXT NOT_NULL DEFAULT 'Unknown'</code></td>
        </tr>
        <tr>
            <td rowspan=3>Users</td>
            <td>id</td>
            <td><code>INTEGER PRIMARY_KEY UNIQUE</code></td>
        </tr>
        <tr>
            <td>username</td>
            <td><code>TEXT NOT_NULL</code></td>
        </tr>
        <tr>
            <td>user_group</td>
            <td><code>FOREIGN KEY (user_group) REFERENCES groups (id)</code></td>
        </tr>
    </tbody>
</table>

That's how your code will look like.

```python
from sqllex import *

# Create some database, with simple structure
db = SQLite3x(
    path='my_data.db',
    template= {
        "users": {
            "username": [TEXT, NOT_NULL],
            "age": INTEGER,
        }
    }
)

# Insert some data
db.insert('users', ['Sqllex', 33])

# Take it back
users = db.select('username', from_table='users', where={'age': 33})

print(users)  # [('Squllex',)]
```


Ok, what if you need more complex structure with FOREIGN KEYs? Not a big deal.

```python
from sqllex import *

DB_TEMPLATE = {
    "groups": {
        "group_id": [INTEGER, PRIMARY_KEY, UNIQUE],
        "name": [TEXT, NOT_NULL, DEFAULT, 'Unknown'],
    },

    "users": {
        "username": [TEXT, NOT_NULL],
        "group_id": INTEGER,

        FOREIGN_KEY: {
            "group_id": ["groups", "group_id"]
        },
    }
}

# and do your business ...
```

What if I have LARGE dataset to insert? Still easy.

```python
...
# Your awesome dataset
dataset = [
    [3, "pi", 0],
    [1, "pi", 1],
    [4, "pi", 2],
    [1, "pi", 3],
    [5, "pi", 4],
    [9, "pi", 5],
    [2, "pi", 6],
    ...
]

# One line
db.insertmany('math', dataset)

# Done
```

# Advances

Ok ok, what if you are SUPER_PRO_1337_SQL_GOY, and you need 100% of SQL features. Check this out.

```python
from sqllex import *

db = SQLite3x(
    path='./path/my_awesome.db',
    template={
        "groups": {
            "group_id": [INTEGER, PRIMARY_KEY, UNIQUE],
            "name": [TEXT, NOT_NULL, DEFAULT, 'Unknown'],
        }
    }
)

# Insert some groups into groups table
db.insertmany(
    'groups',
    group_id=[1, 2],
    name=["Admin", "User"],
)


# Let's create a new table with some FOREIGN_KEYs
db.create_table(
    name='users',
    columns={
        "username": [TEXT, NOT_NULL, DEFAULT, 'Unknown'],
        "group_id": INTEGER,
        FOREIGN_KEY: {
            "group_id": ["groups", "group_id"]
        },
    },
    without_rowid=True,
    as_=__something__
)

# Insert some users into users table
db.insertmany(
    table='users',
    username=['User_1', 'User_2', 'User_3', 'User_4', 'User_5', 'User_6'],
    group_id=[1, 2, 1, 1, 2, 2]
)

db.insert(
    or_=REPLACE,
    table='users',
    username='User_4',
    group_id=1,
)

# ANd now take it back whith some conditions
users = db.select(
    select='username',
    table='users',
    where={
        'group_id': 2
    },
    order_by={
        'username': 'DESC'
    },
    with_=__something__,
    limit=10,
    offset=1,
    execute=True,
)

# and do your business ...
```


## SQLite3x 

### Public methods:

- insert
- insertmany
- update
- replace
- select
- - select_distinct
- - select_all
- markup
- create_table
- - create_temp_table
- - create_temporary_table
- delete
- drop
- get_columns
- pragma
- - foreign_keys
- - journal_mode
- - table_info
- execute
- executemany


