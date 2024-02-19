# Resonite items
This section gives a short description of each slot that has been added in by Resonite upon world creation

## Essentials
Essentials are slots that are integral to working with Resonite, they should not be changed or deleted within the inspector unless absolutely necessary.

**Clipboard importer** \
This slot enables you to copy and paste things from your computer into the Resonite world.

**Controllers** \
Controllers is the Resonite essential movement scheme. It enables you as a player to move around the world in different ways.

**Roles** \
This slot contains the editing permissions that can be put on each user in the world.

**Spawnpointgenerator** \
This slot is used to generate a spawn place for when users spawn in the world for the first time or respawn.

**Undo manager** \
This slot allows you to undo or redo actions by pressing CTRL + z or CTRL + y respectively, while editing or moving items.

## Item holding slots

**Assets** \
Assets contains all textures and materials for objects.

**Player** \
This contains all items that have been spawned in by players for use by players. As well as the players themselves. Items and tools left in the world spawned by the player will remain in this section after saving the world. Remove them if they are no longer used.

## World visualisation

**Ground** \
This is the horizontal plane below the terrain. It will catch anyone that falls trough the terrain without collision. It can be removed if it is desired that someone falls until they respawn.

**Light** \
Controls the ambient light colour in the world. For the sun and sky go to Skybox.

**Skybox** \
This contains the sky and the sun. For the ambient lighting go to Light.


# Rowing reimagined items

## Useful objects

**BMS_Scientist_base_male Random** \
This is an avatar hidden below the environment that can be used by the researcher as to have a different avatar

**Redprint manager** \
This floating red tesseract allows a developer to equip the redprint tool. It is also used as a centralised hub to implement the redprint functionality.

## Important slots

### Environemnt

## Rowing


## Dynamic variable spaces

Dynamic variable spaces are components within the inspector that make it so that any data below the slot to which this is attached can be found by any other slot below it. The locations of this component give a general outline of where important data can be found. The following slots have dynamic variable space components:

* GlobalRowerConfigs
* Devroom
  * Boat (in BoatGrid)
    * RowerDevUIX
* (SFRT1)Scull_Final_RealSize_TEST1
  * Rower
    * Rower menu
    * Websocket
    * WebLogger
* RP3 Machine
