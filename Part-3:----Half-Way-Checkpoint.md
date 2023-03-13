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

* [x] Screen 1 - Create an account
  * [x]  Class: UserAccountActivity
  * [x]  Class: UserAccount

* [x] Screen 2 - Main menu - ( 1. Scan QR Code, 2. Social, 3. Map )
  * [x]  Class: MainMenuActivity
  * [x]  Class: SocialMenuActivity
  * [x]  Class: MapActivity

  * [x] **Screen 2.1 - Scan QR Code Camera**
    * [x]  Class: ScannerActivity
    * [x]  Class: QrActionsActivity
    * [x]  Class: QROptionsActivity
    * [x]  Class: HexBinaryConverter
    * [x]  Class: Hashgenerator
    * [x]  Class: MonsterView
    * [x]  Class: MonsterFeatures
    * [x]  Class: monster_main

    * [x] Screen 2.1.1: Success
      * [x]  Class: ScoreRevealActivity
      * [x]  Class: Score
      * [x]  Screen 2.1.1a: QR options
            * [x]  Class: QROptionsActivity


    
  * [x] **Screen 2.2 - Social Menu**
    * [x]  Class: SocialMenuActivity
    * [x]  Class: SearchUsersActivity
    * [x]  Class: LeaderboardsActivity

    * [x] Screen 2.2.1 - Browse by Users Button
      * [x]  Class: SearchUsersActivity
      * [x]  Class: UserAcount
      * [x]  Class: UserAdapter
      * [x]  Class: UserProfileFragment

     * [x] Screen 2.2.2 - Leaderboards
       * [x]  Class: Leaderboards
       * [x]  Class: LeaderboardsActivity
       * [x]  Class: LeaderboardsArrayAdapter
       * [x]  Class: Score
     
     * [x] Screen 2.2.3 - My profile
          * [x] Screen 2.2.3x - My monster
            * [x]  Class: Comment
            * [x]  Class: CommentArrayAdapter
            * [x]  Class: ViewMonProfile
  
* [ ] **Screen 2.3 Map** 
    * [x]  Class: MapActivity

# ◉ Test Cases
_Runnable intent tests for your model and control classes_
## Checklist
* [x] Screen 1 - Create an account
  * [x]  Class: UserAccountActivity
  * [x]  Class: UserAccount

* [ ] Screen 2 - Main menu - ( 1. Scan QR Code, 2. Social, 3. Map )
  * [x]  Class: MainMenuActivity
  * [x]  Class: ScannerActivity
  * [x]  Class: SocialMenuActivity
  * [ ]  Class: MapActivity

  * [ ] **Screen 2.1 - Scan QR Code Camera**
    * [x]  Class: ScannerActivity
    * [x]  Class: QROptionsActivity
    * [x]  Class: HexBinaryConverter
    * [x]  Class: Hashgenerator
    * [ ]  Class: MonsterView
    * [ ]  Class: MonsterFeatures
    * [ ]  Class: monster_main

    * [x] Screen 2.1.1: Success
      * [x]  Class: ScoreRevealActivity
      * [x]  Class: Score
    
  * [ ] **Screen 2.2 - Social Menu**
    * [x]  Class: SocialMenuActivity
    * [x]  Class: SearchUsersActivity
    * [x]  Class: LeaderboardsActivity

    * [ ] Screen 2.2.1 - Browse by Users Button
      * [x]  Class: SearchUsersActivity
      * [x]  Class: UserAcount
      * [x]  Class: UserAdapter
      * [ ]  Class: UserProfile Fragment

     * [ ] Screen 2.2.2 - Leaderboards
       * [ ]  Class: Leaderboards
       * [ ]  Class: LeaderboardsActivity
       * [ ]  Class: LeaderboardsArrayAdapter
       * [x]  Class: Score
     
     * [ ] Screen 2.2.3 - My profile

  
* [ ] **Screen 2.3 Map** 
    * [ ]  Class: MapActivity


