```js
{
    entities: {
        users: {
            current: {
                id: 1,
                first_name: "Michael",
                last_name: "Scott",
                email: "dundermanager@email.com",
                username: 'MScott',
                deckIds: [1, 2, 3],
                friendIds: [1, 2],
                outgoingFriendRequests: [3,4,19,20,44,99],
                pendingFriendRequests: [5],
                wins: [2, 3],
                losses: [3],
                points: 50,
                icon: '128044'
            },
            friends: {
              2: {
                id: 3,
                first_name: "Pam",
                last_name: "Halpert",
                email: "secretary@email.com",
                username: 'Artist',
                deckIds: [6,8],
                friendIds: [3,4],
                outgoingFriendRequests: [7],
                pendingFriendRequests: [11,14,15],
                wins: [2, 3],
                losses: [3],
                points: 50,
                icon: '128044'
              }
            },
            search: [{
              email: 'dschrute@email.com',
              icon: '128048',
              id: 5,
              username: 'dschrute'
            }]
        },
        decks: {
            1: {
                id: 1,
                name: "Deck 1",
                category: ["Animals", "Ocean", "Elementary"],
                cardIds: [1, 2],
                public: true,
                userId: 1
            },
        },
        cards: {
            1: {
                id: 1,
                front: "Dolphin",
                back: "Aquatic mammal",
                count: 2,
                reviewed: '2022-02-11T04:27:18.952Z'
            },
            2: {
                id: 2,
                front: "Sea turtle",
                back: "Aquatic reptile",
                count: 15,
                reviewed: '2022-02-11T04:27:18.952Z'
            },
        },
    },
    ui: {
        loading: true / false
    },
    errors: {
        session: ["Incorrect username/password"],
        deck: ["Name can't be blank", "Must select privacy"],
        card: ["Front can't be blank", "Back can't be blank"]
    },
    session: { 
        currentUserId: 1 
    }
}      
```