# Welcome to the Oracle-Database-Snippets wiki!

This is a place to store useful sql and pl/sql snippets and other programming tips and get to know GitHub. I've got lots tips stored away which may take a while to add.

## Filtering a table dynamically passing filter by XML

I saw something where a sqlserver stored procedure accepted xml as input and dynamically queried a given table based on this filter. This is a bit more involved with Oracle as a query is so strongly bound to the output column names and dbms_sql is required rather than execute immediate to emulate this. This will change in 12c the return result function https://oracle-base.com/articles/12c/implicit-statement-results-12cr1

You can see a first attempt at this [here](https://github.com/teamexphil/Oracle-Database-Snippets/commit/4f2a385e446adbed48d97c3da29a3477b9a232e5)