# ◉ Object-Oriented Design
* [x] UML class diagram
![image](https://user-images.githubusercontent.com/58762789/224839432-8ebd18c7-ce1e-4945-a2fb-c6f450127926.png)

# ◉ Product Backlog
The table below displays the user stories in descending order of risk level and story points, where the risk level is classified as low, medium, or high, and the story points are measured on a scale from 1 to 13 using the Fibonacci sequence, this was determined based on an average of each member's interpretation of the user stories.
## Legend
| Symbol                     | Meaning                           | 
|----------------------------|-----------------------------------|
| :white_check_mark:         | Complete                          |
| :eight_pointed_black_star: | In progress / or half-implemented | 
| :x:                        | Incomplete                        | 

|Done| User Story Code |                               User Story Description                               | Risk Level | Story Points |
|----|-----------------|------------------------------------------------------------------------------------|------------|--------------|
|:white_check_mark: | US 08.02.01     | Enable decline of geolocation recording                                            | High       | 8            |
|:x: | US 08.01.01     | Save score without code                                                            | High       | 8            |
|:eight_pointed_black_star: | US 07.01.01     | See high scores                                                                    | Medium     | 8            |
|:white_check_mark: | US 02.01.01     | Implement QR code scanning functionality within the app                            | Medium     | 5            |
|:x: | US 01.07.01     | Display a list of other players and their profiles                                 | Medium     | 5            |
|:white_check_mark: | US 05.01.01     | Design a search interface for players                                              | Low        | 3            |
|:x: | US 05.02.01     | Design a search interface for nearby QR codes                                      | Low        | 3            |
|:eight_pointed_black_star: | US 06.01.01     | Design a map interface for displaying geo-location of nearby QR codes              | Low        | 3            |
|:eight_pointed_black_star: | US 02.06.01     | Create a visual representation algorithm that generates a unique image for each QR | Low        | 3            |
|:eight_pointed_black_star: | US 02.05.01     | Create a system to assign human-readable names to                                  | Low        | 3            |
|:eight_pointed_black_star: | US 04.02.01     | Create alternative methods of player authentication                                | Low        | 3            |
|:white_check_mark: | US 02.02.01     | Implement a comment section for each QR code scan                                  | Low        | 2            |
|:x: | US 02.03.01     | Implement a public database of QR code scans made by other players                 | Low        | 2            |
|:eight_pointed_black_star: | US 02.04.01     | Implement a system to track QR codes scanned by other players                      | Low        | 2            |
|:white_check_mark: | US 07.02.01     | Highest scoring unique QR code                                                     | Low        | 2            |
|:eight_pointed_black_star: | US 09.01.01     | Converting Images to lower resolution                                              | Low        | 2            |
|:white_check_mark: | US 01.05.01     | View sum of scores                                                                 | Low        | 2            |
|:eight_pointed_black_star: | US 01.04.01     | View highest and lowest scores                                                     | Low        | 2            |
|:x: | US 01.06.01     | View the total number of QR codes                                                  | Low        | 2            |
|:eight_pointed_black_star: | US 04.01.01     | Create a player profile page for each player                                       | Low        | 2            |
|:eight_pointed_black_star: | US 01.03.01     | Remove QR codes from account                                                       | Low        | 1            |
|:white_check_mark: | US 01.01.01     | Add new QR code                                                                    | Low        | 1            |
|:white_check_mark: | US 01.02.01     | View QR codes added to account                                                     | Low        | 1            |


# ◉ User Interface Mockups and Storyboards
* [x] Update these diagrams
* [x] Include Below

[Part 3 UI Mockup](https://github.com/CMPUT301W23T49/Code-Catchers-MAIN/wiki/Part-3:-User-Interface-Mockups)

Storyboard pdf: [Storyboard.pdf](https://github.com/CMPUT301W23T49/Code-Catchers-MAIN/files/10962013/Group.31.1.pdf)

![storyboard.png](https://user-images.githubusercontent.com/97582439/224833757-f1a6d423-783b-46cf-82b4-a0aa6cf5a1a6.png)




# ◉ Sprint Planning and Reviews
* [ ] Record of user stories planned for each intermediate week sprint at its start, including who is to work on them.
  ## Mon Feb 13 - Sun Feb 19
    * Josie
      * Implement google maps API

    * Zhashe
      * Hamburger fragment
      * QR options fragment
      * Monster settings fragment

    * Mathew
      * Allow the player to search for specific players by username

    * Noah G
      * See the sum of scores of QR codes that I have scanned.

    * Kyle
      * Camera stuff
   
    * Noah S
      * Leaderboards

  ## Mon Feb 20 - Sun Feb 26
    * Reading break - week off
    ## Mon Feb 27 - Sun Mar 5
    * Josie 
       * Map with randomized location symbols
       
         START:
         * Monster generator (visual representation of a QR code)
         * Monster name generator (QR codes to have a unique human-readable name)
         * Hash generator and converter to firebase
      
    * Zhashe
       * View monster activity
       * Save comments to database
          START:
         * Remove QR codes from my account.
         * Implement a device-based authentication system for players.

    * Mathew
       * Implement the ability to search for players by username in the socials tab

         START:
         * Allow the player to search for specific players by username
         * Browse QR codes that other players have scanned.
 
    * Noah E
       * see the sum of scores of QR codes that I have scanned.
         
         START:
         * Display player usernames with high scores

    * Kyle
      * Camera stuff
      
         START:   
         * Converting Images to a lower resolution
         * Browse by QR codes
         * View the total number of QR codes
         * Remove QR codes from the account
         * Add a new QR code

    * Noah Silva
      * Leaderboards

         START:
         * Integrate firestore to read usernames
	 * Integrate firestore to read all scores for each user
	 * Display users and their scores in a listview
         * Sort listview by scores

  ## Mon Mar 6 - Sun Mar 12
     * Josie 

       FINALIZING AND MERGING:
       * Map with randomized location symbols
       * Monster generator (visual representation of a QR code)
       * Monster name generator (QR codes to have a unique human-readable name)
       * Hash generator and converter to firebase
      
    * Zhashe

       FINALIZING AND MERGING:
       * Implement a device-based authentication system for players.
       * Hamburger fragment
       * Remove QR codes from my account.
       * QR code settings
       * Viewable comment section on monsters
       * Multiple comments saveable and viewable from database


    * Mathew

       FINALIZING AND MERGING:
       * Implement the ability to search for players by username in the socials tab
       * Allow the player to search for specific players by username
       * Browse QR codes that other players have scanned.
 
    * Noah E

      FINALIZING AND MERGING:
      * See the sum of scores of QR codes that I have scanned.
      * Display player usernames with high scores

    * Kyle

       FINALIZING AND MERGING:
       * Camera stuff
          * Converting Images to a lower resolution
          * Browse by QR codes
          * View the total number of QR codes
          * Remove QR codes from the account
          * Add a new QR code

    * Noah Silva

       FINALIZING AND MERGING:
       *Leaderboard activity
	* Allow user to see a leaderboard that shows all users and their scores, sorted by highest score first
	* Save geolocation to database after a successful scan, if user opts-in to

# ◉ Tool use

- Github: Created branches based off application feature
- Discord: Once a day we would check in, and regularly communicate troubleshooting
- Google doc: Kept track of tasking and copied to GitHub
- Figma: Story Board and Mockups UI
- Lucid chart: UML design
