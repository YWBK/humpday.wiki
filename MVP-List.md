# MVP List
## 1. Hosting on Heroku (0.5 days)
## 2. Splash/Authentication (2 days)
## 3. Workspaces & Boards (1.5 days)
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