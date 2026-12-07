# Turn On Foreign Key Constraint Enforcement

By default, SQLite does not check and enforce [foreign key
constraints](https://www.sqlite.org/foreignkeys.html) even if they are built in
to your schema.

```sql
sqlite> pragma foreign_keys;
┌──────────────┐
│ foreign_keys │
├──────────────┤
│ 0            │
└──────────────┘
```

Here is some setup for what follows -- `books` and `authors` tables with an
`author_id` foreign key between them.

```sql
sqlite> create table authors (
(x1...>   id integer primary key,
(x1...>   name text not null
(x1...> );
sqlite> create table books (
(x1...>   id integer primary key,
(x1...>   title text not null,
(x1...>   author_id integer not null references authors (id) on delete cascade
(x1...> );
sqlite> insert into authors (id, name) values (1, 'Ursula K. Le Guiin'), (2, 'Octavia E. Butler');
sqlite> insert into books (title, author_id) values
   ...>   ('The Left Hand of Darkness', 1),
   ...>   ('The Parable of the Sower', 2),
   ...>   ('Kindred', 2);
```

Without foreign key constraints being checked, it is possible for all kinds of
data integrity violations to be made. That's things like insertions of invalid
foreign keys or deletions that silently break a reference.

```sql
sqlite> insert into books (title, author_id) values ('Fake Book', 123);
sqlite> .headers on
sqlite> .mode box
sqlite> select * from books;
┌────┬───────────────────────────┬───────────┐
│ id │           title           │ author_id │
├────┼───────────────────────────┼───────────┤
│ 1  │ The Left Hand of Darkness │ 1         │
│ 2  │ The Parable of the Sower  │ 2         │
│ 3  │ Kindred                   │ 2         │
│ 4  │ Fake Book                 │ 123       │
└────┴───────────────────────────┴───────────┘
sqlite> delete from authors where id = 1;
sqlite> select * from books;
┌────┬───────────────────────────┬───────────┐
│ id │           title           │ author_id │
├────┼───────────────────────────┼───────────┤
│ 1  │ The Left Hand of Darkness │ 1         │
│ 2  │ The Parable of the Sower  │ 2         │
│ 3  │ Kindred                   │ 2         │
│ 4  │ Fake Book                 │ 123       │
└────┴───────────────────────────┴───────────┘
```

Notice I can add a book for author `123` even though there is no corresponding
record in `authors`. Then when I delete the author with id `1`, the `books`
table still has the record pointing to `author_id` of `1`.

To avoid these kinds of holes ending up in our data, we need to turn on foreign
key checking. This is a per-connection setting.

```sql
sqlite> pragma foreign_keys = on;
sqlite> pragma foreign_keys;
┌──────────────┐
│ foreign_keys │
├──────────────┤
│ 1            │
└──────────────┘
sqlite> insert into books (title, author_id) values ('Another Fake', 42);
Runtime error: FOREIGN KEY constraint failed (19)
sqlite> delete from authors where id = 2;
sqlite> select * from books;
┌────┬───────────────────────────┬───────────┐
│ id │           title           │ author_id │
├────┼───────────────────────────┼───────────┤
│ 1  │ The Left Hand of Darkness │ 1         │
│ 4  │ Fake Book                 │ 123       │
└────┴───────────────────────────┴───────────┘
```

A similar insert to the above gets blocked with an error. And because of the
`on delete cascade` on the foreign key, the corresponding book records get
deleted when we delete an author.
