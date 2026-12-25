# Tactician (TantaTac) 0.2.15 (alpha, pre-release)

Tactician is a tab in the TantaSuite window. It reads the monster you target and shows what that monster is weak to and what it resists. With GambitsRevamped it offers lines for your mates for this one fight, and takes them out again after it. It also lets your mates and the people around you answer when you talk to them. Your own character is never moved, and your own lines in GambitsRevamped are never changed.

In the setup it is called **TantaTac**, in the game its tab is called **Tactician**.

The lines go to **GambitsRevamped**. In the window its tab is called **Gambits**, and the messages say Gambits too. Both mean GambitsRevamped, not XI Forever's own Gambits.

For XI Forever Offline **v0.5.0** and **v0.5.7 (TO CONFIRM)**. TO CONFIRM: the TantaSuite package it comes in, date, file name and SHA-256.

> **This is an alpha.** I have used an earlier test build in my own game, and saw a skillchain call-out and mates who speak up there. This version is 0.2.15, and I have not played it in the game yet. 0.2.12, which plays the same, passed its tests on a test server of XI Forever v0.5.0 without the game window: it read a monster, handed its lines to GambitsRevamped and took them out again, and a mate answered in Talk. On v0.5.7 nothing of it has run yet: I only compared the server's files.

## Where it comes from

Tactician stands on the work of other people. Without them it would have nothing to say.

