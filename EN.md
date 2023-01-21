# Genshi AHK Flex

# Genshi AHK Flex
Detailed description of each script function

The settings are applied after clicking "Save"

================================
<details>
<summary>Binds tab</summary>

The checkbox next to the function enables-disables it

To change the button, you need to enter the name of the desired key and press "Save", scan codes are supported. If everything is correct, the script will reboot, if not, the button will reset and highlight in red

__F1 - Card__

The first click opens the map, the game is minimized

Pressing again - the game is minimized, the map opens

By pressing the hotkey, the script expands the window with the map and minimizes the window with the game if there is no map, the script will launch the map from the default browser
- Support for multi-monitor configuration (popupwindow mode)
- In the "Settings" menu, select a map
- In the configuration file "data\genConfig.ini" there is a parameter "BrauzerCheck" and "BrauzerPick" to select the desired browser to open the map
- Names of windows that the script should focus on "data\GroupNameMap1337.txt "


__F2 - Overlay__

The first click - the game collapses, the pseudo overlay unfolds

Pressing again - the overlay collapses, the game unfolds
- The Left Right buttons switch pages
- The arrows inside the overlay are clickable (right to left)
- The ESC button always collapses the overlay
- On the first page, you can switch the macro

__F3 - Auto walking__

The first press is the sticking of the "W" button, the character flies-swims-runs by himself, pressing again will cancel the sticking

__F - Fast Loot__

Hold down the "F" button: the script spams the "F" button and the mouse wheel down
- You can quickly remove the camera with a fast loot


__Z - Skip dialogs__

Hold down the "Z" button: the script spams a mouse click into the area of the screen where the negative response of the NPC is located.

The "Lock Skip NPS" check mark changes the operating mode:

The first press of the "Z - Skip dialogs" script skips dialogs until the dialogs end, it is recommended to enable "FIX Macro + chat" in the settings.

Pressing "Z - Skip Dialogs" again will pause the execution.

The loop will also pause if:
``
Press "Esc"
Press "Z - Skip dialogs"
To collapse the game
If "FIX Macro + chat" is enabled, the loop will stop itself at the right moment
``

__X - Fishing__

Double quick press of "X" will start the algorithm for finding pixels on the screen

A single click will stop the algorithm

We cast a fishing rod, catch fish and then the script itself clicks the mouse at the right timing, at sunset-dawn, the colors of fishing and the colors of the environment can merge and the script will start to miss (turn away from sunset?). In "data\genConfig.ini" there is a delay of "OptimizationFis=1" for maximum speed, you can set "0" but it greatly suffocates the percentage(3%) or set "50" but it will work slower.


__Space - Bhop__

When "Space" is clamped, the script spams "Space"
- It is possible to set the response delay, according to the standard ~100ms
- Numpad 0 - Enable/disable banihop, useful when swimming on a boat


__V - MacroKey__

Pressing or holding "V" launches the selected macro below
```
Numpad 1 - AutoAttack
Numpad 2 - Ningguang
Numpad 3 - Yoimiya N1RR stand still(38 arrows)
Numpad 4 - Ganyu Venti Yoimiya Gorou Amber Fischl Aloy Tartaglia *Diona *Sara
Numpad 5 - MachineGun: Ganyu Venti Yoimiya Gorou
Numpad 6 - Legit archers if kicking from the server
Numpad 7 - Diluc DragonStrike(Manual)
Numpad 8 - Hu Tao N2CJ (slow)
Numpad 9 - Hu Tao H1CJ
NumpadAdd - Expeditions, configure "data\genConfig.ini" parameter "ExManualMode=1" and below
NumpadSub - Kaeya seafarer (double click on, single click off)
Alt + Numpad 0 - Hu Tao N2CJ (fast)
Alt + Numpad 1 - Klee N1CJ
Alt + Numpad 2 - Klee N2H1
Alt + Numpad 3 - Klee AutoAttack(Hold WASD + Macro Key)
Alt + Numpad 4 - Xiao N1H1Plunge
Alt + Numpad 5 - Xiao SpamPlunge
Alt + Numpad 6 - Xiao N1SpamPlunge
Alt + Numpad 7 - Ganyu Hold
Alt + Numpad 8 - Hu Tao (Test)
Alt + Numpad 9 - Swimming (double click on, single click off)
Alt + NumpadAdd - Mona-Ayaka infinite swimming (double click on, single click off)
Alt + NumpadSub - Auto skip (double click on, single click off)
``
</details>

<details>
<summary>Settings tab</summary>

__Path to the game folder is needed for:__

- Disabling-enabling cutscenes
- Resheid installations
- In the tray menu (where the clock lives in the start) there is a button "Create a game shortcut" with the launch parameter "-popupwindow" for playing in windowless mode without a frame

If the script is outdated or does not work correctly or the game files are in a non-standard place, then uncheck the box, click "..." and select the path manually

__checkboxes (Checkboxes)__

- RU language GUI - Switch GUI to Russian
- Tooltip MacroKey - By pressing the "Numpad" buttons, the script prompts which macro is selected (Fishing is always enabled)
- GUI at startup - When you run the script, display the GUI, if off, the script will immediately hide in the tray at startup
- RCS WinAPI Bow - To control recoil when archery with a macro(Numpad 4 and Numpad 5), works only(!) on WinAPI and Interception mode, for calibration in "data\genConfig.ini" parameter:
``
"FishMouseMoveX=43"
"VentiMouseMoveX=61"
"InterceptionFishMouseMoveX=43"
"InterceptionVentiMouseMoveX=61"
``
- AHK Max Speed - Maximum performance
- FIX Macro + chat - Part of the script functionality will not work while open: in-game chat, map or dialogue with NPC.
- Run as Administrator - The script requests admin rights before launching, half of the functionality does not work without admin rights
- Auto Exit (3 sec) - Automatically turn off the script if the game is closed
- Lock Skip NPS - Dialog skip operation mode
- Fast pick 1-2-3-4 - Spam buttons 1-2-3-4

__ Map Selection__

+ 1 - Official card from Mihuye
+ 2 - The very first card that everyone uses
+ 3 - A paid card with the right chests (lvl-4)
+ 4 - A Chinese card

__Lira winds__

1. Download and install [Python](https://www.python.org/downloads /) 🐍

2. Run the batnik on behalf of the administrator in the folder with the script "data\pip instal.bat", the batnik will install the missing python libraries

3. We vacuum the pub in search of interesting melodies in the format.mid on the following links
- [Midistock](https://midistock.ru /) (topchik but the site search does not work)
- [Onlinesequencer](https://onlinesequencer.net/sequences ) (normal search, but poor quality)
- [Bitmidi](https://bitmidi.com /) (not used, xs)

4. Launch "Genshi AHK Flex.ahk", open the "Settings" tab

"Exp" - Open the folder with melodies.

"Parse" - Create a playlist for a python script.

"Run" - Running a python script

5. Python Script Keyboard shortcuts:

```
Tab + ~(tilt or E) - Update the list of melodies

