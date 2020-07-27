# Welcome to the PrivateGuard wiki!
_Download:_ (OUTDATED, DOWNLOAD FROM GITHUB RELEASES)
1. http://www.mediafire.com/file/9ts2bm5mc1r6wz8/Private_Guard_%2528v1.0.1-BETA%2529.zip/file
2. https://mega.nz/file/SQoXnAyC#2cJc01OiNHJzVAx18iLdICp8fIE1aDUu6Izz9ipbR-k
3. https://drive.google.com/file/d/13jeSCTbu7UT-d_Gxda-ghNl_xUVbh_H_/view?usp=sharing\
***
Welcome to the Private Guard Password Manager for Windows 10.\
This Wiki page is dedicated to properly using the password manager.\
Make sure to check out this YouTube video at (LINK) which also explains how to properly use the password manager with visual representation.
## **How to get started:**
(1. Start by downloading the program ZIP file from either Media Fire or Mega.nz.\
(2. If neither of these options work try downloading it from Google Drive.\
(3. Install the application by running the Setup.exe file after extracting.\
**IMPORTANT:** _If your antivirus is detecting the file as a virus, it is a false positive. The file is completely safe._\
PROOF:
[Virus Total](https://cdn.discordapp.com/attachments/735187062411755611/735208404729200660/Capture.PNG)\
(Your also free to check the file yourself)
## **In the main menu**
In the main menu you will see an image similar to this.\
![](https://cdn.discordapp.com/attachments/735187062411755611/735204417879408770/Capture.PNG)\
_Here you can:_\
**Drag the program by moving the Gray top bar.**\
**Exit or minimize the program using the "X" or "-" buttons**\
**Go to the GitHub Source code by clicking the "GitHub Source Hyperlink"**
## Create a new file.
When you open the program for the first time you will need to create a new passwords manager file (.pgm).\
Create this file by clicking the "New File" button.\
**Once you have clicked the button you will be redirected to this screen where you will input a master password that will be used to decrypt the file.**\
![](https://cdn.discordapp.com/attachments/735187062411755611/735188523975573574/Capture.PNG)\
**_Do NOT lose this master password as there is no way to recover it!_**\
The File Key creation window has certain requirements that your key **MUST:**
* Not Contain Spaces
* Must be over 4 characters
* Must be less than 256 characters.\
_When you have finished click "Finish" and you will be asked to save the file at a specific location. Navigate to an area on your computer that you will not remove files from and click "Save" you may name the document whatever you want._
## Accessing the Password Database
**Enter the File Key that you used to encrypt your database.**\
_Each password encrypts the file differently._\
**Click the "Select" option to navigate to where you saved your .pgm file.**\
**After that click "Open File".**\
Entering the wrong password will throw an error.
## How to use the Database
**Once you have finished creating your Database and have logged in you will get a screen similar to this.**
![](https://cdn.discordapp.com/attachments/735187062411755611/735190508762300416/Capture.PNG)
### Add a new Database Entry
**Go to Edit -> Add Entry**\
**A new screen will appear similar to this.**\
![](https://cdn.discordapp.com/attachments/735187062411755611/735191207516438548/Capture.PNG)\
**Fill out the Username Field with what your sites username is (Usually an email)**
**Fill out the Password Field with the sites password.**\
_The Password Strength bar is an indicator on how strong your password is. Its value depends on various factors. Your password strength bar does not need to be maxed out to save an entry but it is heavily recommended that it be at least half full._\
**Fill out the "Notes" Field with whatever you need to identify that this password belongs to this specific site or any other important information. There is a limit to how long the notes can be.**\
**_Example Add Entry Window_**\
![](https://cdn.discordapp.com/attachments/735187062411755611/735192189994532945/Capture.PNG)\
**When you have finished click "Submit"**\
**Your entry will be parsed into the Database table.**\
**Before you do anything else now that you have added an entry you should save your file.**\
_Go to File -> Save_\
_The time it takes to save a file varies greatly depending on how many entries you have._\
### Removing an Entry
**You can remove an entry by clicking the remove option (Edit -> Remove) or by Right Clicking the entry and going to "Remove"**
### Copy a Password or Username from an Entry.
**To copy the password or username from your new entry _Right Click_ and then click "Copy Password" or "Copy Username"**
### Edit an existing entry
**Right Click on an entry and then click "Edit" or select the entry and then go to Edit -> "Edit Entry"**\
The edit entry window will fill in with the current data of your entry.
### Duplicate an Entry
**To duplicate an entry go to "Edit -> Duplicate".**\
_Your entry will be duplicated and have the same values as the original but have a different ID. All entries in the database have a unique ID._
## Saving Files (File Tab)
### "Save" Option
Clicking _Save_ will overwrite the existing password database file and replace it with the new database entries. The save option will automatically encrypt the data with your private key.
### "Save As" Option
Clicking the _Save As_ option will allow you to chose a different encryption key and different file location.\
Selecting this option will not overwrite the existing password database file.\
Your new file key, if you chose to make one, will have to follow the standard file key rules.
### "Export As Text" Option
The _Export As Text_ option allows you to export all the data in your database to a standard .txt document for Windows.\
When exported the document will look similar to this:\
![](https://cdn.discordapp.com/attachments/735187062411755611/735195778011758662/Capture.PNG)\
All passwords exported to text are unencrypted so be careful with them.
### "Exit" Option
Selecting the _Exit_ Option will return you to the main menu instead of closing the program.
## Utilities & Support (Utilities Tab)
### "Generate Password" Option
Selecting the _Generate Password_ option will open up a new window where you can generate a password with specific values.\
Password Options:\
* Capital Letters (ABCDEFGHIJKLMNOPQRSTUVWXYZ)
* Special Symbols (!@#$%^&*()[]{}:;<>)
* Numbers (123456789)\
Slide the "Password Length" slider to determine the size of your Password.\
Clicking "Generate" will put the newly generated password below where you can Copy-Paste it.\
![](https://cdn.discordapp.com/attachments/735187062411755611/735197173880193024/Capture.PNG)
### "Help (Github Wiki)" Option
Clicking this option will bring you here.
### "Report Issue" Option
Selecting _Report Issue_ will open up a new window where you type in the specific issue and whether or not the issue prevents you from accessing your passwords.\
After you have finished typing in your issue click "Report Issue" and a specified text block will be copied to your clipboard.\
Next email jprivateguard@gmail.com with the Subject "Private Guard Issue"\
For the body just paste in what is on your clipboard (CTRL+V)\
_**Example:**_\
![](https://cdn.discordapp.com/attachments/735187062411755611/735198845830692874/Capture.PNG)
## Settings Tab
### "Disable Idle Timer" Option
Selecting the _Disable Idle Timer_ option will disable the idle timer in your program.\
You can enable the idle timer again by selecting the option again.\
The status of the Idle Timer is **SAVED** so restarting the program will save your option.\
### _What is the Idle Timer?_
The idle timer is a function of the program that automatically closes the Database if you idle (no mouse movement) from 1:30 to 2 minutes straight.\
You can disable this but it is a security risk as it does leave your passwords exposed.
### "Font" Option
Selecting the _Font_ option will open another mini menu where you can select what font you want.\
Your selecting font is saved in the program so restarting it will have the same font.\
The font does not effect the main menu.
### "Font Size" Option
Selecting the _Font Size_ option will open another mini menu where you can select the specific font size you want.\
There are four font sizes, _8px, 12px, 16px, 20px._\
Your font size is saved in the program so restarting it will keep the same font.
### "Auto Save" Option
Enable or Disable Auto Save (>=1.0.5).\
Auto Save automatically saves your file around every 2-4 minutes.\
Auto Save WILL NOT save your file if it is over the recommended file limit.
### "Change Color Theme" Option
Opens a new window where you can change the color theme for your application.\
Each of the supported color options use RGB values to adjust them.\
You can see the sample of what your color looks like on the right.\
You can reset the values to there defaults by clicking the reset button.\
All values are saved in the settings.bin file so they don't erase on restart, etc.\
Currently Supported: Font, Database background.\
To be added: Separate Text Type color.
Example of changing colors:
![](https://cdn.discordapp.com/attachments/735187062411755611/736832090724892692/Capture.PNG)\
![](https://cdn.discordapp.com/attachments/735187062411755611/736832369163501618/Capture.PNG)
### "Dark Mode" Option
Selecting this option will allow you to switch into Dark Mode.\
Dark Mode is a custom theme that edits almost all the visual aspects of Private Guard.\
Enabling dark mode will disable your current custom color theme (but not remove it).\
If you want to disable dark mode you will need to "reload" the program.\
After you reload your older custom color theme will appear again.\
_**Dark theme is currently in BETA mode and there are known bugs that are being worked on!**_\
**Dark Theme Example:**
![](https://cdn.discordapp.com/attachments/735187062411755611/737136071498006648/Capture.PNG)
## Shortcuts & Right Click functionality
### Shortcuts
* CTRL+S -> Save
* CTRL+T -> Export as Text
* CTRL+E -> Add Entry
* CTRL+X -> Remove Entry
* CTRL+W -> Edit Entry
* CTRL+L -> Duplicate Entry
* CTRL+P -> Disable/Enable Idle Timer
* CTRL+(+) -> Increase Font
* CTRL+(-) -> Decrease Font
### Right Click Functionality
Right-Clicking on an entry allows you to Edit, Remove, Copy Username or Copy Password from it.
## Other Information
### How Secure is this program?
The program uses 256-bit encryption with the Microsoft Crypto Stream method with a Symmetric Key.\
Each program file is encrypted using the key you give it.\
For more information check out [Cipher.cs](https://github.com/jluvisi2021/PrivateGuard/blob/master/PrivateGuard/PrivateGuard/PG_Data/Cipher.cs) in the PG_Data folder.\
### What happens if I forget my File Key?
You can no longer access your file.\
It is recommended you email yourself the key, text yourself, or even store it somewhere secure physically so it is not lost.
### Can I change my private key?
Yes, all you need to do is go to "File" -> "Save as" and then select "yes". You will then be given a window where you can input a new file key.
### How to: Regenerate Settings File
Regenerating the settings file is a common thing you must do if you frequently update Private Guard. Some updates of Private Guard change how the settings.bin file works.\
If you get this message:\
![](https://cdn.discordapp.com/attachments/735187062411755611/736828709956354068/Capture.PNG)\
Then here is what you must do:
1. Go into the %appdata% directory on windows. Type %appdata% in the "Type to search area" in windows 10 (bottom left).
2. Go into the "Private Guard" directory.
3. Delete the settings.bin file. (This will remove all of your previous settings such as font, text size, auto save, etc).
4. Open Private Guard again.\
\
**If you want to save your settings then follow these steps.**\
Saving your settings is not neccessary but it is understandable if you do not want to enter all of your settings again.
1. Before completing Step #3 open settings.bin with a text editor such as Notepad++ (recommended). (If you already deleted the file go into the directory and CTRL+Z or get it from recycle bin.)
2. Copy all of the text in the settings.bin file.
3. Paste that text in a different document.
4. Delete your settings.bin file.
5. Open Private Guard and log in.
6. Close Private Guard.
7. Open the settings.bin file.
8. Delete all the text above and including the last text line of your old settings file.
9. Foe example if the last line of your old settings file was "AUTO_SAVE: Enabled" then delete all the text above (and including) that line (in the new file).
10. Save and close the settings.bin file.


### Future Planned Updates?
**Planned in the Future**
1. ~~_Auto Save_~~ ✅
2. ~~_Color Themes_~~ ✅
3. ~~_Multithreading Support (Saving, Opening files)_~~ ✅ 
4. ~~Make font themes go through different windows.~~ ✅ 