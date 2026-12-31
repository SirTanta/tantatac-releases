# Tactician (TantaTac)

**Knows what you are fighting and builds the gambits for it.**

For XI Forever Offline **v0.5.10**. It also installs on v0.5.0 and v0.5.7. Please stay on v0.5.10 for now: on a later version Setup changes nothing and says so.

A free, unofficial add-on of TantaSuite. Version 0.2.16, a preview. The download is **TantaSuite 0.2.0**, on the [release page of TantaSuite](https://github.com/SirTanta/tantasuite-releases/releases).

**What was tested.** More than 1,200 automatic tests of Tactician pass. On a test server with v0.5.10 (with the build just before this one, whose server files are the same): orders through Tactician, with nobody Active and with everybody Active, and XI Forever's own orders back after switching mine off. No AI service was tried with a real key or account. Nothing of this version was tested on v0.5.0 or v0.5.7. I have played TantaSuite 0.2.0 and fought with it in my game; the pictures here show its menus.

## What it is

Tactician is a tab in the TantaSuite window. It reads the monster you target and shows what that monster is weak to and what it resists. With GambitsRevamped it offers lines for your mates for this one fight, and takes them out again after it. It also lets your mates and the people around you answer when you talk to them. Your own character is never moved, and your own lines in GambitsRevamped are never changed.

In the setup it is called **TantaTac**, in the game its tab is called **Tactician**.

## In the game

![The Tactician tab, with the Orders switch, Mode and the pages under More.](docs/img/tactician-tab.webp)

*The Tactician tab, with the Orders switch, Mode and the pages under More.*

![The Talk page in its Advanced view.](docs/img/tactician-talk.webp)

*The Talk page in its Advanced view.*

![Ask the squad: pick who it is for and press what you need.](docs/img/ask-the-squad.webp)

*Ask the squad: pick who it is for and press what you need.*

![Choosing who answers, with the cost and where your words go.](docs/img/tactician-ai-service.webp)

*Choosing who answers, with the cost and where your words go.*

## TantaSuite, all in one, and every add-on

**[Download TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases/releases).** One file with all six add-ons, and you choose which ones you install. Its page: [TantaSuite](https://github.com/SirTanta/tantasuite-releases). Help for all of it: [the wiki](https://github.com/SirTanta/tantasuite-releases/wiki).

| Add-on | What it is for | Its page | In the wiki |
|---|---|---|---|
| **GambitsRevamped** | Tell each mate what to do and when. Gear sets are in here too | [page](https://github.com/SirTanta/gambits-revamped-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Gambits-Revamped) |
| **SquadsRevamped** | Call, dismiss, recall, and saved squads | [page](https://github.com/SirTanta/squads-revamped-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Squads-Revamped) |
| **CampRevamped** | Pick a spot. Your mates hold it, pull, fight and rest | [page](https://github.com/SirTanta/camp-revamped-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Camp-Revamped) |
| **Wayfarers (preview)** | Meet the other adventurers of your world and ask them along | [page](https://github.com/SirTanta/wayfarers-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Wayfarers) |
| **Tactician** | What a monster is weak to, and lines to match | [page](https://github.com/SirTanta/tantatac-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Tactician) |
| **AP XI Radar** | Nearby monsters, hunts, timers and spawn alerts | [page](https://github.com/SirTanta/tantasuite-releases/wiki/AP-XI-Radar) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/AP-XI-Radar) |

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

Tactician is a part of **[TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases)**.

![A fight: what the monster is weak to, Use these puts five lines into GambitsRevamped, Take them out takes them back](docs/media/tactician-lines.gif)

*A drawing with a made-up squad and fight, not a picture from the game.*

## Your first lines

You need GambitsRevamped, and at least one mate you gave to it with **Activate**. A mate who casts spells is best. Choose an easy monster.

1. Press the small **TantaSuite** button, or type `/suite`, and choose the tab **Tactician**. **Mode** stands on **Suggest**.
2. Attack the monster with your squad, and keep it as your target. After a few seconds its name stands there, and under **For this fight** stand lines for your mates.
3. Press **Use these**. The lines that went in turn blue.
4. Win the fight. The lines are gone by themselves.

![Use these puts the lines in, Take them out takes them back](docs/media/tactician-lines.gif)

*A drawing with a made-up squad and fight, not a picture from the game.*

No lines? Not every monster and mate gives one. If a line says "not run by Gambits", that mate is not **Active** in GambitsRevamped yet. To stop it, press **Take them out**, or set **Mode** to **Off**.

## Why

I play XI Forever Offline myself and just wanted to do my own thing and have the freedom and flexibility to do it: know what I am fighting, let the squad use it, and talk to the people I play with.

## What it does

- **What it is weak to:** target a monster and read it, before the fight too.
- **Lines for this fight:** "Selh nukes with Blizzard, weak to ice". Press **Use these** to put them into GambitsRevamped, or let **Automatic** do it. After the fight they are gone.
- **Skillchains:** the best chain your mates can make, and a call-out when two of them are ready.
- **You and your party:** how well each of you hits this monster, and what the gear gives.
- **Where to go next:** your missions, camps for your levels and your open quests.
- **Ask the squad:** a small window with buttons for buffs, cures and travel.
- **Orders:** on at first. Tactician takes your orders in party chat, also as a sentence.
- **Talk:** ask "MP?" in party chat and a mate answers with real numbers.
- **People around you:** say hi to somebody in town, and they answer. I have not tried this in the game yet.
- **Conversations:** what is said around you, in one list. The newest 30 lines of each person; older ones go into your Talk vault if it is on.

Everything it does, every change since the last test build, and where each thing was tried: [release notes](https://github.com/SirTanta/tantatac-releases/releases).

Every window, each with a moving picture: [the wiki](https://github.com/SirTanta/tantatac-releases/wiki).

## What you need

- XI Forever Offline v0.5.10 (also installs on v0.5.0 and v0.5.7), the game and the server of the same version, on Windows. The setup does not install on a later version. Stay on v0.5.10 for now.
- TantaSuite 0.2.0, from its [release page](https://github.com/SirTanta/tantasuite-releases/releases). This add-on is a tab in its window and does not run without it.
- New squad mates.
- GambitsRevamped 0.2.5 or newer, if you want the lines. TantaSuite 0.2.0 has 0.2.20. Its tab in the window is called **GambitsRevamped**.

## Install

1. Close the game. Press **STOP** in the launcher and close the launcher.
2. Unpack the whole ZIP. Inside your XI Forever Offline folder is easiest, any other place works too.
3. Start **TantaSuite Setup.bat**. Check that **TantaTac** stands on **ON**, and **GambitsRevamped** too if you want the lines. Press **Install selected**.
4. In the launcher open **OPTIONS**, **Addons** and check that **TantaSuite_Core** and **TantaSuite_TantaTac** are ticked. Press **Refresh** if the launcher was open.
5. Start the game. Press the small **TantaSuite** button, or type `/suite`.

Keep the unpacked folder: the way back is in its setup.

More: [Install](https://github.com/SirTanta/tantatac-releases/wiki/Install).

## Take it back

- **In the game:** type `/suite safe`. Every add-on is unloaded and your mates go back to XI Forever. If Talk had switched XI Forever's squad chat off, it is switched on again.
- **The last change:** start the setup again, open **More actions** and choose **Rollback**.
- **Everything:** press **Back to how it was before TantaSuite** in the setup. It asks once and takes back the setup's changes together.
- **If the setup refuses a way back:** that can happen after an update of XI Forever, or when a saved copy is damaged. Open **More actions** and choose **Remove**: it takes TantaSuite out then. More: [Rollback and remove](https://github.com/SirTanta/tantasuite-releases/wiki/Rollback-and-remove).

## Known limits

- Made for XI Forever Offline v0.5.10. It also installs on v0.5.0 and v0.5.7, where this version was not tested.
- The lines need GambitsRevamped 0.2.5 or newer. Without it you get advice only, and the tab says so.
- Only **New** mates get lines and Talk answers.
- Rolls get no line and no tip. Food, medicine and where to stand are tips in words.
- Samurai and Thief get the best skillchain as a tip or a call-out, not as a line.
- What does the most is worked out from the server's files. It was not measured in a fight.
- A line of your own that would waste a spell, and a better Threnody for a Bard, are only named. GambitsRevamped does not take such lines yet.
- A model can be wrong. With an online service chosen, your words leave your PC.
- A letter with an accent that you type reaches Ollama as that letter.
- Tactician does not count a Rune Fencer as a tank or a Scholar as a healer.
- I have not tried any AI service with a real key or account.
- After a crash or a logout with Talk on, XI Forever's squad chat stays off until your next login with TantaTac loaded.
- If you switch squad chat off yourself while TantaTac is not loaded, the next load may turn it on once. Switch it off again and it stays off.

More: [Known issues](https://github.com/SirTanta/tantatac-releases/wiki/Known-issues).

## Your key and AI service

Answers from a model are **off until you choose a service** on the **AI service** page: Ollama on your own PC, OpenRouter free models, DeepSeek, MiniMax, OpenCode Go, the OpenAI API or your ChatGPT plan. Online services use your own key or plan. Paid use costs money, and your words go to the service you choose. Read what the page says about a service before you pick it; OpenCode Go says it is made for coding agents, so your account there could be limited. More: [Chat services and your key](https://github.com/SirTanta/tantatac-releases/wiki/Chat-services-and-your-key).

## Report a problem

Found a problem? Open an issue: https://github.com/SirTanta/tantasuite-releases/issues

Say that it is about Tactician, which version you have, what you did and what happened. If there is one, add the file `Ashita\config\addons\TantaSuite\errors.log`. Look through it first: it can have names of characters in it. Never post a key or a password.

## How each release is checked

1. Offline tests.
2. Planted faults that the tests must catch.
3. Install, update and rollback rehearsals.
4. A full server test on a test world.
5. Side-by-side tests with all add-ons together.
6. An independent review.
7. Then play testing in the game.

What this version has really passed is on the page [Known issues](https://github.com/SirTanta/tantasuite-releases/wiki/Known-issues).

## One person

My goal is fewer, more careful updates that don't break your game, so you rarely need Rollback. It's there if you do.

TantaSuite is a one-person project. That's why updates come only on the 1st and 15th of each month. A fix for a crash may come in between.

## Source code

The source code of this release is on the wiki page [Source code](https://github.com/SirTanta/tantasuite-releases/wiki/Source-code). It is under the GPL-3.0, like the release itself.

## Credit and licence

I am SirTanta. It is not made or supported by the XI Forever team or by Square Enix. Please do not send problems with it to them.

Thank you to the XI Forever team, whose server scripts and numbers this add-on reads and learns from, and to Phoenix and LandSandBoat, on which their server stands.

Free software under the GPL-3.0. Final Fantasy XI belongs to Square Enix. This is an unofficial fan project. The full text is in [LICENSE](LICENSE), the credits are in [LICENSE-AND-CREDITS.md](LICENSE-AND-CREDITS.md).
