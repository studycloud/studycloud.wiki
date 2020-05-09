### To change the seed parameters (so that you can control the creation of fake data)
Edit the `const`'s specified at the top of
```
database/seeds/<some_table>TableSeeder.php
```
where `<some_table>` is the table whose seed parameters you'd like to change
and then run [`php artisan migrate:fresh --seed`](../Helpful-Commands#clearing-and-reseeding-the-database-with-fake-data)