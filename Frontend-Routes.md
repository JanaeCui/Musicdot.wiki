# User-facing routes

## `/signup`
### Sign up page
This page displays a signup form
* `GET /signup`
* `POST /signup`

## `/`
### Home page
This page displays a couple of cards with events' genre, date, and venue, and logged-in users can click the card to navigate to the events page.
* `GET /`

## `/events/genres`
### Events page( get the events by genres)
This page can display events by genre for a logged-in user, as well as a navigation bar with login/signup or logout buttons. And the logged-in user can like the events, bookmark events, and purchase tickets. 
* `GET /events/genres`
* `POST /events/:id/bookmarks`
* `DELETE /events/:id/bookmarks`
* `POST /events/:id/tickets`
* `DELETE /events/:id/tickets`

## `/myevents`
### Personal events page
This page displays the user’s own personal events, and the logged-in user can upload, edit and delete his/her events.
* `GET /myevents`
* `POST /myevents/:id`
* `PUT /myevents/:id`
* `DELETE /myevents/:id`

## `/tickets`
### Tickets page
This page displays the user’s tickets, profile picture, and username.
* `GET /tickes`
* `POST /tickets/:id`
* `PUT /tickets/:id`
* `DELETE /tickets/:id`

## `/bookmarks`
### Bookmarks page
This page displays the user’s bookmarks.
* `GET /bookmarks`
* `POST /bookmarks/:id`
* `PUT /bookmarks/:id`
* `DELETE /bookmarks/:id`

## `/uploadevents`
### Post events page
This page displays a form and logged-in users can post their own events with tile, date, price, venue, pictures and music sample.
* `GET /uploadevents` 
* `POST /uploadevents`