# MVP List
## 1. Hosting on Heroku (0.5 days)
## 2. Splash/Authentication (2 days)
## 3. Workspaces & Boards (1.5 days)
- The workspace navbar can be expanded and collapsed using a expand/collapse button
- When expanded, the navbar has a dropdown menu of User's workspaces; the current workspace is selected
- The dropdown includes:
    - search bar
    - favorites section
    - list of all of User's workspaces
    - Add workspace button
    - Browse all link that expands the navbar to cover the full page
- Below the dropdown, are three list items
    - Add - User can add a new board
    - Filters - User can filter the workspace's boards by privacy (Main, Private, or Sharable)
    - Search - User can search for a board by name
- Further below are a list of the workspace's boards
- User can select a board to open its show page
- By default, the board show page contains:
    - Board name
        - User can click the name to rename the board
    - An unselected star the User can use to favorite a board
    - A Main Table
        - The Main Table contains 2 groups named 'Group Title', each with multiple items named 'Item n'
        - The first group has 3 items and the second group has 2 items.
        - Item 1 is assigned to User and has a status of Working On It and a due date of creation date + 2 days
        - Item 2 has a status of Done with a due date of creation date
        - Item 3 has a due date of creation date + 1 day
        - Item 4 has a due date of creation date
        - Item 5 has a due date of creation date + 2 days
- User can add views to the board
## 4. Tables (2.5 days)
- 
## 5. Groups (0.5 days) 
## 6. Items (2.5 days)
- Each item has its own page
    - The page opens on top of the board
    - While the page is open, users can still use the board
    - Items have 3 default views:
        - Updates
            - Users can write updates on item pages
            - Users can like and reply to updates
        - Files
        - Activity Log
            - Changes to Item columns are logged here
            - Item updates are not logged here
- Items always have the following columns:
    - Selection box
        - User may select at multiple items
        - Ctrl + click is an alternative way for users to select items
        - Selected items can be duplicated, with or without their updates, deleted, or moved to group or board
    - Item name
        - Clicking on name allows for renaming of item
    - Conversation
        - Clicking on conversation opens the item page's Updates view.
- Items have 3 default columns that can be deleted:
    - Person
        - Clicking here opens a search bar to find other users by names, roles, or teams
        - Users may also choose to invite a new member by email
    - Date
        - Clicking here opens a calendar for user to select a due date
        - Users may optionally select a time
        - By default dates are displayed as Mmm, dd, but can also include the year as yyyy and time
    - Status
        - None (grey) (default)
        - Working on it (orange)
        - Stuck (red)
        - Done (green)
- Columns can be added to items
- Items can be clicked and dragged to reposition within a group or to a different group
- Column headers can be clicked and dragged to resize column width
- 
## 7. Production README (0.5 days)
## Bonuses
- Chart View
    - A bar graph where the x and y axes are status and count, respectively
- Kanban View
    - A Kanban Board where the columns are statuses and cards are items
- Gantt View
    - A Gantt chart where bars are bars are item due dates and bar colors are groups.