Tab + 1 2 3 4 5 6 7 8 9 0 - Play a melody on the lyre of the winds

Space - Stop playback
```
__Update__

- Import - Imports settings starting from version v6.3, click import and find in the old folder "genConfig.ini" the script counts the settings and restarts.
- Force Update - Forcibly downloads files from Github

</details>

<details>
<summary>Security tab</summary>

__selection of the input mode__
+ SendInput is the standard mode on which 99% of all scripts in the pub work.
+ WinAPI is the best mode, works perfectly for everyone, knows how to control the recoil when archery with a macro.
There is a problem:
If the anti-cheat genshin is ever lifted from his knees, then there is a risk of losing his account. WinAPI is also (DllCall"mouse_event") burning EAC(APEX), BattlEye(PUBG), VANGUARD(Valorant) and God knows what else. If mihuye buy protection from these people, then there will be trouble. For the last year, mihuya has been pouring money into marketing, they won't get their hands on the game soon. But I'm paranoid about this, there is 1 more input mode.
+ Interception - The old driver lying around in the pub since 2012, works everywhere except VANGUARD (not exactly) and some self-written anti-cheats.

__ How to use Interception?__

1. Install the driver: "Security" => "Interception driver (AHI)" => "Install" (If the installer closes itself, then do not move the mouse during startup!)
2. Restart the computer
3. Run "Genshi AHK Flex.ahk" => "Security" => "Interception driver (AHI)", press any button on the keyboard and mouse, the VID and PID of the device will appear, press "WR" in both cases and close the script. (If the installer closes itself, then do not move the mouse during startup!)
4. Run "Genshi AHK Flex.ahk" => "Security" select "AHI+Input" => "Pick" => "Save"

If everything is not done correctly, the script will give an error and reset the input mode. The last 2 modes are for macro archers, or rather for recoil control. If the bows are not interested, we use the first mode.

__checkboxes (Checkboxes)__

Meaningless functionality with a foundation for the future.
- Name changer - Changes the script name every time it is run
- Hash changer - Changes the script's fingerprints
- WindowNameChanger - Random window name
- Random 15ms (all) - Adds random 15ms, almost everywhere*
</details>

<details>
<summary>Registry tab</summary>

Settings and authorization are stored in the registry, what can be done from this?

- Switch between accounts without logging into the game and without solving the captcha
- Switch between different graphics presets without entering the game

How to use it?

We enter the game from the desired account, exit the game

Save the registry branch "Copy" button

Upload the registry branch "Write" button

Clear the slot "Del" button

The "Clean Registry" button clears the registry as if the game is starting for the first time.

The "Open RegEdit" button automatically opens the registry in the right place "HKEY_CURRENT_USER\Software\miHoYo\Genshin Impact", if we mess up, then we clean the registry and no longer use this function.

</details>

<details>
<summary>ReShade tab</summary>

A meaningless function that I rarely use bypasses checking the game files and slips the game dxgi.dll (ReShade).

Normal mode:

1. Open the GUI and select the "ReShade" tab
2. Click the "Install" button and the files from the script folder are copied to the game folder, the path to the game folder is specified in "Settings"
3. Launch the game
- Home - Open the ReShade menu
- Insert - Enable/disable ReShade

How to use substitution:

1. Install the solution "Instal" button
2. Click "ReName"
3. Open the tray menu (next to the clock), click "Create ReShade shortcut"
4. Run the script on the desktop "Genshi ReShade" and start the game

Nvidia Freestyle

- Instal - Installation of special filters that expand the capabilities of Nvidia Freestyle
</details>

<details>
<summary>Links tab</summary>

Clickable links to useful resources

- Miscellaneous
- Maps
- Creamers
</details>
================================
