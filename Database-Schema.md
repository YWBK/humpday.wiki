# Database Schema

## `users`
| `column name`   | `data type` | `details`                      |
|-----------------|-------------|--------------------------------|
| id              | integer     | not null, unique, primary key  |
| email           | string      | not null, indexed              |
| account_id      | string      | not null, indexed, foreign key |
| full_name       | string      | indexed                        |
| password_digest | string      | not null                       |
| session_token   | string      | not null, unique, indexed      |
| created_at      | timestamp   | not null                       |
| updated_at      | timestamp   | not null                       |
- `account_id` references `accounts 
- `users` have many-to-many relationships with `workspaces`, `boards`, `items`
- index on `[:account_id, :email], unique: true`

## `accounts`
| `column name`    | `data type` | `details`                     |
|------------------|-------------|-------------------------------|
| id               | integer     | not null, unique, primary key |
| account_name     | string      | not null, indexed             |
| account_owner_id | string      | not null, indexed, foreign key|
| created_at       | timestamp   | not null                      |
| updated_at       | timestamp   | not null                      |
- `account_owner_id` references `users`

## `workspaces`
| `column name`      | `data type` | `details`                     |
|--------------------|-------------|-------------------------------|
| id                 | integer     | not null, unique, primary key |
| workspace_name     | string      | not null, indexed             |
| workspace_owner_id | integer     | not null, indexed, foreign key|
| account_id         | integer     | not null, indexed, foreign key|
| created_at         | timestamp   | not null                      |
| updated_at         | timestamp   | not null                      |
- `workspace_owner_id` references `users`
- `account_id` references `accounts`
- `workspaces` have many-to-many relationships with `users`

## `workspace_members`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| id            | integer     | not null, unique, primary key  |
| workspace_id  | integer     | not null, indexed, foreign key |
| user_id       | integer     | not null, indexed, foreign key |
| created_at    | timestamp   | not null                       |
| updated_at    | timestamp   | not null                       |
- `workspace_id` references `workspaces`
- `user_id` references `users`
- this is a joins table

## `boards`
| `column name`     | `data type` | `details`                      |
|-------------------|-------------|--------------------------------|
| id                | integer     | not null, unique, primary key  |
| board_name        | integer     | not null, indexed, foreign key |
| workspace_id      | integer     | not null, indexed, foreign key |
| board_owner_id    | integer     | not null, indexed, foreign key |
| board_permissions | string      | not null                       |
| created_at        | timestamp   | not null                       |
| updated_at        | timestamp   | not null                       |
- `workspace_id` references `workspaces`
- `board_owner_id` references 
- `boards` have a many-to-many relationship with `users`

## `board_members`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| id            | integer     | not null, unique, primary key  |
| board_id      | integer     | not null, indexed, foreign key |
| user_id       | integer     | not null, indexed, foreign key |
| created_at    | timestamp   | not null                       |
| updated_at    | timestamp   | not null                       |
- `board_id` references `board`
- `user_id` references `users`
- this is a joins table

## `columns`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| id            | integer     | not null, unique, primary key  |
| column_name   | string      | not null                       |
| board_id      | integer     | not null, indexed, foreign key |
| created_at    | timestamp   | not null                       |
| updated_at    | timestamp   | not null                       |
- `board_id` references `boards`
- `columns` have a many-to-many relationship with `items`

## `groups`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| id            | integer     | not null, unique, primary key  |
| group_name    | string      | not null                       |
| group_color   | string      | not null                       |
| board_id      | integer     | not null, indexed, foreign key |
| created_at    | timestamp   | not null                       |
| updated_at    | timestamp   | not null                       |
- `board_id` references `boards`

## `items`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| id            | integer     | not null, unique, primary key  |
| item_name     | string      |                                |
| group_id      | integer     | not null, indexed, foreign key |
| created_at    | timestamp   | not null                       |
| updated_at    | timestamp   | not null                       |
- `group_id` references `groups`
- `items` have many-to-many relationships with `users`

## `cells`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| id            | integer     | not null, unique, primary key  |
| column_id     | integer     | not null, indexed, foreign key |
| item_id       | integer     | not null, indexed, foreign key |
| created_at    | timestamp   | not null                       |
| updated_at    | timestamp   | not null                       |
- `column_id` references `columns`
- `item_id` references `items`
- this is a joins table


## `item_persons`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| id            | integer     | not null, unique, primary key  |
| cell_id       | integer     | not null, indexed, foreign key |
| person_id     | integer     | not null, indexed, foreign key |
| created_at    | timestamp   | not null                       |
| updated_at    | timestamp   | not null                       |
- `cell_id` references `cells`
- `person_id` references `users`
- this is a joins table

## `statuses`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| id            | integer     | not null, unique, primary key  |
| cell_id       | integer     | not null, indexed, foreign key |
| board_id      | integer     | not null, indexed, foreign key |
| status        | string      |                                |
| created_at    | timestamp   | not null                       |
| updated_at    | timestamp   | not null                       |
- `cell_id` references `cells`
- `board_id` references `boards`

## `dates`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| id            | integer     | not null, unique, primary key  |
| cell_id       | integer     | not null, indexed, foreign key |
| board_id      | integer     | not null, indexed, foreign key |
| date          | date        |                                |
| created_at    | timestamp   | not null                       |
| updated_at    | timestamp   | not null                       |
- `cell_id` references `cells`
- `board_id` references `boards`

## `timelines`

| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| id            | integer     | not null, unique, primary key  |
| cell_id       | integer     | not null, indexed, foreign key |
| board_id      | integer     | not null, indexed, foreign key |
| start_date    | date        |                                |
| end_date      | date        |                                |
| created_at    | timestamp   | not null                       |
| updated_at    | timestamp   | not null                       |
- `cell_id` references `cells`
- `board_id` references `boards`


