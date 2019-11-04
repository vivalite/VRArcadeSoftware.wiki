# Preparation - Part I
## To add game to game menu, you will need to have:
1. Game installed and run at least once on every intended game station.
* For steam game, install through steam. Must run game at least once to complete game installation.
2.	Game’s main executable file path figured out.
*	Normally Steam games are downloaded under “C:\Program Files(x86)\Steam\steamapps\common\”. 
*	Typically there are two type of game engine used to make VR games. Unity 3D and Unreal. For Unity 3D game you will usually see subdirectory called “xxx_Data” where xxx is the game name. For Unreal engine game you will usually see a subdirectory called “Engine”. 
* For Unity 3D game the main executable file is usually the .EXE file under game directory. You can run the EXE file by double clicking it to test out.
*	For Unreal Engine game it is a bit complex. The EXE file located under game directory is actually a proxy, the real executable file is under “<GameName>\Binaries\Win64\” The EXE name is usually <GameName>-Win64-Shipping.exe. If unsure double-click the EXE to see if game run without problem.
3.	Game tile image. This image usually can be downloaded through the Steam Store game page.
4.	Game description. Again, this can be copy-paste from Steam Store game page. Minor wording change may need to keep the description short and related.
5.	Game video. I usually download the video from Steam Store use Firefox+Video Download Helper, convert the video to MP4/AVI, then upload the file to the management server path and make video accessible through IIS. 

## In summary the exercise before adding a game is: 
1.	Install game on target station.
2.	Record game executable file path
3.	Gather game image.
4.	Gather game description.
5.	Gather game introduction video.

# Preparation - Part II
Now we need to plan out the game menu structure.

At this moment our in-headset menu system can only span to one level deep. Each level can contain up to 32 tiles but the optimal is up to 9 tiles for the first level and up to 16 for the second level.

For example:

    <Category 1>
    |____<Game 1>
    |____<Game 2>
    |____<Game 3>
    
    <Category 2>
    |____<Game 4>
    |____<Game 5>
    |____<Game 1>

One game tile can exist in multiple category. Note that the first level tiles are usually the category type of tiles. You will need to make an image and description for this type of tile. I usually manually create the image with the category short name on it.

# Adding Games to The Management System

Once you have every piece of information collected, open the management system, click Options, go to Tile Configuration tab.

It is always a good idea to create a new config set then assign it to one station for test. This can avoid any unintended issue affecting all production stations while testing settings.

To create a new config set, click New button, then give a name.

![](https://raw.githubusercontent.com/vivalite/VRArcadeSoftware/master/DOCs/Images/image001.jpg)

![](https://raw.githubusercontent.com/vivalite/VRArcadeSoftware/master/DOCs/Images/image002.jpg)

Now you should see the new configuration set in the drop down.

![](https://raw.githubusercontent.com/vivalite/VRArcadeSoftware/master/DOCs/Images/image003.jpg)

Go to Client Configuration tab. Double click one computer you want to designate as testing computer, change the tile configuration set to the new set you’ve just created.

![](https://raw.githubusercontent.com/vivalite/VRArcadeSoftware/master/DOCs/Images/image004.jpg)

![](https://raw.githubusercontent.com/vivalite/VRArcadeSoftware/master/DOCs/Images/image005.jpg)

![](https://raw.githubusercontent.com/vivalite/VRArcadeSoftware/master/DOCs/Images/image006.jpg)

Now go back to Tile Configuration tab and select the new set.

![](https://raw.githubusercontent.com/vivalite/VRArcadeSoftware/master/DOCs/Images/image007.jpg)

Click Add 1st Level Tile button to add first level tile. If you want to add sub level tile, select one of the first level tile then click Add 2nd Level Tile button. You can use the Copy Tile button to copy tile from the same or other config set to save some typing works.

Following is a sample first level category tile. Notice the only limited fields are filled.

![](https://raw.githubusercontent.com/vivalite/VRArcadeSoftware/master/DOCs/Images/image008.jpg)

Following is a typical game tile. 

![](https://raw.githubusercontent.com/vivalite/VRArcadeSoftware/master/DOCs/Images/image009.jpg)

You can put in the earlier collected game title, description, image, full path to executable file, video URL and it will be a new game tile.

Note in the Command field we currently support 3 ways to exectue the game. The recommended way is using the game executable. For example: 

    C:\Program Files (x86)\Steam\steamapps\common\Brookhaven\BrookhavenGame\Binaries\Win64\BrookhavenGame-Win64-Shipping.exe

The second way to execute the game is through the Steam. This is for game that have very deep Steam interaction and cannot execute directly. You will need to put in the steam URL instead of executable (The steam URL can be obtained by generate desktop icon in the Steam game property dialog). After the steam URL you need to put in a pair of square brackets and within the bracket is the game executable(s) to monitor, separate each executable with comma. For example, The Lab is calling 3 executables through the entire game. Our system will periodically check is any of these 3 executables are running, if none of them are running, customer will be redirected to the game selector menu. 

    steam://rungameid/450390[C:\Program Files (x86)\Steam\steamapps\common\The Lab\TheLab\win64\TheLab.exe,C:\Program Files (x86)\Steam\steamapps\common\The Lab\SecretShop\win64\SecretShop.exe,C:\Program Files (x86)\Steam\steamapps\common\The Lab\RobotRepair\bin\win64\vr.exe]

The third way of executing the game is using game’s entry/main executable path instead of Steam URL. For example, for the game The Blu we are monitoring two executables like below:

    C:\Games\theBlu\theblu.exe[C:\Games\theBlu\theblu.exe,C:\Games\theBlu\encounter.exe]

After done config set update please click “Sync All Tile Config to Client” button to update all clients’ local tile set (in-headset menu). This will not terminate current playing session however please do not click this button too frequently as this will generate a lot traffic on your local network.


