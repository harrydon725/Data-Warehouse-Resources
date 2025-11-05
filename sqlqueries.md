```sql
EXPLAIN ANALYZE DELETE from reviews_basic WHERE id = 1;
EXPLAIN ANALYZE DELETE from reviews_indexed WHERE id = 1;
```
basic -  Planning Time: 3.529 ms
 Execution Time: 21.212 ms
indexed -  Planning Time: 0.270 ms
 Execution Time: 2.025 ms
- Indexed way quicker here for delete by id.
```sql
EXPLAIN ANALYZE SELECT * from reviews_basic WHERE username = 'Gina';
EXPLAIN ANALYZE SELECT * from reviews_indexed WHERE username = 'Gina';
```
basic -  Planning Time: 0.896 ms
 Execution Time: 80.533 ms
indexed -  Planning Time: 0.667 ms
 Execution Time: 46.850 ms
- Indexed quicker both accounts (espesh execution)
```sql
EXPLAIN ANALYZE SELECT * from reviews_basic WHERE rating = 5;
EXPLAIN ANALYZE SELECT * from reviews_indexed WHERE rating = 5;
```
basic -  Planning Time: 1.228 ms
 Execution Time: 28.966 ms
Indexed -  Planning Time: 0.866 ms
 Execution Time: 72.208 ms
- Quicker planning but much slower execution.
```sql
EXPLAIN ANALYZE SELECT * from reviews_basic WHERE product = 'Printer';
EXPLAIN ANALYZE SELECT * from reviews_indexed WHERE product = 'Printer';
```
basic -  Planning Time: 0.165 ms
 Execution Time: 29.225 ms
indexed -  Planning Time: 1.460 ms
 Execution Time: 30.820 ms
 ```sql
EXPLAIN ANALYZE SELECT * from reviews_basic WHERE product = 'Printer';
EXPLAIN ANALYZE SELECT * from reviews_indexed WHERE product = 'Printer';
```