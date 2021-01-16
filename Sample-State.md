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
                host_id: 2,
                server_image: null (ActiveStorage)
            },
            2: {
                id: 2,
                name: 'CodeSupport',
                host_id: 3,
                server_image: null (ActiveStorage)
            }
        },
        channels: {
            1: {
                id: 1,
                name: 'daily-chat',
                server_id: 3
            },
            2: {
                id: 2,
                name: 'vacation-planning',
                server_id: 4
            },
            3: {
                id: 3,
                name: 'trading',
                server_id: 5
            }
        },
        friends: {
            1: {
                id: 1,
                user_id: 1,
                friend_id: 2        
            },
            2: {
                id: 2,
                user_id: 2,
                friend_id: 3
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
                message_body: 'Hey whats up!'.,
                created_at: 2020/01/12 06:42:15,
                updated_at: 2020/01/12 08:45:15
            },
            2: {
                id: 2,
                message_body: 'Im good hbu?',
                created_at: 2020/01/13 03:45:15,
                updated_at: 2020/01/13 09:45:15
            }
        },   
    },
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        createAccount: [
            "username or password cannot be blank."
        ],
        createAccount_invalid_email: [
            "Not a valid email."
        ],
        createAccount_invalid_password: [
            "Password is too short, must be atleast 6 characters."
        ],
        login: [
            "Incorret username or password."
        ],
        server: [
            "Server cannot be blank."
        ],
        server_invalid_servername: [
            "This server does not exist, please try again."
        ]
    },
    session: {currentUserId: 1}
}