![RentWarp](http://i.imgur.com/lvr06Rb.png)

**What is RentWarp?**

RentWarp or RW, is a economy warp plugin that allows players to create their own warps at a cost of in game currency. This plugin allows for other functionalities such as players being able to move their warps wherever they want to in the world that RentWarp is enabled in.

**What about unsafe warps?**

RentWarp has a built-in class known as "SafeWarping" this class actively checks to see the locations that a player attemtps to create a warp in, if it deems it unsafe, it will simply return the following error message.

![UnSafeWarp Error](http://i.imgur.com/IzTlEEg.png)

**What about if they already created a warp and made it unsafe?**

Ahah, That's a great question! Well simple. When a user attempts to warp to the "unsafe location" the same process is done, it checks the location of the warp before sending the player, if its unsafe they receive a similar error message.

![Unsafe to warp to Error](http://i.imgur.com/o4V8r23.png)

**How to set a warp**

To set a warp just stand in the location you want to have the warp at. Then face the direction you want to be facing when you warp to it. Then just "/setwarp {warpName}". You will then be promted to confirm warp creation. The plugin tells you what command to use (/rentwarp confirm/cancel set), and that's it! Then you have to renew it every 30 days to keep it up!

**Warps Expire?**

Yes you have to renew your rented warp every 30 days. Once you hit 30 days you hit your 7 days before deletion. If your server has essentials enabled, you will receive /mail in game with your alerts. As well whether essentials is enabled or not, you will receive an in game message on screen every login.

**X Days before its deleted!?**

If you hit this period, this is known as "Last Chance Period". If you hit the last chance period, your warp is completely disabled and cannot be modified or warped to. You have to either renew your warp with /addtime or it deletes on the new date designated. This time frame is configurable in the plugins config.yml.

**How does RentWarp SafeWarping check for unsafe locations?**

Obviously you cant catch every trap, especially elaborate ones. But we can make a few basic checks to initially cut down traps. Note, a block that you warp to and under that block is lava and somehow you end up in that lava is not a trap, just bukkit/spigot glitch where you drop up to 2 blocks before the world renders for you. Its a known issue with no resolved versions at this time. New items have been implemented to fix work around this issue in attempt to keep from happening.

> Please note, most servers will ban users that make traps at warps! You have been warned!

To best describe this, please refer to this diagram.
![SafeWarping Diagram Image](http://i.imgur.com/87dsxxM.png)

**Recommendations**

Although the plugin does check for obstructions, it doesn't determine lava under a block, such as glass. There is also the matter of the fact of Bukkit/Spigot known issue of causing players to fall 1-2 blocks when teleporting or even joining. This does have a fix in this plugin for it; however, it is recommended to avoid using lava under glass. If you wish for the aesthetic thing, then I suggest 2 or more layers of glass or other material where the warp is placed.