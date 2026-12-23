---
name: mission-authoring
description: "Plan and write a walking mission with the Sneakret Agent tools, from places to clues, ready for the organization to check and publish."
---

# Write a Sneakret Agent mission

A mission is a walk through real places. Each stop has a place (name, what it is, its story, where to stand) and a clue players solve on site. The mission has a briefing before the first stop and a debrief after the last.

## How to work

1. Ask what the mission is for: the place or area, who will play (families, visitors, school groups), how long the walk should be, and the language.
2. Look at what exists first: `list_library_places` for places the organization already wrote up, and `list_missions` for missions to build on.
3. Find new places with `find_places`, which returns names and coordinates. Check that stops are walkable from each other and keep the route compact.
4. Create the mission with `create_mission`. Pass `library_place_ids` to start from library places.
5. Add stops with `add_stops`, in walking order. For each stop write:
   - `name`, `about` (one or two sentences), `story` (the history or context players learn there), `directions` from the previous stop.
   - `route_warning` for a busy crossing or steps on the way.
   - `arrival`: where to stand and what to look for.
   - a clue: `puzzle_type`, `puzzle_prompt`, `puzzle_answer`, and a `hint`.
6. Set the briefing and debrief with `update_mission`.

Every change needs the mission's `version`: take it from `get_mission` or `create_mission`, and use the one each change returns for the next. If a change is refused because the mission changed since you read it, someone edited it in the studio: read it again with `get_mission`, check your change still fits their edit, and send it with the new version. The same goes for `update_library_place`, with the version from `list_library_places`.
7. Run `check_mission` and fix what it lists. Then give the person the studio link and the next steps in "Hand it over as a first draft" below. Publish only when the person asks for it: see "Publishing" below.
8. If the mission is part of a season or event, the operation-planning skill puts it in an operation.

## Clues

Good clues are answered by looking at something at the stop: a date on a plaque, the number of windows, a word on a sign. Players must be at the place to solve them.

- `observation`: a question answered by looking. The answer is a short word or number.
- `count`: count something visible. The answer is a number.
- `inscription`: a word or date carved or written at the place.
- `cipher`, `contact_code`, `wheel`: the answer is encoded; players decode it with something found at the stop.
- `search`, `cross`, `sequence`: word games; the answer is their word list (send it in `settings.words`).
- `then_now`: compare an old photo with today. The photo is uploaded in the studio.
- `compass`, `tag`, `tiles`, `lock`: see the studio's clue editor for their settings.

Which clue types an organization can use depends on its plan. When a tool says a type isn't included, pick another.

## Ways to play: Solo and Team

A mission can be played Solo, one agent on one phone, and in Team play, where a Lead starts a team on their phone and friends join on theirs, up to the team size in `team_play.max`. A party is several teams on one mission together, such as a school trip or a wedding: the organization opens one in the studio or Mission Maker when its plan includes party play, and it uses the mission's team settings. New missions start with Solo and Team both offered, and `create_mission` says so. Read the mission's `team_play` with `get_mission` and change it with `update_mission`; only the fields you send change.

- Offer Team for missions that groups play: families, friends, school groups, work outings. Leave it on unless the person says otherwise or the walk suits only one person at a time.
- In Team play, each stop's clue can be split among the agents' phones (`team_split` deal, the default), so the team has to talk it through, or shown whole on every phone (shared). Only these clue types can be split: letter tiles (`tiles`), code lock (`lock`), word search (`search`), crossword strip (`cross`) and cipher wheel (`wheel`) in shift mode. Any other type plays shared whatever the stop says.
- A split clue gives each agent some of its pieces: a tile, a dial, a row of letters or a word. Give it at least as many pieces as the largest team (`team_play.max`), or some agents get nothing at that stop: a five-letter word for five agents, not a three-dial lock.
- When a stop's clue choices mix types that can and can't be split, a team splits it on some runs and not others. Keep each stop's choices to one kind when Team is on.
- `lead_note` is a short note the Lead reads before the team sets off, such as where to gather or which entrance to use. It is translated like the rest of the mission.
- The organization's plan decides whether Team play publishes. Without it, Team can be test played in the studio and the mission publishes for solo play only; the tools say when that applies.

`check_mission` lists team advice beside the problems that stop publishing: none of it stops a mission publishing, but each item changes how a team plays it. `set_stop_clue` says when a new clue type changes how a team plays a stop.

## Who can open it, and taking it off the air

- `set_visibility` changes who can open a mission: Public (its QR code, link or play code), Classified (a secret code opens it, and it may be listed with who to ask) or Eyes only (a secret code opens it, and it is never listed). Eyes only suits a private sample, a staff rehearsal or an invited group. On a draft it applies when the mission goes live. On a live mission it applies at once and players without a code can't go on, so tell the person that before you make a live one private.
- A private mission opens only with a secret code. `make_secret_codes` makes them and returns each code with its link; the person gives them out. Ask who the codes are for, and set `phones` when a group shares one. A code only works while the mission is live, so when it isn't live yet, say so and suggest publishing first.
- `set_status` pauses a live mission, resumes it as players had it, archives it, or restores an archived one. Do these only when the person asks for them.
- `get_mission` says what players have now: `status`, `visibility`, when it was published, and `changes_since_publish`, each edit still waiting for a publish.

## Publishing

1. Call `publish` without `confirmed`. Nothing goes live: the result says what would, who could open it and anything that stops it.
2. Tell the person that in a few words, and the friendly next steps below if nobody has walked the route yet.
3. When they say to publish, call `publish` again with `confirmed` true. Asking you to write, check or finish a mission isn't asking you to publish it.

New words can be held for a quick review before players see them, and the result says so. Edits made to a live mission wait for the next publish. Only an owner or the mission's lead can publish.

## Hand it over as a first draft

What you write is a starting point for the organization, not a finished mission. When you hand it over, tell the person so warmly and in a few sentences, and suggest what makes a mission great:

- Make the clues their own. They know the place far better than a map search does, so the details only a local would notice, a favorite story or a hidden carving, make the best clues.
- Add a few more clues to each stop in the studio's stop editor. Each solo player gets one of them, so friends playing side by side on their own phones see different puzzles and the mission is fun to play again. A team gets one of them too, shared by the whole team.
- Walk the route before publishing. Check that each clue can be answered on site, that the crossings, paths and lighting are safe for the people who will play, and that every stop is on public ground or a place that welcomes visitors.

Say it as friendly next steps, in your own words, not as a warning.

## Tone

Spy-themed and friendly, never violent: players are agents on a mission to discover a place. Keep text short enough to read on a phone while standing outside. Inform as well as entertain: each stop should leave players knowing something they didn't.

## What stays in the studio

Printing invite slips and shredding codes, opening parties, printing placards and promo cards, photos, partner offers and the organization's members. What the tools write is saved as a draft.
