# Welcome to the Oracle-Database-Snippets wiki!

This is a place to store useful sql and pl/sql snippets and other programming tips and get to know GitHub. I've got lots tips stored away which may take a while to add.

I'm also interested in helping people and being helped on [Stackoverflow](https://stackoverflow.com/users/3481220/kayakpim)

Here are some additional topics I'm going to be looking at either as a refresher or for the time:

[Todo](https://github.com/teamexphil/Oracle-Database-Snippets/wiki/Todo)

## Filtering a table dynamically passing filter by XML

I saw something where a sqlserver stored procedure accepted xml as input and dynamically queried a given table based on this filter. This is a bit more involved with Oracle as a query is so strongly bound to the output column names and dbms_sql is required rather than execute immediate to emulate this. This will change in 12c the return result function https://oracle-base.com/articles/12c/implicit-statement-results-12cr1

You can see a first attempt at this [here](https://github.com/teamexphil/Oracle-Database-Snippets/commit/4f2a385e446adbed48d97c3da29a3477b9a232e5)

## Calendar SQL in Oracle

We used to use this as an interview question as we had a requirement for a (Jasper) report just like this to display a full year of month calendars. There a few fiddly bits to do with ordering and knowing some date format masks as well as building up data from the all_objects view (or sys.object in sql server or using a recursive CTE). It took me a while to remember it all and get it working so I thought I'd store it here in cased it's needed again.

https://github.com/teamexphil/Oracle-Database-Snippets/blob/master/calendar.sql

## Recursive CTE (as mentioned above) 

Sometimes it seems a little bit sketchy to generate rows for your query by looking at dictionary views. There's no telling if the user who runs the query will have access to them, or if you use user only views they might not contain enough rows. Here is a query adapted from a sql server query which we can use. I've not really used recursive cte's much although they are a practical alternative to things like connect by prior in Oracle for a SQLServer or other database instance. Here is the original article [cte query](http://www.codeproject.com/Tips/811875/Generating-Desired-Amount-of-Rows-in-SQL-using-CTE)

And here is my Oracle version: 

https://github.com/teamexphil/Oracle-Database-Snippets/blob/master/Recursive_RowGen.sql

## Mandelbrot Java

Here's a non database program I wrote a while back to draw a Mandelbrot set and allow zooming, after creating in placed it in a simple swing container. I first saw Mandelbrot's in an Amiga magazine in the early 90s but never got round to creating one. I didn't understand complex numbers at the time but this time I created a simple class to implement complex numbers and some operations on them. The most complicated part of the project turned out to be deciding how to colour the fractal and how this relates to the number of iterations performed. 

Todo: * Enhance colouring of fractal
      * Allow selection of fractal area using the mouse rather than inputting values by hand

[Mandel Code](https://github.com/teamexphil/Other-snippets/tree/master/mandel_java)

Sample image ![Fractal image](https://github.com/teamexphil/Other-snippets/blob/master/mandel_java/mandel.png)

## 10Print
I came across this one line maze generator a while back and couldn't believe there's a whole book about it (yes, I know it's not technically a maze)
http://10print.org/

I thought about implementing it in the languages I use currently and it's much more verbose. I mainly use Java and PL/SQL, but Python makes it [easy](https://github.com/teamexphil/Other-snippets/blob/master/10print/10print.py). [PL/SQL](https://github.com/teamexphil/Other-snippets/blob/master/10print/10print.sql) - not really one line but possible - first time I've used PUT rather than PUT_LINE, I'm sure some people here can do better!

![Maze](https://github.com/teamexphil/Other-snippets/blob/master/10print/10print.png)

## XSLT
All the examples of an xslt transformation I remember looked needlessly complicated, it was good to see a simple example which I've adapted here with a frivolous example.

[xslt](https://github.com/teamexphil/Oracle-Database-Snippets/blob/master/xslt.sql)

## Merge (SQL)
I've never used merge much although it seems very useful == Upsert! I think this comes from starting at Oracle 7, some things I picked up some things I missed. I didn't feature much in a lot of code bases I was looking at. I can see it would be useful in data warehousing though. Here is about the simplest possible example:

[Merge example](https://github.com/teamexphil/Oracle-Database-Snippets/blob/master/merge_example.sql) 

## Collections
As a reminder I've uploaded some simple collection examples the collection types can be summarized as:

* Associative array - like a hash table, can use many types as a key and can have non sequential keys
* Nested table - can be part of a table, needs to be instantiated with a constructor, can be sparse and of variable size
* Varray - similar to nested table but size defined at creation (although can be increased later) and cannot be sparse

I've also included and example or returning data from a procedure using table types which can then be selected from using the select ... from table() syntax

[Collections 1](https://github.com/teamexphil/Oracle-Database-Snippets/blob/master/collection_examples.sql)
[Collections 2](https://github.com/teamexphil/Oracle-Database-Snippets/blob/master/collection_examples2.sql)
[Collections 3](https://github.com/teamexphil/Oracle-Database-Snippets/blob/master/collection_examples3.sql)

## Analytics
I'd like to become more conversant with complex analytic queries so I'll return to this area later, for now here are some simple examples

[Analytics](https://github.com/teamexphil/Oracle-Database-Snippets/blob/master/analytic_examples.sql)

## Tree walk
For a long time I thought you could only do this with connect by prior, but seeing the recursive query above made me realise you can do the same thing with CTEs. I think the connect by prior example is more readable though.

[treewalk](https://github.com/teamexphil/Oracle-Database-Snippets/blob/master/connectbyprior_example.sql)

## Sed and Regex
While reading up about shell scripting the other day I found a useful guide to SED, regular expressions and other things. I thought I'd make a not here:

[Sed](http://www.grymoire.com/Unix/Sed.html) 
[Regex](http://www.grymoire.com/Unix/Regular.html#uh-7)

## Web services with pl/sql

Interesting blog post here: https://martin-mares.com/2010/08/oracle-db-consume-wsdl-webservice-in-plsql/

Another example using apex https://docs.oracle.com/cd/E14373_01/appdev.32/e13363/web_serv.htm#CHDHEEIB

## Sample ETL
Here's a basic pl/sql package to load, validate and insert data based on a flat file, using 11g we can set a preprocess set to get any file and append it to the file picked up by the external table, I'll add this later as it's likely that a file load would encompass multiple files

[ETL](https://github.com/teamexphil/Oracle-Database-Snippets/blob/master/P_EMP_LOAD.pls)

## Sample Batch Load

Bare Bones unfinished implementation to run and log batch processes dynamically based on inserts
[BatchLoader](https://github.com/teamexphil/Oracle-Database-Snippets/blob/master/P_BATCH_PROCESS.sql)
 