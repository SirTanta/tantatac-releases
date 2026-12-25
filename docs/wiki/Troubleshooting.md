# Troubleshooting

The messages below are taken from the add-on. I have seen almost none of them in the game yet. Three dots mean that more words stand there on screen.

## The Tactician

| Message | What it means, and what to do |
|---|---|
| No confirmed target. Select a living monster. | You target nothing, or something the game client does not confirm as alive. |
| Waiting for a matching squad fight. | Your squad does not fight the monster you target. The glass reads it all the same. |
| Your squad fights another monster. ... | Target the monster your squad fights to see its advice. |
| Lines of ours are in for the monster your squad fights ... | They do not hang on your target. **Take them out** takes them out. |
| Automatic puts no line in: Gambits is not loaded ... | Load Gambits, version 0.2.5 or newer. |
| Automatic puts no line in: this Gambits cannot take lines yet ... | Your Gambits is older than 0.2.5. Install the newer TantaSuite package, or read the lines and set up your mates yourself. |
| Advice only: ... | The same, on **Suggest**. **Gambit preview** under **Features** shows the lines. |
| Gambit lines are off. ... / Lines off | Choose **Suggest** or **Automatic** at **Mode**. |
| Nothing that reads a monster is on ... | Switch something on under **What the Tactician does**. |
| No monster under your cursor. | Target a monster, then press the glass. |
| No answer from the server. Try again. | Nothing came within 10 seconds. |
| The report did not arrive whole ... | Nothing of it is used, and the lines of this add-on are out. Press the glass to read it again. |
| The fight is over (...). Your lists are as they were. | The reason stands in the brackets. |
| Gambits runs none of your mates yet. Pick one there. | Choose in Gambits which mates it runs. |
| No line is chosen. Press one to choose it. | Every line is left out. |
| This changes what a line of yours does, so you decide ... | In Automatic, a line that passes over one of yours waits for your press. |
| Gambits is slow to answer. It is asked again. | Nothing is wrong. It waits for its turn on the line to the server. |
| Gambits did not take them ... / Gambits did not answer ... | It tries again by itself, or press **Use these** again. |
| Gambits did not take them out: ... | Nothing to do: it is told again until it goes, and at the latest they end by themselves in 20 seconds. |
| The list of corrections is full. Delete one first. | 200 is the most. |
| No verified weaknesses reported. | The monster's numbers could not be read, or it has none. |
| What it is weak to is not shown: ... | You switched **Advice** and **Gambit lines** off under **What the Tactician does**. |
| No skillchain reported. / No suggestions to preview. / No eligible squad mates. | There is nothing to propose for this monster and these mates. |
| Feature settings unavailable. No changes saved. | The settings file could not be read, or a newer TantaTac wrote it. It is left as it is. |
| Could not save. The switch is unchanged. | The settings file could not be written. |
| The switch did not reach the server: ... | It is sent again by itself. |
| Something went wrong while reading the monster. The Tactician is off until you switch it on again. | Choose **Mode** again. If it comes back, note the monster's name. |
| This part did not load. Install TantaTac again. | Run the setup and open **More actions**, **Repair**. |
| Not saved: ... It holds until you log out. | The settings file could not be written. |
| Your Tactician settings could not be read ... | The Tactician is Off and your corrections are missing. The unreadable file is not written over by the Tactician. |

## Talk

| Message | What it means, and what to do |
|---|---|
| Checking ... | Talk is reading or switching squad chat. It gives up after about 10 seconds. |
| Could not confirm squad chat. Press Talk to check again. | The server did not answer, squad chat could not be read, or the switch did not arrive. Talk stays off. The next press only checks; press **Talk** once more to switch it on. |
| Talk stays off: the settings file could not be written ... | Talk notes there that it switches squad chat off, so it did not begin. Squad chat is as it was. Check the disk and the file, then press **Talk** again. |
| This part did not load. Install TantaTac again. | The Talk part is missing or damaged on the server side. Install TantaTac again and start the game anew. |
| Talk stopped: ... | Talk ended by itself, for the reason that stands there. Press **Talk** to switch it on again. |
| Talk off. Squad chat was off at the last check. | Talk gave squad chat back once, and it is off since. Press **Turn squad chat on** if you want it. |
| Talk off. Squad chat was given back and is off since. Your own choice? Then leave it. | Talk gave squad chat back when it was unloaded, and it reads as off now. Your own choice? Then leave it. Else press **Check squad chat**. |
| Could not clear the saved squad chat note. It may return after reload. | The settings file could not be written. Squad chat itself is fine. |
| No word from the server about "Your mates speak up". | Press the row again. With Talk off nobody speaks up. |
| Nobody has answered yet. | There is no answer to show yet. |

**My mates stay quiet after a crash or a log out.** Squad chat may still be off. Log in with TantaTac loaded: some seconds later it is on again. Without TantaTac, type `!squad chat on`.

**Talk went off by itself.** Squad chat was switched on again, or three lines in a row could not be said. The page says which, and the server log may say more.

**Nobody answers a line.** Talk answers only greetings, thanks and questions like those listed under **Your mates answer**. It keeps quiet for anything that may be an order or a request, for questions about you, the monster or another player, and for words it does not know. With a bot player in your party, begin with your mate's name.

**"I cannot tell right now."** The game did not give that number at that moment. They do not guess.

## Conversations

| Message | What it means |
|---|---|
| Off. Switch it on to see what is said around you ... | Turn on **Show conversations**. |
| Nothing heard since you switched this on or logged in. ... | Nothing was said since then. |
| Nothing of this kind. ... | There are lines, but none that the filter shows. Choose **All**. |

## The add-on does not show

Check that **TantaSuite_Core** and **TantaSuite_TantaTac** are ticked under **OPTIONS**, **Addons** in the launcher, and that you pressed **Load** at TantaTac. If **Safe mode is on.** stands on **+ Add-ons**, press **Load my list**.
