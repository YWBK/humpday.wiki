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
- `GET /api/workspaces` - account member may view index of all workspaces they are a workspace member of
- `GET /api/workspaces/:id` - account member may view workspace they are a workspace member of
- `PATCH /api/workspaces/:id` - workspace owner may edit workspace
- `DELETE /api/workspaces/:id` - workspace owner may delete workspace

### `boards`
- `POST /api/boards` - workspace member may create new board
- `GET /api/boards` - workspace member may view index of all boards they are a board member of
- `GET /api/boards/:id` - workspace member may view board they are a board member of
- `PATCH /api/boards/:id` - board owner may edit board; board member may edit board in accordance with board permissions
- `DELETE /api/boards/:id` - board owner may delete board

### `columns`
- `POST /api/columns` - board owner may create column; board member may create column in accordance with board permissions
- `PATCH /api/columns/:id` - board owner may edit column; board member may edit column in accordance with board permissions
- `DELETE /api/columns/:id` - board owner may delete column; board member may delete column in accordance with board permissions

### `groups`
- `POST /api/groups` - board owner may create group; board member may create group in accordance with board permissions
- `PATCH /api/groups/:id` - board owner may edit group; board member may edit group in accordance with board permissions
- `DELETE /api/groups/:id` - board owner may delete group; board member may delete group in accordance with board permissions

### `items`
- `POST /api/items` - board owner may create item; board member may create item in accordance with board permissions
- `PATCH /api/items/:id` - board owner may edit item; board member may edit item in accordance with board permissions
- `DELETE /api/items/:id` - board owner may delete item; board member may delete item in accordance with board permissions