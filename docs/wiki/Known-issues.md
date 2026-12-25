# Known issues

- Only for XI Forever Offline v0.5.0.
- The lines need Gambits 0.2.5 or newer. Without it you get advice only, and the tab says so.
- Only **New** mates get lines and Talk answers.
- Rolls get no line and no tip. Food, medicine and where to stand are tips in words.
- Samurai and Thief get the best skillchain as a tip or a call-out, not as a line.
- What does the most is worked out from the server's files. It was not measured in a fight.
- A line of your own that would waste a spell, and a better Threnody for a Bard, are only named. Gambits does not take such lines yet.
- No online chat service can be connected. A model on your own PC can be used through Ollama. That was tried against a pretend Ollama only, and a model can be wrong.
- After a crash or a logout with Talk on, XI Forever's squad chat stays off until your next login with TantaTac loaded.
- If squad chat is still off after TantaTac was unloaded, nothing is switched by itself. The first page says it, with **Turn squad chat on** and **Leave it off**.

## Not tried in the game yet

- The clicks on **Use these**, **Take them out** and **Automatic**. On a test server, without the game window, the lines went into Gambits and out again. Whether a line changes what a mate would have cast anyway is not proven there.
- People around you, and a model through Ollama.
- Squad chat that comes back by itself when you unload the add-on, log out or after a crash. If your mates stay quiet, type `!squad chat on`.
- How well the advice fits real fights.
- A logout you did not ask for, such as a lost connection. The first page should then say that squad chat is off, with a button that turns it on.
- The marks of an auto-translate phrase around weapon skills in the chat log.

## Good to know

- Where to go next covers parties of about level 10 to 75. It does not know whether you can get in, or how to get there.
- A next step of a mission or quest is told only where the server's own script says it for certain. Else it says "not known".
- A line you switched off in Gambits stays off for that same monster while it lives.
- Weapon skills that hang on a relic weapon, and bonuses of a full set of gear, are not known to it.

## Report a problem

Found a problem? Open an issue: https://github.com/SirTanta/tantatac-releases/issues

Say which version you have, what you did and what happened. If there is one, add the file `Ashita\config\addons\TantaSuite\errors.log`. Look through it first: it can have names of characters in it. Never post a key or a password.
