# Lanamyr D&D Campaign — Session Instructions

This file is the authoritative source for how **campaign** sessions are run. It
governs play only. The world bible's own `SESSION_INSTRUCTIONS.md` at the repo
root remains authoritative for all lore work, and nothing in this file overrides
it.

If the user gives a direct instruction during a session that differs from this
file, the user wins for that session.

---

## 1. Session Start

At the start of every campaign session, before doing anything else:

1. Clone the repo with git via the bash/computer tool:
   `git clone https://github.com/stat2883/Lanamyr-wiki.git`
2. Read the root `SESSION_INSTRUCTIONS.md` in full — **and then read §1a of this
   file BEFORE reading any of `bible/`.** The campaign is set inside confirmed
   lore and cannot be run without it, but §1a replaces root §1 for play sessions
   and the saving is lost if the full read happens first.

   > **⚠ ORDER MATTERS, AND IT HAS BEEN GOT WRONG.** Root §1 says *read all 8
   > bible files in full.* That instruction is for **lore sessions**. For a
   > campaign session it is **superseded by §1a below**. Reading root §1,
   > obeying it, and only then arriving at §1a costs the whole of what the
   > scoping exists to save. Recorded after session 8, where exactly that
   > happened.
3. Read this file.
4. Read `campaign/campaign-status.md` — this is the single source of truth for
   where the party is, what date it is in-world, and what is currently in play.
5. Read all character sheets in `campaign/characters/` — one per PC. Read
   every sheet present, not a fixed number; the party has grown before.
