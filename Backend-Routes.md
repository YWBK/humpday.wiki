# Backend Routes

## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `users`
- `POST /api/users` - sign up
- `GET /api/users` - shows all account members
- `GET /api/users/:id` - show user profile
- `PATCH /api/users/:id` - edit user information

### `accounts`
- `POST /api/accounts` - user may create new account at signup
- `GET /api/accounts/:id` - home page when logged in
- `PATCH /api/accounts/:id` - account owner may edit account
- `DELETE /api/accounts/:id` - account owner may delete account

### `workspaces`
- `POST /api/workspaces` - account member may create new workspace
- `PATCH /api/workspaces/:id` - workspace owner may edit workspace
- `DELETE /api/workspaces/:id` - workspace owner may delete workspace

### `boards`
- `POST /api/boards` - workspace member may create new board
- `PATCH /api/boards/:id` - board member may edit board
- `DELETE /api/boards/:id` - board owner may delete board

### `columns`
- `POST /api/columns` - board member may create column
- `PATCH /api/columns/:id` - board member may edit column
- `DELETE /api/columns/:id` - board member may delete column

### `groups`
- `POST /api/groups` - board member may create group
- `PATCH /api/groups/:id` - board member may edit group
- `DELETE /api/groups/:id` - board member may delete group

### `items`
- `POST /api/items` - board member may create item
- `PATCH /api/items/:id` - board member may edit item
- `DELETE /api/items/:id` - board member may delete item