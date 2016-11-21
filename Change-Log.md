This page contains all of the latest changes to RentWarp!


### Updated GitHub / Updated New Features
* Completely ovrhauled the github page with updated files
* Added new GUI for /colors
* Added new GUI for /warp
* Added new /renwarp rename {oldName} {newName}
* Added permission node for Rename

### Spigot/Bukkit 1.9 Issue Log / Future Plans
* Fixed issue with PlayerWarpersListener, when a player attmepted to warp, if they moved it didnt cancel the warp
* Fixed issue with scheduledExpiredWarpsCheck, Fixed casting issue with getPlayer()
* Fixed Sounds and Animations that were renamed in 1.9
* No other known issues at this time! Please report all issues with 1.9!
* Planned removal of dependency of Multiverse or similar to allow for warping between worlds, this is to go along with the new events api based system.

### RentWarp Version 1.0.0 Gold Release (In development)
* Added warp signs, just type [warp] on the 2nd line and the name of the warp on the 3rd line and walla if done correctly, you will be notified of a successful creation of a warp sign. Also the 3rd line the warp name turns blue (it is not case sensitive btw). Anyways now you can just right click it to warp!
* Added permission nodes for creating and using warp signs
* Warp signs in configuration can be made instant teleport or require delay period
* Reconstructed error handling
* Reconstructed plugin.yml
* Added Warp Plates
* Added Sign only warps Command
* Completely Reconstructed /rentwarp help
* /warplist now has a argument length. you can now /warplist <playerName> just like /rentwarp list <playerName> to bring up a selected players warps or just /warplist for complete warp list.
* Added warp buttons
* Warp Buttons and Warp plates use the [s:warp] sign
* Implemented Cuboid class file to RentWarp for player made portals
* Added title on warp. If you warp to a location, instead of a chat message it would be displayed to you as a "title" * message on your screen (configurable) http://i.imgur.com/QliwUlU.png
* Added Effects class api to plugin for special visual effects
* Added Reflections class to plugin to allow for the effects to even work
* Removed old warp effect and replaced with 2 new configurable chosen effects. Ancient and Ender
* Changed warp to effect from ender signal to modified happy villager effect
* Changed old canceled warp effect to new style
* Added New Event Listeners for various events in RentWarp


### Further Plans
**For Warp Effects**
* Overall server default effect for arrival and sending off, completely configurable.
* As well as players being able to set their personal effect from a list of options. Dont like the server default? Choose your own!


***


***

Alright the 2 current official effects of warping in the main config are Ancient (default) and Ender.

The only thing left to do with these is refine them to work accordingly with the time of warp (whether it be 2 seconds or 10 seconds, basically)

In the main config " warpEffect: default " is where this would be updated


**Now some animated gifs**

Ancient (Warp Effect)
![](http://i.imgur.com/HOT1I4X.gif)

Ender (Warp Effect)
![](http://i.imgur.com/ev3WfBO.gif)


## OTHER EFFECTS

Other end effect, Where to warped to! (The effect that appears at your destination)
![](http://i.imgur.com/LfiC9tR.gif)

Canceled Warp Effect! (Occurs if you move while warping)
![](http://i.imgur.com/QQSNz94.gif)

Oh and the title effect animated gif! (The warps custom greeting message)
![](http://i.imgur.com/f4yPDq4.gif)


***
# Playing around with new warp effects
**All below effects shown are not a guarantee addition, just playing around and sharing them, as I work on new ones that will remain as feature!**

### WaterFlex
![](http://i.imgur.com/8hTJOJW.gif)

### LavaFlex
![](http://i.imgur.com/QWYT4sV.gif)

### RadioWave
![](http://i.imgur.com/dIWBPH5.gif)

### BloodHelix
![](http://i.imgur.com/Zms4PV3.gif)