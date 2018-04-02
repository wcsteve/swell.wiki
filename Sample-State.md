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
    },

    routes: {
          1:  {
              id: 1,
              title: "Generic Title Here",
              description: "Run more, or bike more, either one",
              start_point: [237.99999999, 27.99999999],
              end_point: [230.99999999, 27.99999999],
              elevation_change: 756,
              distance: 2.3,
              estimated_duration: 23.7
              user_id: 1,
              type: "run"
          },
          1:  {
              id: 2,
              title: "Generic Title2 Here",
              description: "I wish this app could handle other sports",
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
          1:  {
              title: "Running buzzwords: muscle tone, muscle confusion, target belly fat, fat burning zone, pr",
              date: 6/17/23,
              time: 00:60:37,
              route_id: 6,
              activity_type: "running",
              user_id: 6,
              created_at: "Mon, 1 January 2017 09:39:47"
          }
          2:  {
              title: "HIIT, eat bananas to beat cramps",
              date: 6/06/16,
              time: 06:06:07,
              route_id: 4,
              activity_type: "biking",
              user_id: 2,
              created_at: "Mon, 1 January 2017 09:39:47"
          }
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