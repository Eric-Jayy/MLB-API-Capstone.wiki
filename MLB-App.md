# User Flows and Wireframes

## User-Flow

1. When a user loads the app, they arrive at the Landing Page
* The user will be presented with a 'Welcome' banner
* The user will see a Navbar below the 'Welcome' banner

2. From the Navbar, the user can:
* Select from multiple links:
   * Team Stats
   * Player Stats
   * Standings
   * Stadiums

3. Each of those links will have specific sub-menus
* Team Stats
  * Stats
  * Schedule
  * Roster

4. From any of those sub-menus the main display will be present with links to the other sub-menus present above
* Team Stats
  * Schedule
      > <NewNav>Teams Stats: Stats | Roster </NewNav>

5. The Stadiums page will not have other sub-menus but will only present Team Stats & Player Stats drop-downs

## Data Flow

1. When the user loads the app:
* A fantasydata API call collects a list of Team/Player/Schedule/Stadium details

## Components and their descriptions

1. The landing page
  * Contains:
    * A 'Welcome' banner
    * Navigation bar 
    * A faded MLB logo

2. The Navbar:
* On smaller screens: Will be presented on the right of the screen in a hamburger menu display 

3. The Main display
* Will be the central content area in the app
* Contains
  * **Teams Stats**
    * Team Batting
      * _Dropdowns:_
        * Season
        * League
      * Sortable batting stats rank
    * Team Pitching
       * _Dropdowns:_
         * Season
         * League
      * Sortable pitching stats rank
    * Team Fielding
       * _Dropdowns:_
         * Season
         * League
      * Sortable fielding stats rank

  * **Player Stats**
      * Player Batting
        * _Dropdowns:_
          * Season
          * League
          * Positions
        * Sortable batting stats rank

      * Player Pitching
        * _Dropdowns:_
          * Season
          * League
          * Positions
        * Sortable batting stats rank

      * Player Fielding
        * _Dropdowns:_
          * Season
          * League
          * Positions
        * Sortable batting stats rank

  * **Schedule**
      * Contains:
        * _Dropdown:_
          * Team
        * The schedule for the week w/ team matchups, result

  * **Stadium**
      * Contains:
        * Info
        * Surface
        * Geo-Coordinates

## Wireframe
https://slack-files.com/T02D02A55-FL2DD2709-9db808aa78


    


