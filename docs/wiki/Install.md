# Install

The download is not public yet. These are the steps for the TantaSuite package.

## What you need

- XI Forever Offline v0.5.0 or v0.5.7 (TO CONFIRM), both the game and the server, on Windows. The setup does not install on another version.
- TantaSuite 0.1.7. This add-on is a tab in its window and does not run without it.
- New squad mates.
- GambitsRevamped 0.2.5 or newer, if you want the lines. TantaSuite 0.1.7 has a newer one. In the window its tab is called **Gambits**, and the messages say Gambits too. Both mean GambitsRevamped, not XI Forever's own Gambits.

## Install

1. Close the game. Press **STOP** in the launcher and close the launcher.
2. Unpack the whole ZIP. Inside your XI Forever Offline folder is easiest, any other place works too.
3. Start **TantaSuite Setup.bat**. Switch **TantaTac** to **ON** and press **Install selected**.
4. In the launcher open **OPTIONS**, **Addons** and check that **TantaSuite_Core** and **TantaSuite_TantaTac** are ticked. Press **Refresh** if the launcher was open.
5. Start the game. Press the small **TantaSuite** button, or type `/suite`.

Keep the unpacked folder: the way back is in its setup.

A **Tactician** tab appears. **Mode** stands on **Suggest**: it reads and proposes, and does nothing by itself. Talk, Conversations and call-outs are off.

## Your first lines

You need GambitsRevamped, and at least one mate you gave to it with **Activate**. A mate who casts spells is best. Choose an easy monster.

1. Press the small **TantaSuite** button, or type `/suite`, and choose the tab **Tactician**. **Mode** stands on **Suggest**.
2. Attack the monster with your squad, and keep it as your target. After a few seconds its name stands there, and under **For this fight** stand lines for your mates.
3. Press **Use these**. The lines that went in turn blue.
4. Win the fight. The lines are gone by themselves.

![Use these puts the lines in, Take them out takes them back](../media/tactician-lines.gif)

*A drawing with a made-up squad and fight, not a picture from the game.*

No lines? Not every monster and mate gives one. If a line says "not run by Gambits", that mate is not **Active** in GambitsRevamped yet. To stop it, press **Take them out**, or set **Mode** to **Off**.

## From v0.5.0 to v0.5.7

XI Forever's own update changes its database, and Rollback does not take that back. Back up the database first. The steps are in the [TantaSuite wiki](https://github.com/SirTanta/tantasuite-releases/wiki) (not public yet).

## Update

Close the game and the launcher. Start the setup from the newer package, keep **TantaTac** on **ON** and press **Install selected**. Your settings stay.

## Take it back

- **In the game:** type `/suite safe`. Every add-on is unloaded and your mates go back to XI Forever. If Talk had switched XI Forever's squad chat off, it is switched on again.
- **The last change:** start the setup again, open **More actions** and choose **Rollback**.
- **Everything:** press **Back to how it was before TantaSuite** in the setup. It takes back all changes at once, after one yes.

To stop only this add-on, open **+ Add-ons** in the TantaSuite window and press **Unload** at TantaTac. Its lines leave GambitsRevamped, and squad chat is on again if Talk had switched it off.

What is changed on your PC, and how each change is taken back, is on the page [Rollback and remove](https://github.com/SirTanta/tantasuite-releases/wiki/Rollback-and-remove) of the TantaSuite wiki (not public yet).
