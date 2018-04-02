```Javascript
{
  entities: {
    users: {
       1: {
             id: 1,
             username: 'its_swell_good',
             workout_ids: [1, 2],
             route_ids: [1],
             profile_icon: "https://c.pxhere.com/photos/05/20/bridge_sea_water_sky_suspension_bridge_nature_lake_landscape-495232.jpg!d"
            }
        2: {
             id: 2,
             username: 'blue_macaw_is_an_original_username',
             workout_ids: [2, 3, 5, 7],
             route_ids: [1, 1, 2, 3, 5, 8],
             profile_icon: "https://c.pxhere.com/photos/05/20/bridge_sea_water_sky_suspension_bridge_nature_lake_landscape-495232.jpg!d"
            }
    }
    routes: {
      1:{
         id: 1,
         title: "Generic Title Here",
         start_point: [237.99999999, 27.99999999],
         end_point: [230.99999999, 27.99999999],
         elevation_change: 756,
         distance: 2.3,
         estimated_duration: 23.7
         user_id: 1,
         type: "run"
      },
      1:{
         id: 2,
         title: "Generic Title2 Here",
         start_point: [237.99999999, 27.99999999],
         end_point: [230.99999999, 27.99999999],
         elevation_change: 756,
         distance: 2.3,
         estimated_duration: 23.7
         user_id: 1,
         type: "run"
      }
    }
    workouts: {
description: "Running buzzwords: muscle tone, muscle confusion, target belly fat, fat burning zone, pr",
    }
  },
  ui: {
  },
  errors: {
    login: ["Invalid Credentials"],
    workoutForm: ["Workout title cannot be blank"],
    routeForm: ["Route title cannot be blank"],
  },
  session: {
    id: 1,
    username: "its_swell_good",
    profile_icon: "https://c.pxhere.com/photos/05/20/bridge_sea_water_sky_suspension_bridge_nature_lake_landscape-495232.jpg!d"
  }
}
```