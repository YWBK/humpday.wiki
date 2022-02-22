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
- `/:accountName`
    - redirects to `/:accountName/auth/login_humpday/email_password`
- `/:accountName/auth/login_humpday/email_password`
    - `LoginPage`
- `/:accountName/auth/login_humpday/forgot_password`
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
        - Button to `/:accountName/users/:userId`
        - Button to `/:accountName/users/all`
        - Button to log out
- `/:accountName`
    - `HomePage`
- `/:accountName/workspaces/:workspaceId`
    - `WorkspacePage`
        - `RecentBoards`
        - `Members`
- `/:accountName/boards/:boardId`
    - `Board Title`
    - `ViewsBar`
    - `MainTable`
        - `TableButtonsBar`
        - `Group`
            - `GroupTitle`
            - `Column`
            - `Item`
            - `Cell`
        - `AddGroup`
- `/:accountName/users/:userId`
    - `ProfilePage`
        - `PersonalInfo`
- `/:accountName/users/all`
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
