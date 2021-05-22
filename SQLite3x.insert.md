<div align="center">

# SQLite3x.insert

</div><br>

## About

Method to INSERT data into db's table

```python
def insert(
        self,
        TABLE: AnyStr,
        *args: InsertData,
        OR: OrOptionsType = None,
        WITH: WithType = None,
        execute: bool = True,
        **kwargs: Any,
) -> Union[None, SQLStatement]:
    """
    INSERT data into db's table

    :param TABLE: Table name for inserting
    :param OR: Optional parameter. If INSERT failed, type OrOptionsType
    :param WITH: Optional parameter.
    :param execute: execute script and return db's answer (True) or return script (False)
    """
```


## Examples

```python

from sqllex import *

db = SQLite3x(path='database.db')

db.create_table(
    'users',
    {
        'id': [INTEGER, PRIMARY_KEY, UNIQUE],
        'name': [TEXT, NOT_NULL, DEFAULT, 'Unknown']
    }
)

db.insert('user', 1, 'User1')

db.insert('user', [2, "User2"])

db.insert('user', (3, 'User3'))

db.insert('user', id=4, name="User4")

db.insert(
    TABLE='user',
    id=5, name="User5"
)

db.insert('user', name="User6")

db.insert(
    'users',
    [100, 'Dex1'],
    OR=IGNORE
)

db.insert(
    'users',
    [200, 'Dex2'],
    OR=REPLACE
)

db.insert(
    'users',
    [300, 'Dex3'],
    OR=ABORT
)

```

Read also:
- SQLite3x.insertmany