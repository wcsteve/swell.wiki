# React Component Hierarchy with Wireframes

## Functional Componenent Hierarchy
 
* Root
  * ```App```
    * Header
    * MainPage
    * Footer

## Header

* Logo
* Splash NavBar Container
  * Components:
    * SessionButtonContainer
    * SessionButtons
* Site NavBar Container
  * Components:
    * SiteNavButtonContainer
    * SiteNavBarButtons
    * DropDownButtonContainer
    * DropDownButtons

## Footer
* Footer Container
  * Components:
    * ContactLinks


## New Session
* SessionFormContainer
  * SessionForm


## Create User
* UserFormContainer
  * UserForm

## Activity Feed
* ProfileContainer
  * ProfileImageComponent
  * ProfileInfoComponent
* WorkOutWidgetContainer
  * WeeklyViewComponent
  * WeeklyActivitListComponent
  * ProgressBarComponent
* OverallStatsContainer
* WorkOutFeedContainer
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