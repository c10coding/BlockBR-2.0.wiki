# Post-installation
If you're looking at this section, you most likely have already successfully installed the plugin and setup the MYSQL database, if not please refer back to the repository [home page](https://github.com/c10coding/BlockBR-2.0#installation).
## How to use the plugin
Don't want to read all this junk? Go watch my [YouTube video](https://www.youtube.com/watch?v=gxaXCYhGJGw&feature=youtu.be) on how to use the plugin!
### Creating tiers
First, you're going to want to create all the tiers you're going to need. You can do this by using the command `/bbr tier add <tier name>`. The tier name **_does not matter_**. It can be anything. This creates a new tier in the config and in the database. Once you make all the tiers you need, you are going to need to set the material of each tier
### Editing the material
The material is the block that the player has mine in order to trigger this tier. By default, the material is a random one. To see what it is, you can do `/bbr tier info <tier name>`. If you want to change the material, you can type `/bbr tier edit <tier name> <"mat"> <material name>`. Don't know the different materials? That's fine! Refer to this list of materials - https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html
### Some notable tier properties
   * Threshold
      * The amount of blocks a player must mine to complete this tier
   * Multiplier
      * This comes into play when you level up
      * The multiplier increases the threshold for levels after level 1
        * If the multiplier is 2.0 and you are on level 2. The threshold is multiplied by 2 to obtain a new threshold for you.
    * Money Multiplier
      * Works the same as the multiplier except it affects the money property
### Editing the rewards
There are 4 types of rewards:
   * Money
   * Crate
   * Items
   * Commands

_**You do not have to use all these rewards at the same time**_.

To disable a certain reward you have to set the reward to the corresponding value:
 * Money - **_False_** or **_0_**
 * Crate - **_False_**
 * Items - You just have to remove all the items. You can do with the commands `/bbr rewardremove <tier name> <"item"> <# of item in list>`
 * Commands - You just have to remove all the commands. You can do this with the command `/bbr rewardremove <tier name> <"command"> <# of command in list>`

**_Don't know what # to put? Do_**`/bbr tier info <tier you want to remove a reward from>` 

Now, let's say you want to add or edit a reward. Refer to the [reward commands](https://github.com/c10coding/BlockBR-2.0/wiki/Commands#reward-commands) to see how you can do so!

**_Keep in mind that you WILL need CrateReloaded in order to use the Crate rewards_**




