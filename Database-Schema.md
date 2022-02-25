# Database Schema

## `users`
| `column name`   | `data type` | `details`                      |
|-----------------|-------------|--------------------------------|
| id              | integer     | not null, unique, primary key  |
| email           | string      | not null, indexed              |
| account_id      | integer     | not null, indexed, foreign key |
| full_name       | string      | not null, indexed              |
| password_digest | string      | not null                       |
| session_token   | string      | not null, unique, indexed      |
| created_at      | datetime    | not null                       |
| updated_at      | datetime    | not null                       |
- `account_id` references `accounts` 
- `users` have many-to-many relationships with `workspaces`, `boards`, `items`
- index on `[:account_id, :email], unique: true`

## `accounts`
| `column name`    | `data type` | `details`                             |
|------------------|-------------|---------------------------------------|
| id               | integer     | not null, unique, primary key         |
| account_name     | string      | not null, unique, indexed             |
| account_owner_id | integer     | not null, unique, indexed, foreign key|
| created_at       | datetime    | not null                              |
| updated_at       | datetime    | not null                              |
- `account_owner_id` references `users`

## `workspaces`
| `column name`      | `data type` | `details`                     |
|--------------------|-------------|-------------------------------|
| id                 | integer     | not null, unique, primary key |
| workspace_name     | string      | not null, indexed             |
| workspace_owner_id | integer     | not null, indexed, foreign key|
| account_id         | integer     | not null, indexed, foreign key|
| board_ids          | array       | not null, indexed             |
| created_at         | datetime    | not null                      |
| updated_at         | datetime    | not null                      |
- `workspace_owner_id` references `users`
- `account_id` references `accounts`
- `workspaces` have many-to-many relationships with `users`
- `board_ids` is an array of ids referencing `boards`

## `workspace_members`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| id            | integer     | not null, unique, primary key  |
| workspace_id  | integer     | not null, indexed, foreign key |
| user_id       | integer     | not null, indexed, foreign key |
| created_at    | datetime    | not null                       |
| updated_at    | datetime    | not null                       |
- `workspace_id` references `workspaces`
- `user_id` references `users`
- this is a joins table

## `boards`
| `column name`     | `data type` | `details`                      |
|-------------------|-------------|--------------------------------|
| id                | integer     | not null, unique, primary key  |
| board_name        | string      | not null, indexed, foreign key |
| workspace_id      | integer     | not null, indexed, foreign key |
| board_owner_id    | integer     | not null, indexed, foreign key |
| board_permissions | integer     | not null                       |
| column_ids        | array       | not null, indexed              |
| group_ids         | array       | not null, indexed              |
| created_at        | datetime    | not null                       |
| updated_at        | datetime    | not null                       |
- `workspace_id` references `workspaces`
- `board_owner_id` references 
- `boards` have a many-to-many relationship with `users`
- `column_ids` and `group_ids` are arrays of ids referencing `columns` and `groups`, respectively

## `board_members`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| id            | integer     | not null, unique, primary key  |
| board_id      | integer     | not null, indexed, foreign key |
| user_id       | integer     | not null, indexed, foreign key |
| created_at    | datetime    | not null                       |
| updated_at    | datetime    | not null                       |
- `board_id` references `board`
- `user_id` references `users`
- this is a joins table

## `columns`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| id            | integer     | not null, unique, primary key  |
| column_name   | string      | not null                       |
| column_type   | string      | not null                       |
| board_id      | integer     | not null, indexed, foreign key |
| created_at    | datetime    | not null                       |
| updated_at    | datetime    | not null                       |
- `board_id` references `boards`
- `columns` have a many-to-many relationship with `items`

## `groups`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| id            | integer     | not null, unique, primary key  |
| group_name    | string      | not null                       |
| group_color   | string      | not null                       |
| board_id      | integer     | not null, indexed, foreign key |
| item_ids      | array       | not null, indexed              |
| created_at    | datetime    | not null                       |
| updated_at    | datetime    | not null                       |
- `board_id` references `boards`
- `item_ids` is an array of ids referencing `items`

## `items`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| id            | integer     | not null, unique, primary key  |
| item_name     | string      |                                |
| group_id      | integer     | not null, indexed, foreign key |
| created_at    | datetime    | not null                       |
| updated_at    | datetime    | not null                       |
- `group_id` references `groups`
- `items` have many-to-many relationships with `users`

## `cells`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| id            | integer     | not null, unique, primary key  |
| column_id     | integer     | not null, indexed, foreign key |
| item_id       | integer     | not null, indexed, foreign key |
| created_at    | datetime    | not null                       |
| updated_at    | datetime    | not null                       |
- `column_id` references `columns`
- `item_id` references `items`
- this is a joins table


## `item_persons`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| id            | integer     | not null, unique, primary key  |
| cell_id       | integer     | not null, indexed, foreign key |
| person_id     | integer     | not null, indexed, foreign key |
| created_at    | datetime    | not null                       |
| updated_at    | datetime    | not null                       |
- `cell_id` references `cells`
- `person_id` references `users`
- this is a joins table

## `statuses`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| id            | integer     | not null, unique, primary key  |
| cell_id       | integer     | not null, indexed, foreign key |
| status        | string      |                                |
| created_at    | datetime    | not null                       |
| updated_at    | datetime    | not null                       |
- `cell_id` references `cells`

## `dates`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| id            | integer     | not null, unique, primary key  |
| cell_id       | integer     | not null, indexed, foreign key |
| date          | date        |                                |
| created_at    | datetime    | not null                       |
| updated_at    | datetime    | not null                       |
- `cell_id` references `cells`

