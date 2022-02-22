# Frontend Routes and Components

## Organization for Frontend Components:
- Root
    - App
        - [Landing Component]
        - [Main Component]


## Landing Component
- `/`
    - `NavBar`
    - `SignupPage`

## Main Component - Not Logged In
- `/account`
    - redirects to `/account/auth/login_humpday/email_password`
- `/account/auth/login_humpday/email_password`
    - `LoginPage`
- `/account/auth/login_humpday/forgot_password`
    - `ForgotPasswordPage`

## Main Component - Logged In
- `SideBar` - when logged in, `SideBar` will be available at all times
    - `Homepage` button
    - Button for workspaceMenu modal
        - `WorkspaceMenu`
            - `WorkspacesDropdown`
            - `WorkspacesBar`
            - `BoardsIndex`
    - Button for user modal
        - Button to `/account/users/:userId`
        - Button to `/account/users/all`
        - Button to log out
- `/account`
    - `HomePage`
- `/account/workspaces/:workspaceId`
    - `WorkspacePage`
        - `RecentBoards`
        - `Members`
- `/account/boards/:boardId`
    - `Board Title`
    - `ViewsBar`
    - `MainTable`
        - `TableButtonsBar`
        - `Group`
            - `GroupTitle`
            - `Columns`
            - `Item`
            - `Cell`
        - `AddGroup`
- `/account/users/:userId`
    - `ProfilePage`
        - `PersonalInfo`
- `/account/users/all`
    - `UsersPage`

## Modals
- signup
- invite
- user
- workspaceMenu
- createWorkspace
- allWorkspaces
- createBoard
- editBoard
- boardSettings
- addItemColumnGroup
- addColumn
- personFilter
- advancedfilter
- sort
