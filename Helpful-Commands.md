# Helpful PHP Snippets
The following PHP snippets can be run from inside the `php artisan tinker` command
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
Note that you can [control the parameters](https://github.com/aryam7/studycloud/wiki/Paths-to-Important-Code#to-change-the-seed-parameters-so-that-you-can-control-the-creation-of-fake-data) used to create our fake data, too.
In some cases, it might also be a good idea to clear the cache after migrating and seeding:
```
php artisan cache:clear
```
### After an update to our Laravel Dependencies
```
composer install
```
### To view all of our routes
```
php artisan route:list
```