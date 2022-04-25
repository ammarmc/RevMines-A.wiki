Welcome to the RevMines-A wiki!
# Start
1. Open RevMines.zip 
2. Drag and drop the following jar files into the `/plugins` directory:
  RevMines 
  - RevWorldEditGuardApiOld***
	- ***ONLY USE THIS if your server runs on **versions 1.8 - 1.14**
	- You must use **worldedit-bukkit-6.1.9** and **worldguard-6.2** for this to work!
  - RevWorldEditGuardApiNew
	- Use this if your server runs on **versions 1.14 - 1.16**
	- You must use **worldedit-bukkit-7.2.6** and **worldguard-bukkit-7.0.5** for this to work!  
3. Restart the server
- Get your license key by opening a ticket in our [Discord server](discord.gg/dUWt9PEht7)
- open `/plugins/RevMines/Config.yml` 
- Add the license key
# Create Mines
 1 create region using worldguard 
 3 very important to restart here server so create all the region first then resetart
 2 very important to follow this instructions
  - make sure distance between mines or at least 500+ blocks
  - it's better for you to make deeper mines then bigger mines  the plugin will perform a lot better
 3 execute in game /RevMines Create Region <Region : name of world guard Region> 
 4 execute in game /RevMines setSpawn Region <set players teleport location>
 5 get blocks id for Mines.yml to setup which blocks should mine have 
  - to do that use /RevMines Block ID Data <how the blocks id to use on config>
  - example  /RevMines Block 95 4 
   ![image](https://user-images.githubusercontent.com/25089437/165157190-85f4cf15-c388-4003-8280-9bcdcddc8892.png)
   ![image](https://user-images.githubusercontent.com/25089437/165157319-56febf74-8040-4a2f-b25a-8b748261ab4c.png)
    95:4 Yellow Stained Glass  blocks id list https://minecraft-ids.grahamedgecombe.com/
    if that id did not work then use id in /plugins/RevMines/BlocksID.yml
# Commands and Permission
RevMines.Admin
/RevMines reload
/RevMines Create Region <Region : name of world guard Region>
/RevMines setSpawn Region <set players teleport location>
/RevMines Block ID Data <how the blocks id to use on config>
/RevMines reset Region <reset the mine>
# Placeholders
 %RevMines_MinedBlocksPercentage_RegionName%
 example 
   %RevMines_MinedBlocksPercentage_mine-1%
%RevMines_Blocks_RegionName% 
%RevMines_MinedBlocks_RegionName% 
%RevMines_MinedBlocks_RegionName_FormattedA% 
%RevMines_MinedBlocks_RegionName_FormattedB% 
  