```js
{
    entities: {
        users: {
            1: {
              
                id: 1,
                first_name: "Michael",
                last_name: "Scott",
                email: "dundermanager@email.com",
                deck_ids: [1],
                friend_ids: [1],
                friend_requests: [2],
                friends_requested: [3],
                wins: [2, 3],
                losses: [3],
                points: 50
            },
        },
        decks: {
            1: {
                id: 1,
                name: "Deck 1",
                category: ["Animals", "Ocean", "Elementary"],
                cards: [1, 2],
                public: true,
            },
        },
        cards: {
            1: {
                id: 1,
                front: "Dolphin",
                back: "Aquatic mammal",
            },
            2: {
                id: 2,
                front: "Sea turtle",
                back: "Aquatic reptile",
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