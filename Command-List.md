<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `grw.py` 0.32.0, printed from the tool's own help.

| command | what it does |
|---|---|
| [`init`](#init) | scaffold a state folder |
| [`add`](#add) | add a work item; --source says where the need came from |
| [`set`](#set) | change fields: key=value |
| [`show`](#show) |  |
| [`list`](#list) |  |
| [`rank`](#rank) | rank everything and say why |
| [`next`](#next) | the one thing to do next |
| [`plan`](#plan) | read-only dry run in markdown |
| [`doctor`](#doctor) | which plugins and machines exist, which lanes that closes |
| [`claim`](#claim) | start an item |
| [`handoff`](#handoff) | hand an item to another grindwrighter or anyone: push, note, release, mark |
| [`checkpoint`](#checkpoint) | save progress on an item |
| [`analyse`](#analyse) | decide a worst-class item: keep, cut or shave |
| [`derived`](#derived) | declare a review artifact and what it is built from |
| [`look`](#look) | record that you looked at a built artifact |
| [`wait-human`](#wait-human) | hand to a person; runs the gates |
| [`wait-machine`](#wait-machine) | a detached render is running |
| [`sync`](#sync) | pull in answers, finished renders, expired leases |
| [`relay`](#relay) | record feedback that came by another route |
| [`resolve`](#resolve) | record what the answers became |
| [`redo`](#redo) | a pass failed; escalates after the profile's limit |
| [`done`](#done) | finish an item; evidence is required |
| [`hold`](#hold) | a draft is made but the person's review queue is full |
| [`log`](#log) | record finished work in one call |
| [`reject`](#reject) | a finding was looked at and is not worth an item |
| [`pr-lesson`](#pr-lesson) | triage a merged PR for lessons; no id lists the ones due |
| [`drop`](#drop) |  |
| [`board`](#board) | who works where, notes, decisions waited on |
| [`note`](#note) | tell the other sessions something |
| [`remote`](#remote) | list claims held on the repository host by every computer |
| [`issue-sync`](#issue-sync) | pull GitHub issues into the ledger |
| [`issue-acceptance`](#issue-acceptance) | label open issues whose PRs all merged for a person's acceptance check; never closes |
| [`issue-tested`](#issue-tested) | an acceptance test ran: passed adds the tested label; --failed comments; --blocked tries later |
| [`pr-sync`](#pr-sync) | owner comments on open agent PRs become items to address |
| [`issue-accept`](#issue-accept) | triage says an agent can fix it: make it normal work |
| [`issue-reply`](#issue-reply) | comment, as an agent, why it cannot be worked on |
| [`issue-question`](#issue-question) | ask a question on an issue before building it; approval stays |
| [`issue-ask`](#issue-ask) | ask a named person to green light an issue |
| [`issue-pr`](#issue-pr) | open the PR for review and link it with the issue |
| [`pr-shots`](#pr-shots) | write or replace an open PR's Screenshots section, checked against its branch |
| [`issue-verify`](#issue-verify) | replace a PR's verification steps after the change moved; edits the issue comment and PR body in place |
| [`pr-verify`](#pr-verify) | write or replace the verification steps of a PR that has no issue, in the PR body |
| [`issue-close`](#issue-close) | the last agent PR merged and the issue is wholly done: comment and close it |
| [`issue-finalize`](#issue-finalize) | the last agent PR merged but parts are left: ask the owner for final direction |
| [`pr-images`](#pr-images) | image links in an agent PR's body and comments that no longer load; --fix relinks them |
| [`pr-series`](#pr-series) | call out open PRs as one series in every part: label and the same parts table |
| [`pr-overlap`](#pr-overlap) | open PRs or branches already covering this work; run before starting and before issue-pr |
| [`ticket`](#ticket) | file a bug or feature; refuses duplicates |
| [`todo-sync`](#todo-sync) | update the todo file from its tickets' issues |
| [`scan`](#scan) | open lines of the task list or todo file, read-only |
| [`skip`](#skip) | a scanned line is done or stale |
| [`status`](#status) | live run status; --serve for a self-refreshing local page |
| [`product-scan`](#product-scan) | products and websites: list test gaps, outdated or vulnerable npm packages, deprecations, feature prompts |
| [`product-due`](#product-due) | which product tracks are due by the profile's product.every\_days |
| [`queue`](#queue) | what each person has open, and proposed questions |
| [`guard`](#guard) | may I? merge, touch\_main, stack\_on\_pending, touch, post, publish, deploy... |
| [`pr-brief`](#pr-brief) | breakdown of a branch's changes and how much its risk asks the PR to explain |
| [`lint-text`](#lint-text) | check PR or commit text against the project's text bans |
| [`track`](#track) | record an animation's start/end images; check which animations are stale |
| [`approve`](#approve) | record the owner's approval of files (sha256 into approved.lock) |
| [`approved`](#approved) | list approved files; --check exits 1 on changed or unapproved files |
| [`new-work`](#new-work) | off: only answer what owners raised; on: normal selection; show |
| [`discover`](#discover) | read-only signals of unfinished work |
| [`wait-answers`](#wait-answers) | before stopping on human decisions alone, wait for their askwright answers |
| [`surveyed`](#surveyed) | record that a road milestone was surveyed this window |
| [`metrics`](#metrics) | questions per accepted item, redos, empty sessions |
| [`session`](#session) | start, check (may I stop?), pause, end |

## Options for every command

```text
usage: grw.py [-h] [--version] [--state STATE] [--session SESSION] [--pretty | --no-pretty]
              {init,add,set,show,list,rank,next,plan,doctor,claim,handoff,checkpoint,analyse,derived,look,wait-human,wait-machine,sync,relay,resolve,redo,done,hold,log,reject,pr-lesson,drop,board,note,remote,issue-sync,issue-acceptance,issue-tested,pr-sync,issue-accept,issue-reply,issue-question,issue-ask,issue-pr,pr-shots,issue-verify,pr-verify,issue-close,issue-finalize,pr-images,pr-series,pr-overlap,ticket,todo-sync,scan,skip,status,product-scan,product-due,queue,guard,pr-brief,lint-text,track,approve,approved,new-work,discover,wait-answers,surveyed,metrics,session} ...

grindwright: the work ledger and selector for grinding on an indie game or a long creative project
(film, video, story).

positional arguments:
  {init,add,set,show,list,rank,next,plan,doctor,claim,handoff,checkpoint,analyse,derived,look,wait-human,wait-machine,sync,relay,resolve,redo,done,hold,log,reject,pr-lesson,drop,board,note,remote,issue-sync,issue-acceptance,issue-tested,pr-sync,issue-accept,issue-reply,issue-question,issue-ask,issue-pr,pr-shots,issue-verify,pr-verify,issue-close,issue-finalize,pr-images,pr-series,pr-overlap,ticket,todo-sync,scan,skip,status,product-scan,product-due,queue,guard,pr-brief,lint-text,track,approve,approved,new-work,discover,wait-answers,surveyed,metrics,session}
    init                scaffold a state folder
    add                 add a work item; --source says where the need came from
    set                 change fields: key=value
    show
    list
    rank                rank everything and say why
    next                the one thing to do next
    plan                read-only dry run in markdown
    doctor              which plugins and machines exist, which lanes that closes
    claim               start an item
    handoff             hand an item to another grindwrighter or anyone: push, note, release, mark
    checkpoint          save progress on an item
    analyse             decide a worst-class item: keep, cut or shave
    derived             declare a review artifact and what it is built from
    look                record that you looked at a built artifact
    wait-human          hand to a person; runs the gates
    wait-machine        a detached render is running
    sync                pull in answers, finished renders, expired leases
    relay               record feedback that came by another route
    resolve             record what the answers became
    redo                a pass failed; escalates after the profile's limit
    done                finish an item; evidence is required
    hold                a draft is made but the person's review queue is full
    log                 record finished work in one call
    reject              a finding was looked at and is not worth an item
    pr-lesson           triage a merged PR for lessons; no id lists the ones due
    drop
    board               who works where, notes, decisions waited on
    note                tell the other sessions something
    remote              list claims held on the repository host by every computer
    issue-sync          pull GitHub issues into the ledger
    issue-acceptance    label open issues whose PRs all merged for a person's acceptance check;
                        never closes
    issue-tested        an acceptance test ran: passed adds the tested label; --failed comments;
                        --blocked tries later
    pr-sync             owner comments on open agent PRs become items to address
    issue-accept        triage says an agent can fix it: make it normal work
    issue-reply         comment, as an agent, why it cannot be worked on
    issue-question      ask a question on an issue before building it; approval stays
    issue-ask           ask a named person to green light an issue
    issue-pr            open the PR for review and link it with the issue
    pr-shots            write or replace an open PR's Screenshots section, checked against its
                        branch
    issue-verify        replace a PR's verification steps after the change moved; edits the issue
                        comment and PR body in place
    pr-verify           write or replace the verification steps of a PR that has no issue, in the
                        PR body
    issue-close         the last agent PR merged and the issue is wholly done: comment and close
                        it
    issue-finalize      the last agent PR merged but parts are left: ask the owner for final
                        direction
    pr-images           image links in an agent PR's body and comments that no longer load; --fix
                        relinks them
    pr-series           call out open PRs as one series in every part: label and the same parts
                        table
    pr-overlap          open PRs or branches already covering this work; run before starting and
                        before issue-pr
    ticket              file a bug or feature; refuses duplicates
    todo-sync           update the todo file from its tickets' issues
    scan                open lines of the task list or todo file, read-only
    skip                a scanned line is done or stale
    status              live run status; --serve for a self-refreshing local page
    product-scan        products and websites: list test gaps, outdated or vulnerable npm
                        packages, deprecations, feature prompts
    product-due         which product tracks are due by the profile's product.every_days
    queue               what each person has open, and proposed questions
    guard               may I? merge, touch_main, stack_on_pending, touch, post, publish,
                        deploy...
    pr-brief            breakdown of a branch's changes and how much its risk asks the PR to
                        explain
    lint-text           check PR or commit text against the project's text bans
    track               record an animation's start/end images; check which animations are stale
    approve             record the owner's approval of files (sha256 into approved.lock)
    approved            list approved files; --check exits 1 on changed or unapproved files
    new-work            off: only answer what owners raised; on: normal selection; show
    discover            read-only signals of unfinished work
    wait-answers        before stopping on human decisions alone, wait for their askwright answers
    surveyed            record that a road milestone was surveyed this window
    metrics             questions per accepted item, redos, empty sessions
    session             start, check (may I stop?), pause, end

options:
  -h, --help            show this help message and exit
  --version             show program's version number and exit
  --state STATE         state folder
  --session SESSION     this session's name when several share the state
  --pretty, --no-pretty
                        indent the JSON for a person; the default is one line, which costs an
                        agent fewer tokens, unless the profile sets "pretty": true
```

## init

Scaffold a state folder

<details><summary>Usage and options</summary>

```text
usage: grw.py init [-h] --project PROJECT [--repo REPO] [--force]

options:
  -h, --help         show this help message and exit
  --project PROJECT
  --repo REPO
  --force
```

</details>

## add

Add a work item; --source says where the need came from

<details><summary>Usage and options</summary>

```text
usage: grw.py add [-h] --lane LANE --source SOURCE --value {1,2,3,4,5} [--human-min HUMAN_MIN]
                  [--cost {S,M,L}] [--confidence {low,medium,high}] [--priority {0,1,2,3}]
                  [--goal GOAL] [--road ROAD] [--person PERSON] [--host HOST]
                  [--blocked-by BLOCKED_BY] [--owner-note] [--repair-of REPAIR_OF] [--area AREA]
                  [--appetite APPETITE] [--problem PROBLEM] [--not-duplicate NOT_DUPLICATE]
                  [--question QUESTION] [--guess GUESS] [--signal SIGNAL] [--from FROM_REF]
                  title

positional arguments:
  title

options:
  -h, --help            show this help message and exit
  --lane LANE
  --source SOURCE       file, finding or observation that shows the need
  --value {1,2,3,4,5}   how far it moves the project to finished and polished
  --human-min HUMAN_MIN
                        minutes of a person's attention it will take
  --cost {S,M,L}
  --confidence {low,medium,high}
                        how sure the value is
  --priority {0,1,2,3}  0 urgent .. 3 low; omitted means normal (2)
  --goal GOAL
  --road ROAD
  --person PERSON
  --host HOST           machine tag it needs, such as gpu
  --blocked-by BLOCKED_BY
  --owner-note          the owner asked for this directly; ranks first
  --repair-of REPAIR_OF
                        open agent PR number this repairs (failing checks); owner-driven while new
                        work is off
  --area AREA           path or resource:name it works in
  --appetite APPETITE   sessions this is worth, set before designing it; a failed pass past it
                        reshapes, never extends
  --problem PROBLEM     the moment the current way breaks, not a feature name
  --not-duplicate NOT_DUPLICATE
                        it resembles an open item, and why it is different
  --question QUESTION
  --guess GUESS
  --signal SIGNAL       player evidence that would show it worked
  --from FROM_REF       finding or hypothesis it came from (demo feedback)
```

</details>

## set

Change fields: key=value

<details><summary>Usage and options</summary>

```text
usage: grw.py set [-h] id field [field ...]

positional arguments:
  id
  field

options:
  -h, --help  show this help message and exit
```

</details>

## show

<details><summary>Usage and options</summary>

```text
usage: grw.py show [-h] id

positional arguments:
  id

options:
  -h, --help  show this help message and exit
```

</details>

## list

<details><summary>Usage and options</summary>

```text
usage: grw.py list [-h] [--only {ready,running,waiting-on-human,waiting-on-machine,done,dropped}]

options:
  -h, --help            show this help message and exit
  --only {ready,running,waiting-on-human,waiting-on-machine,done,dropped}
```

</details>

## rank

Rank everything and say why

<details><summary>Usage and options</summary>

```text
usage: grw.py rank [-h] [--no-probe] [--top TOP] [--all]

options:
  -h, --help  show this help message and exit
  --no-probe  do not contact machines
  --top TOP   how many ranked and deferred items to print (default 10); the totals are always
              given
  --all       print the whole ranking
```

</details>

## next

The one thing to do next

<details><summary>Usage and options</summary>

```text
usage: grw.py next [-h] [--no-probe] [--claim]

options:
  -h, --help  show this help message and exit
  --no-probe  do not contact machines
  --claim     also claim it when the action is work or draft
```

</details>

## plan

Read-only dry run in markdown

<details><summary>Usage and options</summary>

```text
usage: grw.py plan [-h] [--no-probe]

options:
  -h, --help  show this help message and exit
  --no-probe  do not contact machines
```

</details>

## doctor

Which plugins and machines exist, which lanes that closes

<details><summary>Usage and options</summary>

```text
usage: grw.py doctor [-h] [--no-probe]

options:
  -h, --help  show this help message and exit
  --no-probe  do not contact machines
```

</details>

## claim

Start an item

<details><summary>Usage and options</summary>

```text
usage: grw.py claim [-h] [--area AREA] [--branch BRANCH] [--new-route NEW_ROUTE] [--take-over] id

positional arguments:
  id

options:
  -h, --help            show this help message and exit
  --area AREA           path or resource:name; refused if another session holds it
  --branch BRANCH
  --new-route NEW_ROUTE
  --take-over           claim paused or handed-off work that is not stale or not yours; refused
                        while the owner is live
```

</details>

## handoff

Hand an item to another grindwrighter or anyone: push, note, release, mark

<details><summary>Usage and options</summary>

```text
usage: grw.py handoff [-h] --to TO --left LEFT --next NEXT [--done DONE] [--worktree WORKTREE]
                      [--no-push]
                      id

positional arguments:
  id

options:
  -h, --help           show this help message and exit
  --to TO              a person from profile people, a session or machine name, or 'anyone'
  --left LEFT          what is left to do
  --next NEXT          the next step
  --done DONE          what is done
  --worktree WORKTREE  the owning session's worktree (default: the current folder)
  --no-push            the work is already pushed
```

</details>

## checkpoint

Save progress on an item

<details><summary>Usage and options</summary>

```text
usage: grw.py checkpoint [-h] [--hill {up,top,down}] id note

positional arguments:
  id
  note

options:
  -h, --help            show this help message and exit
  --hill {up,top,down}  up: still figuring out; down: known steps left
```

</details>

## analyse

Decide a worst-class item: keep, cut or shave

<details><summary>Usage and options</summary>

```text
usage: grw.py analyse [-h] --verdict {keep,cut,shave} --note NOTE [--shave-title SHAVE_TITLE]
                      [--shave-value SHAVE_VALUE] [--shave-human-min SHAVE_HUMAN_MIN]
                      id

positional arguments:
  id

options:
  -h, --help            show this help message and exit
  --verdict {keep,cut,shave}
  --note NOTE
  --shave-title SHAVE_TITLE
  --shave-value SHAVE_VALUE
  --shave-human-min SHAVE_HUMAN_MIN
```

</details>

## derived

Declare a review artifact and what it is built from

<details><summary>Usage and options</summary>

```text
usage: grw.py derived [-h] [--source SOURCE] id path

positional arguments:
  id
  path

options:
  -h, --help       show this help message and exit
  --source SOURCE
```

</details>

## look

Record that you looked at a built artifact

<details><summary>Usage and options</summary>

```text
usage: grw.py look [-h] id path

positional arguments:
  id
  path

options:
  -h, --help  show this help message and exit
```

</details>

## wait-human

Hand to a person; runs the gates

<details><summary>Usage and options</summary>

```text
usage: grw.py wait-human [-h] [--set SET] [--person PERSON] [--why WHY] [--pr PR]
                         [--steps-hold STEPS_HOLD] [--batch BATCH] [--tail]
                         id

positional arguments:
  id

options:
  -h, --help            show this help message and exit
  --set SET
  --person PERSON
  --why WHY
  --pr PR
  --steps-hold STEPS_HOLD
                        the PR's verification steps were read against this change and still hold:
                        what you checked
  --batch BATCH
  --tail                fewer than the batch minimum are left in the whole lane
```

</details>

## wait-machine

A detached render is running

<details><summary>Usage and options</summary>

```text
usage: grw.py wait-machine [-h] --done-file DONE_FILE --why WHY id

positional arguments:
  id

options:
  -h, --help            show this help message and exit
  --done-file DONE_FILE
                        file that appears when the job ends
  --why WHY
```

</details>

## sync

Pull in answers, finished renders, expired leases

<details><summary>Usage and options</summary>

```text
usage: grw.py sync [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## relay

Record feedback that came by another route

<details><summary>Usage and options</summary>

```text
usage: grw.py relay [-h] --person PERSON --note NOTE id

positional arguments:
  id

options:
  -h, --help       show this help message and exit
  --person PERSON
  --note NOTE
```

</details>

## resolve

Record what the answers became

<details><summary>Usage and options</summary>

```text
usage: grw.py resolve [-h] [--accepted ACCEPTED] [--rejected REJECTED] [--rule RULE]
                      [--no-rule NO_RULE]
                      id

positional arguments:
  id

options:
  -h, --help           show this help message and exit
  --accepted ACCEPTED
  --rejected REJECTED
  --rule RULE
  --no-rule NO_RULE    why this answer is a one-off
```

</details>

## redo

A pass failed; escalates after the profile's limit

<details><summary>Usage and options</summary>

```text
usage: grw.py redo [-h] id note

positional arguments:
  id
  note

options:
  -h, --help  show this help message and exit
```

</details>

## done

Finish an item; evidence is required

<details><summary>Usage and options</summary>

```text
usage: grw.py done [-h] --evidence EVIDENCE
                   --oracle {none,compile,tests,boot,scripted-play,snapshot,human}
                   [--steps-hold STEPS_HOLD] [--provenance PROVENANCE] [--shots SHOTS]
                   [--no-shots NO_SHOTS] [--allow-stale ALLOW_STALE]
                   id

positional arguments:
  id

options:
  -h, --help            show this help message and exit
  --evidence EVIDENCE
  --oracle {none,compile,tests,boot,scripted-play,snapshot,human}
                        the strongest check it passed
  --steps-hold STEPS_HOLD
                        the PR's verification steps were read against this change and still hold:
                        what you checked
  --provenance PROVENANCE
                        tool, model, seed or source of a generated asset
  --shots SHOTS         screenshots of a visible change, comma-separated or repeated (repo-
                        relative paths or URLs)
  --no-shots NO_SHOTS   why a visible change has no screenshot
  --allow-stale ALLOW_STALE
                        keep shots that are missing or older than the item's start, and say why
```

</details>

## hold

A draft is made but the person's review queue is full

<details><summary>Usage and options</summary>

```text
usage: grw.py hold [-h] [--person PERSON] --evidence EVIDENCE [--provenance PROVENANCE]
                   [--shots SHOTS] [--no-shots NO_SHOTS] [--allow-stale ALLOW_STALE]
                   id

positional arguments:
  id

options:
  -h, --help            show this help message and exit
  --person PERSON       who reviews it; defaults to the item's person, required when it has none
  --evidence EVIDENCE
  --provenance PROVENANCE
  --shots SHOTS         screenshots of a visible change, comma-separated or repeated (repo-
                        relative paths or URLs)
  --no-shots NO_SHOTS   why a visible change has no screenshot
  --allow-stale ALLOW_STALE
                        keep shots that are missing or older than the item's start, and say why
```

</details>

## log

Record finished work in one call

<details><summary>Usage and options</summary>

```text
usage: grw.py log [-h] --lane LANE --source SOURCE [--value VALUE] [--road ROAD]
                  --evidence EVIDENCE
                  --oracle {none,compile,tests,boot,scripted-play,snapshot,human}
                  [--provenance PROVENANCE] [--shots SHOTS] [--no-shots NO_SHOTS]
                  [--allow-stale ALLOW_STALE]
                  title

positional arguments:
  title

options:
  -h, --help            show this help message and exit
  --lane LANE
  --source SOURCE
  --value VALUE
  --road ROAD
  --evidence EVIDENCE
  --oracle {none,compile,tests,boot,scripted-play,snapshot,human}
  --provenance PROVENANCE
  --shots SHOTS         screenshots of a visible change, comma-separated or repeated
  --no-shots NO_SHOTS   why a visible change has no screenshot
  --allow-stale ALLOW_STALE
                        keep shots that are missing or older than the item's start, and say why
```

</details>

## reject

A finding was looked at and is not worth an item

<details><summary>Usage and options</summary>

```text
usage: grw.py reject [-h] [--source SOURCE] --why WHY finding

positional arguments:
  finding

options:
  -h, --help       show this help message and exit
  --source SOURCE
  --why WHY
```

</details>

## pr-lesson

Triage a merged PR for lessons; no id lists the ones due

<details><summary>Usage and options</summary>

```text
usage: grw.py pr-lesson [-h] [--verdict VERDICT] [--note NOTE] [id]

positional arguments:
  id

options:
  -h, --help         show this help message and exit
  --verdict VERDICT
  --note NOTE        where the lesson went
```

</details>

## drop

<details><summary>Usage and options</summary>

```text
usage: grw.py drop [-h] --why WHY id

positional arguments:
  id

options:
  -h, --help  show this help message and exit
  --why WHY
```

</details>

## board

Who works where, notes, decisions waited on

<details><summary>Usage and options</summary>

```text
usage: grw.py board [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## note

Tell the other sessions something

<details><summary>Usage and options</summary>

```text
usage: grw.py note [-h] [--area AREA] text

positional arguments:
  text

options:
  -h, --help   show this help message and exit
  --area AREA
```

</details>

## remote

List claims held on the repository host by every computer

<details><summary>Usage and options</summary>

```text
usage: grw.py remote [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## issue-sync

Pull GitHub issues into the ledger

<details><summary>Usage and options</summary>

```text
usage: grw.py issue-sync [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## issue-acceptance

Label open issues whose PRs all merged for a person's acceptance check; never closes

<details><summary>Usage and options</summary>

```text
usage: grw.py issue-acceptance [-h] [--dry-run]

options:
  -h, --help  show this help message and exit
  --dry-run   list what would be labelled; change nothing
```

</details>

## issue-tested

An acceptance test ran: passed adds the tested label; --failed comments; --blocked tries later

<details><summary>Usage and options</summary>

```text
usage: grw.py issue-tested [-h] [--evidence EVIDENCE] [--failed FAILED] [--blocked BLOCKED] id

positional arguments:
  id                   the acceptance-test item, or the issue number

options:
  -h, --help           show this help message and exit
  --evidence EVIDENCE  what you ran, where, and what you saw
  --failed FAILED      what failed; the issue gets a comment and no label
  --blocked BLOCKED    why the tests could not run the project's way; nothing is posted
```

</details>

## pr-sync

Owner comments on open agent PRs become items to address

<details><summary>Usage and options</summary>

```text
usage: grw.py pr-sync [-h] [--full]

options:
  -h, --help  show this help message and exit
  --full      read every open PR again, also those that have not moved since the last sync
```

</details>

## issue-accept

Triage says an agent can fix it: make it normal work

<details><summary>Usage and options</summary>

```text
usage: grw.py issue-accept [-h] [--value VALUE] [--area AREA] id

positional arguments:
  id

options:
  -h, --help     show this help message and exit
  --value VALUE
  --area AREA
```

</details>

## issue-reply

Comment, as an agent, why it cannot be worked on

<details><summary>Usage and options</summary>

```text
usage: grw.py issue-reply [-h] --why WHY [--tips TIPS] id

positional arguments:
  id

options:
  -h, --help   show this help message and exit
  --why WHY
  --tips TIPS
```

</details>

## issue-question

Ask a question on an issue before building it; approval stays

<details><summary>Usage and options</summary>

```text
usage: grw.py issue-question [-h] --question QUESTION [--person PERSON] id

positional arguments:
  id

options:
  -h, --help           show this help message and exit
  --question QUESTION
  --person PERSON
```

</details>

## issue-ask

Ask a named person to green light an issue

<details><summary>Usage and options</summary>

```text
usage: grw.py issue-ask [-h] --person PERSON --why WHY id

positional arguments:
  id

options:
  -h, --help       show this help message and exit
  --person PERSON
  --why WHY
```

</details>

## issue-pr

Open the PR for review and link it with the issue

<details><summary>Usage and options</summary>

```text
usage: grw.py issue-pr [-h] --branch BRANCH --title TITLE --why WHY --why-not WHY_NOT
                       --evidence EVIDENCE [--verify VERIFY] [--base BASE] [--person PERSON]
                       [--series SERIES] [--not-duplicate NOT_DUPLICATE] [--shots SHOTS]
                       [--no-shots NO_SHOTS] [--shots-later] [--allow-stale ALLOW_STALE]
                       id

positional arguments:
  id

options:
  -h, --help            show this help message and exit
  --branch BRANCH
  --title TITLE
  --why WHY             why this PR is a good idea
  --why-not WHY_NOT     why it may not be
  --evidence EVIDENCE
  --verify VERIFY       one step a person follows to check the change, and what they should see;
                        repeat per step
  --base BASE
  --person PERSON
  --series SERIES       one part of a bigger change split on purpose: labels it and names the part
                        in the body
  --not-duplicate NOT_DUPLICATE
                        pr-overlap matched, but this is a different concept because...
  --shots SHOTS         pictures of the finished change, uploaded to the PR with gh --attach (gh
                        2.99.0+): repo-relative or absolute paths, or URLs, comma-separated or
                        repeated
  --no-shots NO_SHOTS   nothing a person sees changed: why (the PR shows it)
  --shots-later         the change shows on screen and the pictures follow: the PR is a draft
                        until pr-shots --shots
  --allow-stale ALLOW_STALE
                        keep shots taken before the last commit to the work, and say why
```

</details>

## pr-shots

Write or replace an open PR's Screenshots section, checked against its branch

<details><summary>Usage and options</summary>

```text
usage: grw.py pr-shots [-h] [--pr PR] [--shots SHOTS] [--no-shots NO_SHOTS] [--shots-later]
                       [--allow-stale ALLOW_STALE]
                       id

positional arguments:
  id

options:
  -h, --help            show this help message and exit
  --pr PR               the PR, when the item does not record one
  --shots SHOTS         pictures of the finished change, uploaded to the PR with gh --attach (gh
                        2.99.0+): repo-relative or absolute paths, or URLs, comma-separated or
                        repeated
  --no-shots NO_SHOTS   nothing a person sees changed: why (the PR shows it)
  --shots-later         the change shows on screen and the pictures follow: the PR is a draft
                        until pr-shots --shots
  --allow-stale ALLOW_STALE
                        keep shots taken before the last commit to the work, and say why
```

</details>

## issue-verify

Replace a PR's verification steps after the change moved; edits the issue comment and PR body in place

<details><summary>Usage and options</summary>

```text
usage: grw.py issue-verify [-h] [--verify VERIFY] [--pr PR] [--ready] id

positional arguments:
  id

options:
  -h, --help       show this help message and exit
  --verify VERIFY  one step and what the person should see; repeat per step
  --pr PR          the PR, when the item does not record one
  --ready          the PR is a draft and the work is finished: mark it ready for review, then
                   write the steps
```

</details>

## pr-verify

Write or replace the verification steps of a PR that has no issue, in the PR body

<details><summary>Usage and options</summary>

```text
usage: grw.py pr-verify [-h] [--verify VERIFY] [--pr PR] [--ready] id

positional arguments:
  id

options:
  -h, --help       show this help message and exit
  --verify VERIFY  one step and what the person should see; repeat per step
  --pr PR          the PR, when the item does not record one
  --ready          the PR is a draft and the work is finished: mark it ready for review, then
                   write the steps
```

</details>

## issue-close

The last agent PR merged and the issue is wholly done: comment and close it

<details><summary>Usage and options</summary>

```text
usage: grw.py issue-close [-h] --evidence EVIDENCE id

positional arguments:
  id

options:
  -h, --help           show this help message and exit
  --evidence EVIDENCE  how you checked every part of the issue is done
```

</details>

## issue-finalize

The last agent PR merged but parts are left: ask the owner for final direction

<details><summary>Usage and options</summary>

```text
usage: grw.py issue-finalize [-h] --done DONE --left LEFT [--person PERSON] id

positional arguments:
  id

options:
  -h, --help       show this help message and exit
  --done DONE
  --left LEFT
  --person PERSON
```

</details>

## pr-images

Image links in an agent PR's body and comments that no longer load; --fix relinks them

<details><summary>Usage and options</summary>

```text
usage: grw.py pr-images [-h] [--fix] pr

positional arguments:
  pr

options:
  -h, --help  show this help message and exit
  --fix       edit the agent's PR body; post a new comment for each agent comment
```

</details>

## pr-series

Call out open PRs as one series in every part: label and the same parts table

<details><summary>Usage and options</summary>

```text
usage: grw.py pr-series [-h] name prs [prs ...]

positional arguments:
  name
  prs         PR numbers in part order

options:
  -h, --help  show this help message and exit
```

</details>

## pr-overlap

Open PRs or branches already covering this work; run before starting and before issue-pr

<details><summary>Usage and options</summary>

```text
usage: grw.py pr-overlap [-h] [--title TITLE] [--issue ISSUE] [--base BASE] [--head HEAD] [id]

positional arguments:
  id

options:
  -h, --help     show this help message and exit
  --title TITLE
  --issue ISSUE
  --base BASE
  --head HEAD
```

</details>

## ticket

File a bug or feature; refuses duplicates

<details><summary>Usage and options</summary>

```text
usage: grw.py ticket [-h] --type {bug,feature} --body BODY [--value VALUE] [--lane LANE]
                     [--person PERSON] [--from-task FROM_TASK] [--checked CHECKED]
                     [--not-duplicate NOT_DUPLICATE] [--from-todo FROM_TODO] [--propose]
                     title

positional arguments:
  title

options:
  -h, --help            show this help message and exit
  --type {bug,feature}
  --body BODY
  --value VALUE
  --lane LANE
  --person PERSON
  --from-task FROM_TASK
                        the line from the read-only task list
  --checked CHECKED     how you confirmed it is not already done
  --not-duplicate NOT_DUPLICATE
                        the match is wrong because...
  --from-todo FROM_TODO
                        the full line from the todo file, which stays the master list
  --propose             work no person asked for: file it for approval; nothing is built before
                        the green light
```

</details>

## todo-sync

Update the todo file from its tickets' issues

<details><summary>Usage and options</summary>

```text
usage: grw.py todo-sync [-h] [--write] [--file FILE]

options:
  -h, --help   show this help message and exit
  --write      edit the file; without it, show the changes
  --file FILE  the todo file in this session's tree, when it is not the profile's repo
```

</details>

## scan

Open lines of the task list or todo file, read-only

<details><summary>Usage and options</summary>

```text
usage: grw.py scan [-h] [--limit LIMIT] {tasks,todo}

positional arguments:
  {tasks,todo}

options:
  -h, --help     show this help message and exit
  --limit LIMIT
```

</details>

## skip

A scanned line is done or stale

<details><summary>Usage and options</summary>

```text
usage: grw.py skip [-h] --why WHY key

positional arguments:
  key

options:
  -h, --help  show this help message and exit
  --why WHY
```

</details>

## status

Live run status; --serve for a self-refreshing local page

<details><summary>Usage and options</summary>

```text
usage: grw.py status [-h] [--serve] [--port PORT] [--no-open]

options:
  -h, --help   show this help message and exit
  --serve
  --port PORT
  --no-open
```

</details>

## product-scan

Products and websites: list test gaps, outdated or vulnerable npm packages, deprecations, feature prompts

<details><summary>Usage and options</summary>

```text
usage: grw.py product-scan [-h] [--track {tests,deps,deprecations,features,all}] [--limit LIMIT]

options:
  -h, --help            show this help message and exit
  --track {tests,deps,deprecations,features,all}
  --limit LIMIT         findings shown per track, and deprecated-package lookups
```

</details>

## product-due

Which product tracks are due by the profile's product.every\_days

<details><summary>Usage and options</summary>

```text
usage: grw.py product-due [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## queue

What each person has open, and proposed questions

<details><summary>Usage and options</summary>

```text
usage: grw.py queue [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## guard

May I? merge, touch\_main, stack\_on\_pending, touch, post, publish, deploy...

<details><summary>Usage and options</summary>

```text
usage: grw.py guard [-h] action [target]

positional arguments:
  action
  target

options:
  -h, --help  show this help message and exit
```

</details>

## pr-brief

Breakdown of a branch's changes and how much its risk asks the PR to explain

<details><summary>Usage and options</summary>

```text
usage: grw.py pr-brief [-h] [--base BASE] [--head HEAD] [--repo REPO] [--markdown]

options:
  -h, --help   show this help message and exit
  --base BASE
  --head HEAD
  --repo REPO
  --markdown   also return a PR body skeleton with the breakdown filled in
```

</details>

## lint-text

Check PR or commit text against the project's text bans

<details><summary>Usage and options</summary>

```text
usage: grw.py lint-text [-h] [file]

positional arguments:
  file

options:
  -h, --help  show this help message and exit
```

</details>

## track

Record an animation's start/end images; check which animations are stale

<details><summary>Usage and options</summary>

```text
usage: grw.py track [-h] [--start START] [--end END] [--output OUTPUT] [--repo REPO] [--add]
                    [--lane LANE] [--value {1,2,3,4,5}]
                    {record,check,forget} [name]

positional arguments:
  {record,check,forget}
  name                  animation name (record, forget)

options:
  -h, --help            show this help message and exit
  --start START         start image, relative to the repo
  --end END             end image, relative to the repo
  --output OUTPUT       the rendered animation file
  --repo REPO
  --add                 check: add a redo item per stale animation
  --lane LANE           lane for redo items (default: the animation-kind lane)
  --value {1,2,3,4,5}
```

</details>

## approve

Record the owner's approval of files (sha256 into approved.lock)

<details><summary>Usage and options</summary>

```text
usage: grw.py approve [-h] [--by BY] [--repo REPO] files [files ...]

positional arguments:
  files        paths relative to the repo

options:
  -h, --help   show this help message and exit
  --by BY      who approved
  --repo REPO
```

</details>

## approved

List approved files; --check exits 1 on changed or unapproved files

<details><summary>Usage and options</summary>

```text
usage: grw.py approved [-h] [--check] [--repo REPO] [files ...]

positional arguments:
  files        files that must be approved (check)

options:
  -h, --help   show this help message and exit
  --check
  --repo REPO
```

</details>

## new-work

Off: only answer what owners raised; on: normal selection; show

<details><summary>Usage and options</summary>

```text
usage: grw.py new-work [-h] [--why WHY] {off,on,show}

positional arguments:
  {off,on,show}

options:
  -h, --help     show this help message and exit
  --why WHY      why it was switched, kept in mode.json
```

</details>

## discover

Read-only signals of unfinished work

<details><summary>Usage and options</summary>

```text
usage: grw.py discover [-h] [--repo REPO] [--no-gh] [--dry-run]

options:
  -h, --help   show this help message and exit
  --repo REPO
  --no-gh
  --dry-run    do not record the pass
```

</details>

## wait-answers

Before stopping on human decisions alone, wait for their askwright answers

<details><summary>Usage and options</summary>

```text
usage: grw.py wait-answers [-h] [--no-probe] [--minutes MINUTES]

options:
  -h, --help         show this help message and exit
  --no-probe         do not contact machines
  --minutes MINUTES  overall wait for this session; default the profile's answer_wait_minutes
                     (120; at most 1440, 24 hours), 0 off
```

</details>

## surveyed

Record that a road milestone was surveyed this window

<details><summary>Usage and options</summary>

```text
usage: grw.py surveyed [-h] [--why WHY] milestone

positional arguments:
  milestone

options:
  -h, --help  show this help message and exit
  --why WHY   required when no open item names the milestone: what you checked
```

</details>

## metrics

Questions per accepted item, redos, empty sessions

<details><summary>Usage and options</summary>

```text
usage: grw.py metrics [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## session

Start, check (may I stop?), pause, end

<details><summary>Usage and options</summary>

```text
usage: grw.py session [-h] [--no-probe] [--budget BUDGET] [--reason REASON] [--until UNTIL]
                      [--force FORCE] [--lesson LESSON] [--no-lessons NO_LESSONS]
                      {start,check,pause,end,release}

positional arguments:
  {start,check,pause,end,release}

options:
  -h, --help            show this help message and exit
  --no-probe            do not contact machines
  --budget BUDGET       work units for this session: S=1, M=3, L=8
  --reason REASON
  --until UNTIL
  --force FORCE         end anyway; say why
  --lesson LESSON       end: '<plugin or project>: <lesson> -> <where it was saved>'
  --no-lessons NO_LESSONS
                        end: why this session taught nothing worth keeping
```

</details>