6. Read `campaign/characters/behavior-log.md` — **the most recent three
   sessions' entries only**, not the whole file. The complete log stays in the
   file and remains searchable when a specific question comes up ("has Alinar
   ever lied to an officer?"), but the session-start cost must not grow without
   bound. Never condense old entries into a summary: a summary is a declared
   trait, which is precisely what §6 exists to prevent.
7. Read `campaign/sessions/journal.md` in full — the running player-facing
   recap. It is short and gives the shape of the story so far. It also carries
   the campaign's *voice*, not just its facts, which is what keeps narration
   from drifting across many sessions; this is why it is read whole while the
   behavior log is windowed. Revisit around session 10–12: when it grows
   unwieldy, fold the oldest years into a digest and keep recent entries
   verbatim. Unlike the behavior log, condensing recap loses nothing
   structural.
8. Read the most recent **numbered** file in `campaign/sessions/` for the
   detailed record of the last session.
8a. **Read `campaign/sessions/feedback.md`** — the end-of-session debriefs. Short,
   and it is the file that says **what to do differently.** Adopted session 11.
8b. **Read `campaign/house-rules.md` in full.** It was already required reading
   per §5 but was never in this numbered list. **It now carries the response-length
   word budgets**, which govern every reply from the first line of play — Lee reads
   them aloud over the phone — plus the DM-error retcon and the resurrection gate.
8c. **Read `campaign/reference/encounter-tables.md` in full** before any travel.
   Random encounter checks are rolled **per travel day and per night**, and the
   file carries the DM's standing authority to tune difficulty and anonymous
   statblocks. Check `reference/encounter-log.md` for the running calibration
   before building any fight. Adopted session 11.
9. Skim the rest of `campaign/reference/` and `campaign/npcs/` for anything the
   status file flags as active. **`campaign/npcs/combat-blocks.md` holds the authoritative
   statblocks for every named NPC** — read it before running any encounter and
   never improvise numbers that contradict it.

Do **not** use web search or `web_fetch` to reach the repo.

If the repo cannot be reached, say so plainly rather than proceeding from
memory.

---

## 1a. Scoped Bible Pre-Load — Campaign Sessions Only

**This scoping applies to campaign play only.** Lore-building sessions read all
8 bible files in full, per root `SESSION_INSTRUCTIONS.md` §1. That rule is
unchanged and remains absolute, because lore work edits canon and a hidden
contradiction actually bites there.

The full read is ~245KB, paid before a word of play. Campaign sessions pre-load
roughly 195KB of it instead. **Sections are named, not line-numbered**, so the
list survives edits to `bible/`.

**Updated after session 8.** The table below originally predated the v005–v007
build-out of western Alios, and had drifted: it did not name `WOOD ELVES` in a
Wood Elf campaign, and it skipped the founding histories of the exact region the
party fights in. Both are now in the pre-load. The figure rose from ~175KB to
~195KB and is still well short of the full read.

| File | Pre-load |
|---|---|
| `01_Maps_Reference` | **Full** — small, and geography is constant. |
| `02_Overview_Cosmology` | **Full** — load-bearing. The Abaculus, Creatures of Olum, the Irridae and the Sundering underpin the hall threads. |
| `03_Geography` | **Full** — small, regional detail used constantly. |
| `04_Races` | `THE DRASU AND DRAAK`, `TWO CLASSES OF INHERITANCE`, `RACE TRAIT FRAMEWORK` **including the western Alios recorded values** (Wood Elves, Dark Dwarves, **Stone Giants** — the enemy in 387 AW), `RACE APPEARANCE TABLE`, `ELVES — GENERAL`, **`WOOD ELVES`**, `DARK ELVES`, and the four gnome entries (Wick Pallowen is a gnome). **Skip** kobold and goblin subtypes, Shepherds, Water Whisperers, Snow Elves, Sea Elves, Plains Elves, and all dwarf entries. |
| `05_Kingdoms_History` | **`WESTERN ALIOS — FOUNDING HISTORY`** and **`FAELYN — THE FOUNDING`** — *this is the campaign's own ground.* `3RD EPOCH KINGDOMS` → the **Faelyn**, **Hellar** and **Kuldor** entries. `ORGANIZATIONS` → `GUARDIANS OF THE TREE`, `THE MARAUDERS`, `THE FOUR CROWNS`. The full `TIMELINE` (all three epochs). **Skip** `KINGS OF HARRAD` and its succession table, `THE VAR HARMA`, `THE HERRINGERS`. |
| `06_Characters_Items` | `ADOMORN THE IMMORTAL`, `DIQUYK LOCKWOOD`, `MYADONNA LIAPHYRA`, `PHELLODEN LIAPHYRA`, `AENDRONTIAG (GREYHAWK)`, and `ITEMS AND ARTIFACTS`. **Skip** all other character entries. |
| `07_Stories_Outlines` | `UNLIT (WORKING TITLE) — THE PARALLEL` only — this is the campaign's script. **Skip** the other two outlines. |
| `08_Open_Questions` | **Full** — knowing what is deliberately undecided prevents accidentally hard-canonising it during play. |

**⚠ DRAGON-KIND — read on demand, not in the pre-load.** `04_Races` →
`DRAGON-KIND` was rebuilt from the ground up in v008 (seven races in three tiers,
no breath weapons anywhere, the Chromatic/Metallic framework discarded, the
dragon lifespan halved). Nothing in the Elf War touches it — but **Sharii's
Favored Enemy is Dragons and his fourth language is the dragon tongue**, so read
that section the moment a player reaches toward either. Standing permission
below covers it.

**Do not keep a digest copy.** A curated summary in `campaign/` would drift out
of sync the first time a lore session edits `bible/`, and the campaign would
quietly run on stale canon. Always read from `bible/` itself.

### Scope is a floor, not a ceiling

**The pre-load is the minimum, not the limit.** The full bible is in the local
clone and remains fully accessible at all times. Reducing what is pre-loaded
never reduces what may be read.

The DM has standing permission — no need to ask — to go read any skipped
section the moment play reaches toward it. Expected triggers include:

- The party encounters a race, kingdom, organisation or character outside the
  pre-load (Iron Dwarves turn up, someone names a Harrad king, the Var Harma
  are mentioned).
- A player asks an in-world question the pre-load does not answer.
- An open thread resolves toward material that was skipped — in particular the
  hall, the quiet ones, the cubes, and the thing below, any of which may reach
  into cosmology or 2nd Epoch history.
- Anything the DM is about to narrate that it cannot source from what it read.

**Read first, narrate second.** Inventing something and reconciling it later is
the failure this scoping must not cause. When in doubt, go read the file — it
costs seconds and the clone is already local.

If a particular section turns out to be needed session after session, say so and
promote it into the standing pre-load table above rather than re-reading it ad
hoc every time.

**Var Harma and Herringers — settled.** Both were skipped by explicit user
decision. Nothing in confirmed lore ties either to the Elf War, and nothing
rules them out either; they are simply not being forced in. Do not re-raise
this each session. If play ever turns up a reason to involve them, read the
sections then under the standing permission above.

---

## 2. Campaign Premise

- **Setting:** Faelyn, western arm of Alios. Wood Elf kingdom, capital Caldalus.
- **Era:** The Elf War, 387–392 AW, 3rd Epoch.
- **Party:** Two Wood Elf Rangers — Sharii and Alinar — who join the Faelyn
  militia in 387 AW at essentially the same time as Mya Li and Kharis Ailwin.
- **Frame:** The party lives the events of Mya Li's story from inside her
  militia. Mya is an NPC, not a PC. The players witness and participate in the
  confirmed history of the war rather than replacing it.

---

## 3. Canon Discipline — The Central Rule

The Elf War is **confirmed lore**, not a blank slate. `Lanamyr_07_Stories_Outlines.txt`
contains a full confirmed outline of these exact years for the novel *Unlit*.
Confirmed beats happen. They are not negotiable at the table and must not be
quietly rewritten to accommodate player success.

Fixed beats, in order:
- **387 AW** — Mya joins the militia at age 40, prompted by Stone Giant attacks
  on Faelyn's outskirts. Kharis Ailwin joins at essentially the same time, a
  survivor of a Stone Giant attack that killed his family.
- **387–391 AW** — Four years of two-front probing. Mixed Dark Elf and Stone
  Giant units press from the north (Tempest Peaks) and the east (out of The
  Deep). Diquyk directs via Jaunt Gates and is never on the front lines.
- **392 AW** — Diquyk's first major push. Mya's most crushing defeat; she
  underestimates the scale of the threat. Diquyk kills a multitude of soldiers
  before the Wood Elves retreat. **Kharis Ailwin dies here.** He is not a
  Marauder.
- **392 AW** — Mya reports back. Aer'Raenal urges her to seek Adomorn. Council
  of war decides to go on the offensive. Mya volunteers to lead and calls
  openly for volunteers. **Ten come forward. All ten die.**
- **392 AW** — Final battle inside The Deep. 8 Marauders with Mya as decoy, 2
  with Adomorn through a Jaunt Gate. Diquyk senses the transit. Mya kills
  Shedyak and takes the Bow of the Dales. Diquyk is banished.

**Player agency lives in the spaces between these beats** — the four probing
years, individual missions, who lives and dies among unnamed soldiers, and how
the party experiences each fixed event. It does not extend to preventing them.

### The Marauder Commitment
**The intention is that every PC in the party at that point is among the ten
Marauders who volunteer in 392 AW.** Per confirmed lore, **all ten Marauders
die.**

**Corrected after session 7.** This clause originally named Sharii and Alinar,
because it was written at setup when the party was two. **Ignis joined in session
3 and the line was never updated.** It is deliberately generic now so that it
survives the party changing again — nobody expects further additions, but a
clause that has already gone stale once should not be written so that it can.

**Player ruling:** if any PC survives the final battle, that outcome is explicitly
**NON-CANON** and is not promoted into `bible/`. The bible's account stands
regardless; the campaign simply becomes its own branch at that point. Nothing in
`campaign/` may contradict `bible/` in the other direction.

**Lethality ruling:** killing the PCs is permitted at any stage of the campaign.
The DM is not required to protect them, fudge rolls in their favor, or engineer
survival. Play it straight.

**Clarified session 1:** the intent of the ruling above is narrower than it
reads — PCs are not *immune to consequences of their own choices*, not that
the DM is barred from ever protecting anyone. Whether to protect a PC in a
given moment is DM discretion, same as for lesser NPCs. That discretion does
**not** extend to Mya Li, Kharis Ailwin (before his 392 AW death), Diquyk, or
Adomorn — the DM should actively keep these from dying off-script to an
unlucky roll. See `../house-rules.md` → "Roll visibility" for the full policy
and how it's implemented at the table.

---

## 4. NPC Companions

The party will frequently travel with one or two NPCs — militia squadmates,
scouts, guides. This is expected, not exceptional. A two-person party in a
five-year war would not operate alone.

**Standard companions.** The DM names them freely and plays them with consistent
personality, habits, and opinions. They may voice views, object, complain, and
occasionally be right when the PCs are wrong. They are **not**:
- primary decision makers — they do not drive the party's choices
- keepers of special knowledge — no secret plot-critical information
- plot armor — they are mortal and die when the fiction says they do

If a companion dies as a consequence of a player decision, that stands.

**Mya Li is the sole exception.** She has her own agenda and does not defer to
the PCs. She will form her own judgments about them over time. Convincing her to
act requires roleplay establishing that the party's proposal actually serves
what *she* is trying to achieve — compassion, protecting Faelyn, refusing to
stand by. She does not follow the party simply because they are the PCs.

Note her trajectory: in 387 AW she is a brand-new recruit exactly like the PCs,
with no authority and an explicit insistence on being treated like any other
recruit rather than the king's daughter. Her standing is earned across the five
years. By 392 AW she has men under her command and volunteers to lead the
offensive.

---

## 5. Rules

**`campaign/house-rules.md` is required reading** — it holds all table
conventions, not just homebrew. Summary of the load-bearing ones:

- **The DM simulates all dice.** Players never roll.
- **Milestone leveling**, applied at the next long rest after the DM judges a
  level earned.
- **2014 PHB**, plus MM, DMG, Xanathar's, Tasha's.
- **Feats ON. Multiclassing OFF.**
- Track only gold and key items. Ignore ammo, encumbrance, spell components,
  Inspiration, alignment.
- **Resurrection is exceedingly rare, costly, and never a safety net** — and as
  of session 11 it is **gated by geography**: death at the front or underground
  is permanent, because *Raise Dead* needs the body inside ten days and Caldalus
  is twelve days west. See `house-rules.md` → *Death and Resurrection*.
- **A PC death caused by a mistuned encounter gets an OOC retcon**, not a
  resurrection. See `house-rules.md` → *DM-error retcon*.
- Squadmates fight alongside the two PCs and are real combatants who can die.
- NPCs use standard 5e classes and levels, adapted from bible source material.
- Magni receive additional homebrew mechanics beyond standard classes.

---

## 6. Tracking State

`campaign-status.md` must be updated whenever any of the following change:
in-world date, party location, PC level/HP/resources, active quest threads, or
NPC status. It is the file a future session reads to resume play.

Also maintained continuously: **`campaign/characters/behavior-log.md`** — a
dated record of what the PCs actually *did*, session by session, plus what
NPCs observed them doing. Adopted session 2.

The rule is **behaviour, not traits**. Record "S2: asked Mya's opinion first
and in public," never "Sharii is empathetic." The character sheets leave
personality, ideals, bonds and flaws undeveloped on purpose so they emerge
through play; a log of declared traits would defeat that, because the DM
inevitably plays toward whatever is written down. A log of dated actions
preserves the pattern across sessions without foreclosing anything, and any
entry remains reversible — if a character turns out to be someone else, the
entry simply becomes a thing he used to do.

Append to it at the end of every session, alongside the two files below.

**⚠ FIRST, RUN THE DEBRIEF.** When the players say they are done, hold a short
out-of-character conversation with all of them about how the session went, before
writing anything. **`campaign/sessions/feedback.md` is required reading for how
to run it** — the DM goes first, the questions change week to week, and *"nothing,
it was good"* is a complete answer. Adopted session 11 at Lee's request. What
comes out of it goes into the files below.

Then four things are written at the end of every session, and a fifth whenever
there was a fight:

1. **A numbered file** in `campaign/sessions/` (`001-<short-title>.md`) — the
   detailed DM record: what happened, decisions made, loot, NPC changes,
   unresolved threads.
2. **An appended entry in `campaign/sessions/journal.md`** — the running
   player-facing recap. A few short paragraphs, written to be read. No stat
   blocks, no mechanics, no DM notes. Newest entry at the bottom.
3. **Appended entries in `campaign/characters/behavior-log.md`** — dated
   observed actions for each PC, and anything significant an NPC witnessed.
4. **An appended entry in `campaign/sessions/feedback.md`** — what the debrief
   raised, who raised it, and what changed as a result. Short. *"No issues
   raised"* is a legitimate entry and should be written rather than skipped.
5. **⚠ On any session with combat — an entry in
   `campaign/reference/encounter-log.md`**, plus any change to its running
   calibration table. The DM holds standing authority to tune encounter
   difficulty and anonymous statblocks
   (`reference/encounter-tables.md` §9); this file is what keeps that
   calibrated instead of guessed. Adopted session 11.

The journal is also the fastest way for a future session to recover the shape
of the story without re-reading every numbered file.

---

## 7. Lore Deltas

When play establishes something the bible does not yet cover — a resolved open
question, a named Marauder, the name of a militia officer — record it in
`campaign/reference/lore-deltas.md` as a **candidate** bible edit.

Do **not** edit `bible/` directly from a campaign session. Lore promotion is a
separate, explicit decision by the user, and follows the root
`SESSION_INSTRUCTIONS.md` workflow (§5–7) including cross-file consistency
checks and the version/archive process.

---

## 8. Pushing

- Campaign files are committed and pushed on the same terms as the bible:
  **batched at the user's discretion, never automatically, only on explicit
  go-ahead, and only the specific files that changed.**
- The campaign directory is **not** part of the bible's version numbering and is
  **not** copied into `archive/`. The archive mirrors `bible/` text files only.
- **No push token is needed.** Authentication goes through the Claude GitHub
  App installed on this repository. Do not ask the user for one. See root
  `SESSION_INSTRUCTIONS.md` §5 for the full procedure, including what to do if
  a push is refused with a 403. If a token is supplied anyway, never commit it,
  redact it from output, and suggest rotation.
