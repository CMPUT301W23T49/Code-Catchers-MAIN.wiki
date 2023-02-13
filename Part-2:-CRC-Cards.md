## ◉ Camera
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

## ◉ Player Profile
### PlayerProfile
|  **Responsibilities**  | **Collaborators** |
|:----------------------:|:-----------------:|
| Hold info about player |                   |
| start location         |                   |
| device/player name     |                   |
| points                 |                   |
| QR codes scanned       |                   |

### SearchPlayer
| **Responsibilities** | **Collaborators** |
|:--------------------:|:-----------------:|
| find a player        | PlayerProfile     |

## ◉ Wallet
### Wallet
| **Responsibilities** | **Collaborators** |
|:--------------------:|:-----------------:|
| Hold QR codes        |                   |
| Hold Monsters        |                   |
| show points          |                   |