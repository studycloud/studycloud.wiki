### Viewing an ascii representation of the class tree
Run `php artisan tinker` to open a PHP console. Then, run
```
App\Repositories\ClassRepository::asciiTree(<class_id>)
```
where <class_id> is the ID of the class whose descendants and ancestors you'd like to view.
