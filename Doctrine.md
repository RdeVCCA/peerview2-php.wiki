# Key Concepts
Symfony uses Doctrine to let apps connect to databases. The idea behind Doctrine is that you can write classes that hold data as per usual, then let Doctrine sync your data objects with the database.

For example we could make a simple `User` class that holds their username and user ID:
```php
namespace App\Entity;

class User
{
    private int $id;
    private string $username;
    // getters and setters below
}
```

We can then mark the class and attributes with PHP annotations to inform Doctrine about the relationship between this class and the database:
```php
namespace App\Entity;

#[Entity]
class User
{
    #[Id]
    #[GeneratedValue]
    #[Column]
    private int $id;

    #[Column(length: 255)]
    private string $username;

    // getters and setters below
}
```

By annotating the data class, Doctrine can infer how to represent these data types in the database. These data classes become "entities" that Doctrine can manage.

## DBAL (Database Abstraction Layer)
Internally Doctrine accesses the database using their own database abstraction layer (DBAL). The main goal of the DBAL is to allow Doctrine code to work with different databases, like MySQL, SQLite, MongoDB, etc., without needing to care too much about the differences between the database implementations.

Usually you will not be writing DBAL code directly, but rather using the Data Query Language (DQL) instead.

## DQL (Data Query Language)
The DQL is a language similar to SQL that Doctrine understands. The main difference is that SQL works with the database schema, while DQL works with the structure of your data classes.

For example, in SQL you may write this to get all usernames:
```sql
SELECT username FROM users;
```
In the SQL, `users` refers to the table named `users` in the database, and `username` refers to the `username` column in the `users` table.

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

More complex queries can also be achieved with the query builder. For example, if we had a field `User::timeJoined` that stored when the `User` signed up for the website, we could do:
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

However, sometimes it is impossible to perform hydration on the `User` class. For example, if you only want the usernames of users:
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

Generally, Doctrine will return your data classes if you select an entire alias instead of one field. For example, `select('u')` will return a `User` while `select('u.username')` will return an associative array.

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
If `persist()` was not called, then `flush()` will not save the new `User` into the database, as the `EntityManager` would not care about the new `User`.

This is how you update an existing user:
```php
$user = $userRepository->find($userId);
$user->setUsername('cool_new_username');
$entityManager->flush();
```
Notice how there is no need to call `persist()`, because the `EntityManager` already knows about the existence of the `User`.

## Associations
In SQL we can set up foreign keys to reference the primary keys of other tables. This lets us specify relationships between the different entries in the database.

Doctrine has a similar concept called "associations", which let us specify how fields of one object relate to other classes. For example, if our site was a blog site, then our `User` may create many `Post`s on our website. We can model each class individually:
```php
namespace App\Entity;

#[Entity]
class User
{
    #[Id]
    #[GeneratedValue]
    #[Column]
    private int $id;

    #[Column(length: 255)]
    private string $username;

    // getters and setters below
}

#[Entity]
class Post
{
    #[Id]
    #[GeneratedValue]
    #[Column]
    private int $id;

    #[Column]
    private string $title;

    #[Column(length: 2048)] // to keep things simple, let's assume our posts are only 2048 characters long
    private string $content;

    // getters and setters below
}
```

However, if these were our actual classes, then the relationship between a `User` and a `Post` is not modeled in our data classes. Instead, it is more beneficial to have a `User` hold references to `Post`s that the user wrote, and a `Post` to hold a reference to the `User` that wrote it:
```php
namespace App\Entity;

#[Entity]
class User
{
    #[Id]
    #[GeneratedValue]
    #[Column]
    private int $id;

    #[Column(length: 255)]
    private string $username;

    private array $posts;

    // getters and setters below
}

#[Entity]
class Post
{
    #[Id]
    #[GeneratedValue]
    #[Column]
    private int $id;

    #[Column]
    private string $title;

    #[Column(length: 2048)] // to keep things simple, let's assume our posts are only 2048 characters long
    private string $content;

    private User $author;

    // getters and setters below
}
```

