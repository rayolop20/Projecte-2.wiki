# Index

[**Introduction**](https://github.com/rayolop20/Projecte-2/wiki/Tech-Design-Document#Introduction)

[**Objective and Complications**](https://github.com/rayolop20/Projecte-2/wiki/Tech-Design-Document#Objective-and-Complications)

[**Develop Tools**](https://github.com/rayolop20/Projecte-2/wiki/Tech-Design-Document#Develop-Tools)

[**Target Hardware**](https://github.com/rayolop20/Projecte-2/wiki/Tech-Design-Document#Target-Hardware)

[**Performance Budgets**](https://github.com/rayolop20/Projecte-2/wiki/Tech-Design-Document#Performance-Budgets)

[**Branching**](https://github.com/rayolop20/Projecte-2/wiki/Tech-Design-Document#Branching)

[**Method of delivery**](https://github.com/rayolop20/Projecte-2/wiki/Tech-Design-Document#Method-of-delivery)

[**Version List**](https://github.com/rayolop20/Projecte-2/wiki/Tech-Design-Document#Version-List)

[**Code Style**](https://github.com/rayolop20/Projecte-2/wiki/Tech-Design-Document#Code-Style)

[**XML**](https://github.com/rayolop20/Projecte-2/wiki/Tech-Design-Document#XML)

# Introduction
This is Blood wars Tech Desing document. We will develop this project using C++, SDL and XML

# Objective and Complications
Game Idea:

our goal is to make a game that focuses on exploration, looking for items/equipment that will help you progress in the game by giving you more stats, it will also have a turn-based combat system with a pathfining system that when you come into contact with an enemy go into battle with him.

Complications:

We believe that we may have problems in:
    
* Combat system: we believe that establishing the turns will give us problems, since there will be more than one character in combat, and we will 
have to order them in some way.

* Pathfinding: Pathfinding can cause us problems since it makes it difficult for us, the fact that the enemy focuses on the character.

# Technicals goals
* turn based fights
* 2D ortogonal Map
* Exploration Map
* Interactive NPC
* Equipable items

# Develop Tools
We are going go use Microsoft Visual Studio 2019, Tiled and Github Desktop

# Target Hardware
| Hardware | Minimum Requirements |
|:--------:|:--------:|
| CPU | Intel Core i7-2720QM @ 2.2GHz ( 8 CPUs) |
| GPU | nVidia 4200M |
| RAM | 8 GB |
| Disk Space| 250 MB |
| SO | Windows 10 Enterprise |

# Performance Budgets

- The game should be running at stable 60 FPS or a minimum of 30 FPS
- Maximum of 250 MB
- Maximum of 30 seconds to load the levels and 5 seconds to start the fights (not including possible animations)

# Branching
We are using a main Branch where the project is working perfect, and another branch that the programers make, for add new implementations on the code, thanks this we can modify the code without delete or modify the work from the others programmers, an the same time we can push more than one brach without wait that the others programmers finished.
When we finish the work, we push the changes on the main project, if this for something doesn't work, we Push back that push and then we see and Fix the errors. 

![Branching Diagram Flow](https://github.com/rayolop20/Projecte-2/blob/main/Docs/Wiki_Files/TDD_Documents/TDD-diagram-Branches.png)

# Method of delivery

* Team_Name-Game_Name_v0.5.zip                         //Game zipped
     *  Output                                         //Game directory
            * Assets                                   //Assets directory, it could contain
                     * multiple sub-dirs and files
                     * Assets license files must be near
                     * the asset file
            * game_name.exe                            //Main binary for the game (release)
            * config.xml                               //Configuration file
            * save_game.xml                            //Save game
            * Xxx.dll                                  //ONLY required DLLs to run the game
     * LICENSE                                         //Game license file
     * README.md                                       //Game detailed info

# Version List
1. For the 13th of March of 2022, the wiki of the game should be completed and checked to be correct. Also some basis should be coded, such as colisions or the entity system.
2. For the 17th of April of 2022, the game should be playable, with these characteristics:
SCREEN: LOGO
* Team logo: custom art, avoid plain text
* AUDIO: Sound FX characteristic for the logo
SCREEN: TITLE
* Game title, custom art, avoid plain text
* Game SAVE/LOAD state to/from external file
* AUDIO: Sound FX characteristic for the title appearing
* AUDIO: Music track specific for the screen
* UI: Main game menu (custom font): START - CONTINUE - OPTIONS - EXIT
* UI: AUDIO: Buttons/controls fx feedback sounds
SCREEN: GAMEPLAY
* Implement a TOWN map with at least 3 locations to visit (i.e. House, Tavern,
Graveyard...)
* Implement at least **2 Playable Characters**, available as the base Team Party
* Implement at least **3 NPC Characters** (town people, wizard, tavern…)
* Implement at least **4 Dialogs** with branching with NPC characters (`Research:
Dialog System`)
* INPUTS: Keyboard/Gamepad inputs supported
* UI: PAUSE menu available on pause
* AUDIO: Music track specific for the screen
* AUDIO: Music effects fade-in/fade-out, lower volume on PAUSE
SCREEN: BATTLE
* Implement at least **3 Types of Enemies** (or Boss) with different stats
(`Research: RPG Enemies AI`)
* Implement turn-based combat system, players and enemies should alternate attacks
(`Research: RPG Turn-based Combat`)
* UI: Implement a minimal menu to choose next player actions. (`Research: RPG UI
Menus`)
3. For the 25th of May of 2022, the game should be improved with these characteristics:

* GitHub Actions automated builds (`Research: Automated builds CI + CD`)
* Assets/Resources loaded from one or multiple ZIP files (`Research: Assets ZIP
Management`)
* ANIM: Animated logo in/out (`Research: Easing for UI Animations`)
* ANIM: Title animation with easings (`Research: Easing for UI Animations`)
* UI: Basic game config options implemented with custom font
* UI: OPTION: GRAPHICS: Full Screen mode selection
* UI: OPTION: GRAPHICS: VSync enabled
* UI: OPTION: AUDIO: Music volume slider
* UI: OPTION: AUDIO: Fx sounds volume slider
* AUDIO: Sound feedback for buttons and sliders
* AUDIO: Music track specific for the screen
* Implement a DUNGEON map with at least 3 map-puzzles to solve (i.e. Activate level,
Move rock, Push button…)
* Implement at least **6 Types of Items** to collect (i.e. Keys, Fruits, Mana, Magic
Orb...)
* Implement at least **3 Quests** (i.e. speak with some NPC, kill some enemy, find
some Item) (`Research: Quests and Missions`)
* AUDIO: Minimum of 10 fx game sounds implemented
* AUDIO: Sound feedback for menus controls
* AUDIO: Minimum of 10 fx player/enemies sounds implemented
* AUDIO: Music track specific for the screen
* AUDIO: Music track specific for the screen
4. For the 9th of July of 2022, the game must be finished with some improvements:
* Game installer: Game should come on an installer. Also the game executable must
include a custom icon and executable properties (metadata). (`Research: Installer
Creation`)
* UI: ANIM: Animated main menu (`Research: Easing and Splines for UI Animations`)
* UI: ANIM: Animated options menu (`Research: Easing and Splines for UI Animations`)
* UI: ANIM: Animated pause menu (`Research: Easing and Splines for UI Animations`)
* UI: AUDIO: Sound feedback for the interface elements (when required)
* UI: Allow basic Items selection and usage (HP/MP items)
* UI: ANIM: Animated stats/inventory menu (`Research: Easing and Splines for UI
Animations`)
* UI: AUDIO: Sound feedback for buttons and other controls
* FX: Implement at least **3 Particle Systems** (`Research: Particle System`)
* UI: ANIM: Animated battle menu (`Research: Easing and Splines for UI Animations`)
* UI: Minimal menu to CONTINUE or RETURN to TITLE

# Code Style
* All variables, comments and functions should be written in English.
* All variables and functions are well defined so that it cannot be confused.
* All entities have their own module and all the elements have his own propieties and functions.
* We use virtual funtions to define generic functions that we will use in various modules.
* Here we show some code examples of how we organize our code of some generic functions.
```#C
if (app->input->GetKey(SDL_SCANCODE_F9) == KEY_DOWN) {
		debug = !debug;
	}
```
```#C
for (int i = 0; i < points; ++i)
{
	// Write Anything
}
```
* The variables are always written in lowercase, but if there are compound variables we write them first in lowercase and the second name the first letter goes with mayus. If we use acronyms we write them with mayus.

**Single variable:**
```#C
variable
```
**Compound variable:**
```#C
compoundVariable

```
**Acronym variable:**
```#C
Avariable

```
**Space:**

All the time, we are going to separate with a space all the calculations and general code 

```#C
     A = B + C;
```
```#C
     if (c = a);
```
```#C
     Void playerMove(int a, int MD, int c)
```
```#C
     for (i = 0; i < 10; i++)
```

**Includes:**

Call the necesary includes (allways the .h) for Each module

```#C
#ifndef __MODULEPLAYER_H__
#define __MODULEPLAYER_H__

#include "Module.h"
#include "Animation.h"
#include "Point.h"
```
**Functions:**

All the functions as accurate as possible, Remember put what type of function is
```#C
void playerMove();
```
if Function is called on the same module don't need her type
```#C
playerMove();
```
if Function is called onother module first call app, then the module and then the function
```#C
app->player->playerMove();
```
**Loops:**

We are going to use Loops **for** 

when we are going to do Something that has to be done many times but only once Like Upload Enemies or put the coliders on the tiled:

```#C
	for (uint i = 0; i < MAX_COLLIDERS; ++i)
	{
		if (colliders[i] != nullptr && colliders[i]->pendingToDelete == true)
		{
			delete colliders[i];
			colliders[i] = nullptr;
		}
	}
```
the variables is a number nad we have more than one, we are going to use i and Then j 
```#C
	for (uint i = 0; i < MAX_COLLIDERS; ++i){
	   for (uint j = 0; j < MAX_COLLIDERS; ++j) 
           {}
        }
```
**Conditionals:**

All the ifs, the conditions need to be they must be in the following lines

```#C
	If (Player = 0)
               Player = 1;
```

If we are using Booleans, the other conditional we are going to put it on else
```#C
	If (Player = 0){
               Player = true;
        }

        else {
        Player = false;
        }
```

**Increase o decrease**

* If: we increase o decrease with ++ or --

* Else:  we increase o decrease with ++ or --

Increase:
```#C
	If (Player = 0){
            Player++;
        }

        else{
            Player++;
        }

```
Decrease:
```#C
	If (Player = 0){
            Player--;
        }

        else{
            Player--;
        }

```
**Classes and structs:**

Use a struct when the class is essentially a data structure.

Class elements must be written in this order:
```#C
class Player : public Module
{
public:
	Player();

	~Player();
Private:

public:
	SDL_Rect player;
	Collider* Wall = nullptr;

};
```
# XML
We are going to use XML for upload and save the Game information 

Int structure:
```#XML
<player>
	<Position PositionX = "150" PositionY = "875"/>
</player>

```

Bools structure:
```#XML
<player>
	<Generals isJumping = "true" GodMode="false" dead = "false"/>
</player>

```
XML structure example:
```#XML
<player>
	<Position PositionX = "150" PositionY = "875"/>
	<Vel yVel = "5" xVel = "5"/>
	<Generals isJumping = "true" GodMode="false" dead = "false"/>
	<Vides v = "3"/>

</player>

```

