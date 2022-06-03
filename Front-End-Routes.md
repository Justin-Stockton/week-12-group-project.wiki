# User-facing routes

## `/`

This page displays a splash page for a non-logged in User.

- `GET /`

## `/users`

This is the route that displays the log-in and sign-up pages and allows Users to sign-up, log-in, or use the Demo user.

- `GET /login`
- `POST /login`
- `GET /signup`
- `POST /signup`
- `POST /logout`
- `POST /demo`

- `GET /games`

## `/games`

This is the route that gives users access to games and their reviews.

- `GET /games`
- `GET /games/:gameId`
- `POST /games/:gameId`


- `GET /reviews`

## `/reviews`

This is the route that gives users access to reviews of games.

- `GET /reviews`
- `GET /reviews/:reviewId`
- `POST /reviews/:reviewId`
- `POST /reviews/:reviewId/edit`
- `POST /reviews/:reviewId/delete`

- `GET /gamesRack`

## `/gamesRack`

This is the route that gives users access to their different game racks.

- `GET /gamesRack`
- `GET /gamesRack/:gamesRackId`
- `POST /gamesRack/:gamesRackId`
- `POST /gamesRack/:gamesRackId/edit`
- `POST /gamesRack/:gamesRackId/delete`
