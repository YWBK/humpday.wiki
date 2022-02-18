# Backend Routes

## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints
### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `users`
- `GET /api/users` - shows all account members
- `GET /api/users/:id` - show user profile
- `POST /api/users` - sign up
- `PATCH /api/users/:id` - edit user information

### `accounts`
- `POST /api/accounts` - user may create new account at signup
- `GET /api/accounts/:id` - home page when logged in
- `PATCH /api/accounts/:id` - account owner may edit account
- `DELETE /api/accounts/:id` - account owner may delete account

### `workspaces`
- `POST /api/accounts/:id/workspaces` - account member may create new workspace
- `GET /api/accounts/:id/workspaces` - account member may view all workspaces they are a workspace member of
- `GET /api/accounts/:id/workspaces/:id` - account member may view workspace they are a workspace member of
- `PATCH /api/accounts/:id/workspaces/:id` - workspace owner may edit workspace
- `DELETE /api/accounts/:id/workspaces/:id` - workspace owner may delete workspace

### `boards`
- `POST /api/accounts/:id/boards` - workspace member may create new board
- `GET /api/accounts/:id/boards` - workspace member may view all boards they are a board member of
- `GET /api/accounts/:id/board/:id` - workspace member may view board they are a board member of
- `PATCH /api/accounts/:id/boards/:id` - board owner may edit board; board member may edit board in accordance with permissions
- `DELETE /api/accounts/:id/boards/:id` - board owner may delete board

### `columns`
- `POST /api/accounts/:id/columns` - board owner or member may create column in accordance with permissions
- `PATCH /api/accounts/:id/columns/:id` - board owner or member may edit column in accordance with permissions
- `DELETE /api/accounts/:id/columns/:id` - board owner or member may delete column in accordance with permissions

### `groups`
- `POST /api/accounts/:id/groups` - board owner or member may create group in accordance with permissions
- `PATCH /api/accounts/:id/groups/:id` - board owner or member may edit group in accordance with permissions
- `DELETE /api/accounts/:id/groups/:id` - board owner or member may delete group in accordance with permissions

### `items`
- `POST /api/accounts/:id/boards/:id/items` - board owner or member may create item in accordance with permissions
- `GET /api/accounts/:id/boards/:id/items/:id` - board member may view item page
- `PATCH /api/accounts/:id/boards/:id/items/:id` - board owner or member may edit item in accordance with permissions
- `DELETE /api/accounts/:id/boards/:id/items/:id` - board owner or member may delete item in accordance with permissions