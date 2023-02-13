## ◉ Camera
### Scanner
| **Responsibilities** |  **Collaborators** |
|:--------------------:|:------------------:|
| Opens camera         |                    |
| Scan qr codes        |                    |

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