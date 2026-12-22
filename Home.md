# grindwright

grindwright keeps an indie game moving the way a grinding solo dev would. A ledger and a selector rank work across lanes, value first. Work that needs no person gets done. Questions go on a decision page, and the agent moves to another lane instead of waiting.

It is not a promise of a finished game. There has been no live pilot on a real game yet, and whether a game is fun stays a person's call.

Install in Claude Code:

<!-- snippets: skip (install lines are not run by the verify script) -->
```sh
/plugin marketplace add m4bwav/grindwright
/plugin install grindwright@grindwright
```

Then say "grind on my game" in the game's folder.

A quick look at the selector: a value 5 item that costs a person 30 minutes still beats a value 2 item that costs nothing.

```text
   "title": "Finish the ending",
   "lane": "bugs",
   "score": 18.75,
```

```text
   "title": "Rename a menu label",
   "lane": "bugs",
   "score": 4.6,
```

Current version: 0.19.7.

## Pages

- [Getting started](Getting-Started): set up a game's state folder.
- [Commands](Commands): what the scripts print and how they refuse.
- [Command list](Command-List): every command of `grw.py` 0.32.0 with its options, from the tool's own help.
- [How work is ranked](How-Work-Is-Ranked): the score, the caps and what defers an item.
- [Errors and edge cases](Errors-and-Edge-Cases): each refusal, with its message.
- [Running unattended](Running-Unattended): the bounded driver and what is unproven.
- [Versions and upgrading](Versions-and-Upgrading): releases.
- [FAQ](FAQ): short answers.
- [Development](Development): tests, evals and releases.

## Works with

Which other plugins pair with this one, and what each pair gives you: [Works with](Works-With).
