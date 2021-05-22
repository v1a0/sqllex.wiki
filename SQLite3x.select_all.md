<div align="center">

# SQLite3x.select_all

</div><br>

## About

SELECT ALL records from table

```python
def select_all(
        self,
        TABLE: str,
        WHERE: WhereType = None,
        WITH: WithType = None,
        ORDER_BY: OrderByType = None,
        LIMIT: LimitOffsetType = None,
        OFFSET: LimitOffsetType = None,
        execute: bool = True,
        FROM: str = None,
        **kwargs,
) -> Union[SQLRequest, List]:
    """
    SELECT ALL records from table

    :param TABLE: table for selection
    :param FROM: table for selection
    :param WHERE: optional parameter for conditions, example: {'name': 'Alex', 'group': 2}
    :param WITH: with_statement
    :param ORDER_BY: optional parameter for conditions, example: {'name': ['NULLS', 'LAST']}
    :param LIMIT: optional parameter for conditions, example: 10
    :param OFFSET: optional parameter for conditions, example: 5
    :param execute: execute script and return db's answer (True) or return script (False)
    :return: List[List] of selects
    """
```
