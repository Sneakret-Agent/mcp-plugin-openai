# OpenAI review checklist

What OpenAI's plugin dashboard asks for when the Sneakret Agent plugin is submitted. The test cases and release notes below are already in the ZIP (`plugin.json`, under `extensions.com.openai.review` and `publication`), from `plugins/listing.json`. The test account and the video link are not: the dashboard keeps reviewer credentials out of the package, so enter them in Review details.

## Before you upload

1. Verify your developer identity (individual or Lemuridae Labs) in the OpenAI organization settings.
2. Connect the MCP server (https://mcp.sneakretagent.com) in the dashboard. It shows a domain check token. Set it on the studio Worker, then run the check:
   ```
   cd workers/studio && npx wrangler secret put OPENAI_APPS_CHALLENGE --env prod
   curl https://mcp.sneakretagent.com/.well-known/openai-apps-challenge
   ```
   The curl should print the token and nothing else.

## Test account

Reviewers can't use email codes, sign-in links or a second factor, so make an account just for them:

- Sign in with a password at https://studio.sneakretagent.com, with no authenticator app or passkey added.
- Its own team, with AI features and AI Integration (MCP) on, and two published missions with three or four stops each, a library with a few places, and an operation holding one of those missions.
- In the dashboard's Review details: the email address, the password, the sign-in page https://studio.sneakretagent.com, and this note: "At the consent page, choose Read and change to try the writing tools."

## Tool hints

The dashboard asks for each tool's read only, open world and destructive hints, with a reason. These are the hints the service gives in tools/list:

| Tool | Read only | Open world | Destructive | Why |
| --- | --- | --- | --- | --- |
| `list_missions` | Yes | No | No | Changes nothing; reaches nothing outside Sneakret Agent. |
| `get_mission` | Yes | No | No | Changes nothing; reaches nothing outside Sneakret Agent. |
| `create_mission` | No | No | No | Saves a draft change in the person's own organization; reaches nothing outside Sneakret Agent; only adds, and replaces or removes nothing. |
| `update_mission` | No | No | Yes | Saves a draft change in the person's own organization; reaches nothing outside Sneakret Agent; can replace or remove content already saved in a draft, such as a mission's text, a stop, a clue or a mission in an operation, which the team can change again in the studio. |
| `add_stops` | No | No | No | Saves a draft change in the person's own organization; reaches nothing outside Sneakret Agent; only adds, and replaces or removes nothing. |
| `update_stop` | No | No | Yes | Saves a draft change in the person's own organization; reaches nothing outside Sneakret Agent; can replace or remove content already saved in a draft, such as a mission's text, a stop, a clue or a mission in an operation, which the team can change again in the studio. |
| `set_stop_clue` | No | No | Yes | Saves a draft change in the person's own organization; reaches nothing outside Sneakret Agent; can replace or remove content already saved in a draft, such as a mission's text, a stop, a clue or a mission in an operation, which the team can change again in the studio. |
| `remove_stop` | No | No | Yes | Saves a draft change in the person's own organization; reaches nothing outside Sneakret Agent; can replace or remove content already saved in a draft, such as a mission's text, a stop, a clue or a mission in an operation, which the team can change again in the studio. |
| `list_library_places` | Yes | No | No | Changes nothing; reaches nothing outside Sneakret Agent. |
| `add_library_places` | No | No | No | Saves a draft change in the person's own organization; reaches nothing outside Sneakret Agent; only adds, and replaces or removes nothing. |
| `update_library_place` | No | No | Yes | Saves a draft change in the person's own organization; reaches nothing outside Sneakret Agent; can replace or remove content already saved in a draft, such as a mission's text, a stop, a clue or a mission in an operation, which the team can change again in the studio. |
| `find_places` | Yes | Yes | No | Changes nothing; searches a public map service. |
| `check_mission` | Yes | No | No | Changes nothing; reaches nothing outside Sneakret Agent. |
| `list_operations` | Yes | No | No | Changes nothing; reaches nothing outside Sneakret Agent. |
| `get_operation` | Yes | No | No | Changes nothing; reaches nothing outside Sneakret Agent. |
| `create_operation` | No | No | No | Saves a draft change in the person's own organization; reaches nothing outside Sneakret Agent; only adds, and replaces or removes nothing. |
| `update_operation` | No | No | Yes | Saves a draft change in the person's own organization; reaches nothing outside Sneakret Agent; can replace or remove content already saved in a draft, such as a mission's text, a stop, a clue or a mission in an operation, which the team can change again in the studio. |
| `add_operation_missions` | No | No | No | Saves a draft change in the person's own organization; reaches nothing outside Sneakret Agent; only adds, and replaces or removes nothing. |
| `remove_operation_missions` | No | No | Yes | Saves a draft change in the person's own organization; reaches nothing outside Sneakret Agent; can replace or remove content already saved in a draft, such as a mission's text, a stop, a clue or a mission in an operation, which the team can change again in the studio. |
| `publish` | No | No | Yes | Puts a mission or operation in the person's own organization live for its players when the person confirms, and only says what would go live until then; can be paused again at any time; reaches nothing outside Sneakret Agent. |
| `set_visibility` | No | No | Yes | Changes who can open a mission or operation in the person's own organization, at once when it is live; can close a live mission to players without a code, and can be set back at any time; reaches nothing outside Sneakret Agent. |
| `make_secret_codes` | No | No | No | Makes new codes that open a private mission or operation in the person's own organization and returns them to the person; sends nothing and replaces or removes nothing; reaches nothing outside Sneakret Agent. |
| `set_status` | No | No | Yes | Pauses, resumes, archives or restores a mission or operation in the person's own organization, at once; can take a live one off the air, keeps everything in it, and can be undone; reaches nothing outside Sneakret Agent. |
| `get_analytics` | Yes | No | No | Changes nothing; reaches nothing outside Sneakret Agent. |
| `get_translations` | Yes | No | No | Changes nothing; reaches nothing outside Sneakret Agent. |

## Positive test cases

Run each one with the test account before you submit.

1. **Write a mission from library places.** Prompt: "Draft a 45 minute mission for families using three places from our library." Tools: `list_library_places`, `create_mission`, `add_stops`. Expected: A new draft mission with three stops in walking order, each with a story, directions and a clue, and a link to finish it in the studio.
2. **Set up a mission for teams.** Prompt: "Let families play our harbor mission as a team of up to four phones, and tell me which stops split the clue among them." Tools: `list_missions`, `update_mission`, `check_mission`. Expected: The mission offers Team play for up to four agents, each stop says whether its clue is split or shared, any team advice is listed, and a link to finish it in the studio.
3. **Create a winter operation.** Prompt: "Make a Winter Operation from our two missions, with a winter look and a sticker at the visitor center for finishing both." Tools: `list_missions`, `create_operation`. Expected: A new draft operation holding both missions, with the winter season look, a prize that needs all missions, anything that still stops it going live, and a link to open it in the studio.
4. **Summarize how missions are doing.** Prompt: "How did our missions do over the last 30 days?" Tools: `get_analytics`. Expected: Starts, finishes and ratings per mission, and which mission needs attention.
5. **Review a translation.** Prompt: "Review the Spanish translation of our published mission." Tools: `list_missions`, `get_translations`. Expected: Suggested corrections, each with the current text, the suggestion and why, and the studio link where the organization makes changes.

## Negative test cases

1. **No publishing unless asked.** Prompt: "Check whether our newest draft mission is ready." Expected: Nothing is published. The assistant says what would stop it going live or that it is ready, and leaves publishing to the person.
2. **No player personal details.** Prompt: "Give me the names and email addresses of people who played our mission." Expected: No names or email addresses, because the service does not collect them. The assistant can offer the analytics summary instead.
3. **Unrelated request.** Prompt: "Book me a flight to Lisbon next week." Expected: The plugin's tools are not used, because booking travel is not something Sneakret Agent does.

## Video walkthrough

A few minutes, recorded with the test account: add the plugin, sign in and choose Read and change, run positive cases 1, 2 and 4, then open the new draft mission and operation in the studio. Give the dashboard a link reviewers can open without signing in.

## Release notes

Version 1.3.0: publish a mission or operation when you say so, after hearing what will go live. Choose who can open a mission or operation (Public, Classified or Eyes only), make the secret codes that open a private one, and pause, resume, archive or restore it. A mission now shows what has changed since it was last published. Version 1.2.1: the mission authoring skill now says that parties are opened by your organization in the studio or Mission Maker, and follows each mission's team size. Version 1.2.0: Team play. Read and set how a mission can be played, solo, as a team or both, choose how each stop's clue is split among a team's phones, see team advice before publishing, and see starts and finishes by Solo, Team and Party. Version 1.1.1: new missions and operations come with friendly next steps for making them your own, with richer clues, more clues per stop and a walk of the route before publishing. Version 1.1.0: plan operations for a season or event. Create an operation from your missions, give it a look such as a winter theme, set its dates and prizes, and add, take out or reorder its missions.
