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
![alt text](https://i.imgur.com/rNmkN8Q.png)

  * Site NavBar Container
    * Components:
      * ```SiteNavButtonsList```
        * ```SiteNavBarButton```
      * ```DropDownButtonList```
        * ```DropDownButtonItem```
![alt text](https://i.imgur.com/L8OPKa0.png)

## Footer
* ```FooterContainer```
  * Components:
    * ```ContactIcons```
![alt text](https://i.imgur.com/4SFgWCV.png)

## New Session
* ```SessionFormContainer```
  * Components:
    * ``SessionForm``
![alt text](https://i.imgur.com/38H6jrS.png)

## Create User
* ```UserFormContainer```
  * Components:
    * ```UserForm```
![alt text](https://i.imgur.com/4UWKQpG.png)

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
![alt text](https://i.imgur.com/4GzRoZ6.png)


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
![alt text](https://i.imgur.com/izTiyCX.png)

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
![alt text](https://i.imgur.com/10N658O.png)
![alt text](https://i.imgur.com/v7otonW.png)
![alt text](https://i.imgur.com/tRGC396.png)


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
![alt text](https://i.imgur.com/hd5ws2q.png)
![alt text](https://i.imgur.com/ehNT2Fn.png)



[Wireframes Link](https://imgur.com/gallery/SzfPm)