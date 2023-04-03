# ◉ Code Base of Prototype
* [x] Screen 1 - Create an account
* [x] Screen 2 - Main menu - ( 1. Scan QR Code, 2. Social, 3. Map )

* [x] **Screen 2.1 - Scan QR Code Camera 
  * [x] Screen - Display Monster catch 
  * [x] Screen 2.1.1a: QR options appear (Toggle geolocation, photo-taking. User can add their comment)

* [x] **Screen 2.2 - Social Menu - ( 1. Profile, 2. Browse Users, 3. Leaderboards)
    * [x] Screen 2.2.1 - Profile
    * [x] Screen 2.2.2 - Browse Users
    * [x] Screen 2.2.3 - Leaderboards

* [x] **Screen 2.3 Map**


# ◉ Code Documentation
_Javadocs Checklist_

 * []  Class: CameraActivity
 * []  Class: Comment
 * [x]  Class: CommentArrayAdapter
 * [x]  Class: HamburgerMenuFragment
 * [x]  Class: Hashgenerator
 * [x]  Class: HexBinaryConverter
 * [x]  Class: Leaderboards
 * [x]  Class: LeaderboardsActivity
 * [x]  Class: LeaderboardsArrayAdapter
 * [x]  Class: MainActivity
 * [x]  Class: MainMenuActivity
 * [x]  Class: MapDisplayActivity
 * [x]  Class: Monster
 * [x]  Class: MonsterFeatures
 * [x]  Class: MonsterAdapter
 * [x]  Class: MonsterView
 * [x]  Class: MyMonsterProfile
 * [x]  Class: QROptionsActivity
 * [x]  Class: ScanErrorActivity
 * [x]  Class: ScannerActivity
 * [x]  Class: Score
 * [x]  Class: ScoreRevealActivity
 * [x]  Class: SearchUsersActivity
 * [x]  Class: SocialMenuActivity
 * [x]  Class: UserAcount
 * [x]  Class: UserAccountActivity
 * [x]  Class: UserAdapter
 * [x]  Class: UserProfileFragment
 * [x]  Class: UserSettignsActivity
 * [x]  Class: ViewMonProfile


# ◉ Test Cases
_Runnable intent tests for your model and control classes_
_Test Cases Checklist_

 * []  Class: CameraActivity
 * []  Class: Comment
 * []  Class: CommentArrayAdapter
 * []  Class: HamburgerMenuFragment
 * []  Class: Hashgenerator
 * []  Class: HexBinaryConverter
 * []  Class: Leaderboards
 * []  Class: LeaderboardsActivity
 * []  Class: LeaderboardsArrayAdapter
 * []  Class: MainActivity
 * []  Class: MainMenuActivity
 * []  Class: MapDisplayActivity
 * []  Class: Monster
 * []  Class: MonsterFeatures
 * []  Class: MonsterAdapter
 * []  Class: MonsterView
 * []  Class: MyMonsterProfile
 * []  Class: QROptionsActivity
 * []  Class: ScanErrorActivity
 * []  Class: ScannerActivity
 * []  Class: Score
 * []  Class: ScoreRevealActivity
 * []  Class: SearchUsersActivity
 * []  Class: SocialMenuActivity
 * []  Class: UserAcount
 * []  Class: UserAccountActivity
 * []  Class: UserAdapter
 * []  Class: UserProfileFragment
 * []  Class: UserSettignsActivity
 * []  Class: ViewMonProfile


# ◉ Object-Oriented Design
* [] UML class diagram


# ◉ Product Backlog
_The following table presents the user stories, arranged in descending order of risk level and story points. The risk levels are categorized as low, medium, or high, while the story points follow the Fibonacci sequence ranging from 1 to 8. These values were determined by averaging the interpretations of each team member interpretation for the respective user stories._
## Legend
| Symbol                     | Meaning                           | 
|----------------------------|-----------------------------------|
| :white_check_mark:         | Complete                          |
| :eight_pointed_black_star: | In progress / or half-implemented | 
| :x:                        | Incomplete                        | 

