## **Index**

[**General Idea**](https://github.com/rayolop20/Projecte-2/wiki/GUI-Design-Document#general-idea)

[**Main Menu**](https://github.com/rayolop20/Projecte-2/wiki/GUI-Design-Document#main-menu)

[**HUD**](https://github.com/rayolop20/Projecte-2/wiki/GUI-Design-Document#hud)

[**Combat Menu**](https://github.com/rayolop20/Projecte-2/wiki/GUI-Design-Document#combat-menu)

[**Pause Menu**](https://github.com/rayolop20/Projecte-2/wiki/GUI-Design-Document#pause-menu)

[**Similar UI Styles/References**](https://github.com/rayolop20/Projecte-2/wiki/GUI-Design-Document#similar-ui-stylesreferences)

[**Font**](https://github.com/rayolop20/Projecte-2/wiki/GUI-Design-Document#font)

## **UI Document**

This document contains the entire explanation of Blood War user interface. The intention of this document is to show all the user interface functionality, for this reason the document will show flow diagrams and all the UI art possible. We will focus on the main menu, in-game interface and the pause menu, it will also include similar UI styles and references.

### **General Idea**

The three main pillars that the UI will follow are:

* Simple UI

* Dark Style Art

* Provide the needed information without overwhelming the player

### **Main Menu**

The menu consists on four simple buttons with text. Which are:

* Adventure, to start a new game or a previous save
* Options, where the audio or video settings can be changed
* Credits, where the player can find all the information about the team
* Exit, close and exit the application

We will create a dark background related to the game visual art using the color palette that we have previously shown in the Art Bible, a menu that will be composed by different texts containing all the options of the game and finally a main character in the middle of the screen.

  * ### **Main Menu Diagram Flow**

![Main Menu Diagram Flow](https://github.com/rayolop20/Projecte-2/blob/main/Docs/Wiki_Files/GUI_Design_Document/Main%20Menu%20Diagram%20Flow.png)

### **Main Menu Concept**

![](https://github.com/rayolop20/Projecte-2/blob/main/Docs/Wiki_Files/GUI_Design_Document/Main%20Menu%20Concept.png)

### **HUD**

We are aiming for a simple HUD with little to no components on the main screen, this is done in order to achieve an immversive world and add the need of exploration. The main use of the HUD will be to show different notifications, which include "Press E to interact" or any tips the player may need to follow with their adventure. The HUD wil consist of:

* Dialogue Boxes, made to display the text of NPCs'after interacting with them

* Interactions Icons, simple icons to show you can interact with that NPC, object or any other feature that the player needs to interact with

### **HUD Concept**

![](https://github.com/rayolop20/Projecte-2/blob/main/Docs/Wiki_Files/GUI_Design_Document/HUD%20Concept.png)

### **Combat Menu**

This is a turn-based combat system, which means the concept of the combat menu will be made around it. Using different boxes to provide all the information needed without overwhelming the player with excess of numbers or text, only relevant or important information should be shown such as health, magic points, initial actions that can be shown such as the attack menu or objects menu.

* Use of a dialogue box on the bottom side of the screen with the planned fonts of the game, in order to show what is happening during the combat which include attacks being used, amount of damage dealt or taken or items used, it will only show up between actions while hiding the other Combat UI elements.

* Use of a box on the bottom right side of the screen with the different options of the player, which include Attack, Special, Objects and Run. The objects and special will develop into another submenu with a list of special attacks or objects that can be used.

* Use of the font on the bottom left of the screen showing the amount of Hit Points and Magic Points each character has, consisting of the actual number they can have.

### **Combat Menu Diagram Flow**

![Combat Diagram Flow](https://github.com/rayolop20/Projecte-2/blob/main/Docs/Wiki_Files/GUI_Design_Document/Combat%20Menu%20Diagram.png)

### **Combat Menu Concept**

![](https://github.com/rayolop20/Projecte-2/blob/main/Docs/Wiki_Files/GUI_Design_Document/Combat%20Menu%20Concept.png)

### **Pause Menu**

The pause menu of our game, which appears when pressing the ESC key, will be very simple, as it will be formed by a rectangle in front of the screen, with a text showing that the game is paused, below there will be multiple rectangles with the different options of the menu.

* Resume: The pause menu will be closed and the game will continue.

* Save and Load: This will lead to a new screen showing wheter to save or load a game.

* Options: This will lead to a new screen where the player will be able to change the settings such as the audio volume, video settings and FPS Cap. 

* Exit (Continue Playing): This option will ask the player if he wants to continue playing or leave to main screen.

* Stats: This will show the stats of the different characters and their skills.

* Objects: This will show a list of all the objects the player has.

### **Pause Menu Diagram Flow**

![Pause Menu Diagram Flow](https://github.com/rayolop20/Projecte-2/blob/main/Docs/Wiki_Files/GUI_Design_Document/Pause%20Menu%20Diagram%20b.png)

### **Pause Menu Concept**

![](https://github.com/rayolop20/Projecte-2/blob/main/Docs/Wiki_Files/GUI_Design_Document/Pause%20Menu%20Concept.png)

### **Similar UI Styles/References**

When designing the UI for our game we have followed different UI styles/references.

* Final Fantasy IX: Our combat system is modeled after this game’s own combat system. Similar ideas can be appreciated between both combat systems, as we can see on the bottom left side of the screen we can find the action menu and on the left side there are the stats of the players displayed(Health Points and Magic Points).

*Final Fantasy IX Combat UI*

![](https://github.com/rayolop20/Projecte-2/blob/main/Docs/Wiki_Files/GUI_Design_Document/FinalFantasyIX%20Combat%20system.jpg)

* Blasphemous: For our main menu we took Blasphemous as inspiration, mainly because it has a simple menu with basic options to choose between and the dark style created by the background character. Having the menu options on the right side of the screen leaves a wide space to focus on the main character, bosses of the game or the logo while having the menu as a secondary but visible option.

*Blasphemous Main Menu*

![](https://github.com/rayolop20/Projecte-2/blob/main/Docs/Wiki_Files/GUI_Design_Document/Blasphemous%20Main%20Menu.png)

* Pokemon: For the pause menu we took Pokemon as an example. using the same style of a rectangle with the different options listed, not only it fits with our idea of the game but also helps the player to access and easy and fast menu, options are clear and do not lead to any confusion or misunderstanding. This kind of menu works well with the overall UI of the game.

*Pokemon Pause Menu*

![](https://github.com/rayolop20/Projecte-2/blob/main/Docs/Wiki_Files/GUI_Design_Document/Pokemon%20PauseMenu.png)

### **Other References**

*Pokemon Combat Menu*

![](https://github.com/rayolop20/Projecte-2/blob/main/Docs/Wiki_Files/GUI_Design_Document/Combat%20Menu%20Pokemon.jpg)

*Devil May Cry 5 Pause Menu*

![](https://github.com/rayolop20/Projecte-2/blob/main/Docs/Wiki_Files/GUI_Design_Document/Pause%20Menu%20Devil%20May%20Cry%205.jpg)

*Castelvania Main Menu*

![](https://github.com/rayolop20/Projecte-2/blob/main/Docs/Wiki_Files/GUI_Design_Document/Main%20Menu%20Castelvania.jpg)

### **Font**
The fonts that we plan to incorporate are subject to vary depending on the level of finish we achieve. Even so, the fonts that we plan to use now are the following:
The fonts that are going to be used may vary for the final version of the game. The initial fonts are:

* [Bad boys](https://www.dafont.com/es/bad-boys.font)
* [Arcade Classic](https://www.1001fonts.com/arcadeclassic-font.html)
* [Bradley](https://www.dafont.com/es/bradley-gratis.font)