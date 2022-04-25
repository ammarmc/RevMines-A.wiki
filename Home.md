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
 2 very important to follow this instructions
  - make sure distance between mines or at least 500+ blocks
  - it's better for you to make deeper mines then bigger mines  the plugin will perform a lot better
 3 execute in game /RevMines Create Region <Region : name of world guard Region> 
 4 execute in game /RevMines setSpawn Region <set players teleport location>
 5 get blocks id for Mines.yml to setup which blocks should mine have 
  - to do that use /RevMines Block ID Data <how the blocks id to use on config>
  - example  /RevMines Block 95 4       
    95:4 Yellow Stained Glass  blocks id list https://minecraft-ids.grahamedgecombe.com/
    if that id did not work then use id in /plugins/RevMines/BlocksID.yml
