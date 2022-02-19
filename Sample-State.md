# Sample State

``` javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                email: "bkim@xyz.com",
                accountId: 1,
                fullName: 'bill kim',
            },
            2: {
                id: 2,
                email: "jdoe@xyz.com",
                accountId: 1,
                fullName: 'john doe'
            }
        },
        accounts: {
            1: {
                id: 1,
                accountName: 'xyz',
                accountOwnerId: 1
            }
        },
        workspaces: {
            1: {
                id: 1,
                workspaceName: 'ws1',
                workspaceOwnerId: 1,
                accountId: 1
            }
        },
        workspaceMembers: {
            1: {
                id: 1,
                workspaceId: 1,
                userId: 1
            },
            2: {
                id: 2,
                workspaceId: 1,
                userId: 2
            }
        },
        boards: {
            1: {
                id: 1,
                boardName: 'board1',
                workspaceId: 1,
                boardOwnerId: 1,
                boardPermissions: 4,
            }
        },
        boardMembers: {
            1: {
                id: 1,
                boardId: 1,
                userId: 1
            },
            2: {
                id: 2,
                boardId: 1,
                userId: 2
            }
        },
        columns: {
            1: {
                id: 1,
                columnName: 'unnamed',
                boardId: 1
            },
            2: {
                id: 2,
                columnName: 'person',
                boardId: 1
            },
            3: {
                id: 3,
                columnName: 'status',
                boardId: 1
            },
            4: {
                id: 4,
                columnName: 'date',
                boardId: 1                
            },
        },
        groups: {
            1: {
                id: 1,
                groupName: 'Group Title',
                groupColor: 'blue',
                boardId: 1
            },
            2: {
                id: 2,
                groupName: 'Group Title',
                groupColor: 'green',
                boardId: 1
            }
        },
        items: {
            1: {
                id: 1,
                itemName: 'Item 1',
                groupId: 1
            },
            2: {
                id: 2,
                itemName: 'Item 2',
                groupId: 2
            }
        },
        cells: {
            1: {
                id: 1,
                columnId: 1,
                itemId: 1
            },
            2: {
                id: 2,
                columnId: 2,
                itemId: 1
            },
            3: {
                id: 3,
                columnId: 3,
                itemId: 1
            },
            4: {
                id: 4,
                columnId: 4,
                itemId: 1
            },
            5: {
                id: 5,
                columnId: 1,
                itemId: 2
            },
            6: {
                id: 6,
                columnId: 2,
                itemId: 2
            },
            7: {
                id: 7,
                columnId: 3,
                itemId: 2
            },
            8: {
                id: 8,
                columnId: 4,
                itemId: 2
            }
        },
        item_persons: {
            1: {
                id: 1,
                itemId: 1,
                personId: 1
            },
            2: {
                id: 2,
                itemId: 2,
                personId: 2
            }
        },
        statuses: {
            1: {
                id: 1,
                itemId: 1,
                status: 'Working On It'
            },
            2: {
                id: 2,
                itemId: 2,
                status: ''
            }
        },
        dates: {
            1: {
                id: 1,
                itemId: 1,
                date: 03-11-2022
            },
            2: {
                id: 2,
                itemId: 2,
                date: ''
            }
        },
    },
    session: {
        currentUserId: 1
    },
    ui: {
        signupModal: false 
    },
    errors: {
        login: ['Incorrect email or password.'],
        workspaceOwnerPermission: ['This action is available only for workspace owner'],
        boardOwnerPermission: ['This action is available only for board owner'],
        boardPermission: ['You do not have permission to do this action']
    },
}
```