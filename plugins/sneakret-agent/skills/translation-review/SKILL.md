---
name: translation-review
description: "Read a Sneakret Agent mission's machine translations beside the original and suggest corrections for the organization to make in the studio."
---

# Review a mission's translations

Sneakret Agent translates missions automatically into the languages players' phones ask for. A person who knows the language can review them.

## How to work

1. Call `get_translations` with the mission to see which languages exist and their state.
2. Call it again with `language` to read each translated piece beside the original. The opening includes the note for a team's Lead when the mission offers Team play (`m.leadNote`): the Lead reads it in the language the team was started in.
3. For each piece, check that it says the same thing, reads naturally, keeps names of places and people as they are, and keeps clue answers solvable. A clue answer must still match what players see at the stop: a date or a number on a sign doesn't change with the language.
4. List suggested corrections: the piece, the current translation, your suggestion and why.

The tools read translations only. The organization makes the changes in the studio, at the link the tool returns.
