<div align="center">

# SQLite3x.update

</div><br>

## About

Method to UPDATE record in table

```python
    def update(
            self,
            TABLE: AnyStr,
            SET: Union[List, Tuple, Mapping],
            WHERE: WhereType,
            OR: OrOptionsType = None,
            execute: bool = True,
            WITH: WithType = None,
            **kwargs,
    ):
        """
        UPDATE table_name SET column_name=something WHERE x=y and more complex requests

        :param TABLE: Table name
        :param SET: Column and value to set
        :param WHERE: where_statement
        :param OR: Optional parameter. If INSERT failed, type OrOptionsType
        :param execute: execute script and return db's answer (True) or return script (False)
        :param WITH: with_statement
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

...

db.update(
    'users',                            # table name
    ['username', 'Updated_name_0'],     # set username 'Updated_name_0'
    ['id', 1]                           # where id == 1
)



db.update(
    'users',                            # table name
    ['username', 'Updated_name_1'],     # set username 'Updated_name_1'
    ['id', ['>', 1]]                    # where id > 1
)


db.update(
    'users',
    SET={
        'name': 'Updated_name_1'
    },
    WHERE={
        'id': 1
    }
)

db.update(
    'users',
    SET={
        'name': 'Updated_name_<_2'
    },
    WHERE={
        'id': ['<', 2]
    }
)

db.update(
    'users',
    SET={
        'name': 'Updated_name_!=_1_and_2'
    },
    WHERE={
        'id': ['!=', [1,2]]
    },
    OR=IGNORE
)

db.update(
    'users',
    SET=['name', 'Updated_name_4'],
    WHERE=['id', 4]
)

```

Read also:
- SQLite3x.insert
- SQLite3x.insertmany