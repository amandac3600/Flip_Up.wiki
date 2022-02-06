## HTML
```GET /StaticPagesController#root```

## API Endpoints
### ```users```
- ```GET /api/users``` -returns a list of all users
- ```GET /api/users/:id``` -returns the profile of a particular user
- ```GET /api/users/:id/decks``` -returns all the decks for a particular user** (unsure)
- ```PATCH /api/users/:id``` -updates existing user 
- ```POST /api/users``` -signs up a new user

### ```sessions```
- ```POST /api/session``` -logs in the user
- ```DELETE /api/session``` -logs out the user

### ```decks```
- ```GET /api/decks``` -returns a list of all decks
- ```GET /api/decks/:id``` -returns the specific deck of flash cards
- ```PATCH /api/decks/:id``` -updates existing deck
- ```POST /api/decks``` -create a new deck
- ```DELETE /api/decks/:id``` -delete a deck

### ```cards```
- ```GET /api/cards``` -returns a list of all cards 
- ```GET /api/cards/:id``` -returns a specific card
- ```PATCH /api/cards/:id``` -updates existing card 
- ```POST /api/cards``` -create a new card 
- ```DELETE /api/cards/:id``` -delete a card 

