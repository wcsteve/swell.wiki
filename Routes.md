# Swell Routes

## HTML
* ```GET /staticpage#root```

## Frontend Routes
* ```/``` - homepage
* ```/signin```
* ```/signup```
* ```/users/:userId``` - activity feed
* ```/routes/``` - user routes
* ```/routes/create``` - create a new route
* ```/workouts/``` - user workouts

## API Endpoints

### users
* ```POST /api/users``` - signs up new user
* ```GET /api/users/:id``` - returns user info


### session
* ```POST /api/session``` - signs in user
* ```DELETE /api/session``` - signs out user

### routes
* ```GET /api/routes``` - returns user's route
* ```GET /api/routes/:route_id``` - returns route
* ```POST /api/routes/:route_id``` - creates route
* ```PATCH /api/routes/:route_id``` - updates route
* ```DELETE /api/routes/:route_id``` - deletes route

### workouts
* ```GET /api/workouts``` - returns user's workouts
* ```GET /api/workouts/:workout``` - returns workout
* ```POST /api/workouts/:workout``` - creates workout
* ```PATCH /api/workout/:workout``` - updates workout
* ```DELETE /api/workouts/:workout``` - deletes workout