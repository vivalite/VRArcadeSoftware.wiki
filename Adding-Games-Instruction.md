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
