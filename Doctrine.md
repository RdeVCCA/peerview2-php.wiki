# Key Concepts
Symfony uses Doctrine to let users connect to databases. The idea behind Doctrine is that you can write classes that hold data as per usual, then let Doctrine sync your data objects with the database.

For example I could make a simple `User` class that holds their username and user ID:
```php
namespace App\Entity;

class User
{
    private int id;
    private string username;
    // getters and setters below
}
```

I can then mark the class and attributes with PHP annotations to inform Doctrine about the relationship between this class and my database:
```php
namespace App\Entity;

#[Entity]
class User
{
    #[Id]
    private int id;

    #[Column(length: 255)]
    private string username;

    // getters and setters below
}
```

## DBAL (Database Abstraction Layer)
Internally Doctrine accesses the database using their own database abstraction layer (DBAL). The main goal of the DBAL is to allow Doctrine code to work with different databases, like MySQL, SQLite, MongoDB, etc., without needing to care too much about the differences between the database implementations.

Usually you will not be writing DBAL code directly, but rather using the Data Query Language (DQL) instead.

## DQL (Data Query Language)
The DQL is a language similar to SQL that Doctrine understands. The main difference is that SQL works with the database schema, while DQL works with the structure of your data classes.

For example, in SQL you may write this to get all usernames:
```sql
SELECT username FROM users;
```
In the SQL, `users` refers to the table named `users` in the database. `username` refers to the `username` column in the `users` table.

However, in DQL you write something like this:
```
SELECT u.username FROM App\Entity\User u;
```
In the DQL, `App\Entity\User` is the full class name of the `User` class in your PHP code. Because the full class name is quite long, we assign the alias `u` to the class, so we can just use `u` in our code to refer to the class. `username` then refers to the field `username` in the class `User`.

## Query Builder
In Doctrine we don't have to write DQL directly. We can use the query builder to do this instead. Instead of writing DQL, we chain method calls to achieve the same thing.
```
SELECT u.username FROM App\Entity\User u;
```
is equivalent to
```php
$queryBuilder->select('u.username')->from(User::class, 'u')->getQuery();
```

The `getQuery()` at the end finishes our method chain and returns a `Query` object that we can execute. To actually get the results, we can add `getResult()` after `getQuery()`:
```php
$queryBuilder->select('u.username')->from(User::class, 'u')->getQuery()->getResult();
```


More complex queries can also be achieved with the query builder. For example:
```php
$queryBuilder
    ->select('u.username')
    ->from(User::class, 'u')
    ->where('u.timeJoined > :datetime')
    ->setParameter('datetime', new \DateTime())
    ->orederBy('u.id', 'ASC')
    ->getQuery()
;
```
which gets all users that have joined after a certain time arranged by their IDs in ascending order.

## Hydration
Where possible, Doctrine will try to return the class that you are trying to query. For example, when you query the `User` class like this:
```php
$queryBuilder->select('u')->from(User::class, 'u')->getQuery()->getResult();
```
Doctrine will try to return you an array of `User` objects. This process of filling up objects with your data is called hydration.

However, sometimes it is impossible to perform hydration. For example, if you only want the usernames of users:
```php
$queryBuilder->select('u.username')->from(User::class, 'u')->getQuery()->getResult();
```
Doctrine cannot give you an array of `User`s because it didn't get `User::id` which it needs to create a `User` object. In this case, Doctrine will return an array of "associative arrays" (dictionaries/hash maps), which will end up looking like this:
```php
[
    [ 'username' => 'cool_user_1' ],
    [ 'username' => 'cool_user_2' ],
    [ 'username' => 'cool_user_3' ],
    [ 'username' => 'cool_user_4' ],
]
```

To force Doctrine to return associative arrays instead of doing hydration, you can replace `getResult()` with `getArrayResult()`, which will always return associative arrays:
```php
$queryBuilder->select('u')->from(User::class, 'u')->getQuery()->getArrayResult();
```
will return something like
```php
[
    [ 'id' => 1, 'username' => 'cool_user_1' ],
    [ 'id' => 2, 'username' => 'cool_user_2' ],
    [ 'id' => 3, 'username' => 'cool_user_3' ],
    [ 'id' => 4, 'username' => 'cool_user_4' ],
]
```
even though Doctrine has all the information it needs to make a `User` object.

## Repositories
There are also repositories, which help simplify the process of creating queries. Repositories are classes defined in files in the `src/Repository` folder, and they can be used to replace `from()` statements. Here is the query to get all usernames using a `UserRepository`:
```php
$userRepository->createQueryBuilder('u')->select('u.username')->getQuery()->getResult();
```
Notice now you have to set the alias in the `createQueryBuilder()` method call, and no longer have to specify which class to fetch data into. This is because you're using `UserRepository`, which Doctrine already associates with the `User` class.

## Entity Manager
An `EntityManager` is a singleton (object) that manages data objects. All data objects (entities) can be in one of four possible states:
- new, where the `EntityManager` doesn't know of its existence yet,
- managed, where the `EntityManager` knows of the entity's existence and will perform functions syncing the entity with the database,
- detached,
- removed, where the `EntityManager` will remove the entity from the database soon (when the next `flush()` is called)

In DQL, there are no `INSERT` or `UPDATE` statements, because users are expected to create new objects/update existing objects and letting the `EntityManager` sync the changes with the database.

When an object is fetched from the database, it is automatically already managed. However, new objects need to be managed by calling `persist()` on them. For example, this is how you create a new user:

```php
$newUser = new User();
// no need to set User::id manually as it is an auotgenerated field
$newUser->setUsername('cool_new_user'); // give the user a username
$entityManager->persist($newUser); // informs EntityManager of a new User
$entityManager->flush(); // gets EntityManager to sync data into the database (save the new User)
```