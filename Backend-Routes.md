# Routes
each route should be proceeded with '/api'

## User Authentication and Authorization
* `/users/:id` 'GET' returns the current user info
* `/users/login` 'POST' logs in a current user
* `/users/signup` 'POST' creates a new user, logs them in as the current user, and returns the current user's info

## Animals
* `/animals` 'GET' returns all animals
* `/user/:userId/animals` 'GET' returns all of the animals created by the current user
* `/animals/:id` 'GET' returns the details of an animal
* `/animals` 'POST' creates and returns a new animal
* `/animals/:animalId/images` 'POST' creates and returns a new image for an animal based on their id
* `/animals/:id` 'PUT' updates and returns an existing animal
* `/animals/:id` 'DELETE' deletes an existing animal

## Reservations
* `/users/:userId/reservations` 'GET' return all reservations that a current user has made
* `/animals/:animalId/reservations` 'GET' return all reservations for an animal based on the animal id
* `/users/:userId/reservations` 'POST' create and return a new reservation for an animal specified by id
* `/reservations/:id` 'PUT' update and return an existing reservation
* `/reservations/:id` 'DELETE delete an existing reservation

## Reviews
* `/users/:userId/reviews` 'GET' return all reviews written by the current user
* `/animals/:animalId/reviews` 'GET' return all reviews for an animal based on their id
* `/animals/:animalId/reviews` 'POST' create and return a new review for an animal specified by id
* `/reviews/:id` 'PUT' update and return an existing review
* `/reviews` 'DELETE' delete an existing review

## Images
* `/animals/:animalId/images/:imageId` 'DELETE' delete an existing image for an animal