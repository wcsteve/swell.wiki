```Javascript
{
  entities: {

      users: {
          1: {
              id: 1,
              username: 'its_swell_good',
              workoutIds: [1, 2],
              routeIds: [1],
              iconImgUrl: "https://c.pxhere.com/photos/05/20/bridge_sea_water_sky_suspension_bridge_nature_lake_landscape-495232.jpg!d"
          }
          2: {
              id: 2,
              username: 'blue_macaw_is_an_original_username',
              workoutIds: [3],
              routeIds: [2],
              iconImgUrl: "https://c.pxhere.com/photos/05/20/bridge_sea_water_sky_suspension_bridge_nature_lake_landscape-495232.jpg!d"
      }
    },

    routes: {
          1:  {
              id: 1,
              title: "Generic Title Here",
              description: "Run more, or bike more, either one",
              startPoint: [237.99999999, 27.99999999],
              endPoint: [230.99999999, 27.99999999],
              elevationChange: 756,
              distance: 2.3,
              estimatedDuration: 23.7
              userId: 1,
              type: "run"
              mapImg:
          },
          2:  {
              id: 2,
              title: "Generic Title2 Here",
              description: "I wish this app could handle other sports",
              startPoint: [237.99999999, 27.99999999],
              endPoint: [230.99999999, 27.99999999],
              elevationChange: 756,
              distance: 2.3,
              estimatedDuration: 23.7
              userId: 2,
              type: "run"
              mapImg:
          }
    }

    workouts: {
          1:  {
              id: 1
              title: "Running buzzwords: muscle tone, muscle confusion, target belly fat, fat burning zone, pr",
              date: 6/17/23,
              time: 00:60:37,
              routeId: 6,
              activityType: "running",
              userId: 1,
              createdAt: "Mon, 1 January 2017 09:39:47"
          },
          2:  {
              id: 2
              title: "HIIT, eat bananas to beat cramps",
              date: 6/06/16,
              time: 06:06:07,
              routeId: 4,
              activityType: "biking",
              userId: 1,
              createdAt: "Mon, 1 January 2017 09:39:47"
          },
          3:  {
              id: 3
              title: "Calf Crusher",
              date: 6/026/16,
              time: 06:06:07,
              routeId: 4,
              activityType: "biking",
              userId: 2,
              createdAt: "Mon, 1 January 2017 09:39:47"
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
      profileIcon: "https://c.pxhere.com/photos/05/20/bridge_sea_water_sky_suspension_bridge_nature_lake_landscape-495232.jpg!d"
  }

}
```