- **XI Forever Offline.** The squad mates are the work of the XI Forever Offline team, and so is the game server that Tactician reads. What it knows of monsters, weapon skills, skillchains, spells, levelling camps, missions and quests comes from the files of that server. The server stands on **[Phoenix](https://github.com/phoenixffxi/Phoenix)**, and Phoenix on **[LandSandBoat](https://github.com/LandSandBoat/server)**.
- **Code and word lists from XI Forever Offline, changed by me:** how a line in party chat is cut into words, and which words are an order or a request. Tactician uses them to keep quiet, so that XI Forever's own answer comes through. How a chat line is cleaned up began in **Gambits**, XI Forever's own add-on.
- **Rules of theirs that I wrote anew:** which camp fits a party and is safe, how much a weapon skill does, how a mission or a quest goes on, and when a player NPC answers a party line, so that two do not answer at once.
- **Players' guides.** Which camps are in the list goes back to levelling guides and camp lists that players wrote years ago. XI Forever's files do not name them, so I cannot name them either. Thank you to everybody who wrote one.
- **[GambitsRevamped](https://github.com/SirTanta/gambits-revamped-releases)**, my own add-on, runs the lines for your mates. It started from XI Forever's Gambits. The tables of monsters and skillchains came to Tactician by way of it, and so did some of its code.
- **Ashita**, by atom0s and the Ashita team, runs the add-ons.

My part is how the lines for a fight are chosen and taken out again, the pages in the window, and the written answers of your mates. The numbers and many of the rules behind the advice are not mine.

Thank you to all of them. The XI Forever Offline team did not make Tactician and does not support it: please bring problems with it to me, not to them. The full list is in [LICENSE-AND-CREDITS](https://github.com/SirTanta/tantatac-releases/blob/main/LICENSE-AND-CREDITS.md).

Tactician is a part of **[TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases)** (not public yet).

![Talk is switched on, three mates answer with their numbers, and Talk is switched off again](docs/media/tactician-talk.gif)

*A drawing with a made-up squad and fight, not a picture from the game.*

## Everything it does

This is the first release, so here is the whole list. The last column says where each thing has been tried. **Game** means I saw it in my own game, with an earlier test build. **Server** means it passed on a test server without the game window, with 0.2.6 and again with 0.2.12, on XI Forever v0.5.0. **Pretend** means only in my offline tests, with a pretend game.

### The monster

| What | Tried |
|---|---|
| **Weak to, Resists, Heals from, Takes nothing from, Weapons, Never lands, Hard to land** for the monster you target while your squad fights it | Server |
| **The glass** reads your target before a fight, the round arrow reads it again | Server, the click only Pretend |
| **Watch for:** what its moves do, and what takes that off. On the page only | Pretend |
| **Call-outs** in your own chat log when a fight begins, and when two of your mates are ready for a skillchain. Off at first | Game: one skillchain call-out |

### Lines for your mates

| What | Tried |
|---|---|
| **Mode:** Off, Suggest or Automatic. Suggest is the start value | Server, the click only Pretend |
| **Use these, Take them out, Use the new ones, Not now, Show them.** Lines go into GambitsRevamped for this one fight and out again after it. Your own lines are never changed | Server, the clicks only Pretend |
| Lines for nukes, for spells that weaken the monster, and for the two halves of a skillchain. At most 4 for one mate and 12 in all | Server: some of them. Pretend: the rest |
| Leave one line out, or say **Not for ...** so it is never proposed for that sort of monster again. **Corrections** lists these, with Undo | Pretend |
| **Gambit preview:** the lines to read and set up yourself. Nothing is sent | Pretend |
| **Last fight:** what went out of the lines, and whether it held | Pretend |

### Planning

| What | Tried |
|---|---|
| **Skillchains:** the best chain your mates can make, before a fight too. Press it to have it go in with the next fight it suits | Server, the press only Pretend |
| **You and your party:** how many of 100 blows land, your strongest weapon skill, spells worth casting, and the stats of the gear | Server |
| **Where to go next:** your missions, camps for your levels, open quests, and the next step where the server's own scripts say it. Only read | Server |

### Talk

| What | Tried |
|---|---|
| **Talk:** your New mates answer your own party lines with written lines and real numbers: HP, MP, TP, buffs, what they do, what they need, who is out, what the monster is weak to. Off after every login | Server: one question. Pretend: the rest |
| **Your mates speak up** when HP or MP is low or TP waits. Off at first | Game |
| **People around you answer:** an NPC, an adventurer in town or a bot player you target answers your line in /say. Off at first | Server: who answers and the facts. Typing it in the game: not tried |
| **Ollama on this PC** may word an answer when no written line fits. Off at first | Pretend |
| **Conversations:** what is said around you in one list, with a filter. Kept in memory only. Off at first | Pretend |

### Switches and the way back

| What | Tried |
|---|---|
| **What the Tactician does** and **Features:** a switch for each thing. Off reads nothing and says nothing | Pretend |
| **Ask the squad** opens that page in the Gambits tab, **Links** opens a page in your browser | Pretend |
| Unloading takes every line out and gives XI Forever's squad chat back | Pretend. The lines going out: Server |

## Everything that changed since 0.2.1

0.2.1 is the test build I had in my own game. The versions between it and this one were 0.2.2, 0.2.3, 0.2.4, 0.2.6, 0.2.10, 0.2.12, 0.2.13 and 0.2.14. There is no 0.2.5, no 0.2.7 to 0.2.9 and no 0.2.11.

### New

- **People around you can answer** a line in /say. Off at first. (0.2.4)
- **A model on your own PC** may word their answer through Ollama, only when no written line fits. Only a model that is loaded already is used. Off at first. (0.2.4)
- **What is switched off is named** on the first page, with **Switch them on** and **Choose**. (0.2.4)
- **Ask the squad** and **Links** are new rows. Ask the squad opens the page of that name in the Gambits tab. With an older GambitsRevamped it says where to find it. (0.2.4)
- **Skillchains with a Samurai or a Thief** stand on the Skillchains page and are called out, as words. (0.2.3)

### Changed

- **XI Forever v0.5.7 (TO CONFIRM)** is meant to work beside v0.5.0. The files behind the advice are the same in both. (0.2.13)
- **Shorter comments** inside the files. (0.2.13)
- **Links:** Links opens the pages of GambitsRevamped and AP XI Radar in the TantaSuite wiki, which is not public yet. Before, one link went to the separate desktop program XI Radar. (0.2.14) Hold the mouse on a name to see its address. (0.2.15)
- **Credits:** The credits in the package are more complete: XI Forever's own Gambits for the clean-up of a chat line, XI Forever's rule for who answers a party line, and the players who wrote the levelling guides behind the camps. (0.2.14)
- **Skillchain call-outs name two of your mates.** You are named only when no two mates can make a chain that pays. They also come with the gambit lines off, as long as Advice is on. (0.2.3)
- **A tank mate closes a chain** only when nobody else can. (0.2.3)
- **Every page inside the tab is titled like the tab,** for example "Tactician - Talk". (0.2.3)
- **Weapon skills are spelled as in the game,** such as "Tachi: Yukikaze". In the chat log they stand between the marks of an auto-translate phrase. I have not seen those marks in the game yet. (0.2.4)
- **Questions to GambitsRevamped are shorter and wait longer,** up to 30 seconds, and are repeated less often. (0.2.3, 0.2.4)
- **Conversations** says why it is empty, and holds every line this add-on made somebody say. (0.2.4)
- On the Talk page, "They answer" is now called "Your mates answer". (0.2.4)
- The count of model requests on the Talk page now also counts Ollama. It holds numbers only, never your text. (0.2.4)

### Fixed

- **Squad chat is given back until it really reads as on.** Before, one lost line while the add-on was unloaded left it off until you pressed two buttons. Now the next load gives it back by itself. If you switch it off yourself while the add-on is not loaded, the next load may turn it on once. Switch it off again and it stays off. (0.2.10)
- **Ollama on this PC:** an answer with accents, curved quotes, long dashes or the three-dot sign is said now, in plain letters ("café" becomes "cafe"). Before, most such answers were thrown away. An answer with a sign the game's chat cannot show is still not used, and you get the written line. (0.2.12)
- **Ollama on this PC:** a model that is about to be let go is not asked any more, also in the seconds before midnight. (0.2.10)
- **Squad chat comes back by itself.** What Talk switches off is on again when you switch Talk off, when Talk stops, when you unload the add-on and in safe mode. After a logout or a crash it comes back at your next login with the add-on loaded. If it does not come back at once, it is tried again. If you had squad chat off yourself, it stays off. (0.2.6)
- **A line you leave out leaves GambitsRevamped at once,** not up to 5 seconds later. The other lines pause with it and come back within 5 seconds. (0.2.2)
- **A slow GambitsRevamped is no longer shown as a fault in red,** and the words go away with its answer or the end of the fight. (0.2.3)
- A late answer from GambitsRevamped about lines you already took back no longer counts. (0.2.2)
- A bot player keeps quiet in /say on "stay", "stop" and "escape": those are orders. (0.2.6)
- No second full stop behind the words of GambitsRevamped. (0.2.6)

### Removed

- The small arrow at the right of each page. **< Back** at the left takes its place. (0.2.3)
- **Turn squad chat on** is no longer needed after each use of Talk. The button shows only for a moment, while squad chat is not back yet. (0.2.6, 0.2.10)

## Not tried yet

- This version has not been played in the game at all.
- XI Forever v0.5.7. Tactician has not run on a v0.5.7 server or in that game. I compared the server's files only.
- On v0.5.7: the chat of others and NPC lines in Conversations, and squad chat after a logout.
- The clicks in the window. On the test server the lines went in and out without a window.
- Whether a line changes what a mate would have cast anyway. On the test server a mate cast Stone with a Stone line in, but the monster was weak to earth, so they may have picked it by themselves.
- Squad chat that comes back when you unload the add-on in the game. If your mates stay quiet, type `!squad chat on`.
- A real Ollama, a real crowd in town, and how well the advice fits real fights.
- A logout you did not ask for, such as a lost connection. Squad chat should come back at your next login.

## Known limits

- For XI Forever Offline v0.5.0 and v0.5.7 (TO CONFIRM). Tactician has not run on a v0.5.7 server or in that game yet. I compared the server's files: what it uses is there and unchanged, and the files behind the advice are the same.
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
- Where to go next covers parties of about level 10 to 75. It does not know how to get there or whether you can get in.
- A next step of a mission or quest is told only where the server's own script says it for certain. Else it says "not known".
- Weapon skills that hang on a relic weapon, and bonuses of a full set of gear, are not known to it.
- A line you switched off in GambitsRevamped stays off for that same monster while it lives.
- Talk takes no orders and remembers nothing. People around you hear only /say, from the one you target, within 12 yalms.

## Report a problem

Found a problem? Open an issue: https://github.com/SirTanta/tantasuite-releases/issues (not public yet)

Say that it is about Tactician, which version you have, what you did and what happened. If there is one, add the file `Ashita\config\addons\TantaSuite\errors.log`. Look through it first: it can have names of characters in it. Never post a key or a password.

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
