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
- `POST /api/accounts/:account_id/workspaces` - account member may create new workspace
- `GET /api/accounts/:account_id/workspaces` - account member may view all workspaces they are a workspace member of
- `GET /api/accounts/:account_id/workspaces/:id` - account member may view workspace they are a workspace member of
- `PATCH /api/accounts/:account_id/workspaces/:id` - workspace owner may edit workspace
- `DELETE /api/accounts/:account_id/workspaces/:id` - workspace owner may delete workspace

### `workspace_members`
- `GET /api/accounts/:account_id/workspace_members` - shows all workspace members

### `boards`
- `POST /api/accounts/:account_id/boards` - workspace member may create new board
- `GET /api/accounts/:account_id/boards` - workspace member may view all boards they are a board member of
- `GET /api/accounts/:account_id/board/:id` - workspace member may view board they are a board member of
- `PATCH /api/accounts/:account_id/boards/:id` - board owner may edit board; board member may edit board in accordance with permissions
- `DELETE /api/accounts/:account_id/boards/:id` - board owner may delete board

### `columns`
- `POST /api/columns` - board owner or member may create column in accordance with permissions
- `PATCH /api/columns/:id` - board owner or member may edit column in accordance with permissions
- `DELETE /api/columns/:id` - board owner or member may delete column in accordance with permissions

### `groups`
- `POST /api/groups` - board owner or member may create group in accordance with permissions
- `PATCH /api/groups/:id` - board owner or member may edit group in accordance with permissions
- `DELETE /api/groups/:id` - board owner or member may delete group in accordance with permissions

### `items`
- `POST /api/items` - board owner or member may create item in accordance with permissions
- `GET /api/items/:id` - board member may view item page
- `PATCH /api/items/:id` - board owner or member may edit item in accordance with permissions
- `DELETE /api/items/:id` - board owner or member may delete item in accordance with permissions