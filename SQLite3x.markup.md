<div align="center">

# SQLite3x.markup

</div><br>

## About

Method to INSERT many values into db's table. Same as [SQLite3x.create_table](https://github.com/V1A0/sqllex/wiki/SQLite3x.create_table)

```python
def insertmany(self,
               TABLE: AnyStr,
               *args: Union[list[list], list[tuple], tuple[list], tuple[tuple], list, tuple],
               execute: bool = True,
               **kwargs: Any
               ) -> Union[None, SQLStatement]:
```

>The same as regular insert but for lists of inserting values

>:param TABLE: Table name for inserting

>:param execute: Execute script and return db's answer (True) or return script (False)

>:param args: 1'st way set values for insert

>:param kwargs: 2'st way set values for insert


## Examples

```python

from sqllex import *

db = SQLite3x(path='database.db')

db.markup(
    template={
        'table': {
            'column_1': INTEGER,
            'column_2': TEXT
        } 
    }
)

# database.db
#
# - table
# - - column_1
# - - column_2


db.markup(
    template={
        'books': {
            'id': [INTEGER, PRIMARY_KEY, UNIQUE],
            'name': [TEXT, NOT_NULL, DEFAULT, 'Unknown']
        } 
    }
)

# database.db
#
# - table
# - - column_1
# - - column_2
#
# - books
# - - id
# - - name


db.markup(
    template={
        'descriptions': {
            'book_id': [INTEGER, PRIMARY_KEY, UNIQUE],
            'about': [TEXT, NOT_NULL, DEFAULT, 'Unknown'],
            FOREIGN_KEY: {
                'book_id': ['books', 'id']
            }
        } 
    }
)

# database.db
#
# - table
# - - column_1
# - - column_2
#
# - books
# - - id  <─────────┐
# - - name          │
#                   │ FOREIGN_KEY
# - descriptions    │
# - - book_id >─────┘
# - - about


```

Read also:
- SQLite3x.create_table