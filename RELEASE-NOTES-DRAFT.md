# Tactician (TantaTac) 0.2.6 (alpha)

Tactician is a tab in the TantaSuite window. It reads the monster you target and shows what that monster is weak to and what it resists. With Gambits it offers lines for your mates for this one fight, and takes them out again after it. It also lets your mates and the people around you answer when you talk to them. Your own character is never moved, and your own lines in Gambits are never changed.

In the setup it is called **TantaTac**, in the game its tab is called **Tactician**.

For XI Forever Offline v0.5.0, in TantaSuite 0.1.7. TO CONFIRM: date, file name and SHA-256.

> **This is an alpha.** I have used an earlier test build in my own game, and saw a skillchain call-out and mates who speak up there. This version, 0.2.6, passed its tests on a test server without the game window: it read a monster, handed its lines to Gambits and took them out again, and a mate answered in Talk. I have not played this version in the game yet.

![Talk is switched on, three mates answer with their numbers, and Talk is switched off again](docs/media/tactician-talk.gif)

*A drawing with a made-up squad and fight, not a picture from the game.*

## What is new

- **Squad chat comes back by itself.** What Talk switches off is on again when you switch Talk off, when Talk stops, when you unload the add-on and in safe mode. After a logout or a crash it comes back at your next login with the add-on loaded. If you had squad chat off yourself, it stays off.
- **People around you can answer.** Target an NPC, an adventurer in town or a bot player, and say something in /say. Off at first. I have not tried this in the game yet.
- **Skillchain call-outs name two of your mates,** also a Samurai or a Thief.
- **What is switched off is named** on the first page, with a button that switches it on.
- **A slow answer from Gambits is no fault any more.** The page waits longer and asks less often.

## Known limits

- Only for XI Forever Offline v0.5.0.
- The lines need Gambits 0.2.5 or newer. Without it you get advice only, and the tab says so.
- Only **New** mates get lines and Talk answers.
- Rolls get no line and no tip. Food, medicine and where to stand are tips in words.
- Samurai and Thief get the best skillchain as a tip or a call-out, not as a line.
- What does the most is worked out from the server's files. It was not measured in a fight.
- A line of your own that would waste a spell is only named. It is not skipped.
- No online chat service can be connected. A model on your own PC can be used through Ollama. That was tried against a pretend Ollama only, and a model can be wrong.
- After a crash or a logout with Talk on, XI Forever's squad chat stays off until your next login with TantaTac loaded.

## Report a problem

Found a problem? Open an issue: https://github.com/SirTanta/tantatac-releases/issues

Say which version you have, what you did and what happened. If there is one, add the file `Ashita\config\addons\TantaSuite\errors.log`. Look through it first: it can have names of characters in it. Never post a key or a password.

## How this release was checked

1. Offline tests.
2. Planted faults that the tests must catch.
3. Install, update and rollback rehearsals.
4. A full server test on a test world.
5. Side-by-side tests with all add-ons together.
6. An independent review.
7. Then play testing in the game.

What this version has really passed is on the page [Verification](https://github.com/SirTanta/tantasuite-releases/wiki/Verification) of the TantaSuite wiki (not public yet). Not every step is done for it yet.

## Install and the way back

1. Close the game. Press **STOP** in the launcher and close the launcher.
2. Unpack the whole ZIP. Inside your XI Forever Offline folder is easiest, any other place works too.
3. Start **TantaSuite Setup.bat**. Switch **TantaTac** to **ON** and press **Install selected**.
4. In the launcher open **OPTIONS**, **Addons** and check that **TantaSuite_Core** and **TantaSuite_TantaTac** are ticked. Press **Refresh** if the launcher was open.
5. Start the game. Press the small **TantaSuite** button, or type `/suite`.

Keep the unpacked folder: the way back is in its setup.

- **In the game:** type `/suite safe`. Every add-on is unloaded and your mates go back to XI Forever. If Talk had switched XI Forever's squad chat off, it is switched on again.
- **The last change:** start the setup again, open **More actions** and choose **Rollback**.
- **Everything:** press **Back to how it was before TantaSuite** in the setup. It takes back all changes at once, after one yes.

## Part of TantaSuite

- [TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases) (not public yet)
- [The TantaSuite wiki](https://github.com/SirTanta/tantasuite-releases/wiki) (not public yet)

## Source code

The source code of this release is in the file `TantaSuite-0.1.7-source.zip`, beside the download on the [release page of TantaSuite](https://github.com/SirTanta/tantasuite-releases/releases) (not public yet). It is under the GPL-3.0, like the release itself.

## Credit and licence

I am SirTanta. It is not made or supported by the XI Forever team or by Square Enix. Please do not send problems with it to them.

Thank you to the XI Forever team, whose server scripts and numbers this add-on reads and learns from, and to Phoenix and LandSandBoat, on which their server stands.

Free software under the GPL-3.0. Final Fantasy XI belongs to Square Enix. This is an unofficial fan project. The full text is in [LICENSE](LICENSE), the credits are in [LICENSE-AND-CREDITS.md](LICENSE-AND-CREDITS.md).
