No matter what type of mission you are making it is important to follow these steps to ensure it is functional in the end

## Step 1: Using the correct Editior

ARMA 3 includes both a singleplayer and a multiplayer mission editor. Without getting into the specifics of how they are different rest assured failure to use the multiplayer editor can lead to problems further down the line.

In order to select the correct editor you must:
1. Go to the ARMA 3 Main Menu
2. Select Multiplayer from the options at the top
3. Go the the rightmost option and Host Server
4. Press ok nothing needs to be changed here
5. Start a new 3d Editor on the map of your choosing.

## Step 2: Setting up the slots

By default when you first add a unit to the mission it will be saved as the player unit which can be annoying if that unit happens to be an enemy or civilian or scenery AI. 

To prevent this first choose where you want the players to start the mission and then go to compositions and load the 509thUnitTemplate composition (See SSG. Exile for the current up to date version). 

This composition will include all the required player slots and will stop any further units from being playable by default

## Step 3: Setting up Respawn

It is very easy to forget to add a respawn so I recommend doing it immediately. Most of our operations rely on a custom respawn position which can be setup as follows:

1. Go to markers and under System select 'Empty'
2. Place the empty marker down where you want players to respawn (be careful about placing it in structures as this can lead to newly spawned players becoming stuck in the floor)
3. Select the Marker and open its attributes
4. change the text in the Variable Name to "respawn_west"
5. Go to Multiplayer Options, scroll down to respawn and select "respawn on custom position" from the dropdown
6. save the scenario

## Step 4: Addon options

If you have played a mission with the 509th before then this is incredibly easy to do.
First click on addon options from the upper toolbar and then click load settings and select the most recent op you played.
This will copy over the settings and you are good to go


This covers the basic setup for all missions and represents the minimum that must be done before building the actual mission which will be covered in additional articles.
