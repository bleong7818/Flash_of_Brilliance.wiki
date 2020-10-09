## Users
* GET /api/users/:id - returns the user's user page, list of classes, and list of decks
* POST /api/users - sign up

## Session
* POST /api/session - log in
* DELETE /api/session - log out

## Decks
* GET /api/decks - returns relevant decks (filtered by data/params)
* GET /api/decks/:id - returns specific deck
* POST /api/decks - creates a deck
* PATCH /api/decks/:id - edit a deck
* DELETE /api/decks/:id - remove a deck

## Flashcards
* GET /api/card/:id - returns specific card
* POST /api/card - creates a card
* PATCH /api/cards/:id - edit a card
* DELETE /api/cards/:id - remove a card

