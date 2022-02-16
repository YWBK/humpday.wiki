# Database Schema

## `users`
| `column name`   | `data type` | `details`                      |
|-----------------|-------------|--------------------------------|
| id              | integer     | not null, unique, primary, key |
| email           | string      | not null, indexed, uniqe       |
| full_name       | string      | indexed                        |
| password_digest | string      | not null                       |
| session_token   | string      | not null, unique, indexed      |
| created_at      | timestamp   | not null                       |
| updated_at      | timestamp   | not null                       |
- `users` have many-to-many relationships with `workspaces`, `boards`, `items`, `updates`

## `workspaces`


## `boards`


## `favorites


## `tables`


## `groups`


## `items`


## `updates`


