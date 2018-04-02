# Swell Routes
## Frontend Routes
* ```/``` - homepage
* ```/login```
* ```/signup```
* ```/users/:userId``` - activity feed
* ```/routes/:userId``` - user routes
* ```/routes/create``` - create a new route
* ```/workouts/:userId``` - user workouts

## API Endpoints
### HTML
* ```GET /staticpage#root```

### users
* ```POST /api/users``` - signs up new user

### routes
* ```GET /api/routes``` - returns user's route
* ```GET /api/routes/:routeId``` - returns route
* ```POST /api/routes/:routeId``` - creates route
* ```DELETE /api/routes/:routeId``` - deletes route

### workouts
* ```GET /api/workouts``` - returns user's workouts
* ```GET /api/workouts/:routeId``` - returns workout
* ```POST /api/workouts/:routeId``` - creates workout
* ```DELETE /api/workouts/:routeId``` - deletes workout