|Done| User Story Code |                               User Story Description                               | Risk Level | Story Points |
|----|-----------------|------------------------------------------------------------------------------------|------------|--------------|
|:white_check_mark: | US 08.02.01     | Enable decline of geolocation recording                                            | High       | 8            |
|:white_check_mark: | US 08.01.01     | Save score without code                                                            | High       | 8            |
|:white_check_mark: | US 07.01.01     | See high scores                                                                    | Medium     | 8            |
|:white_check_mark: | US 02.01.01     | Implement QR code scanning functionality within the app                            | Medium     | 5            |
|:white_check_mark: | US 01.07.01     | Display a list of other players and their profiles                                 | Medium     | 5            |
|:white_check_mark: | US 05.01.01     | Design a search interface for players                                              | Low        | 3            |
|:white_check_mark: | US 05.02.01     | Design a search interface for nearby QR codes                                      | Low        | 3            |
|:white_check_mark: | US 06.01.01     | Design a map interface for displaying geo-location of nearby QR codes              | Low        | 3            |
|:white_check_mark: | US 02.06.01     | Create a visual representation algorithm that generates a unique image for each QR | Low        | 3            |
|:white_check_mark: | US 02.05.01     | Create a system to assign human-readable names to                                  | Low        | 3            |
|:white_check_mark: | US 04.02.01     | Create alternative methods of player authentication                                | Low        | 3            |
|:white_check_mark: | US 02.02.01     | Implement a comment section for each QR code scan                                  | Low        | 2            |
|:white_check_mark: | US 02.03.01     | Implement a public database of QR code scans made by other players                 | Low        | 2            |
|:white_check_mark: | US 02.04.01     | Implement a system to track QR codes scanned by other players                      | Low        | 2            |
|:white_check_mark: | US 07.02.01     | Highest scoring unique QR code                                                     | Low        | 2            |
|:white_check_mark: | US 09.01.01     | Converting Images to lower resolution                                              | Low        | 2            |
|:white_check_mark: | US 01.05.01     | View sum of scores                                                                 | Low        | 2            |
|:white_check_mark: | US 01.04.01     | View highest and lowest scores                                                     | Low        | 2            |
|:white_check_mark: | US 01.06.01     | View the total number of QR codes                                                  | Low        | 2            |
|:white_check_mark: | US 04.01.01     | Create a player profile page for each player                                       | Low        | 2            |
|:white_check_mark: | US 01.03.01     | Remove QR codes from account                                                       | Low        | 1            |
|:white_check_mark: | US 01.01.01     | Add new QR code                                                                    | Low        | 1            |
|:white_check_mark: | US 01.02.01     | View QR codes added to account                                                     | Low        | 1            |


# ◉ User Interface Mockups and Storyboards
* [] Update these diagrams
* [] Include Below


# ◉ Sprint Planning and Reviews
* [x] Record of user stories planned for each intermediate week sprint at its start, including who is to work on them.

  ## Mon Mar 6 - Sun Mar 12
    * Josie  
      - Implement monster generator for names and faces to be used in the score reveal activity
      
    * Zhashe
      - Implement the comment section feature

    * Mathew
      - Develop the personal user profile feature
 
    * Noah E
      - Create the map display activity

    * Kyle
      - Develop the camera activity

    * Noah Silva
      - Implement the scoring system

  ## Sprint: Mon Mar 13 - Sun Mar 19
    * Josie 
      
    * Zhashe
      - Comment section

    * Mathew
      - Personal User profile 
 
    * Noah E
       - Map display activity

    * Kyle
      - Camera activity

    * Noah Silva
      - Scoring


  ## Sprint: Mon Mar 20 - Sun Mar 26
     * Josie 
       - Continue implementing monster generator for names and faces to be used in the score reveal activity with kyle
      
    * Zhashe
      - Continue working on the comment section feature

    * Mathew
      - Work on database-related tasks
      - Implement user settings feature
 
    * Noah E
      - Develop the search radius fragment
      - Build search functionality for QR code integration with Firebase

    * Kyle
       - Continue working on the camera activity, and score reveal activity with Josie

    * Noah Silva
      - Continue working on the scoring system


  ## Sprint: Mon Mar 27 - Sun Apr 5
    * Josie 
      - Improve the score reveal activity
      - Enhance the UI theme
      - Resolve bugs
      - Contribute to the project Wiki
      - Write Javadocs
      - Develop the storyboard
      - Create the UML diagram

    * Zhashe
      - Develop the monster profile feature
      - Continue working on the comment section
      - Implement delete functionality
      - Address miscellaneous database tasks
      - Write Javadocs
      - Resolve bugs
      - Create the UML diagram

    * Mathew
      - Address the database-related tasks
      - Implement user settings
      - Write Javadocs
      - Resolve bugs
      - Create the UML diagram
 
    * Noah E
      - Develop the search radius fragment
      - Build search functionality for QR code integration with Firebase
      - Update the score class to accept hash input (refactor)
      - Conduct testing for maps and QR code functionality
      - Write Javadocs
      - Resolve bugs
      - Create the UML diagram

    * Kyle
      - Improve the score reveal activity
      - Complete tests
      - Write Javadocs
      - Resolve bugs
      - Create the UML diagram

    * Noah Silva
      - Address the database tasks
      - Implement geolocation saving
      - Write Javadocs
      - Resolve bugs
      - Create the UML diagram
     

# ◉ Tool use

- Github: Developed application features using separate branches
- Discord: Conducted daily check-ins and facilitated regular troubleshooting discussions
- Google doc:  Maintained task tracking and integrated it with GitHub
- Figma: Designed original storyboards and UI mockups
- Lucid chart: Created UML diagrams and used for creating final storyboards and UI mockups
