# codevedx_taskno
1. sales data analysis
Microsoft Windows [Version 10.0.19045.6466]
(c) Microsoft Corporation. All rights reserved.

mysql> create database customer_bdb;
Query OK, 1 row affected (0.93 sec)

mysql> use customer_bdb;
Database changed
mysql> create table tle;
ERROR 4028 (HY000): A table must have at least one visible column.
mysql> create table customer(
    -> cust_id int primary key,
    -> name varchar(100),
    -> email varchar(100),
    -> signup_date date,
    -> ;
mysql> create table customer(
    -> cust_id int primary key,
    -> name varchar(100),
    -> email varchar(100),
    -> signup_date date);
Query OK, 0 rows affected (1.36 sec)

mysql> create table transact(
    -> transact_id int primary key,
    -> cust_id int,
    -> tranct_d date,
    -> amt decimal(10,2),
    -> foreign key (cust_id) references customer(cust_id));
Query OK, 0 rows affected (1.26 sec)

mysql> create table interact(
    -> interact_id int primary key,
    -> cust_id int,
    -> interact_type varchar(50),
    -> interact_date date,
    -> foreign key (cust_id) references customer(cust_id));
Query OK, 0 rows affected (2.12 sec)

mysql> insert into customer values
    -> (501,'devin tech','devin@cloud.com','2025-10-01'),
    -> (502,'lara legacy','lara@oldtch.com','2025-11-15'),
    -> (503,'trial tom','tom@newuser.com','2026-03-10');
Query OK, 3 rows affected (0.45 sec)
Records: 3  Duplicates: 0  Warnings: 0

mysql> insert into transact values
    -> (9001,501,'2026-02-01',49.00),
    -> (9002,501,'2026-03-01',49.00),
    -> (9003,502,'2025-12-01',67.99);
Query OK, 3 rows affected (0.25 sec)
Records: 3  Duplicates: 0  Warnings: 0

mysql> insert into interact values
    -> (1, 501,'api_call', '2026-03-01'),
    -> (2, 501,'dashboard', '2026-03-24'),
    -> (3, 503,'account_setup', '2026-03-12'),
    -> (4, 503,'login', '2026-03-24');
Query OK, 4 rows affected (0.36 sec)
Records: 4  Duplicates: 0  Warnings: 0

mysql> select * from customer;
+---------+-------------+-----------------+-------------+
| cust_id | name        | email           | signup_date |
+---------+-------------+-----------------+-------------+
|     501 | devin tech  | devin@cloud.com | 2025-10-01  |
|     502 | lara legacy | lara@oldtch.com | 2025-11-15  |
|     503 | trial tom   | tom@newuser.com | 2026-03-10  |
+---------+-------------+-----------------+-------------+
3 rows in set (0.00 sec)

mysql> select * from transact;
+-------------+---------+------------+-------+
| transact_id | cust_id | tranct_d   | amt   |
+-------------+---------+------------+-------+
|        9001 |     501 | 2026-02-01 | 49.00 |
|        9002 |     501 | 2026-03-01 | 49.00 |
|        9003 |     502 | 2025-12-01 | 67.99 |
+-------------+---------+------------+-------+
3 rows in set (0.00 sec)

mysql> select * from interact;
+-------------+---------+---------------+---------------+
| interact_id | cust_id | interact_type | interact_date |
+-------------+---------+---------------+---------------+
|           1 |     501 | api_call      | 2026-03-01    |
|           2 |     501 | dashboard     | 2026-03-24    |
|           3 |     503 | account_setup | 2026-03-12    |
|           4 |     503 | login         | 2026-03-24    |
+-------------+---------+---------------+---------------+
4 rows in set (0.00 sec)


mysql> SELECT
    ->     c.name,
    ->     DATEDIFF('2026-03-23', MAX(t.tranct_d)) AS Recency_Days,
    ->     COUNT(t.transact_id) AS Frequency,
    ->     SUM(t.amt) AS Monetary_Value
    -> FROM Customer c
    -> LEFT JOIN Transact t ON c.cust_id = t.cust_id
    -> GROUP BY c.name;
+-------------+--------------+-----------+----------------+
| name        | Recency_Days | Frequency | Monetary_Value |
+-------------+--------------+-----------+----------------+
| devin tech  |           22 |         2 |          98.00 |
| lara legacy |          112 |         1 |          67.99 |
| trial tom   |         NULL |         0 |           NULL |
+-------------+--------------+-----------+----------------+
3 rows in set (0.20 sec)

mysql>
mysql>
