`grw.py --help` lists every command, and `grw.py <command> --help` lists its flags. Commands print one JSON object.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | It worked, or the answer is yes. |
| 2 | A gate refused, or an argument is missing. The JSON or usage text says why. |

`grw.py session check` exits 0 either way. Read `may_stop` in its output.

## The commands

| Group | Commands |
|---|---|
| Set up | `init`, `doctor` |
| The ledger | `add`, `set`, `list`, `drop` |
| Choosing | `rank`, `next`, `plan`, `queue`, `discover` |
| Working | `claim`, `checkpoint`, `analyse`, `redo`, `done` |
| Handing over | `wait-human`, `wait-machine`, `sync`, `relay`, `resolve` |
| Review media | `derived`, `look` |
| Rules | `guard`, `lint-text` |
| Session | `session start`, `session check`, `session pause`, `session end` |
| Reporting | `metrics` |

## Add an item

`--lane`, `--source` and `--value` are required. `--source` must point at the file, finding or observation that shows the need, which keeps invented busywork out.

```text
$ grw.py add "Finish the ending" --lane bugs --value 5 --human-min 30 --road core --source "design.md: no ending"
```

The answer holds an id, which changes per run, and the item's class:

```text
 "class": "worth-the-ask"
```

## Ask whether something is allowed

```text
$ grw.py guard merge
{
 "ok": true,
 "allowed": true,
 "why": "allow: after checks pass"
}
```

The answer comes from the profile's `guards`. Outward-facing actions are refused whatever the profile says; see [Errors and edge cases](Errors-and-Edge-Cases).
