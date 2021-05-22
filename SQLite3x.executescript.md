<div align="center">

# SQLite3x.executescript

</div><br>

## About

Method to execute :param script: or executing :param request:

```python
def executescript(
        self,
        script: AnyStr = None,
        request: SQLRequest = None
) -> Union[List, None]:
    """
    Method to execute :param script:
    or executing :param request:

    :param script: single or multiple SQLite script(s), might contains placeholders
    :param request: Instead of script and values might execute full request
    :return: Database answer if it has
    """
```
