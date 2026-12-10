# candy-carnage

A 2D tower-defense prototype made with Godot 4.7.

## Run it

1. **Download this repo as ZIP**
2. Extract the ZIP file and open **Candy Carnage.exe**. Keep **Candy Carnage.pck** in the same folder: it holds the game itself, and the .exe won't start without it.
3. Play and Enjoy :)

## How to play

A **How to Play** popup opens when the game starts. Reopen it any time with the **?** button in the top-right corner.

- Enemies follow the road. Each one that reaches the end takes HP from your base. At 0 HP it's game over, and **Restart** starts a new game.
- The game has 6 waves. Survive all of them to reach the **Victory** screen, then **Play Again** to start over.
- **Left-click a blue tower spot** to select it (it turns yellow), then pick a tower in the bottom HUD to build it there (Laser costs 15 bones and 5 organs, Cannon costs 25 bones and 7 organs). A greyed-out button means you can't afford it yet.
- Towers shoot the nearest enemy in range. A killed enemy drops a random body part on the ground: bones (60%), organs (35%) or eyeballs (5%). **Click it to collect it**, otherwise it is collected automatically after 8 seconds.
- **Click a tower** to open its panel, then **Upgrade** (up to level 3) or **Sell** (refunds half the build cost).
- **Towers Decay!** remember to **click the repair button** to recover the tower's health for 6 secs at no cost.
- If you want to instantly recover your tower's health, **click upgrade** and meet the resource requirements for the upgrade. 
- **Click the Special Character Button** to enable special character ability/deployment.
- **Right-Click to cancel Special Character deployment** if you chose not to deploy.
- **Use your cursor to choose where to deploy your special character**
- **Click on the chosen area** to deploy your special character

Work in Progress: 
- HP label for Special Character 
- Additional Shape and Color Shift in tower type upgrades

## UPDATE 1.2
- **Added 3 more waves to test game difficulty**
- Nerfed towers to make current enemies harder to kill
- Gave enemies more HP for testing purposes

## UPDATE 1.3.1
- Build buttons show their cost and grey out when you can't afford them
- The Upgrade button shows "NOT ENOUGH RESOURCES" or "MAX LEVEL" instead of silently doing nothing
- The selected tower spot is highlighted
- Moved the 6th tower spot out from under the bottom HUD, where it couldn't be clicked

## UPDATE 1.3.2 (playtest build)
- Victory screen when all 6 waves are cleared, with waves cleared, base HP left and a Play Again button
- How to Play popup on launch (the game waits until you close it), reopenable with the ? button
- Enemies now deal 2 damage to the base (was 1): you could win 6 waves without building a single tower
- Code cleanup: removed debug logs and unused files

## UPDATE 1.4.0
- **Level 2 map is now live**
- **New enemies have been introduced (Blacksmith Bear, Rogue Skunk, & Healer Dog)**
- Sucream and Special Character Upgrade system has been implemented 
- Main Menu, Level Select, and Game Menu has been implemented (with design)
- Inserted Assets and Sprites, icons for tower and special character buttons are not present yet
- Inserted Menu Music and Game Music

## UPDATE 1.5.0
- Added animations for skunk rogue attacks and hero attacks
- Inserted projectile sprite for cannon
- Changed Game Icon and Logo 
