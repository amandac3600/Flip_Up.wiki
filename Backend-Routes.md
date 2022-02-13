## HTML
```GET /StaticPagesController#root```

## API Endpoints
### ```users```
- ```GET /api/users/search``` -returns a list of all users
- ```GET /api/users/search/:keyword``` -returns a list of all users with username's matching the keyword
- ```GET /api/users/:id``` -returns the profile of a particular user
- ```GET /api/users/current``` -returns the profile of the logged in user
- ```GET /api/users/friends``` -returns all data for all friend users including pending and outgoing requests
- ```PATCH /api/users/friends``` -updates friend data for user and friend
- ```PATCH /api/users``` -updates existing user 
- ```POST /api/users/register``` -signs up a new user
- ```POST /api/users/login``` -logs in the user

### ```decks```
- ```GET /api/decks/:id``` -returns the specific deck
- ```GET /api/decks/user/:user_id``` -returns all decks created by the user id. only public decks unless the creator is logged in
- ```PATCH /api/decks/:id``` -updates existing deck
- ```POST /api/decks``` -create a new deck
- ```DELETE /api/decks/:id``` -delete a deck
- ```GET /api/decks/search``` -returns a list of all public and user created decks
- ```GET /api/decks/search/:filters``` -returns a list of all public and user created decks matching the filters

### ```cards```
- ```GET /api/cards/deck/:deck_id``` -returns a list of all cards belonging to the deck
- ```GET /api/cards/:id``` -returns a specific card
- ```PATCH /api/cards/:id``` -updates existing card 
- ```POST /api/cards/deck/:deck_id``` -create a new card for the deck belonging to the deck
- ```DELETE /api/cards/:id``` -delete a card 

