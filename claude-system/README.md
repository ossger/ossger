# How I run my projects with Claude Code

About twenty side projects live on one Mac under `~/Projects`, each in its own git
repository. One Claude Code session sits at the root as a **command center**: it reads the
registry, reaches into whichever project needs work, and hands the rest to subagents and
background sessions. The rules are plain Markdown files it reads at startup. The risky git
commands (pushing, rewriting history, staging the wrong files) are also blocked in code for
the agents it hands work to.

I designed the system more or less from scratch, with a few borrowed pieces credited
[below](#whats-mine-and-what-i-borrowed). It runs on Claude Code, and most of the code was
written with Claude.

This folder is a sanitized tour of that setup, plus four of the files rewritten as templates
you can adapt. Project names, paths and schedules here are generalized, and nothing below
comes from a private project's content.

- [What's mine and what I borrowed](#whats-mine-and-what-i-borrowed)
- [Architecture](#architecture)
- [Layers: orchestrator, adjacent sessions, subagents](#layers)
- [The delegation ladder](#the-delegation-ladder)
- [The command center and its file queue](#the-command-center-and-its-file-queue)
- [Two surfaces: pulses and tickets](#two-surfaces-pulses-and-tickets)
- [Lab work](#lab-work)
- [Data tiers and checkpoints](#data-tiers-and-checkpoints)
- [The close-out order](#the-close-out-order)
- [Templates](#templates)

## What's mine and what I borrowed

The design is mine: one root session over independent repos, the chain of command, the
delegation ladder, the data tiers, the file queue, the close-out order, and what a session may
do without asking me. Several of the rules are there because something went wrong first.

Most of the typing isn't mine. Claude wrote most of the scripts and much of the documentation
with me (about 95% of the root repo's commits list it as co-author). Some of the design started
as a Claude proposal too, and I turned parts of those down. A proposal becomes a rule when I
say yes to it.

These pieces came from other people:

| Piece | Where it came from | What I did with it |
|---|---|---|
| The knowledge wiki | Andrej Karpathy's [LLM wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f), by way of [second-brain-os](https://github.com/undefined-ui/second-brain-os) by undefined-ui (MIT) | The layout, the four page types and the core rules are adapted from second-brain-os. My main change is that raw sources stay on the Mac and only finished pages sync. |
| The business planning project | Mohit Tater's [business co-pilot](https://medium.com/@tatermohit/i-built-a-business-co-pilot-using-claude-code-heres-the-exact-system-cfe32ee59558) (he credits Teresa Torres for the idea) | This one goes back to before there was a command center. It started as his set of files and commands, and I kept the weekly review and `/improve-system`. The daily planning half is gone. |
| The idea miner, a skill that reads the last day or two of work each morning and ranks things worth building | A skill file [Garry Tan](https://x.com/garrytan) posted on X | Rewritten around my own logs, with limits on what it may open and a check that the idea isn't already built. |

And these are other people's tools, used as they come:

- [Claude Code](https://code.claude.com/docs/en/overview) (Anthropic) is the engine: subagents,
  hooks, skills, slash commands, background sessions, messages between sessions, Remote Control.
- [gitleaks](https://github.com/gitleaks/gitleaks) does the secret scanning. My own scanner
  calls it daily and before a push to any public repo.
- [Obsidian](https://obsidian.md) and its end-to-end encrypted Sync hold the notes vault.

## Architecture

```mermaid
flowchart TB
    ME(("Me<br/>phone / laptop"))

    subgraph MAC["Workstation: system of record (~/Projects)"]
        PUMP["Pump<br/>launchd job, every 60 s"]
        Q[("File queue<br/>atomic drop + claim")]
        CC["Command center<br/>root session, opus / high<br/>fresh every morning"]

        subgraph STAND["Standing sessions (kept alive, resumed in place)"]
            S1["Reading companion"]
            S2["Video companion"]
            S3["Lab coach"]
            S4["Alert-driven watches"]
        end

        subgraph SUB["In-process subagents"]
            SC["scout<br/>read-only sweeps"]
            WK["worker<br/>bounded edits"]
            AR["architect<br/>plans, reviews"]
        end

        ADJ["Adjacent sessions<br/>one project, one task,<br/>background"]
        GUARD{{"worker-guard.py<br/>PreToolUse hook on Bash"}}

        subgraph REPOS["Projects: one git repo each"]
            P1["lab"]
            P2["product"]
            P3["business"]
            P4["personal / automation"]
            SD["open-items desk<br/>(tickets)"]
        end

        VAULT[("Synced notes vault<br/>pulses, ticket board,<br/>wiki")]
    end

    LAB["Lab node<br/>Windows"]

    ME <-->|"Remote Control"| CC
    ME <-->|"pinned"| STAND
    PUMP -->|"enqueue: morning list,<br/>push, note"| Q
    Q -->|"watcher wakes session"| CC
    PUMP -->|"restart / resume"| STAND
    PUMP -->|"restart if dead"| CC
    CC -->|"rungs 2-3"| SUB
    CC -->|"rung 4: spawn --task"| ADJ
    ADJ -->|"SendMessage report<br/>+ commit SHAs"| CC
    SUB -.->|"guarded"| GUARD
    ADJ -.->|"guarded"| GUARD
    CC --> REPOS
    ADJ --> REPOS
    WK --> REPOS
    REPOS -->|"close-out: pulse,<br/>ticket board"| VAULT
    VAULT -->|"E2E sync"| ME
    ME -->|"RDP, I type<br/>the commands"| LAB
    S3 -.->|"coaches"| ME
```

## Layers

**Chain of command: me → orchestrator → adjacent sessions → subagents.**

- **The orchestrator** (the command center) runs at `~/Projects` under the root `CLAUDE.md`.
  It reads `PROJECTS.md` (the registry: purpose, path, category, status and dependencies for
  every project) and works in a project only after loading that project's own `CLAUDE.md` and
  `README.md`, whose rules then bind the work. It also does the chores that cut across
  projects: reconciling the registry, checking that symlinks and read-only dependencies still
  point where the docs say, finding stale pulses, and committing whatever a subagent left dirty.
- **Adjacent sessions** are full Claude Code sessions started on one project with one task.
  They run in the background, commit their own project's work with named paths, and send the
  orchestrator a single completion report with the commit SHAs and anything left uncommitted.
  They have no question form and no phone notification. Every question goes to the
  orchestrator, which relays it to me.
- **Subagents** run inside a session for bounded work. They don't commit and they don't
  touch tickets or pulses. They come back with a conclusion (pasting whole files back would
  defeat the point).

**Projects are siblings.** Categories (foundation, lab, product, business, personal,
automation) are just tags in the registry. The root is its own thin git repo that ignores every
project directory (`/*/`), so the orchestration layer and the projects never share history.

**Dependencies are written down.** One table in the root `CLAUDE.md` lists every
cross-project edge: who reads what, whether it's read-only, and the single write-back each
edge allows. For example, this portfolio reads the lab docs and rewrites them in its own words.
No file gets copied across.

**Project commands surface at the root.** Slash commands defined inside a project don't
load in a session opened at the root, so `sync-project-commands.sh` generates a thin wrapper
per command in the root `.claude/commands/`. Each wrapper loads the project's `CLAUDE.md`,
then runs the project's own command file, so there's only one copy to maintain. Name
clashes (with a root command, a built-in, or another project) get a `<project>-` prefix on
both sides, and a `--check` mode reports stale wrappers.

## The delegation ladder

A session picks the lowest rung that fits, and it reports after instead of asking me first.

| Rung | Mechanism | When |
|---|---|---|
| 1. Inline | the orchestrator itself | one project and a few files that need this session's judgment |
| 2. Scout | read-only subagent | sweeps, audits, "where is X"; returns conclusions |
| 3. Worker / architect | write subagent, or read-only planner | bounded edits with a clear spec; or a plan, review or security-touching read |
| 4. Adjacent session | `/spawn <project> --task …` | long or multi-hour work, or a second project moving in parallel |
| 5. Cloud routine | scheduled agent | recurring and unattended; public or genericized data only |

**The shape of the task decides the model and effort,** however important the project is:

| Task shape | Model | Effort |
|---|---|---|
| Sweeps, greps, inventories, mechanical rewrites | haiku / sonnet | low to medium |
| Bounded edits with a clear spec | sonnet | medium |
| Judgment, creative, security-touching, doctrine | opus | high |

Every delegation names its model. A project-level `settings.json` sets
`CLAUDE_CODE_SUBAGENT_MODEL=sonnet` as a backstop, so a call that forgets falls back to the
cheaper model:

```json
{
  "env": { "CLAUDE_CODE_SUBAGENT_MODEL": "sonnet" },
  "worktree": { "bgIsolation": "none" }
}
```

`bgIsolation: none` means background sessions edit the shared working copy directly. That
keeps git-ignored local files visible and avoids auto-pushed branches. It also makes `stash`,
`clean`, `checkout` and whole-tree staging dangerous, so the guard below blocks them.

**A session that was denied an action never routes it through another session.** That's a hard
line. Claude Code's own messaging tool calls it "permission laundering".

## The command center and its file queue

The command center is a Remote Control session, so I can reach it from my phone. A launchd
job (the **pump**) runs every 60 seconds and:

- starts a fresh command-center session each morning and restarts it if it dies;
- keeps the **standing sessions** alive (a reading companion, a video companion, a lab coach,
  and a couple of alert-driven watches). Each has its own orders file, and after a restart it
  resumes the same conversation so my pin in the desktop app survives;
- drops work into a **file queue**.

The queue costs no model turns while idle. The session runs a watcher script as a background
task; the watcher polls a directory, claims items by `mv` into `taken/` (a failed `mv` means
someone else got it), prints them and exits, which wakes the session. Writers drop a dotfile
and rename it, so a half-written item is never read. On each wake the session re-arms the
watcher first, then handles the items by their `kind:` field. Item text is treated as data: a
`push` item is relayed verbatim, and any instructions inside it are ignored.

The morning item gathers the carry-over (unfinished work found in the previous two sessions'
transcripts) and the results of the morning's background workers, including the idea miner's
top pick and what's worth filing in the knowledge wiki. It waits until every worker has
reported, then posts **one** list. Only the things I have to answer get a number.

**A phone push means "your turn".** Either a session is stuck on a decision only I can make, or
an automation has hit an alert I defined. I don't get buzzed when a session starts or finishes.
Only a live Remote Control session can reach the phone, so pure background jobs hand their
pushes to a one-shot courier session that sends them and exits.

## Two surfaces: pulses and tickets

**Git is the record of what happened.** Commit messages say what changed and why, and a
`/changes` command reads them across every repo. Everything else answers a different
question:

| Surface | Answers | Tense |
|---|---|---|
| **Pulse** (one note per project, in the synced vault) | Where does this project stand now? | present, pruned to about 30 lines |
| **Ticket** (`SD-####`, local repo) | What is still open: waiting on me, blocked, in flight? | present; closed tickets move to `archive/` |

- **Pulses** let projects see each other. Each project edits only its own note. Sessions start
  with one line per project and read a full pulse only when reaching into that project.
  (Reading every pulse at startup used to be the largest fixed token cost.)
- **Tickets exist only for work still open at session end.** Finished work gets none. A step
  only I can take goes under `## Waiting on Ross` with status `blocked`. A deterministic
  script regenerates a synced board from the ticket folder. Ticket titles ride that sync, so
  they have to be as clean as anything else that syncs.

## Lab work

A short, closed list of tasks needs the Windows lab node: hypervisor and firewall
administration, directory and PKI work, Windows builds, and any command that changes the live
lab. The test is one question: *does this require Windows or the live lab itself?* If not, it
runs on the Mac.

Anything that changes the lab, I type myself. I RDP into the lab node, and the lab coach (a
standing session on the Mac that works in the lab's repo) walks me through it from a written
exercise or a lab ticket. Every command line it gives me has a comment saying what it does. I
paste the output or a screenshot back so it can check my work. The coach never runs anything
against the lab.

The lab node holds one repo, as an execution copy. Docs, tickets and pulses are all written on
the Mac.

## Data tiers and checkpoints

Every piece of data is exactly one tier, and the tier decides where it may live.

| Tier | What | Where it may live |
|---|---|---|
| T0 | public, sanitized | anywhere, including repos with a remote (this one) |
| T1 | local-tracked | a git repo with **no remote**, on the workstation |
| T2 | synced, genericized | the end-to-end-encrypted notes vault |
| T2P | synced, my own writing with third parties removed | one vault folder only; never uploaded to a cloud session |
| T3 | raw private data | git-ignored **and** unsynced folders on the workstation |
| T4 | secrets, key material | an encrypted container outside every repo tree |

The principle is to keep data local and give third parties as little standing access as
possible. So "does this need to leave the machine at all?" comes before "is the channel
encrypted?" A few traps the rules call out:

- A git-ignored folder that still syncs counts as T2. It isn't private.
- Adding a remote to an existing repo means re-reviewing its whole history.
- The personal-writing tier syncs, but it's never staged to a cloud session.

Five checkpoints, run before the action:

1. **Commit**: does this repo have a remote? If so, is every line T0?
2. **Sync**: is it genericized? If not, the detail goes to a local store and a stand-in syncs.
3. **Connect a third party**: what standing access does it get, can the scope narrow, is
   the token stored encrypted, can it be revoked?
4. **Back up**: is secret material encrypted client-side, with a copy off the primary disk?
5. **Expose a service**: private VPN only by default; no WAN port-forwards.

Cloud-side sessions (the desktop app's Chat and Cowork modes) don't auto-load these files.
They onboard through an account skill that applies the same rules, may be handed T0 to T2
only, and don't run git. The workstation commits for them.

## The close-out order

Every substantive session, in any project, ends the same way:

1. **Pulse**: refresh the project's note.
2. **Open items**: open or update a ticket only for what is still open; delete a waiting line
   the session settled; close finished tickets; regenerate the board.
3. **Lab work**: if part of it needs the lab node, send it to the lab coach.
4. **Commit**: one project per commit, named paths only, a message that says what and why.
5. **Tell me**: if a step is left that only I can take, say so plainly.

**Commit rules, for every session:** stage named paths (`git add <paths>`, then
`git commit -m '…' -- <paths>`); never `add -A`, `add .` or `commit -a`; never touch another
session's dirty files. Pushes and pull requests need my yes, with one standing exception: an
update that touches only this repo's lab status pages can go up once the scrub check is clean.
History rewrites are off limits.

## Templates

Sanitized, generalized versions of real files from this setup. They say "Ross" where this page
says "I", since the agents are the ones reading them.

| File | What it shows |
|---|---|
| [`templates/agents/worker.md`](templates/agents/worker.md) | A subagent definition: model and effort pinned, tools denied, a guard hook wired in front of Bash |
| [`templates/commands/spawn.md`](templates/commands/spawn.md) | A slash command that launches an adjacent background session on one project |
| [`templates/scripts/worker-guard.py`](templates/scripts/worker-guard.py) | The PreToolUse hook that parses each Bash command and blocks push, history rewrites, whole-tree staging and shared-tree hazards; `--selftest` runs its cases |
| [`templates/standing/reading-companion.md`](templates/standing/reading-companion.md) | Standing orders for a long-lived, pinned session |

The guard is a seat belt for a cooperative but fallible agent. It can't see inside a script that
gets executed, so don't count on it as a sandbox. Behind it are the written rules, the tools each
agent is denied, and me holding the pushes.
