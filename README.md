# μReddit

Reddit backend implemented with Rails featuring `Active Record`,`Migrations`, basic database(Active Record) `Validations` and `Associations`.

## 1. Setup & Commands

### Start PostgreSQL (If not started at boot)

```bash
systemctl status postgresql
systemctl start  postgresql
```

### Create project

```bash
rails new micro-reddit --database=postgresql
cd micro-reddit
```

### Create database

```bash
bin/rails db:create
```

### Generate models

```bash
bin/rails generate model User username:string

bin/rails generate model Post title:string url:string user:references

bin/rails generate model Comment body:text user:references post:references
```

### Run migrations

```bash
bin/rails db:migrate
```

### Open Rails console

```bash
bin/rails console
# or
bin/rails c
```

### Useful database commands

```bash
bin/rails db:migrate:status
bin/rails db:rollback
bin/rails db:reset
bin/rails db:drop db:create db:migrate
```

## 2. Rails Naming Conventions

| Component | Convention | Example |
|---|---|---|
| Model class | Singular, PascalCase | `User` |
| Model file | Singular, snake_case | `user.rb` |
| Database table | Plural, snake_case | `users` |
| Primary key | - | `users.id` |
| Foreign key | Singular model + `_id` | `user_id` |
| Controller | Plural, PascalCase | `PostsController` |
| Controller file | Plural, snake_case | `posts_controller.rb` |

**Examples:**

| Model | Table | Foreign key |
|---|---|---|
| `User` | `users` | `user_id` |
| `Post` | `posts` | `user_id` |
| `Comment` | `comments` | `user_id`, `post_id` |

**Remember:**
- Models are singular; database tables are plural.
- Model classes use PascalCase; filenames use snake_case.
- Rails uses these conventions to automatically connect models and tables.

## 3. Database Architecture (ERD)

```text
┌──────────────────┐
│      USERS       │
├──────────────────┤
│ PK  id           │
│     username     │
│     timestamps   │
└────────┬─────────┘
         │
         │ 1
         ├───────────────────┐
         │                   │
         │ *                 │ *
┌────────▼─────────┐  ┌──────▼────────────┐
│      POSTS       │  │     COMMENTS      │
├──────────────────┤  ├───────────────────┤
│ PK  id           │  │ PK  id            │
│     title        │  │     body          │
│     url          │  │ FK  user_id       │
│ FK  user_id      │  │ FK  post_id       │
│     timestamps   │  │     timestamps    │
└────────┬─────────┘  └───────────────────┘
         │                    ▲
         └────────────────────┘
                1       *
```
## 4. Active Record Associations

```text
User
 ├── has_many :posts
 └── has_many :comments

Post
 ├── belongs_to :user
 └── has_many   :comments

Comment
 ├── belongs_to :user
 └── belongs_to :post
```

>### `has_many`

Declares a one-to-many relationship.

```ruby
class User < ApplicationRecord
  has_many :posts
  has_many :comments
end
```

One user → many posts and comments.

>### `belongs_to`

Declares the owning side of a relationship. The foreign key is stored on this model's table.

```ruby
class Post < ApplicationRecord
  belongs_to :user
  has_many   :comments
end

class Comment < ApplicationRecord
  belongs_to :user
  belongs_to :post
end
```


### Build through associations

```ruby
user.posts.new(title: "Hello", url: "https://example.com")
```

Builds an unsaved post with `user_id` automatically assigned.

```ruby
user.posts.create(title: "Hello", url: "https://example.com")
```

Creates and saves the post in database.


## 5. Model Validations

Validations prevent invalid records from being saved through Active Record.

```ruby
# User
validates :username, presence: true, uniqueness: true

# Post
validates :title, presence: true
validates :url,   presence: true

# Comment
validates :body, presence: true
```

### Useful validation checks

```ruby
user.valid?
user.invalid?
user.errors.full_messages
user.save
user.save!
```

- `valid?` → checks validations.
- `save` → returns `false` if invalid.
- `save!` → raises an exception if invalid.
- `errors.full_messages` → displays validation errors.


## 6. Migrations & Database Concepts

### Migration

A version-controlled Ruby file describing database schema changes.

```bash
bin/rails generate migration AddSomethingToUsers
bin/rails db:migrate
```

### Model vs Migration

- **Model:** Ruby class; handles data, associations, validations.
- **Migration:** Defines or changes database tables and columns.
- **Schema:** Current database structure, recorded in `db/schema.rb`.

### References

```ruby
user:references
```

Generates:
- `user_id` foreign-key column.
- Database index on `user_id`.
- Foreign-key constraint when generated with the default options.

### Index

A database structure that speeds up lookups.

```sql
SELECT * FROM posts WHERE user_id = 1;
```

An index on `user_id` helps PostgreSQL find matching posts faster.

Trade-off: indexes consume storage and add overhead to writes.

### Foreign key vs Validation

- **Validation:** Rails-level check before saving.
- **Foreign key:** Database-level protection against references to nonexistent records.


## 7. Console Revision

```ruby
# Create records
user = User.create!(username: "jarif")
post = user.posts.create!(title: "Hello", url: "https://example.com")
comment = user.comments.create!(body: "Nice!", post: post)

# Find records
User.all
Post.find(1)
User.find_by(username: "jarif")

# Associations
user.posts
post.user
post.comments
comment.user
comment.post

# Inspect schema
User.column_names
Post.columns
```

---

**No controllers, views or frontend** 