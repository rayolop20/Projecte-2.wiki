# Index

[**Introduction**](https://github.com/rayolop20/Projecte-2/wiki/Tech-Design-Document#Introduction)

[**Develop Tools**](https://github.com/rayolop20/Projecte-2/wiki/Tech-Design-Document#Develop-Tools)

[**Target Hardware**](https://github.com/rayolop20/Projecte-2/wiki/Tech-Design-Document#Target-Hardware)

[**Branching**](https://github.com/rayolop20/Projecte-2/wiki/Tech-Design-Document#Branching)

[**Code Style**](https://github.com/rayolop20/Projecte-2/wiki/Tech-Design-Document#Code-Style)

[**XML**](https://github.com/rayolop20/Projecte-2/wiki/Tech-Design-Document#XML)

# Introduction
This is Blood wars Tech Desing document. We will develop this project using C++, SDL and XML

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



# Branching
We are using a main Branch where the project is working perfect, and another branch that the programers make, for add new implementations on the code, thanks this we can modify the code without delete or modify the work from the others programmers, an the same time we can push more than one brach without wait that the others programmers finished.
When we finish the work, we push the changes on the main project, if this for something doesn't work, we Push back that push and then we see and Fix the errors. 

![Branching Diagram Flow](https://github.com/rayolop20/Projecte-2/blob/main/Docs/Wiki_Files/TDD_Documents/TDD-diagram-Branches.png)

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

**Single variable**
```#C
variable
```
**Compound variable**
```#C
compoundVariable

```
**Acronym variable**
```#C
Avariable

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

