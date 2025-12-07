Neodock Recipes - Windows Server 2025 - Full Setup

The following steps cover a step-by-step installation of Neodock Recipes on a Windows 2025 Server and SQL Server platform.  The guide assumes that there is already a Microsoft SQL Server 2019 Standard (or better/newer) installation completed and that connectivity to it is available from the application server.

Additionally, our suggested setup is to manually install PHP using the non-thread safe distribution provided via https://php.net, and to locate the installation of the PHP software and the Neodock Recipes site on a drive other than C:, and it must have the the CREATOR OWNER privileges completely removed prior to setup/installation or the creation of any files on the drive.   A bare server (brand new image) is recommended, and the instructions below assume that this is the scenario, but you can adapt to your environment.   

Please note that Neodock does not know your environment and any changes to it are your responsibility/at your own risk.  Administrate with care!

1. Image or build a new Windows Server 2025 server.  We used Server 2025 Datacenter (with GUI) 24H2 for these instructions.
2. Ensure that all Windows Updates,  Driver Updates and other patches are current and installed, and that the system has been rebooted.
3. Start Disk Management.   Online, Initialize (use GPT) and Format (NTFS) a disk to install Neodock Recipes and it's dependencies.  We will assume E: for the instructions.
4. Open This PC, right click on the new E: drive.  Go to the Security tab, click Advanced (elevating, if needed) and recursively remove the CREATOR OWNER permission on the drive.  Note: it is not enough to try to do this at a folder/subfolder level - this MUST be performed at the disk level, and should be performed before any files or folders are created on the drive.
5. To reset permission on the Recycle Bin that are now corrupt, create a file on the E: drive (right click -> new text file), delete it and then Empty the recycle bin.
6. Reboot the Server.
7. Create a E:\Installers folder to hold the downloads of the software and other dependencies you will need.
8. Obtain the latest Windows 64-bit Non-Thread Safe (NTS) ZIP distribution of PHP from [php.net](https://www.php.net), and save this to the E:\Installers folder.
9. Obtain the latest revision of the Visual Studio C++ 17 64-bit runtime from Microsoft [microsoft.com](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#latest-supported-redistributable-version) and save this to the E:\Installers folder
10. Obtain the latest PHP-compatible SQL Server PDO and base drivers from PECL.  Download the latest Windows version that matches your PHP build, 64-bit and NTS and put it in E:\Installers.  [pecl.net](https://pecl.php.net/package/sqlsrv).  Note: browse to the desired version and then add /windows to the URL to get to the DLL download options.  For example, https://pecl.php.net/package/sqlsrv/5.12.0/windows...
11. Obtain the latest ODBC SQL Server driver that is compatible with the version that you are running.  This is usually MS ODBC Driver 17 or later.   [microsoft.com](https://learn.microsoft.com/en-us/sql/connect/odbc/download-odbc-driver-for-sql-server)