
# TGML-The-Great-Mobile-Launcher
A highly customizable Mobile Launcher for android. Will soon be the top. i hope. i wish. Built from the ground up.

## What TGML
Built from the ground up, TGML is an experimental andriod laucher system that focuses on features on demand. any feature can be enabled or disables to make the laucher as personalised as possible.

## Why TGML
Ever since my favorite launcher got adverts unless i paid, i decided i am gonna replace it permanently. and down i went the launcher loop hole to be minimalist or not, what features i want, without sacrificing battery or lag in my half a decade old trust phone.
since every launcher had one tradeoff or the other, i decided to make my own (how original). This also turned into an exploration of how customisable android could be, so i went on to build diy interaction systems, navigations, and stuff like wallpaper passthrough and app handle.

## How TGML 
TGML is developed in Kotlin for android using the android studio environment.
developed in a highly decentral manner, new features and changes can be added by just the feature file, then linking with the launcher and settings screen. at max 5 edits to existing code plus the feature files (adopted this method after the spagettis that were my previous projects)

main activity is the entry point to the system, and the settings point required for integration lies in UI/setting.kt and ui/settings/(respective feature)settigns.kt. ALL FEATURES MUST GO HERE. The option for a completely empty launcher must never be eliminated. optionally add the feature to the editor bar as well if it is of decent importance.
also dont use global gestures. i am routing all gestures through the gesture system to keep away any conflicts. 

## Where TGML
umm... here TGML
## Running TGML

1. Android 11 or newer. Tested on Android 13 and 15.
2. Download the latest APK from the Releases tab.
3. Install the APK.
4. Set TGML as your default home launcher.

### To Build yourself you need:
1. Android Studio
2. Android SDK
3. Emulator or phone with android 13 or newer if you wanna test it
4. USB debugging enabled

### Follow these steps:
1. Clone the repo or download zip
2. open project in android studio and allow it to finish sdk and gradle setup
3. connect android phone with usb debugging enabled
4. select it as target
5. click run and there you gp

Set TGML as the launcher
After install android will ask what launcher to use. Select TGML - The Great Mobile Launcher and choose always if you want it to be default


## Current Feature List:
1. Scrollable app arc with smooth slowdown
2. Quick jump alphabet bar
3. A cooool background
4. Support to display infinite apps and open them tooo
6. Add your own cooooool (but not as cool) background
7. Choose between 3 intricately designed appscreen layouts, the radial, the proximity magnifier, and the grid scroll
8. Multi page layout
9. Transitions!!!!!!
10. Home Screen!!!
11. multi home screen!!!!!!!!!!!
12. Configurable Home Screen Grid
13. Crosspage dragging of icons
14. drag and drop to delete
15. persistence of shortucts 
16. A BRAND NEW BACKGROUND PASSTHOUGH (SYNCS WITH ANDROID BACKGROUND)
17. AMAZING UNIVERSAL SIDE HANDLE TO QUICK LAUNCH APPS AS WELL AS A LOT OF CUSTOMIZATIONS 
18. IMPROVED FOLDER MANAGEMENT NOW SUPPORTS DRAG TO DELETE AND DRAG TO REMOVE FROM FOLDER
19. A dedicated settings screen!!!
20. App hold menu and command center search!!!!!!!!!
21. a separate notification center connected to the phone's native one
22. App locks and privacy guards
23.  multi home envrionments to support multiple users
   
WIDGETS AND FOLDERS LATEST!!!!!!!!
    
## Future possibilities:
INFINITE
widgets and more are priority

<img width="100" height="250" alt="WhatsApp Image 2026-11-15 at 4 12 46 PM" src="img_1.png" /> <img width="100" height="250" alt="WhatsApp Image 2026-11-15 at 4 12 46 PM" src="https://github.com/user-attachments/assets/1cfb99a8-d0d4-4e8d-b561-e9e2ea74892f" /> <img width="100" height="250" alt="Screenshot 2026-11-07 163228" src="https://github.com/user-attachments/assets/6608ad2c-cdbf-448f-8ac2-57de8598a567" />



https://github.com/user-attachments/assets/69075ad1-b447-4254-8fcb-d73447db3602


**Important**

TGML is currently a development project. The launcher may change significantly between builds, and some features may not work correctly on every Android device.

For development, installing directly through Android Studio is recommended.
