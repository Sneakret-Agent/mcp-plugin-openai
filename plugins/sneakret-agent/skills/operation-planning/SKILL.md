---
name: operation-planning
description: "Group Sneakret Agent missions into an operation for a season or event, such as a winter operation, with its look, dates and prizes, ready for the organization to check and publish."
---

# Plan a Sneakret Agent operation

An operation is a named set of missions that players start with one code, such as "Operation Winter Lights". Players see the missions they haven't played yet, can stop for the day and come back, and earn prizes as they finish them. The missions stay separate: the same mission can sit in several operations, so a spring operation can reuse missions from a winter one.

## How to work

1. Ask what the operation is for: the season or event, its dates, who will play, and what players can collect (a sticker at the visitor center, a badge, a treat).
2. Look at what exists: `list_operations` for operations already set up and what the plan allows, and `list_missions` for missions to put in it. If a mission it needs doesn't exist yet, write it first with the mission-authoring skill.
3. Create it with `create_operation`. Give it a name, a short story players read before they pick a mission, the missions in the order players see them, and a look.
4. Change it with `update_operation`: the name, story, look, dates, the order of its missions, or its prizes. Add missions with `add_operation_missions` and take them out with `remove_operation_missions`. Taking a mission out of an operation leaves the mission itself as it was.
5. Read it with `get_operation` to see its missions, prizes and anything that still stops it going live. Then give the person the studio link and the next steps in "Hand it over as a first draft" below.

Every change needs the operation's `version`: take it from `get_operation` or `create_operation`, and use the one each change returns for the next. If a change is refused because the operation changed since you read it, someone edited it in the studio: read it again, check your change still fits their edit, and send it with the new version.

## The look

An operation's look has four parts, each chosen from a list the tools describe: a theme pack, a seasonal touch, a landmark silhouette and a clue voice. `color` sets its accent color, and `dress_missions` decides whether the missions wear the operation's look while they are played as part of it.

For a winter operation, set `season` to `winter`, pick a theme that fits the place (`village` for a main street, `harbor_night` for a waterfront, `colonial_ink` for a historic district), a voice that suits the players (`playful` for families, `kids` for young children), set `dress_missions` to true so every mission looks the part, and choose a cool accent color such as `#2a6f97`. Tell the person what you picked and why, in a sentence, so they can change it.

## Prizes

Each prize says how many missions a player must finish (`need`, or `"all"` for every mission, which moves with the operation as missions are added), what they get (`title`), where to claim it (`claim_at`), how many days they have to redeem it once earned (`redeem_days`, or null for no end date), and optionally a few letters in front of the claim code (`prefix`). A prize can point at one of the organization's counters with `partner_id`, so players also see its address and usual hours; the organization sets counters and their hours up in the studio, on the Partners page. Leave `partner_id` and `redeem_days` out to keep what a prize already has. Prizes are sent as the whole list: keep each existing prize's `id` so codes players already hold stay with it. The plan sets how many prizes and missions one operation can have; when a tool refuses for that reason, say what the plan allows and leave the choice to the person.

## Before it goes live

- Every mission in it must be published, since players can only start live missions. `get_operation` lists any that aren't.
- A prize can't need more missions than the operation holds.
- An operation can't be more open than the missions in it. When a private mission needs to go in a Public operation, make the operation as private with `set_visibility` first, then add the mission. To make them all more open again, change the missions first, then the operation.
- `publish` puts it live, missions first and then the operation. Call it without `confirmed` to hear what would go live, tell the person, and call it again with `confirmed` true only when they say to publish. Publishing also brings a paused operation back.
- Dates are optional. Finishes count toward prizes only between `starts_on` and `ends_on` when they are set.

## Hand it over as a first draft

An operation you set up is a starting point for the organization, not a finished one, and so is any mission you wrote for it. When you hand it over, say so warmly in a few sentences and suggest the next steps: make each mission's clues their own and add a few more clues to each stop in the studio, so players see different puzzles; walk each mission's route to check that it's safe and every clue can be answered on site; and check with the place where prizes are claimed that they're ready for players. Say it as friendly next steps, in your own words, not as a warning.

## What stays in the studio

Printing invite slips and shredding codes, choosing its lead, printing its cards and posters, and translations. What the tools write is saved as a draft. `set_visibility` changes who can open it, and `set_status` pauses, archives or restores it: both apply at once, so do them only when the person asks. `make_secret_codes` makes the codes that open a private one.
