Neodock Recipes - Windows Server 2025 - Full Setup

The following steps cover a step-by-step installation of Neodock Recipes on a Windows 2025 Server and SQL Server platform.  The guide assumes that there is already a Microsoft SQL Server 2019 Standard (or better/newer) installation completed and that connectivity to it is available from the application server.

Additionally, our suggested setup is to manually install PHP using the non-thread safe distribution provided via https://php.net, and to locate the installation of the PHP software and the Neodock Recipes site on a drive other than C:, and it must have the the CREATOR OWNER privileges completely removed prior to setup/installation or the creation of any files on the drive.   A bare server (brand new image) is recommended, and the instructions below assume that this is the scenario, but you can adapt to your environment.   

Please note that Neodock does not know your environment and any changes to it are your responsibility/at your own risk.  Administrate with care!

### Prerequisite Setup and Obtaining Dependencies

1. Image or build a new Windows Server 2025 server.  We used Server 2025 Datacenter (with GUI) 24H2 for these instructions.
2. Ensure that all Windows Updates,  Driver Updates and other patches are current and installed, and that the system has been rebooted.
3. Start Disk Management.   Online, Initialize (use GPT) and Format (NTFS) a disk to install Neodock Recipes and it's dependencies.  We will assume E: for the instructions.
4. Open This PC, right click on the new E: drive.  Go to the Security tab, click Advanced (elevating, if needed) and recursively remove the CREATOR OWNER permission on the drive.  Note: it is not enough to try to do this at a folder/subfolder level - this MUST be performed at the disk level, and should be performed before any files or folders are created on the drive.  You should also provide the Read/Execute and Modify (all privs other than Full Control) for either your Users group or the identity that you will use to perform the install.
5. To reset permissions on the Recycle Bin that are now corrupt, create a file on the E: drive (right click -> new text file), delete it and then Empty the recycle bin.
6. Reboot the Server.
7. Create a E:\Installers folder to hold the downloads of the software and other dependencies you will need.
8. Obtain the latest Windows 64-bit Non-Thread Safe (NTS) ZIP distribution of PHP from [php.net](https://www.php.net), and save this to the E:\Installers folder.
9. Obtain the latest revision of the Visual Studio C++ 17 64-bit runtime from Microsoft [microsoft.com](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#latest-supported-redistributable-version) and save this to the E:\Installers folder
10. Obtain the latest PHP-compatible SQL Server PDO and base drivers from PECL.  Download the latest Windows version that matches your PHP build, 64-bit and NTS and put it in E:\Installers.  [pecl.net](https://pecl.php.net/package/sqlsrv) and [pecl.net](https://pecl.php.net/package/pdo_sqlsrv).  Note: browse to the desired version and then add /windows to the URL to get to the DLL download options.  For example, https://pecl.php.net/package/sqlsrv/5.12.0/windows and https://pecl.php.net/package/pdo_sqlsrv/5.12.0/windows ...
11. Obtain the latest ODBC SQL Server driver that is compatible with the version that you are running.  This is usually MS ODBC Driver 17 or later.   [microsoft.com](https://learn.microsoft.com/en-us/sql/connect/odbc/download-odbc-driver-for-sql-server)
12. Obtain the latest version of Git CLI for Windows.  [gitforwindows.org](https://gitforwindows.org)

### Installation and IIS setup
1. Install the VC++ 64-bit Runtime.  Reboot if prompted.
2. Install the MS ODBC drivers for SQL Server.  Reboot if prompted.
3. Install the Git CLI for Windows.  Default options should work, but suggest installing to E:\git instead of under C:\Program Files
4. Extract the PHP NTS zip file to E:\php   Make sure that there are no extraneous folders, etc. and that php.exe is found at E:\php\php.exe.   Also copy either the php.ini-development or php.ini-production file as php.ini in your E:\php directory. 
5. Extract the SQL Server driver DLLs only (note: NTS) needed for both sqlsrv and pdo_sqlsrv into E:\php\ext
6. Open a command prompt and run "E:\php\php.exe -v" and verify that it does not fault
7. Open a new command prompt and change to the root of your E:\ drive  (typically "E:" and then "cd E:\" as two commands) 
7. Type the following command to pull the latest repository for Neodock Recipes from GitHub:
```
git clone https://github.com/neodock/recipes.git E:\recipes
```
9. Run the following command to diagnose your PHP installation, and follow any instructions provided to complete prerequisites:
```
E:\php\php.exe E:\recipes\setup\diagnose.php
```
10. Go to Server Manager -> Add Roles and Features.   Add the Web Server (IIS) Role with the following dependent Role Services enabled:
- Default Document
- Directory Browsing
- HTTP Errors
- Static Content
- HTTP Redirection
- HTTP Logging
- Static Content Compression
- Request Filtering
- IP and Domain Restrictions
- Application Initialization
- CGI
- WebSocket Protocol
11. Open Internet Information Services (IIS) Manager
12. Create a new Site (it is not recommended to use Default Website) and setup your desired hostname, bindings, port, protocol.  Bind the site to E:\recipes\public
13. In the Site, go to Handler Mappings, and add a Module Mapping.
- *.php
- FastCGIModule
- E:\php\php-cgi.exe
- PHP
- When asked, say 'yes' to create a new module handler.
14. Copy the sample configuration_local.php file from the E:\recipes\setup folder and place it at the root of the project (E:\recipes).  Edit any settings that you need to for your environment, access permissions, database connections, etc.
15. Perform an iisreset
16. Open your SQL Server Management Studio or other db admin tool.  Login with an account that has database creation permissions.  Open and run the create.sql file in the db folder under the project root.
16. Browse to your site and verify that the site loads