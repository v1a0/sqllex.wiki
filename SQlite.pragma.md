<div align="center">

# SQLite3x.pragma

</div><br>

## About

Method to Set PRAGMA params

```python
def pragma(self,
           *args: str,
           **kwargs
           ) -> Union[List, None]:
```
> :param args: Pragma args

> :param kwargs: Pragma kwargs



## Examples

```python

from sqllex import *

db = SQLite3x(path='database.db')

db.pragma("database_list")

db.pragma(foreign_keys="ON")

db.pragma("table_info(my_table)")

```

Read also:
- SQLite3x.drop