# React Component Hierarchy with Wireframes

## Functional Componenent Hierarchy
 
* Root
  * ```App```
    * ```Header```
    * ```MainPage```
    * ```Footer```

## Header
* ```HeaderContainer```
  * ```Logo```
  * ```Splash NavBar Container```
    * Components:
      * ```SessionButtonsList```
        * ```SessionButtonItem```
  * Site NavBar Container
    * Components:
      * ```SiteNavButtonsList```
        * ```SiteNavBarButton```
      * ```DropDownButtonList```
        * ```DropDownButtonItem```

## Footer
* ```FooterContainer```
  * Components:
    * ```ContactIcons```


## New Session
* ```SessionFormContainer```
  * Components:
    * ``SessionForm``


## Create User
* ```UserFormContainer```
  * Components:
    * ```UserForm```

## Activity Feed
* ```ProfileContainer```
  * Components:
    * ```ProfileImage```
    * ```ProfileInfoList```
      * ```ProfileInfoListItem```
* ```WorkOutWidgetContainer```
  * Components:
    * ```WeeklyViewChart```
    * ```WeeklyActivitList```
      * ```WeeklyActivityListItem```
    * ```ProgressBar```
* ```OverallStatsContainer```
* ```WorkOutFeedContainer```
  * Components:
    * ```WorkOutFeedList```
      * ```WorkOutFeedListItem```
        * ```Profile Icon```
        * ```WorkOutStats```
        * ```RouteMapImage```
        * ```WorkOutCommentList```
          * ```WorkOutCommentListItem```
        * ```WorkOutCommentButtonList```
          * ```WorkOutCommentButtonListItem```



## Routes
* ```Route Container```
  * Components: 
    * ``RouteHeader```
      * ```LinktoCreateRoute```
    * ```RouteList```
      * ```RouteListItem```
        * ```RouteImage```
        * ```RouteListItemTitle```
        * ```RouteStatList```
          * ```RouteStatListItem```
        * ```RouteCreatedDate```

## Create New Route
* ```RouteCreateContainer```
  * Components: 
    * ```MapButtonBar```
    * ```MapOverLay```
    * ```MapIcon```
      * ```SettingsToggle```
      * ```RouteListToggle```
      * ```InfoToggle```
    * ```RouteDetail```
    * ```SaveRouteForm```


## Workout Log
* ```WorkoutLogContainer```
  * Components:
    * ```TrainingLogHeader```
    * ```WeeklyTraining```
      * ```StatTotal```
      * ```WorkOutDaysList```
      * ```WorkoutDayItem```
        * ```WorkoutDayDetail```
    * ```WorkoutLogForm```