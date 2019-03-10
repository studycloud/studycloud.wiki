# Helpful PHP Commands
The following commands can be run from inside `php artisan tinker`
### Viewing an ascii representation of the class tree
```
App\Repositories\ClassRepository::asciiTree(<class_id>)
```
where <class_id> is the ID of the class whose descendants and ancestors you'd like to view.

### Retrieving a list of leaf classes
```
App\Repositories\ClassRepository::getLeafClasses()
```

# Helpful Artisan Commands
The following commands can be run from your terminal, navigated to the root of the `studycloud` directory.
### Clearing and reseeding the database with fake data
```
php artisan migrate:fresh --seed
```