# Tactician (TantaTac)

**Knows what you are fighting and builds the gambits for it.**

A free, unofficial add-on of TantaSuite for **XI Forever Offline v0.5.0**. Version 0.2.12, an alpha. The download is not public yet.

> **This is an alpha.** I have used an earlier test build in my own game, and saw a skillchain call-out and mates who speak up there. This version is 0.2.12. An earlier one, 0.2.6, passed its tests on a test server without the game window: it read a monster, handed its lines to GambitsRevamped and took them out again, and a mate answered in Talk. 0.2.12 adds three small fixes, tested offline only so far. I have not played either in the game yet.

![A fight: what the monster is weak to, Use these puts five lines into GambitsRevamped, Take them out takes them back](docs/media/tactician-lines.gif)

*A drawing with a made-up squad and fight, not a picture from the game.*

## What it is

Tactician is a tab in the TantaSuite window. It reads the monster you target and shows what that monster is weak to and what it resists. With GambitsRevamped it offers lines for your mates for this one fight, and takes them out again after it. It also lets your mates and the people around you answer when you talk to them. Your own character is never moved, and your own lines in GambitsRevamped are never changed.

In the setup it is called **TantaTac**, in the game its tab is called **Tactician**.

## Why

I play XI Forever Offline myself and just wanted to do my own thing and have the freedom and flexibility to do it: know what I am fighting, let the squad use it, and talk to the people I play with.

## What it does

- **What it is weak to:** target a monster and read it, before the fight too.
- **Lines for this fight:** "Selh nukes with Blizzard, weak to ice". Press **Use these** to put them into GambitsRevamped, or let **Automatic** do it. After the fight they are gone.
- **Skillchains:** the best chain your mates can make, and a call-out when two of them are ready.
- **You and your party:** how well each of you hits this monster, and what the gear gives.
- **Where to go next:** your missions, camps for your levels and your open quests.
- **Talk:** ask "MP?" in party chat and a mate answers with real numbers.
- **People around you:** say hi to somebody in town, and they answer. I have not tried this in the game yet.
- **Conversations:** what is said around you, in one list. Kept in memory only.

Everything it does, every change since the last test build, and where each thing was tried: [release notes](RELEASE-NOTES-DRAFT.md).

Every window, each with a moving picture: [the wiki](https://github.com/SirTanta/tantatac-releases/wiki).

## What you need

- XI Forever Offline v0.5.0, both the game and the server, on Windows. The setup does not install on another version.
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

More: [Install](https://github.com/SirTanta/tantatac-releases/wiki/Install).

## Take it back

- **In the game:** type `/suite safe`. Every add-on is unloaded and your mates go back to XI Forever. If Talk had switched XI Forever's squad chat off, it is switched on again.
- **The last change:** start the setup again, open **More actions** and choose **Rollback**.
- **Everything:** press **Back to how it was before TantaSuite** in the setup. It takes back all changes at once, after one yes.

## Known limits

- Only for XI Forever Offline v0.5.0.
- The lines need GambitsRevamped 0.2.5 or newer. Without it you get advice only, and the tab says so.
- Only **New** mates get lines and Talk answers.
- Rolls get no line and no tip. Food, medicine and where to stand are tips in words.
- Samurai and Thief get the best skillchain as a tip or a call-out, not as a line.
- What does the most is worked out from the server's files. It was not measured in a fight.
- A line of your own that would waste a spell, and a better Threnody for a Bard, are only named. GambitsRevamped does not take such lines yet.
- No online chat service can be connected. A model on your own PC can be used through Ollama. That was tried against a pretend Ollama only, and a model can be wrong.
- An accent you type in the game does not reach the model: it arrives as question marks. I found no source for the game's own accent codes, so I did not guess.
- After a crash or a logout with Talk on, XI Forever's squad chat stays off until your next login with TantaTac loaded.
- If you switch squad chat off yourself while TantaTac is not loaded, the next load may turn it on once. Switch it off again and it stays off.

More: [Known issues](https://github.com/SirTanta/tantatac-releases/wiki/Known-issues).

## Your key

**This version asks for no key and connects to no online service.** Everything stays on your PC. More: [Chat services and your key](https://github.com/SirTanta/tantatac-releases/wiki/Chat-services-and-your-key).

## Report a problem

Found a problem? Open an issue: https://github.com/SirTanta/tantatac-releases/issues

Say which version you have, what you did and what happened. If there is one, add the file `Ashita\config\addons\TantaSuite\errors.log`. Look through it first: it can have names of characters in it. Never post a key or a password.

## How each release is checked

1. Offline tests.
2. Planted faults that the tests must catch.
3. Install, update and rollback rehearsals.
4. A full server test on a test world.
5. Side-by-side tests with all add-ons together.
6. An independent review.
7. Then play testing in the game.

What this version has really passed is on the page [Verification](https://github.com/SirTanta/tantasuite-releases/wiki/Verification) of the TantaSuite wiki (not public yet). Not every step is done for it yet.

## Part of TantaSuite

- [TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases) (not public yet)
- [The TantaSuite wiki](https://github.com/SirTanta/tantasuite-releases/wiki) (not public yet)

## One person

My goal is fewer, more careful updates that don't break your game, so you rarely need Rollback. It's there if you do.

TantaSuite is a one-person project. That's why updates come only on the 1st and 15th of each month. A fix for a crash may come in between.

## Source code

The source code of this release is in the file `TantaSuite-0.1.7-source.zip`, beside the download on the [release page of TantaSuite](https://github.com/SirTanta/tantasuite-releases/releases) (not public yet). It is under the GPL-3.0, like the release itself.

## Credit and licence

I am SirTanta. It is not made or supported by the XI Forever team or by Square Enix. Please do not send problems with it to them.

Thank you to the XI Forever team, whose server scripts and numbers this add-on reads and learns from, and to Phoenix and LandSandBoat, on which their server stands.

Free software under the GPL-3.0. Final Fantasy XI belongs to Square Enix. This is an unofficial fan project. The full text is in [LICENSE](LICENSE), the credits are in [LICENSE-AND-CREDITS.md](LICENSE-AND-CREDITS.md).