We can let Doctrine set up the classes like this:
```php
namespace App\Entity;

#[Entity]
class User
{
    #[Id]
    #[GeneratedValue]
    #[Column]
    private int $id;

    #[Column(length: 255)]
    private string $username;

    // NOTE: $posts has changed from type `array` to `Collection`
    /**
     * @var Collection<int, Post>
     */
    #[OneToMany(targetEntity: Post::class, mappedBy: 'author')] // specifies that this is the inverse of Post::author
    private Collection $posts;

    // getters and setters below

    public function __construct() {
        // we have to manually initialize $this->posts to be an empty array
        $this->posts = new ArrayCollection();
    }

    public function addPost(Post $post) {
        $post->author = $this; // set the post's author to this user (we have to do this manually)
        $this->posts[] = $post;
    }

    public function removePost(...) { ... }
}

#[Entity]
class Post
{
    #[Id]
    #[GeneratedValue]
    #[Column]
    private int $id;

    #[Column]
    private string $title;

    #[Column(length: 2048)] // to keep things simple, let's assume our posts are only 2048 characters long
    private string $content;

    #[ManyToOne(inversedBy: 'posts')] // specifies that this is the inverse of User::posts
    private User $author;

    // getters and setters below
}
```

### Owning and Inverse Sides
Now our program has two sides of truth. To get the relationship between a `User` and a `Post`, we could either use `User::posts` or `Post::author`. Our job as a programmer is to make sure that both sides give the same information: every `Post` that has the same `Post::author` should be stored under that `User`'s `User::posts`.

However, when syncing `User`s and `Post`s to the database, Doctrine only looks at one side. This side is called the "owning" side. The side that isn't the owning side is called the "inverse" side. For a many-to-one association, the owning side is the one that holds a reference to only one object. In other words, the side with `#[OneToMany()]` is the inverse side, while the side with `#[ManyToOne()]` is the owning side.

In our case, `User` holds a reference to many `Post`s, so it is the inverse side, while `Post` holds a reference to only one `User`, so it is the owning side.

See https://www.doctrine-project.org/projects/doctrine-orm/en/3.5/reference/unitofwork-associations.html#association-updates-owning-side-and-inverse-side for how to determine owning and inverse sides for other association types, like `ManyToMany` or `OneToOne`.

Doctrine only looks at the owning side when it syncs to the database. This means that, if we added a post to `User::posts` but forgot to update the `Post::author`, then Doctrine will not associate the new `Post` with the `User` when it syncs both `User` and `Post` to the database.

### Cascades
Now, suppose we want to create a new `User` and initialize the `User` with several `Post`s.
```php
$user = new User();
$user->setUsername('author_of_many_posts');
for ($i = 1; $i <= 10; $i++) {
    $post = new Post();
    $post->setTitle("Post number $i");
    $post->setContent("These are the contents of post number $i");
    $user->addPost($post);
}
$entityManager->persist($user);
$entityManager->flush();
```

The code above seems more-or-less correct, but will throw an error. This is because we are not persisting the individual `Post`s that we have created. If the `Post`s are not going to be added to the database, then the `User` cannot be added to the database either.

To fix this, we need to get Doctrine to persist the `Post`s when we persist the `User`. This is done via "cascading":
```php
namespace App\Entity;

#[Entity]
class User
{
    #[Id]
    #[GeneratedValue]
    #[Column]
    private int $id;

    #[Column(length: 255)]
    private string $username;

    /**
     * @var Collection<int, Post>
     */
    #[OneToMany(targetEntity: Post::class, mappedBy: 'author', cascade: ['persist', 'remove'])] // NOTE: the new cascade field
    private Collection $posts;

    // getters and setters below

    public function __construct() {
        $this->posts = new ArrayCollection();
    }

    public function addPost(Post $post) {
        $post->author = $this;
        $this->posts[] = $post;
    }

    public function removePost(...) { ... }
}

#[Entity]
class Post
{
    #[Id]
    #[GeneratedValue]
    #[Column]
    private int $id;

    #[Column]
    private string $title;

    #[Column(length: 2048)]
    private string $content;

    #[ManyToOne(inversedBy: 'posts')]
    private User $author;

    // getters and setters below
}
```

By adding `'persist'` to `cascade`, we tell Doctrine to persist `Posts` in `User::posts` when the `User` is persisted. The `'remove'` does something similar: when the `User` is deleted from the database, their `Post`s are also removed.

