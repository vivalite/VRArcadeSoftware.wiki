# Install Required Software
On a Windows 10 computer:
1. Install Visual Studio 2019 from [here](https://visualstudio.microsoft.com/vs/), default installation should be OK.
2. Telerik UI For WinForms 2018.1.220.40 or above version. (Download from [here](https://www.telerik.com/products/winforms.aspx))
3. Install Entity Developer Free (Download from [here](https://www.devart.com/entitydeveloper/?gclid=Cj0KCQjwuZDtBRDvARIsAPXFx3DaCf0VGQ1xjnVl_pjoVd3mDDRtqQztLFSk3iGgs05zfGGyiQtJp6EaAimyEALw_wcB))
4. Install Steam & Steam VR (Download Steam from [here](https://store.steampowered.com/))
5. Install Unity 5.3.6f1 or 5.3.6p1 (Download from [here](https://unity3d.com/get-unity/download/archive)) Note: Currently we do not support higher version of Unity3D due to dashboard overlay issue.
6. Install MariaDB 10.4.8+ (Download from [here](https://mariadb.org/))
7. Install NSIS (Download from [here](https://nsis.sourceforge.io/Download)) Note: You also need to install the plugins from [this folder](https://github.com/vivalite/VRArcadeSoftware/tree/master/NSISInstallerProject/NSIS_Pre_Setup) or installer won't build.

# Install Optional Software
If you want to get waiver running you will need to install PHP7 & (IIS / Apache / Nginx) on the server PC. Ideally the waiver server should be the same computer that hosts the Server Service. Otherwise you need to modify client URL in index.php

# Database Setup
First secure your database and do not allow remote root login. Login as root use for example HeidiSQL. Create a database call "vrarcade". Run [this SQL script](https://github.com/vivalite/VRArcadeSoftware/blob/master/NSISInstallerProject/SupportingFiles/SQL.sql) to create base database structure and insert default data. Run [this SQL script](https://github.com/vivalite/VRArcadeSoftware/blob/master/NSISInstallerProject/SupportingFiles/SETUP.sql) to create user "vrarcade" and grant it on the vrarcade database.

# Verify The Solution Build
Use Visual Studio 2019 to open following solution and try to build manually:
- VRGameSelectorServer
- VRGameSelectorClientDaemon
- ManagingSystem
- VRArcadeHelper

Use Unity 3D to open following solution and try to build: (Note: these are not Visual Studio projects!)
- VRGameSelectorClientUI
- VRGameSelectorDashboardUnity

If no problem encountered, try run the Build.bat in each above mentioned solution folder. If encountered issue please log it in the [issue](https://github.com/vivalite/VRArcadeSoftware/issues) tab.

Once all Build.bat runs without issue, you can try to run the BuildAllApplications.bat in root folder. This command will generate final Server, Client and Managing System files in the BuildTemp folder.

If everything run smoothly, you can run the BuildInsallerNSIS.bat to build the installer.

When Installers are built, copy them to their intended PC & run. Make sure you modify the IP address in config.xml and copy it with the installer.
