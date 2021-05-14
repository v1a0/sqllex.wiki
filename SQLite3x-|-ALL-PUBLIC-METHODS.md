
# SQLite3x

- [insert](https://github.com/V1A0/sqllex/wiki/SQLite3x.insert)
- [insertmany](https://github.com/V1A0/sqllex/wiki/SQLite3x.insertmany)
- [update](https://github.com/V1A0/sqllex/wiki/SQLite3x.update)
- [replace](https://github.com/V1A0/sqllex/wiki/SQLite3x.replace)
- [select](https://github.com/V1A0/sqllex/wiki/SQLite3x.select)
- - select_distinct
- - select_all
- [markup](https://github.com/V1A0/sqllex/wiki/SQLite3x.markup)
- [connect](https://github.com/V1A0/sqllex/wiki/SQLite3x.connect)
- [create_table](https://github.com/V1A0/sqllex/wiki/SQLite3x.create_table)
- - create_temp_table
- - create_temporary_table
- [delete](https://github.com/V1A0/sqllex/wiki/SQLite3x.delete)
- [disconnect](https://github.com/V1A0/sqllex/wiki/SQLite3x.disconnect)
- [drop](https://github.com/V1A0/sqllex/wiki/SQLite3x.drop)
- get_columns
- [pragma](https://github.com/V1A0/sqllex/wiki/SQLite3x.pragma)
- - [foreign_keys](https://github.com/V1A0/sqllex/wiki/SQlite3x.pragma#sqlite3xforeign_keys)
- - [journal_mode](https://github.com/V1A0/sqllex/wiki/SQlite3x.pragma#sqlite3xjournal_mode)
- - [table_info](https://github.com/V1A0/sqllex/wiki/SQlite3x.pragma#sqlite3xtable_info)
- [execute](https://github.com/V1A0/sqllex/wiki/SQLite3x.execute)
- [executemany](https://github.com/V1A0/sqllex/wiki/SQLite3x.executemany)


# [insert](https://github.com/V1A0/sqllex/wiki/SQLite3x.insert)

            INSERT data into db's table

            :param table: Table name for inserting
            :param or_: Optional parameter. If INSERT failed, type OrOptionsType
            :param with_: Optional parameter.

# [insertmany](https://github.com/V1A0/sqllex/wiki/SQLite3x.insertmany)


            INSERT many data into db's table.
            The same as regular insert but for lists of inserting values

            :param table: table name for inserting
            :param args: 1'st way set values for insert
            :param kwargs: 2'st way set values for insert



# [update](https://github.com/V1A0/sqllex/wiki/SQLite3x.update)

            UPDATE table_name SET column_name=something WHERE x=y and more complex requests

            :param table: Table name
            :param set_: Column and value to set
            :param where: where_statement
            :param or_: Optional parameter. If INSERT failed, type OrOptionsType
            :param execute: execute script and return db's answer (True) or return script (False)
            :param with_: with_statement

# [replace](https://github.com/V1A0/sqllex/wiki/SQLite3x.replace)

            REPLACE data into db's table

            :param table: Table name for inserting
            :param with_: Optional parameter.


# [select](https://github.com/V1A0/sqllex/wiki/SQLite3x.select)

            SELECT data from table

            :param select: columns to select. Value '*' by default
            :param table: table for selection
            :param where: optional parameter for conditions, example: {'name': 'Alex', 'group': 2}
            :param kwargs: shadow names holder (columns, from_table)
            :param execute: execute script and return db's answer (True) or return script (False)
            :param with_: with_statement
            :param order_by: optional parameter for conditions, example: {'name': ['NULLS', 'LAST']}
            :param limit: optional parameter for conditions, example: 10
            :param offset: optional parameter for conditions, example: 5

            :return: List[List] of selects

## select_distinct
## select_all
# [markup](https://github.com/V1A0/sqllex/wiki/SQLite3x.markup)


            Mark up table by template

            :param template: Structure of database (DBTemplateType)


# [create_table](https://github.com/V1A0/sqllex/wiki/SQLite3x.create_table)

            CREATE TABLE table-name

            Optional:
                CREATE TABLE (IF NOT EXISTS) schema-name.table-name
                (AS select-stmt) / (column-def table-constraint) (WITHOUT ROWID)

            :param name: Table name
            :param columns: Columns of table (ColumnsType)
            :param if_not_exist: Turn on/off "IF NOT EXISTS" prefix
            :param as_:
            :param without_rowid:

## create_temp_table
## create_temporary_table
# [delete](https://github.com/V1A0/sqllex/wiki/SQLite3x.delete)

            DELETE FROM table WHERE {something}

            :param table: Table name as string
            :param where: where_statement
            :param with_: with_statement

# [drop](https://github.com/V1A0/sqllex/wiki/SQLite3x.drop)

            DROP TABLE (IF EXIST) table_name

            :param table: Table name
            :param if_exist: Check is table exist (boolean)
            :param execute: execute script and return db's answer (True) or return script (False)

# get_columns

            Get list of table columns

            :param table: schema-name.table-name or just table-name

            :return: List[List] of columns

# [pragma](https://github.com/V1A0/sqllex/wiki/SQLite3x.pragma)

            Set PRAGMA params

            :param args: Might be execute like this:
                            > db.pragma("database_list")
            :param kwargs: Might be set like this:
                            > db.pragma(foreign_keys="ON")


## [foreign_keys](https://github.com/V1A0/sqllex/wiki/SQlite3x.pragma#sqlite3xforeign_keys)
## [journal_mode](https://github.com/V1A0/sqllex/wiki/SQlite3x.pragma#sqlite3xjournal_mode)
## [table_info](https://github.com/V1A0/sqllex/wiki/SQlite3x.pragma#sqlite3xtable_info)

# [execute](https://github.com/V1A0/sqllex/wiki/SQLite3x.execute)

            Child method of _execute_stmt_ method

            :param script: single SQLite script, might contains placeholders
            :param values: Values for placeholders if script contains it
            :param request: Instead of script and values might execute full statement

            :return: Database answer if it has

# [executemany](https://github.com/V1A0/sqllex/wiki/SQLite3x.executemany)


            Child method of __executemany__ method

            :param script: single or multiple SQLite script(s), might contains placeholders
            :param values: Values for placeholders if script contains it
            :param request: Instead of script and values might execute full request

            :return: Database answer if it has

