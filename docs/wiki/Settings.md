# Settings

TantaTac has no settings page of its own. These are all its choices.

| On screen | Where | Choices | Start value | Saved |
|---|---|---|---|---|
| **Mode** | Tactician tab | Off, Suggest, Automatic | Suggest | for each character |
| **Gambit lines** | What the Tactician does | Off, Suggest, Automatic | Suggest | for each character |
| **Advice**, **Party help**, **Guidance** | What the Tactician does | on or off | on | for each character |
| **Call-outs** | What the Tactician does | on or off | off | for each character |
| **Fight advice** | Features | on or off: the same switch as **Mode**. On again: **Mode** and **Gambit lines** as you left them; on Automatic the lines then go in again by themselves | on | for each character |
| **Not for ...** (right button on a line) | For this fight | adds a correction | none | for each character, at most 200 |
| **Party and skillchains**, **Callouts**, **Gambit preview** | Features | on or off | off | for each character |
| **People around you answer** | Talk | on or off | off | for each character |
| **When no written line fits** | Talk | Written lines, Ollama on this PC | Written lines | for each character |
| **Talk** (switch) | Talk | on or off | off | no: off after every login |
| **Your mates speak up** | Talk | on or off | off | for each character. It works only while Talk is on |
| **Show conversations** | Conversations | on or off | off | for each character |
| **Show** | Conversations | All, Party, Say, Shout and yell, Tell, Linkshell, NPC | All | no |

The lines you leave out in the preview hold for one report, those you leave out under **For this fight** for that monster. Corrections can be deleted under **Corrections**.

What is saved stands in `tantatac.lua` in your character's folder under `Ashita\config\addons\TantaSuite`. It is a plain file you can read and copy. While Talk is on, the same file also notes that Talk switched squad chat off, so that it can be turned on again after a crash.

TantaTac writes nothing into your GambitsRevamped lists or your character's save by itself. One thing is changed by your click: **Talk** on switches XI Forever's own squad chat off. When Talk ends, in whatever way, it is switched on again. XI Forever keeps that switch with your character.

Theme, size and motion are TantaSuite's, behind the settings icon of the window.
