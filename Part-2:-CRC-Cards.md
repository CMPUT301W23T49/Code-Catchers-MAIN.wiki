## ◉ Login/Create an Account
### CreateAccountActivity
|                    **Responsibilities**                    | **Collaborators** |
|:----------------------------------------------------------:|:-----------------:|
| Allows new users to create an account                      |                   |
| The user can enter a user name, stored in userDB           | userDB            |
| The user can also set their contact info, stored in userDB | userDB            |
| Continue button to move to the main menu                   | continueButton    |

### ContinueButton
|           **Responsibilities**           | **Collaborators** |
|:----------------------------------------:|:-----------------:|
| Moves to the main menu activity on press | MainMenu          |

## ◉ Main Menu
### MainMenuActivity
|                   **Responsibilities**                  | **Collaborators** |
|:-------------------------------------------------------:|:-----------------:|
| Displays 3 buttons, "Scan QR Code", "Social", and "Map" |                   |
| When scan QR is pressed open the camera for scanning    | Scanner           |
| When Social is pressed open SocialMenu                  | SocialMenu        |
| When Map is pressed show the Map                        | MonsterMap        |

## ◉ Scan QR Codes
### Scanner
| **Responsibilities** |  **Collaborators** |
|:--------------------:|:------------------:|
| Opens camera         |                    |
| Scan QR codes        |                    |

### ScanError
|           **Responsibilities**          | **Collaborators** |
|:---------------------------------------:|:-----------------:|
| On scan error displays an error message | Scanner           |
| Handles quit to main menu               |                   |
| Handles retry scan                      | Scanner           |

### ShowMonInfo
|                                     **Responsibilities**                                    | **Collaborators** |
|:-------------------------------------------------------------------------------------------:|:-----------------:|
| On successful scan display a monster, points associated with that monster, and monster name | Scanner           |

### GetMetaData
|   **Responsibilities**  | **Collaborators** |
|:-----------------------:|:-----------------:|
| Extract photo meta data | Scanner           |

### MonInfoActivity
|                       **Responsibilities**                      | **Collaborators** |
|:---------------------------------------------------------------:|:-----------------:|
| Handles which data the user would like to save                  |                   |
| Handles geolocation data                                        | GetMetaData       |
| Handles if the user would like to save a picture of the QR code | Scanner           |
| The user can add additional comments                            |                   |
| Has a continue button to bring back to Scanner                  |                   |

## ◉ Social
### SocialMenu
|                        **Responsibilities**                       | **Collaborators** |
|:-----------------------------------------------------------------:|:-----------------:|
| Displays 4 buttons, the buttons will redirect to other activities |                   |
| Browse for Other Users                                            | BrowseActivity    |
| Browse for QR Codes                                               | QRBrowseActivity  |
| Leaderboards, displays play rank compared to other users          | LeaderActivity    |
| My Profile will display the current player's profile              | PlayerProfile     |

### PlayerProfile
|  **Responsibilities**  | **Collaborators** |
|:----------------------:|:-----------------:|
| Hold info about player |                   |
| Start location         |                   |
| Device/player name     |                   |
| Points                 |                   |
| Monsters held          | InventoryDB       |

### PlayerSettings
|                    **Responsibilities**                   | **Collaborators** |
|:---------------------------------------------------------:|:-----------------:|
| Allows the user to change their username and contact info |                   |
| Updates the userDB                                        | userDB            |

### BrowseActivity
| **Responsibilities**                 | **Collaborators** |
|:------------------------------------:|:-----------------:|
| Handles search queries               | userDB            |
| Show list of players from search     | userDB            |
| Allow user to view a players profile | OtherPlayerProfile|

### MonsterInfo
|                  **Responsibilities**                  |  **Collaborators**  |
|:------------------------------------------------------:|:-------------------:|
| Displays info about a monster                          |                     |
| Gets info from MonsterDB                               | monsterDB           |
| Shows who caught the monster using inventoryDB         | inventoryDB         |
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
| Display leader board with sort feature | scoresDB          |
| Show user names from usersDB           | userDB            |

### QRBrowseActivity
|          **Responsibilities**                 |   **Collaborators**    |
|:---------------------------------------------:|:----------------------:|
| Display monsters using sort feature           | monsterDB              |
| Show monsters and their associated score      | monsterDB              |
| Allow user to select a monster                | SelectedMonsterActivity|

### SelectedMonsterActivity
|          **Responsibilities**                      |**Collaborators**|
|:--------------------------------------------------:|:---------------:|
| Show monsters score and location                   | monsterDB       |
| Show number of players who have caught the monster | inventoryDB     |
| Allow user to see the monster location on a map    | MonsterMap      |

## ◉ Databases / Collections
### userDB
|   **Responsibilities**  | **Collaborators** |
|:-----------------------:|:-----------------:|
| Holds info about player |                   |
| Name                    |                   |
| Location                |                   |

### inventoryDB
|           **Responsibilities**           | **Collaborators** |
|:----------------------------------------:|:-----------------:|
| Holds info on a player's inventory       |                   |
| UID                                      |                   |
| Monster's caught                         |                   |
| Location at where the monster was caught |                   |

### scoresDB
|       **Responsibilities**      | **Collaborators** |
|:-------------------------------:|:-----------------:|
| Holds info on a player's points |                   |
| UID                             |                   |
| Total points                    |                   |

### commentsDB
|       **Responsibilities**           | **Collaborators** |
|:------------------------------------:|:-----------------:|
| Holds comments for a players monster |                   |
| UID                                  |                   |
| Comments made by users               |                   |

### monsterDB
|   **Responsibilities**   | **Collaborators** |
|:------------------------:|:-----------------:|
| Holds info about monster |                   |
| MID                      |                   |
| Name                     |                   |
| Location                 |                   |
| Score                    |                   |
| Picture                  |                   |

## ◉ Map
### MonsterMap
|                         **Responsibilities**                         |  **Collaborators**  |
|:--------------------------------------------------------------------:|:-------------------:|
| Displays a map with player location and location of scanned monsters |                     |
| Displays an icon that shows where monsters have been scanned         | MonsterLocationIcon |

### MonsterLocationIcon
|                  **Responsibilities**                  | **Collaborators** |
|:------------------------------------------------------:|:-----------------:|
| On press display monster info and distance from player |                   |