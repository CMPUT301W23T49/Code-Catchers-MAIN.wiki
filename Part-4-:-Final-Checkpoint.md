# ◉ Code Base of Prototype
* [x] Screen 1 - Create an account ( User name: TEXTBOX, Contact information: TEXT BOX)
* [x] Screen 2 - Main menu - ( 1. Scan QR Code, 2. Social, 3. Map )

  * [x] **Screen 2.1 - Scan QR Code Camera**
     * [x] Screen 2.1.1: Success
        * [x] Screen - Display Monster catch (Points, picture, name, and tap anywhere to continue)
        
           * [x] Screen 2.1.1a: QR options appear
              * [x] Screen - Toggle geolocation, photo-taking. User can add their comment.
              * [x] Screen -  Continue to camera (if photo-taking toggled)


    * [x] Screen 2.1.2: Scan Failure
      * [x] Screen - Could not scan (Quit to Menu, Retry )

  * [x] **Screen 2.2 - Social Menu**
    * [x] Screen 2.2.1 - Browse by Users
        * [x] Screen - Browse by user
        * [x] Screen - Show best matches
        * [x] Screen - User found
        * [x] Screen - Clicked monster, show monster, comments
     * [x] Screen 2.2.2 - Leaderboards
     * [x] Screen 2.2.3 - My profile
       * [x] Screen - User Display
         * [x] Screen - Settings ( Username: TEXTBOX, Contact Information: TEXT BOX)
       * [x] Screen - Monster display

  * [x] **Screen 2.3 Map** 
    * [x] Screen - Opens Map with randomized locations


```mermaid
graph TD;
    Screen1-->Screen2;

    Screen2-->Screen2.1;
    Screen2.1-->Screen2.1.1;
    Screen2.1.1-->Screen2.1.1.a-->Screen2.1.1.b-->Screen2.1.1.c;
    Screen2.1-->Screen2.1.2;

    Screen2-->Screen2.2;
    Screen2.2-->Screen2.2.1.a-->Screen2.2.1.b-->Screen2.2.1.c;
    Screen2.2-->Screen2.2.2;
    Screen2.2-->Screen2.2.3;
    Screen2.2.3-->Screen2.2.3.x;
    Screen2.2.3-->Screen2.2.3.y;

    Screen2-->Screen2.3;
```

# ◉ Code Documentation
_Javadocs Checklist_

 * []  Class: CameraActivity
 * []  Class: Comment
 * []  Class: CommentArrayAdapter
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
 * []  Class: ViewMonProfile


# ◉ Test Cases
_Runnable intent tests for your model and control classes_
_Test Cases Checklist_

 * []  Class: CameraActivity
 * []  Class: Comment
 * []  Class: CommentArrayAdapter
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
|:eight_pointed_black_star: | US 05.02.01     | Design a search interface for nearby QR codes                                      | Low        | 3            |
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
      
    * Zhashe

    * Mathew
 
    * Noah E

    * Kyle

    * Noah Silva

  ## Mon Mar 13 - Sun Mar 19
    * Josie 
      
    * Zhashe

    * Mathew
 
    * Noah E

    * Kyle

    * Noah Silva

  ## Mon Mar 20 - Sun Mar 26
     * Josie 
      
    * Zhashe

    * Mathew
 
    * Noah E

    * Kyle

    * Noah Silva

  ## Mon Mar 27 - Sun Apr 5
    * Josie 
      
    * Zhashe

    * Mathew
 
    * Noah E

    * Kyle

    * Noah Silva


# ◉ Tool use

- Github: Developed application features using separate branches
- Discord: Conducted daily check-ins and facilitated regular troubleshooting discussions
- Google doc:  Maintained task tracking and integrated it with GitHub
- Figma: Designed storyboards and UI mockups
- Lucid chart: Created UML diagrams
