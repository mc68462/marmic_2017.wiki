### Introduction
Databases are an organized collection of data (e.g. tables, reports, ...) and are extremely useful for large amounts of data, when using plain text files to store all your information is not feasible anymore. In order to access data in such databases one would use a database management system that simplifies the access via rapid search and retrieval of data. There are different types of databases and database management systems (see [here](https://en.wikipedia.org/wiki/Database) if you want to know more). But we will focus on [relational databases](https://en.wikipedia.org/wiki/Relational_database) today.

***
###Relational databases
In relational databases sets of tables are used for data representation. Each two-dimensional table holds different type of data in each column and a record in each row. Redundant data is used to link records in different tables. 

| customer_ID | l_name | f_name |
|:--------:|:------:|:------:|
| 1       | Chafee | Meghan |
| 2       | Krüger | Karen  |
| 3       | Avci   | Burak  |
| 4      |  Francis   | Ben       |
| 5       | Kappelmann       | Lennart |

| account_ID | customer_ID | balance | type |
|:--------:|:------:|:------:|:------:|
| 101       | 1 | 75  | Checking |
| 102       | 2 | 50  | Saving   |
| 103       | 3 | 30  | Saving   |
| 104       | 4 | 55  | Checking |
| 105       | 5 |  60 | Saving   |
| 106       | 2 | 100 | Checking |

***
### SQL
