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


### Awesome table created, it's time to insert some data into it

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

Run it. It returns:

```python
[1, 'Alex']
```
Great! Now let's add more users.

### Insert many data

It's kind of the same as just `insert` one record, but only use `insertmany` method if you want make it for lists (or tuples) of data. In this example we have 2 lists: 1'st one is lists of ids and 2'nd of usernames. Time to save it

```python
users_ids = [2, 3, 4, 5]
users_names = ['User2', 'User3', 'User4', 'User5']

db.insertmany(
    TABLE='users',
    id=users_ids, username=users_names
)
```

<img src="https://github.com/v1a0/imgs/blob/main/sqllex/examples/1/db_4.png">

And select all data from table again:

```python
users = db.select(
    TABLE='users'
)

print(users)
```

Returns: 
```python
[[1, 'Alex'], [2, 'User2'], [3, 'User3'], [4, 'User4'], [5, 'User5']]
```

Perfect!

### Little bit more about selects


