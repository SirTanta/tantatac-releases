# Changes

## 0.2.15 for XI Forever v0.5.0 and v0.5.7 (TO CONFIRM)

- The page Links is shorter: the addresses no longer stand under the names. Hold the mouse on a name to see its address.

## 0.2.14 for XI Forever v0.5.0 and v0.5.7 (TO CONFIRM)

- Links opens the pages of GambitsRevamped and AP XI Radar in the TantaSuite wiki, which is not public yet. Before, one link went to the separate desktop program XI Radar.
- The credits in the package are more complete: XI Forever's own Gambits for the clean-up of a chat line, XI Forever's rule for who answers a party line, and the players who wrote the levelling guides behind the camps.

## 0.2.13 for XI Forever v0.5.0 and v0.5.7 (TO CONFIRM)

- This version does the same as 0.2.12. Only comments inside its files are shorter.
- Its files were compared with XI Forever v0.5.7 too: what Tactician uses on the server is there and unchanged. It has not run there yet.

## 0.2.12 for XI Forever v0.5.0

- With Ollama on this PC: an answer with accents, curved quotes, long dashes or the three-dot sign is said now, in plain letters ("café" becomes "cafe"). Before, most such answers were thrown away. An answer with a sign the game's chat cannot show is still not used, and you get the written line.
- An accent you type in the game does not reach the model: it arrives as question marks. I found no source for the game's own accent codes, so I did not guess.

There is no 0.2.11.

## 0.2.10 for XI Forever v0.5.0

- Squad chat that Talk switched off is given back until it really reads as on. Before, one lost line while TantaTac was unloaded left XI Forever's squad chat off until you pressed two buttons. Now the next load gives it back by itself. If you switch squad chat off yourself while TantaTac is not loaded, the next load may turn it on once. Switch it off again and it stays off.
- With Ollama on this PC: a model that is about to be let go is not asked any more, also in the seconds before midnight.

There is no 0.2.7, 0.2.8 or 0.2.9.

## 0.2.6 for XI Forever v0.5.0

- What Talk switches off comes back by itself: XI Forever's squad chat is on again when you switch Talk off, when Talk stops, when TantaTac is unloaded, in safe mode and when the TantaSuite window is closed for good. After a logout or a crash it comes back at your next login with TantaTac loaded. If you had squad chat off yourself, it stays off. If it does not come back at once, it is tried again.
- **Turn squad chat on** is left for one case: squad chat was given back and is off again since.
- A bot player keeps quiet in /say on "stay", "stop" and "escape": those are orders.
- No second full stop behind the words of GambitsRevamped.

There is no 0.2.5.

## 0.2.4 for XI Forever v0.5.0

- **People around you answer:** target an NPC, an adventurer in town or a bot player and say something in /say. Off until you switch it on under **Talk**.
- When no written line fits, a model on your own PC may word the answer. Off at first. See [Chat services and your key](Chat-services-and-your-key).
- The first page of the tab names what is switched off and would show something, with a button that switches it on. New rows: "Ask the squad" (it opens that page in the Gambits tab, or says where it is with an older GambitsRevamped) and "Links". Conversations says why it is empty and holds every line Talk made somebody say.
- A question to GambitsRevamped is shorter and may take longer, because the line to the server carries about two short packets a second. Weapon skills in call-outs are spelled as in the game ("Tachi: Yukikaze") and stand between the marks of an auto-translate phrase.
- On the Talk page, "They answer" is now called "Your mates answer". The count of model requests there now also counts Ollama.

## 0.2.3 for XI Forever v0.5.0

- Skillchain call-outs name two of your mates, also a Samurai or a Thief. You are named only when no two mates can make a chain that pays. The Skillchains page does the same. Chains with a Samurai or a Thief stand there as words. Call-outs also come with the gambit lines off, as long as Advice is on.
- A tank mate closes a chain only when nobody else can.
- Every page inside the tab is titled like the tab now: "Tactician - Talk", "Tactician - Skillchains" and so on.
- On every page inside the tab a button "< Back" stands at the left beside the title. The small arrow at the right is gone.
- A slow answer of GambitsRevamped is no fault any more: the page waits longer, asks less often, says it without red, and the words go with the answer or with the end of the fight.

## 0.2.2 for XI Forever v0.5.0

