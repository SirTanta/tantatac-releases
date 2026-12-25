# Known issues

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

## Not tried in the game yet

- The clicks on **Use these**, **Take them out** and **Automatic**. On a test server, without the game window, the lines went into GambitsRevamped and out again. Whether a line changes what a mate would have cast anyway is not proven there.
- People around you, and a model through Ollama.
- Squad chat that comes back by itself when you unload the add-on, log out or after a crash. If your mates stay quiet, type `!squad chat on`.
- How well the advice fits real fights.
- A logout you did not ask for, such as a lost connection. Squad chat should come back at your next login.
- The marks of an auto-translate phrase around weapon skills in the chat log.

## Good to know

- Where to go next covers parties of about level 10 to 75. It does not know whether you can get in, or how to get there.
- A next step of a mission or quest is told only where the server's own script says it for certain. Else it says "not known".
- A line you switched off in GambitsRevamped stays off for that same monster while it lives.
- Weapon skills that hang on a relic weapon, and bonuses of a full set of gear, are not known to it.

## Report a problem

Found a problem? Open an issue: https://github.com/SirTanta/tantasuite-releases/issues (not public yet)

Say that it is about Tactician, which version you have, what you did and what happened. If there is one, add the file `Ashita\config\addons\TantaSuite\errors.log`. Look through it first: it can have names of characters in it. Never post a key or a password.
