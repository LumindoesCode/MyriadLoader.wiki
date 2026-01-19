In order to access, modify, or include new functionality in your mods, you will have to use Lua Functions.
This page contains all of the current included functions.

#Accessing Data
## **register_data(double dataType)** 
Allows to register data from your mod into the Myriad Launcher. Must be used in order for the game to load new content. 

## **get_var(obj, string variableName)** 
Allows to get a gamemaker variable on an object, from the name of that variable.

## **set_var(obj, string variableName, object newValue)**
Allows to set a gamemaker variable on an object, from the name of that variable.

## **init_global(string variableName, var parameter)**
Initializes a global variable within Star of Providence. If the variable was already initialized, it won't initialize it again.

## **get_global(string variableName)**
Allows to get a global gamemaker variable from Star of Providence.

## **set_global(string variableName, object newValue)**
Allows to set a global gamemaker variable from Star of Providence.
 
## **call_function(string functionName, table arguments)**
Allows to pass variables through a given gamemaker function and then call it.

## **call_game_function(string functionName, table arguments)**
Allows to pass variables through a given Star of Providence function and then call it.

# Musics & Sound
## **play_sound(double soundType, double volume)**
Plays a given sound file at a given volume.

## **play_sound_ext(double soundType, double pitch, double gain, double volume)**
Plays a given sound file with the parameters pitch, gain and volume

## **play_music(double soundType)**
Plays a given sound file and loops it once it reaches the end.

# Graphics
## **boss_message(double posX, double posY, string BossName)**
Makes a boss title appear at a given position, displaying a given string.

## **spawn_particle(double xPos, double yPos, double xVel, double yVel, double sprite)**
Allows to spawn a particle with no collision at a given xy location with a given xy velocity, with a given sprite.

## **add_screenshake(double amount)**
Adds screenshake at a given intensity.

#Gameplay
##spawn_object(double xPos, double yPos, string objectName)
Spawns any object at a given position, assuming it was registered with register_data.
This object can be anything from an enemy to an interactable.



