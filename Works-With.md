# Works with

grindwright decides what to work on next and keeps going. It doesn't make art, sound or code itself. It sends each piece of work to the plugin that owns that lane, and sends each question to askwright.

## askwright

**Handoff.** Questions only a person can answer go into an [askwright](https://github.com/m4bwav/askwright) set. The ledger item is marked waiting, with the set id. grindwright then picks the next most valuable item in another lane. Each session starts by reading the answered sets and closing their items. The status page lists every set still open.

**Status page links and who is running.** `grw.py --state X status --serve` shows a Who is running card: every agent session in the project when askwright is installed (its `agents.py`, including sessions that claimed nothing and open chainwright claims), otherwise the ledger's running claims alone. The page links back to the askwright project page and, since 0.19.0, to the steerwright project page, each only when that plugin knows the project and askwright's hub answers. Askwright also mounts this page at `/grind/<slug>/` on its hub.

**Example.** A run on a film project needs a decision on the ending and an approval for a trailer cut. Both go on one page. Meanwhile grindwright renders sound effects and fixes subtitle timing. When you answer, the next session finishes the ending.

**Use both when** you want the project to keep moving while you're away. Without askwright, grindwright can only leave questions in chat or in the HANDOFF file.

## Lane plugins

| Lane | Plugin |
|---|---|
| animation | [pixelwright](https://github.com/m4bwav/pixelwright) |
| art | [artwright](https://github.com/m4bwav/artwright) |
| sound | [sfxwright](https://github.com/m4bwav/sfxwright) or [musicwright](https://github.com/m4bwav/musicwright) |
| music | [musicwright](https://github.com/m4bwav/musicwright) |
| voice | [voicewright](https://github.com/m4bwav/voicewright) |
| video, edit | [cinewright](https://github.com/m4bwav/cinewright) |
| model | [polywright](https://github.com/m4bwav/polywright) |
| balance | [ludowright](https://github.com/m4bwav/ludowright) |
| feel | [game-juice](https://github.com/m4bwav/game-juice) |
| writing | [editwright](https://github.com/m4bwav/editwright) |

**Handoff.** The selector counts a lane as workable only when its plugin is installed. Ledger items in a lane carry the brief, and the session runs that plugin's skill on it. Lessons about a plugin go back to that plugin's own learnings file, so the plugin improves too.

**Use both when** a project has work in that lane. Every plugin you install opens up another lane grindwright can work without you.

## tokenwright

**Handoff.** Long grinds run many sessions in a row. [tokenwright](https://github.com/m4bwav/tokenwright) keeps the skills each session loads small and shows where the context goes.

**Use both when** a grind runs unattended for hours and the cost per session matters.
