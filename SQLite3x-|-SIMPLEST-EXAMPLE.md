# Simplest SQLite3x example

### First of all you need to install sqllex by pip

```
pip install sqllex
```


### Сreate main.py file and 

<img src="https://raw.githubusercontent.com/v1a0/imgs/main/sqllex/examples/1/py_main.png">


### And type some code into it

```python
from sqllex import *

db = SQLite3x()
```

After you run this code you'll see a database file in the same directory as your `mail.py` file

<img src="https://raw.githubusercontent.com/v1a0/imgs/main/sqllex/examples/1/db_and_main.png">

You can open it (by [sqlitebrowser](https://github.com/sqlitebrowser/sqlitebrowser) for example) and make sure it works and it's empty

<img src="https://raw.githubusercontent.com/v1a0/imgs/main/sqllex/examples/1/db_0.png">


### Let's add table into this database
Imagine you need save some data about users consist of `id` and `username`. 

Let't ask db to "`create table` `named` `'users'` with `columns`:
- `'id'` (have to be `integer` and main column in db)
- `'username'` (have to be `text`-like)". Now type it as code.

```python
db.create_table(
    name='users',
    columns={
        'id': [INTEGER, PRIMARY_KEY],
        'username': TEXT
    }
)
```

Run it. Done, and results:

<img src="https://github.com/v1a0/imgs/blob/main/sqllex/examples/1/db_1.png">
<img src="https://github.com/v1a0/imgs/blob/main/sqllex/examples/1/db_2.png">


### Awesome table created, it's time to `insert` some data into it

So `insert` into TABLE called `'users'` next data (record): `user_id` in column `id` and `user_name` in column `username` 

```python
user_id = 1
user_name = 'Alex'

db.insert(
    TABLE='users',
    id=user_id, username=user_name
)
```

Run it.

<img src="https://github.com/v1a0/imgs/blob/main/sqllex/examples/1/db_3.png">


And yup, we're in! So now we'll take it back.

### Select all records from table

So `select` ALL (by default) form TABLE named `'users'`, save it into var `users` and print it.

```python
users = db.select(
    TABLE='users'
)

print(users)    # [1, 'Alex']
```

