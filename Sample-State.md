```js
{
     entities: {
        users: {
            1: {
                id: 1,
                username: "crystics",
                tag: 1111,
                avatar: null (ActiveStorage)
            },
            2: {
                id: 2,
                username: "appacademy",
                tag: 2222,
                avatar: null (ActiveStorage)
            },
            3: {
                id: 3,
                username: "helloworld",
                tag: 3333,
                avatar: null (ActiveStorage)
            }
        },
        servers: {
            1: {
                id: 1,
                name: 'Goon Squad',
                hostId: 2,
                serverImage: null (ActiveStorage),
            },
            2: {
                id: 2,
                name: 'CodeSupport',
                hostId: 3,
                serverImage: null (ActiveStorage)
            }
        },
        channels: {
            1: {
                id: 1,
                name: 'daily-chat',
                serverId: 3
            },
            2: {
                id: 2,
                name: 'vacation-planning',
                serverId: 4
            },
            3: {
                id: 3,
                name: 'trading',
                serverId: 5
            }
        },
        friends: {
            1: {
                id: 1,
                friendId: 2        
            },
            2: {
                id: 2,
                friendId: 3
            }
        },
        conversations: {
            1: {
                id: 1,
                name: 'crystics'
            },
            2: {
                id: 2,
                name: 'crystics, bob, imollah'
            },
            3: {
                id: 3,
                name: 'bob'
            }
        },
        messages: {
            1: {
                id: 1,
                messageBody: 'Hey whats up!',
                senderId: 1,
                messageableType: 'channel',
                messageableId: 5,
                createdAt: 2020/01/12 06:42:15,
                updatedAt: 2020/01/12 08:45:15
            },
            2: {
                id: 2,
                messageBody: 'Im good hbu?',
                senderId: 2,
                messageableType: 'conversation',
                messageableId: 5,
                createdAt: 2020/01/13 03:45:15,
                updatedAt: 2020/01/13 09:45:15
            }
        },   
    },
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        createAccount: ["username or password cannot be blank."],
        createAccount_invalid_email: ["Not a valid email."],
        createAccount_invalid_password: ["Password is too short, must be atleast 6 characters."],
        login: ["Incorret username or password."],
        server: ["Server cannot be blank."],
        server_invalid_servername: ["This server does not exist, please try again."]
    },
    session: {currentUserId: 1}
}