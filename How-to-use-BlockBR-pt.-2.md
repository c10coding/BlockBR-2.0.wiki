# Post-installation (cont...)
Now that you did all that, it's time to make an important decision
## MineType
The "MineType" defines how many tiers you can do/trigger at once. There are 3 types:
* Group
* All
* OneByOne
### Group
When you use this MineType, it enables the user to mine tiers in groups. When you initially switch to this mode, there will be 3 groups. You can move tiers around into different group by using the `/bbr tier move <tier name> <group name>` command. After you complete each tier in your group, you will move up to the next group. Once you complete all the groups, you will go to the next level.
### All
When you use this MineType, it enables the user to mine all tiers at once. You level up once you complete all the tiers
### OneByOne
When you use this MineType, it enables the user to mine tiers one at a time. Once you complete one tier, you go up to the next. You level up once you complete all the tiers.
### How to change it
By default, the plugin will be set to the OneByOne type. To change this, do `/bbr changetype <"all" | "group" | "onebyone">`