### Lazy Loading
(from https://symfony.com/doc/current/doctrine/associations.html#fetching-related-objects)

When you fetch an entity that has a field that references another entity, Doctrine will not actually fill in that field right away. In our example, `Post::author` is a `User`, so when we fetch a `Post`, `Post::author` isn't actually filled in. Likewise, when you fetch a `User`, `User::posts` isn't actually filled in.

You don't notice this because `Post::author` and `User::posts` are private and cannot be accessed unless you call `Post::getAuthor()` and `User::getPosts()`, which actually makes another database query behind the scenes to fetch the relevant `User` and `Post`s.

This "lazy loading" is done to prevent infinite recursion. If Doctrine filled in `Post::author`, then it would have to fetch the `User` and fill in `User::posts`, which would fetch the same `Post` again and fill it with the same `Post::author` and so on.

To force Doctrine to load `Post::author`, you have to manually make a new query and join `p.author`:
```php
$postRepository
    ->createQueryBuilder('p')
    ->select('p', 'a')
    ->innerJoin('p.author', 'a') // NOTE
    ->getQuery()
    ->getResult()
;
```

Now Doctrine will fill in `Post::author`, so when you call `Post::getAuthor()` no new database query is made.

#### n+1 problem
Knowing the behaviour of lazy loading is very important to avoid the "n+1 problem". Suppose that we have updated our blog site so that multiple people can collaborate to write one post, so each post can have multiple authors. Instead of `Post::author`, we have `Post::authors`.

```php
$posts = $postRepository->findAll();
foreach ($posts as $post) {
    $authors = $post->getAuthors();
    // display post title and names of authors
}
```

Thhe code above seems like a perfectly valid way to get all posts and their authors. Indeed, the code does work, but has a very big performance issue.

Since `Post::authors` is now a collection, it is not loaded when we call `$postRepository->findAll()`. So, when we iterate through each post one by one and call `getAuthors()`, we are making a database query for every post on the site. This is called the "n+1 problem" because we are making `n+1` queries: 1 query to get all posts, and `n` queries to get the authors of each post.

To fix this, we need to tell Doctrine to fetch the authors (or their usernames at least) along with the posts. This is a regular join:
```php
$posts = $postRepository->createQueryBuilder('p')->leftJoin('p.authors', 'a')->select('p', 'a')->getQuery()->getResult();
foreach ($posts as $post) {
    $authors = $post->getAuthors();
    // display post title and names of authors
}
```

Now `Post::authors` comes populated with `User` objects, and calling `Post::getAuthors()` will not trigger any more database queries.

## Dependency Injection
So far we keep using variables like `$entityManager`, `$userRepository` without ever explaining where we got them from.

Symfony makes it very easy to get these variables. Simply include them as arguments to your route function, and specify their type (you must specify the type for this to work):
```php
#[Route('/')]
public function index(EntityManagerInterface $entityManager, UserRepository $userRepository): Response
{
    // now you can use $entityManager and $userRepository!
}
```

### Eliminating Simple Database Queries
For some pages, all you want to do is to get the relevant `User` or `Post` so that you can display its contents. For example:
```php
#[Route('/accounts/{id<\d+>}')] // <\d+> checks if `id` is an integer
public function accountView(int $id, UserRepository $userRepository): Response
{
    $user = $userRepository->find(id);
    // do stuff with $user
}
```

This is a pattern that is so common, that the Symfony developers let you request the `User` object directly, provided that the variable that stores the user ID is called `id`:
```php
#[Route('/accounts/{id<\d+>}')] // we call our user ID `id`
public function accountView(User $user): Response
{
    // now you already have $user!
}
```
The added benefit of using this is that Symfony even automatically returns an error 404 when the `User` is not found, which we forgot to include in the code where we manually query the `User`:
```php
#[Route('/accounts/{id<\d+>}')]
public function accountView(int $id, UserRepository $userRepository): Response
{
    $user = $userRepository->find(id);
    // we forgot to handle the "no such user" case!
    if ($user === null) {
        throw $this->createNotFoundException("Could not find user with ID $id");
    }
    // do stuff with $user
}
```