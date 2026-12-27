# mod-tofu-quest-shelf

The quest log holds 25 quests, the most the game client allows. This module adds a shelf that holds the rest with their progress.

<!-- screenshot: The Quest Shelf panel beside the quest log (docs/mod-tofu-quest-shelf.png) -->

- `.shelf add`, `take`, `swap`, and `drop` move quests between the log and the shelf.
- Shelved quests earn no credit until taken back.
- With a full log, accepting a quest shelves a completed one first, else the oldest.
- After a turn-in, shelved quests refill free slots.

## Install

Clone into `modules/` of your AzerothCore source, re-run CMake, and rebuild. Copy `conf/mod_tofu_quest_shelf.conf.dist` to `mod_tofu_quest_shelf.conf` and set `TofuQuestShelf.Enable = 1`.

Requires core patch 0005 (quest log full hook) with `Tofu.Quests.LogFullHook = 1` in `worldserver.conf`, and the client addon in `addon/TofuQuestShelf`.

MIT License. Part of [Tofu Worldview](https://github.com/Tofu-Worldview-AzerothCore).
