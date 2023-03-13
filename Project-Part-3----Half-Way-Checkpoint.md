## Code Base of Prototype
* [x] Screen 1 - Create an account ( User name: TEXTBOX, Contact information: TEXT BOX)
* [x] Screen 2 - Main menu - ( 1. Scan QR Code, 2. Social, 3. Map )

  * [x] **Screen 2.1 - Scan QR Code Camera**
    * [ ] Screen 2.1.1: Sucess
        * [x] Screen - Display Monster catch (Points, picture, name, and tap anywhere to continue)
        * [ ] Screen - Continue ( Geolocation, take a photo, comment )
        * [ ] Screen -  Continue to camera 
    * [x] Screen 2.1.2: Scan Failure
      * [x] Screen - Could not scan (Quit to Menu, Retry )

  * [ ] **Screen 2.2 - Social Menu**
    * [ ] Screen 2.2.1 - Browse by Users button
        * [ ] Screen - Browse by user
        * [ ] Screen - Show best matches
        * [ ] Screen - User found
        * [ ] Screen - Clicked monster, show monster, comments
     * [ ] Screen 2.2.2 - Leaderboards
     * [ ] Screen 2.2.3 - My profile
       * [ ] Screen - User Display
         * [ ] Screen - Settings ( Username: TEXTBOX, Contact Information: TEXT BOX)
       * [ ] Screen - Monster display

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

## Code Documentation
* [ ] Screen 1 - Create an account
* [ ]  Class: UserAccount
* [ ]  Class: UserAccountActivity
* [ ]  Class: 
* [ ]  Class: 

* [x] Screen 2 - Main menu - ( 1. Scan QR Code, 2. Social, 3. Map )
* [ ]  Class: 
* [ ]  Class:
* [ ]  Class: 
* [ ]  Class: 

  * [x] **Screen 2.1 - Scan QR Code Camera**
  * [ ]  Class: 
  * [ ]  Class: 
    * [ ] Screen 2.1.1: Sucess
        * [x] Screen - Display Monster catch (Points, picture, name, and tap anywhere to continue)
        * [ ] Screen - Continue ( Geolocation, take a photo, comment )
        * [ ] Screen -  Continue to camera 
    * [x] Screen 2.1.2: Scan Failure
      * [x] Screen - Could not scan (Quit to Menu, Retry )

  * [ ] **Screen 2.2 - Social Menu**
    * [ ] Screen 2.2.1 - Browse by Users button
        * [ ] Screen - Browse by user
        * [ ] Screen - Show best matches
        * [ ] Screen - User found
        * [ ] Screen - Clicked monster, show monster, comments
     * [ ] Screen 2.2.2 - Leaderboards
     * [ ] Screen 2.2.3 - My profile
       * [ ] Screen - User Display
         * [ ] Screen - Settings ( Username: TEXTBOX, Contact Information: TEXT BOX)
       * [ ] Screen - Monster display

  * [x] **Screen 2.3 Map** 
    * [x] Screen - Opens Map with randomized locations


## Test Cases - Runnable intent tests for your model and control classes.
* 
* 
* 

## Object-Oriented Design - UML class diagram
