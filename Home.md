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
 1 first press F3 + G : Toggles visibility of the chunk borders around the player

 2 your mine must be in less chunks as you can 

 3 so you must try your best to make the mind from chunk border to chunk border

 4 select the first location with world edit
  ![image](https://user-images.githubusercontent.com/25089437/166574496-1235b1d4-7571-4acb-bd75-414bbf57dabc.png)
  and 2s location like this
  ![image](https://user-images.githubusercontent.com/25089437/166574540-ae306db4-5b64-4d78-aad6-a37464141761.png)
  make sure they are from border to border
  ![image](https://user-images.githubusercontent.com/25089437/166576948-d0425355-54ca-4e6c-913f-3f2b30860048.png)

 5 it's better for you to make deeper mines then bigger mines  the plugin will perform a lot better (Y0 to Y256)

 6 create region using worldguard 

 7 very important to restart here server so create all the region first then restart

 8 very important to follow this instructions
  - make sure distance between mines or at least 1000+ blocks

 9 execute in game /RevMines Create Region <Region : name of world guard Region> 

 10 execute in game /RevMines setSpawn Region <set players teleport location>
  - you must set the spawn outside the chunks of the mine 
    and at least 20 blocks away from the mine

 11 get blocks id for Mines.yml to setup which blocks should mine have 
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
  