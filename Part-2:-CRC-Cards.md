## ◉ Login/Create an Account
### CreateAccountActivity
|                    **Responsibilities**                    | **Collaborators** |
|:----------------------------------------------------------:|:-----------------:|
| Allows new users to create an account                      |                   |
| the user can enter a user name, stored in userDB           | userDB            |
| the user can also set their contact info, stored in userDB | userDB            |
| continue button to move to the main menu                   | continueButton    |

### ContinueButton
|           **Responsibilities**           | **Collaborators** |
|:----------------------------------------:|:-----------------:|
| moves to the main menu activity on press | MainMenu          |

## ◉ Main Menu
### MainMenuActivity
|                   **Responsibilities**                  | **Collaborators** |
|:-------------------------------------------------------:|:-----------------:|
| displays 3 buttons, "Scan QR Code", "Social", and "Map" |                   |
| when scan QR is pressed open the camera for scanning    | Scanner           |
| when Social is pressed open SocialMenu                  | SocialMenu        |
| when Map is pressed show the Map                        | MonsterMap        |

## ◉ Scan QR Codes
### Scanner
| **Responsibilities** |  **Collaborators** |
|:--------------------:|:------------------:|
| Opens camera         |                    |
| Scan qr codes        |                    |

### ScanError
|           **Responsibilities**          | **Collaborators** |
|:---------------------------------------:|:-----------------:|
| on scan error displays an error message | Scanner           |
| handles quit to main menu               |                   |
| handles retry scan                      | Scanner           |

### ShowMonInfo
|                                     **Responsibilities**                                    | **Collaborators** |
|:-------------------------------------------------------------------------------------------:|:-----------------:|
| on successful scan display a monster, points associated with that monster, and monster name | Scanner           |

### GetMetaData
|   **Responsibilities**  | **Collaborators** |
|:-----------------------:|:-----------------:|
| extract photo meta data | Scanner           |

### MonInfoActivity
|                       **Responsibilities**                      | **Collaborators** |
|:---------------------------------------------------------------:|:-----------------:|
| Handles which data the user would like to save                  |                   |
| handles geolocation data                                        | GetMetaData       |
| handles if the user would like to save a picture of the qr code | Scanner           |
| The user can add additional comments                            |                   |
| has a continue button to bring back to Scanner                  |                   |

## ◉ Social
### SocialMenu
|                        **Responsibilities**                       | **Collaborators** |
|:-----------------------------------------------------------------:|:-----------------:|
| displays 4 buttons, the buttons will redirect to other activities |                   |
| Browse for Other Users                                            | BrowseActivity    |
| Browse for QR Codes                                               | QRBrowseActivity  |
| Leaderboards, displays play rank compared to other users          | LeaderActivity    |
| My Profile will display the current player's profile              | PlayerProfile     |

### PlayerProfile
|  **Responsibilities**  | **Collaborators** |
|:----------------------:|:-----------------:|
| Hold info about player |                   |
| start location         |                   |
| device/player name     |                   |
| points                 |                   |
| Monsters held          | InventoryDB       |

### PlayerSettings
|                    **Responsibilities**                   | **Collaborators** |
|:---------------------------------------------------------:|:-----------------:|
| Allows the user to change their username and contact info |                   |
| updates the userDB                                        | userDB            |

### BrowseActivity
| **Responsibilities**                 | **Collaborators** |
|:------------------------------------:|:-----------------:|
| Handles search queries               | userDB            |
| Show list of players from search     | userDB            |
| Allow user to view a players profile | OtherPlayerProfile|

### MonsterInfo
|                  **Responsibilities**                  |  **Collaborators**  |
|:------------------------------------------------------:|:-------------------:|
| displays info about a monster                          |                     |
| gets info from MonsterDB                               | monsterDB           |
| shows who caught the monster using inventoryDB         | inventoryDB         |
| Monster can be deleted from a player's inventory       | inventoryDB         |
| A monster has a location which can be shown on the map | MonsterLocationIcon | 

### OtherPlayerProfile
|               **Responsibilities**           	| **Collaborators**    |
|:-------------------------------------------:	|:--------------------:|
|         Hold info about other player        	| PlayerProfile        |
|         Show other players score  	        |    scoresDB          |
|         Show other players inventory          | inventoryDB          |
| Allow user to select other players monster    | PlayerMonsterActivity|

### PlayerMonsterActivity
|             **Responsibilities**             	| **Collaborators** 	|
|:----------------------------------------:	|:-------------:	|
|        Show other players monster        	|    MonsterInfo	|
|    Show comments from other users            	|    commentsDB   	|
| Allow user to comment on players monster 	|    commentsDB 	|

### LeaderBoardActivity
|          **Responsibilities**          | **Collaborators** |
|:--------------------------------------:|:-----------------:|
| display leader board with sort feature | scoresDB          |
| show user names from usersDB           | userDB            |

### QRBrowseActivity
|          **Responsibilities**                 |   **Collaborators**    |
|:---------------------------------------------:|:----------------------:|
| display monsters using sort feature           | monsterDB              |
| show monsters and their associated score      | monsterDB              |
| allow user to select a monster                | SelectedMonsterActivity|

### SelectedMonsterActivity
|          **Responsibilities**                      |**Collaborators**|
|:--------------------------------------------------:|:---------------:|
| show monsters score and location                   | monsterDB       |
| show number of players who have caught the monster | inventoryDB     |
| allow user to see the monster location on a map    | MonsterMap      |

## ◉ Databases / Collections
### userDB
|   **Responsibilities**  | **Collaborators** |
|:-----------------------:|:-----------------:|
| holds info about player |                   |
| name                    |                   |
| location                |                   |

### inventoryDB
|           **Responsibilities**           | **Collaborators** |
|:----------------------------------------:|:-----------------:|
| holds info on a player's inventory       |                   |
| uid                                      |                   |
| monster's caught                         |                   |
| location at where the monster was caught |                   |

### scoresDB
|       **Responsibilities**      | **Collaborators** |
|:-------------------------------:|:-----------------:|
| holds info on a player's points |                   |
| uid                             |                   |
| total points                    |                   |

### commentsDB
|       **Responsibilities**           | **Collaborators** |
|:------------------------------------:|:-----------------:|
| holds comments for a players monster |                   |
| uid                                  |                   |
| comments made by users               |                   |

### monsterDB
|   **Responsibilities**   | **Collaborators** |
|:------------------------:|:-----------------:|
| holds info about monster |                   |
| mid                      |                   |
| name                     |                   |
| location                 |                   |
| score                    |                   |
| picture                  |                   |

## ◉ Map
### MonsterMap
|                         **Responsibilities**                         |  **Collaborators**  |
|:--------------------------------------------------------------------:|:-------------------:|
| displays a map with player location and location of scanned monsters |                     |
| displays an icon that shows where monsters have been scanned         | MonsterLocationIcon |

### MonsterLocationIcon
|                  **Responsibilities**                  | **Collaborators** |
|:------------------------------------------------------:|:-----------------:|
| On press display monster info and distance from player |                   |