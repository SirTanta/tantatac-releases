# Tactician (TantaTac): licence and credits

TantaTac 0.2.14, TantaSuite edition. Author: SirTanta.

## Licence

TantaTac is free software under the **GNU General Public License, version 3 (GPL-3.0)**. It comes without any warranty. The full text is in [LICENSE](LICENSE).

**The source code.** The source code of this release is in the file `TantaSuite-0.1.7-source.zip`, beside the download on the [release page of TantaSuite](https://github.com/SirTanta/tantasuite-releases/releases) (not public yet). It is under the GPL-3.0, like the release itself. TantaTac is written in Lua, and nothing of it is compiled. You may read, change and share it.

## Credits, as they stand in the NOTICE file of the package

```text
TantaTac: notice and credits

TantaTac 0.2.14. Author: SirTanta. TantaSuite edition.
Copyright (c) 2026 SirTanta and the authors named below.

TantaTac is free software under the GNU General Public License, version 3 (GPL-3.0). The full text is in LICENSE.

WHERE IT COMES FROM

From GambitsRevamped by SirTanta (GPL-3.0), as it stood on 2026-12-22 (the build for 0.2.0):

  Our file                                  Their file                  What was taken, and what changed
  server/tantatac/tactics/foes.lua          gown_mobdata.lua            the lines of species and templates, without areas, general magic
                                                                        damage, resistance mods and the immunity mob mod
  server/tantatac/tactics/chains.lua        gown_sc_data.lua,           weapon skills, their properties and the pairs that form a
                                            gown_ws_data.lua            skillchain, put into one table
  server/tantatac/tactics/facts.lua         gown_mobinfo.lua            how a monster is looked up in the table, and the columns. New: the
                                                                        living monster is read first, ranks instead of damage taken
  server/tantatac/tactics/plan.lua          gown_sc.lua                 P.form is SC.form, unchanged in what it does; the names of
                                                                        weapon skills are made readable as gown_wspick.lua does it
  server/tantatac/tactics/rules.lua         gown_wspick.lua             the list of weapon skills that are not there for damage
  client/tantatac/chatpkt.lua               gr_transport.lua            plain(): colour codes, time stamp and controls out of a line, and
                                                                        the modes of player chat. New: auto-translate blocks dropped.
                                                                        plain() began in transport.lua of Gambits, XI Forever
                                                                        Offline's own add-on

From XI Forever Offline v0.5.0 by the XI Forever dev team (GPL-3.0), which stands on Phoenix and LandSandBoat (both GPL-3.0).
None of their files is changed or included. Out of them come facts, made into tables by a tool or copied by hand:

  server/tantatac/tactics/foes.lua          data/ecosystems.yaml, data/zones/*/mobs.yaml: ranks and immunities
  server/tantatac/tactics/chains.lua        data/weapon_skills.yaml, and the pairs of the engine (battleutils.cpp);
                                            modules/custom/lua/squad_ws_data.lua: hits, factor and stat shares of each weapon skill
  server/tantatac/tactics/moves.lua         data/ecosystems.yaml, data/mob_skill_lists.yaml, data/mob_skills.yaml, and which effects
                                            the files in scripts/actions/mobskills name
  server/tantatac/tactics/rules.lua         scripts/combat/skillchain.lua: the worth of a level and of a rank;
                                            scripts/globals/spells/damage_spell.lua: the strength of the spells;
                                            scripts/combat/basic/magic_hit_rate.lua: what comes through at each rank
  server/tantatac/tactics/plan.lua          scripts/combat/skillchain.lua: which element of a skillchain counts;
                                            modules/custom/v2/wsrank.lua (W.estimate): P.blow is the same sum, written anew, with the kind
                                            of weapon added
  server/tantatac/tactics/camps.lua         modules/custom/lua/bots_camps_data.lua: the levelling camps, their levels, spots and dangers, shortened;
                                            sql/zone_settings.sql: names of areas; scripts/globals/teleports/survival_guide_map.lua.
                                            Which camps there are goes back to levelling guides and camp lists that players wrote; their file
                                            (modules/custom/tools/bots_camps_guides.py) does not name them. Thank you to whoever wrote one
  server/tantatac/tactics/skills.lua        data/weapon_skills.yaml with modules/era/data/weapon_skills.yaml: who can use which weapon skill
  server/tantatac/tactics/where.lua         modules/custom/lua/bots_hunt.lua (H.partyLevels, levelRange, GUARD_CAP, LOW_CAP) and
                                            modules/custom/lua/bots_camps.lua (what fits, what is safe, the weights): the same rule, written
                                            anew and small. Changed: sorted instead of drawn by chance, camps in use are not looked for
  server/tantatac/tactics/stories.lua       scripts/missions, scripts/quests, scripts/globals/missions.lua, scripts/globals/quests.lua: names of missions and quests
                                            and which script is whose; sql/zone_settings.sql: names of areas
  server/tantatac/tactics/story.lua         scripts/globals/interaction (container, mission, quest, interaction_lookup) and npc_util.lua: how a script
                                            is built and asked, written anew and small, without anything that acts. The scripts
                                            themselves are read from the server's folder; none of them is in this package
  server/tantatac/tactics/people.lua        modules/custom/lua/bots.lua (requestCanCast), by way of atLevel in TantaSuite's core: is a spell
                                            of his level
  server/tantatac/talk/know.lua             modules/custom/lua/bots.lua, bots_chat.lua (B.onParty) and alliance_calls.lua: when a player NPC answers
                                            a party line. The same rule, written anew, so that two do not answer
  server/tantatac/tactics/facts.lua         modules/custom/v2/wsrank.lua (W.body): F.body reads the same numbers of a mate, written anew

Copied from XI Forever's own code (GPL-3.0, credit kept in the file):

  server/tantatac/talk/read.lua             modules/custom/v2/words.lua: the word sets LEAD, TAIL, GROUP and the keys of ORDERS, and
                                            the small function that makes a set of words. Added: more order words, the questions
  server/tantatac/talk/read.lua             modules/custom/lua/squad_requests_data.lua: every word and phrase of FAMILIES and
                                            every key of BUNDLES, as one list (REQUEST); squad_requests.lua R.tokens: how a line
                                            is cut into words. Changed: used only to keep Talk silent; the tier-digit shorthand
                                            rule follows the idea of v2/words.lua W.expand, written small
  server/tantatac/talk/know.lua             custom/lua/squad.lua (its diag line), gambit_status.lua and bots.lua: which calls give a mate's TP,
                                            effects, target and rest. Facts only, no code
  server/tantatac/talk/things.lua           data/zones/*/npcs.yaml: names only, picked by tools/make_things.py
  server/tantatac/talk/near.lua             custom/lua/crowds.lua and crowds_chat.lua: how an adventurer in town is told and says a line. Facts only
  client/tantatac/ollama.lua                crowds/crowd_chat_ai.py and squad-chat/squad_chat.py: which models think. Facts only, no code
  client/tantatac/chatpkt.lua               cpp/bots.cpp (reading of packet 0x0B5): where kind and text stand. Facts only, no code

The weapon skill, spell and monster names belong to the game.

Our own, nothing copied: init.lua and version.lua of the server side, tactics.lua, words.lua, report.lua, pages.lua, talk/talk.lua,
talk/know.lua, talk/say.lua, talk/near.lua, and of client/ all but chatpkt.lua (talk_model.lua, talk_page.lua, talk_ask.lua, near_model.lua,
ollama.lua, links.lua, convo.lua,
convo_page.lua, tools_model.lua and tools_page.lua included).

Ashita, by atom0s and the Ashita team, runs the add-on. Nothing of it is in this package.

No artwork, sound or game file of XI Forever or of the game is shipped. Final Fantasy XI belongs to Square Enix; this is an
unofficial fan project.
```

## Not included

No artwork, sound or game file of Final Fantasy XI is included. Final Fantasy XI belongs to Square Enix. This is an unofficial fan project. The XI Forever team did not make it and does not support it.
