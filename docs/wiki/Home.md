# Tactician (TantaTac)

**Knows what you are fighting and builds the gambits for it.** Version 0.2.13. For XI Forever Offline **v0.5.0** and **v0.5.7 (TO CONFIRM)**.

> **This is an alpha.** I have used an earlier test build in my own game, and saw a skillchain call-out and mates who speak up there. This version is 0.2.13, and I have not played it in the game yet. 0.2.10 passed its tests on a test server of XI Forever v0.5.0 without the game window: it read a monster, handed its lines to GambitsRevamped and took them out again, and a mate answered in Talk. What came after it was tested offline only. On v0.5.7 nothing of it has run yet: I only compared the server's files.

## What it is

Tactician is a tab in the TantaSuite window. It reads the monster you target and shows what that monster is weak to and what it resists. With GambitsRevamped it offers lines for your mates for this one fight, and takes them out again after it. It also lets your mates and the people around you answer when you talk to them. Your own character is never moved, and your own lines in GambitsRevamped are never changed.

In the setup it is called **TantaTac**, in the game its tab is called **Tactician**.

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

![A fight: what the monster is weak to, Use these puts five lines into GambitsRevamped, Take them out takes them back](../media/tactician-lines.gif)

*A drawing with a made-up squad and fight, not a picture from the game.*

## Why

I play XI Forever Offline myself and just wanted to do my own thing and have the freedom and flexibility to do it: know what I am fighting, let the squad use it, and talk to the people I play with.

## Start here

| Page | What is in it |
|---|---|
| [Install](Install) | What you need, how to install, update and remove, and your first lines |
| [The Tactician](The-Tactician) | Every button and page of the tab: advice, lines, skillchains, your party, where to go next |
| [Talk](Talk) | Your mates answer in party chat, and the people around you in /say |
| [Conversations](Conversations) | What is said around you, in one list |
| [Settings](Settings) | Every setting, its choices and its default |
| [Chat services and your key](Chat-services-and-your-key) | What can answer you, and why no key is asked for |
| [Known issues](Known-issues) | What does not work yet |
| [Troubleshooting](Troubleshooting) | The messages you can see and what to do |
| [Changes](Changes) | What is new in each version |

## Good to know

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

## Credit and licence

I am SirTanta. It is not made or supported by the XI Forever team or by Square Enix. Please do not send problems with it to them.

Thank you to the XI Forever team, whose server scripts and numbers this add-on reads and learns from, and to Phoenix and LandSandBoat, on which their server stands.

Free software under the GPL-3.0. Final Fantasy XI belongs to Square Enix. This is an unofficial fan project. The full text and the credits are in the [releases repository](https://github.com/SirTanta/tantatac-releases).
