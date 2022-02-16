# Database Schema

## `users`
| `column name`   | `data type` | `details`                      |
|-----------------|-------------|--------------------------------|
| id              | integer     | not null, unique, primary key |
| email           | string      | not null, indexed, unique       |
| full_name       | string      | indexed                        |
| password_digest | string      | not null                       |
| session_token   | string      | not null, unique, indexed      |
| created_at      | timestamp   | not null                       |
| updated_at      | timestamp   | not null                       |
- `users` have many-to-many relationships with `workspaces`, `boards`, `items`, `updates`

## `workspaces`
| `column name`  | `data type` | `details`                     |
|----------------|-------------|-------------------------------|
| id             | integer     | not null, unique, primary key |
| workspace_name | string      | not null, indexed             |
| owner_id       | integer     | not null, foreign key         |
| created_at     | timestamp   | not null                      |
| updated_at     | timestamp   | not null                      |
- `owner_id` references `users`
- `workspaces` have many-to-many relationships with `users`

## `workspace_members`


## `boards`
## `board_members`


## `tables`


## `groups`


## `items`


## `updates`


