[Techguide for Android Studio Set Up in SF](https://techguide.opr.statefarm.org/index.php/Android_Studio_Set_Up)  

## General Setup
* Open Self Service application on Mac and search for "Android Studio". Install the latest available stable version (green icon).
*  Install "Android SDK Tools" from Self Service (should be located next to Android Studio)
* For new users, this download may place the file into the "Users/Shared/" directory on your computer. You want to make a copy of the sdk file, and place it in your local library directory ("Users/<statefarm alias>/Library/")
* After successfully installing, open the application.
* On the first run, Android Studio will ask for the path to the SDK tools. Make sure to point to the tools in your local library directory, and not the "Users/Shared/" directory.

## Proxy Settings
Open Android Studio > Preferences > HTTP Proxy

### Option 1: Manual
* Check the "Manual Proxy configuration" and 
* Fill in the following:

            Host name - in00pxy1.opr.statefarm.org
            Port number - 9000
            No proxy for - *.opr.statefarm.org
            Check Proxy authentication checkbox
            Type in your alias and SFNet password for the "Login" and "Password" fields.
            Make sure the "Remember" is checked so you don't have to type in your credentials repeatedly.
### Option 2: Automatic
* Select "Auto-detect proxy settings"
* Check the "Automatic proxy configuration URL:" option and 
* Use "http://mp00mps02.opr.statefarm.org/proxy.js"

### Let's check if all the fields are correct
* Click on check connection button and 
* Type in "https://www.google.com" and press OK. 
* If you get a connection successful message, you can proceed. Else double check if all the proxy settings are correct.

## Gradle Setting
* Open Android Studio > Preferences > Build, Execution, Deployment > Gradle >Android Studio, then 
* Check "Enable embedded Maven repository" box.

    Gradle Settings

    Select OK on the settings window.
    Follow the errors and install all the missing components.

End
