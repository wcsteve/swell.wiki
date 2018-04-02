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
* ProfileContainer
  * Components:
    * ProfileImageComponent
    * ProfileInfoListComponent
* WorkOutWidgetContainer
  * Components:
    * WeeklyViewComponent
    * WeeklyActivitListComponent
    * ProgressBarComponent
* OverallStatsContainer
* WorkOutFeedContainer
  * Components:
    * WorkOutListComponent
      * WorkOutListItemComponent


## Routes
* RouteHeader Component
* RouteListComponent
  * RouteListItem Component

## Create New Route
* RouteCreateContainer
  * MapButtonBar Component
  * MapIconComponent
    * SettingsToggleComponent
    * RouteListToggleComponent
    * InfoToggleComponent
  * RouteDetailComponent
  * SaveRouteFormComponent


## Workout Log
* WorkoutLogContainer
  * TrainingLogHeaderComponent
  * WeeklyTrainingComponent:
    * StatTotalComponent
    * WorkOutDaysListComponent
    * WorkoutDayItemComponent:
      * WorkoutDayDetailComponent
  * WorkoutLogFormComponent