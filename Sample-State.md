```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "crystics",
                alias: 'jung park',
                tag: 1111,
                avatar: null (ActiveStorage)
            },
            2: {
                id: 2,
                username: "appacademy",
                alias: 'AAcademy',
                tag: 2222,
                avatar: null (ActiveStorage)
            },
            3: {
                id: 3,
                username: "helloworld"
                alias: 'hello',
                tag: 3333,
                avatar: null (ActiveStorage)
            }
        },
        friends: {
            1: {not sure what do here for relational data}
        },
        servers: {
            1: {
                id: 1,
                name: 'Goon Squad',
                server_image: null (ActiveStorage)
            },
            2: {
                id: 2,
                name: 'CodeSupport',
                server_image: null (ActiveStorage)
            }
        },
        channels: {
            1: {
                id: 1,
                name: 'daily-chat'
            },
            2: {
                id: 2,
                name: 'vacation-planning'
            },
            3: {
                id: ,
                name: 'trading'
            }
        },
        channel_messages: {
            1: {
                id: 1,
                message_body: 'Hey whats up!'
            },
            2: {
                id: 2,
                message_body: 'Im good hbu?'
            }
        },
        direct_messages: {
            1: {
                id: 1,
                message_body: 'Yo what time are you free to chill?'
            },
            2: {
                id: 2,
                message_body: 'After dinner around six'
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
    session: {id: 1}
}