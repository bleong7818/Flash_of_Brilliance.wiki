## Users
* GET /api/users - returns the user's user page, list of classes, and list of decks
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
* GET /api/decks/card - returns relevant card (filtered by data/params)
* GET /api/decks/card/:id - returns specific card
* POST /api/decks/card - creates a card
* PATCH /api/decks/card/:id - edit a card
* DELETE /api/decks/card/:id - remove a card