- A line you leave out leaves GambitsRevamped at once, not up to 5 seconds later. The others pause with it and come back within 5 seconds.
- A late answer from GambitsRevamped about lines you already took back no longer counts.

## 0.2.1 for XI Forever v0.5.0

- **GambitsRevamped 0.2.5 or newer takes the lines.** TantaSuite 0.1.7-alpha1 has 0.2.8. Tested on the test server, not yet in the game.
- On **Automatic**, lines that GambitsRevamped ended by itself go in again: a mate fell and was raised, a short pause, the next pull. What you took out stays out.
- From **Automatic** to **Suggest**, a line that still waits for its turn is asked first.
- On **Suggest**, a line pressed out and in again waits for **Use these**.
- If GambitsRevamped cannot let the lines go when you press **Off**, the page says so until they are out.
- Wrong words are gone: an empty red line on **Features**, "0 lines are in" while they are in, "your lists are fine" right after the gambit lines went off or on.
- Talk: "Mira's HP?" is answered by Mira. Questions about you, the monster or somebody else get no mate's numbers. "Who is out of MP?" gets each mate's own number, and "WHM MP?" is answered by the White Mage.
- The Talk page says why Talk is off, and your own `!squad chat` wins over Talk's.

## 0.2.0 for XI Forever v0.5.0

- The Tactician tab shows its advice for **your own target** only. **Mode** (Off, Suggest, Automatic), **Use these** and the glass stand inside the new layout. When no GambitsRevamped is there that takes lines, Automatic says so in red.
- New page **What the Tactician does:** gambit lines, advice, party help, call-outs and guidance, each on or off by itself.
- **Skillchains** before a fight, **You and your party**, the gear of each one in stats, and **Where to go next**: camps, your missions and your open quests.
- **Take them out** and **Not now** hold in that fight, also when an answer of GambitsRevamped comes late. **Fight advice** off and on again keeps **Mode** and **Gambit lines**.
- Talk answers a word like HP or element only in a question.
- A report that arrives cut off is not used, and its lines go out.
- New **Features** page: **Fight advice** (the same switch as Mode), and three views that are off at first: skillchains, callouts and a preview of the gambit lines.
- The Talk page has one **Talk** row (ON or OFF) that stays in the same place, and a line that says who answers now.
- Switching Talk on never switches XI Forever's squad chat on. Switching it off does not either: **Turn squad chat on** does, when you press it.
- Your mates answer questions about themselves with real numbers: HP, MP, TP, buffs and bad effects, what they do, what they need. Alone by name, or everyone with one short line each.
- **Your mates speak up**, off at first: a short line about low HP, low MP or waiting TP.
- The offer to turn squad chat on no longer gets lost, and "could not confirm" shows only after a press.

## 0.1.0 for XI Forever v0.5.0

Not released yet. An unofficial first test build. **It has not been played in the game**, and only its reading of monsters has run on the v0.5.0 test server.

### What is in it

- A **Tactician** tab that reads the monster your squad fights and offers lines for this one fight, each with its reason. **Off**, **Suggest** or **Automatic**.
- A look at a monster before a fight.
- **Good to know** tips, **Last fight** and **Corrections**.
- **Talk:** New mates answer your own party lines with written lines, no AI.
- **Conversations:** the chat this game receives, in one list.

### Fixed during the build

- A weakness decides only between spells that do about the same. Skillchains count how hard the weapon skills hit. Slow and Paralyze are left out on monsters weaker than your squad.
- A mate who fights another monster gets no line, and a line you switch off stays off.
- If something goes wrong, the tab says so and takes its lines back.
- When Talk stops by itself, squad chat stays off until you turn it on.
- With a bot player in your party or alliance, a mate answers only a line that names that mate, and two mates never use the same words.
- **Not now** puts the lines away, and **Show them** brings them back.
- A line to the server that could not be sent is sent again.

### Known limits

- The GambitsRevamped of that time did not take the lines: the tab said "Advice only".
- Only New mates get lines and Talk answers.
- Food, medicine and where to stand show only as tips in words. Rolls get no line and no tip.
- Samurai and Thief get the best chain as a tip and no line. Magic bursts stay as they are.
- What does the most is reckoned from the server's files, not measured in a fight.
