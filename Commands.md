**/rentwarp** (Command Alias's: /rw) 
> This command alone will display a usage, this command requires params.

**/rentwarp version** (Command Alias's: /rw v) 
> Returns plugin version, description and author.

**/rentwarp help** (Command Alias's: /rw h) 
> This command will show all available command parameters you have access to. Pick an item from the list provided and to get help on that item, just /rentwarp help <parameter>.

**/warplist** (Command Alias's: /warps, /rentwarp list {(optional)playername}) 
> This command by it self will display a list of warps.

**/warp {warpName}** (Command Alias's: /warp, /rentwarp teleport {warpName}) 
> This command as defined will teleport you to the designated warp, if you don't designate a warp name, You will be presented with the following clickable GUI (http://i.imgur.com/OWit22l.gif).

**/warpcost** (Command Alias's: /wc, /rentwarp prices) 
> This command will tell you how much it would cost to create a warp, and how much it would cost to add "air time" (add 30 days).

**/setwarp {warpName}** (Command Alias's: /addwarp, /definewarp, /claimwarp, /createwarp, /rentwarp set {warpName})
> This command allows you to create a warp at the location you are standing, including the direction you are facing, as well with the name you designate.

**/movewarp {warpName}** (Command Alias's: /redefinewarp, /rentwarp move {warpName}) 
> This command allows you to move your warps to wherever you like at no cost!

**/delwarp {warpName}** (Command Alias's: /remwarp, /deletewarp, /removewarp, /rentwarp delete {warpName}) 
> This command allows you to delete your warps!

**/rentwarp addtime {warpName} {IncTime}** (Command Alias's: /rw at {warpName} {incTime}) 
> This command allows you to add more time to your warp in 30 day intervals. Replace IncTime with how many 30 day intervals you would like (Max currently will allow up to 3 months from current date.)

**/mywarps** (Command Alias's: /listmywarps, /rentwarp list mywarps) 
> This command displays all your warps that you may own.

**/rentwarp info {warpName}** (Command Alias's: /rw i {warpName}) 
> This command allows you to view a warps information. Including the Owner, Warp Location, The greeting message of that warp, and if your the owner, the expiration date of the warp.

**/rentwarp greeting {warpName} {CustomMessage}** 
> This command allows you to set your own custom greeting for your warp. If you do not set a custom greeting and just use "/rentwarp greeting {warpName}", the warps greeting will reset to default! Also you can use %name% to display the person who warps to the warps name! You can also use colored text in your warp greetings!

**/rentwarp requiresign**  (Command Alias's: /rw rs) 
> Makes it so the only way to teleport to a designated warp is via warp sign.

**/rentwarp rename {oldWarpName} {newWarpName}**
> Makes it so you can rename a warps name!

**/rentwarp tutorial** (Command Alias's: /rw t) 
> Provides a link to tutorial information about rentwarp.

**/colors** (Command Alias's: /c, /rentwarp colors) 
> This command displays all the colors codes and shows what color they are. This is useful for customization of warp greetings! (http://i.imgur.com/g54amtP.gif)

### Staff Commands 
**/rentwarp reload** 
> This command reloads plugin config file.

**/rentwarp lock {warpName}** 
> This command locks a warp so it can not be used.

**/rentwarp exempt {warpName}** 
> This command exempts a designated warp from rent.

**/rentwarp setowner {warpName} {playerName}** 
> This command allows a staff member to change a warps owner.