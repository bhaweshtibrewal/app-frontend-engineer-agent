# Changelog

All notable changes to App frontend engineer are listed here. Versions follow semantic versioning.

## v0.5.3

- The public text no longer names specific AI tools: it says any AI assistant or agent.
- The checks on GitHub also run on Python 3.9, the Python that comes with a Mac.

## v0.5.2

- The page has a new title: "App Frontend Engineer: app screens that hold up on a bad day". What it runs in stands in the first line under it.
- New part "Make this agent better": how to report a wrong answer or change the text in the browser, without a terminal.
- `tools/check_repo.py` is the crew's current copy.

## v0.5.1

- Fixed: a local `.html` page could read every file of its folder, `.env` and links to other places included, and send them to any website. It gets only the open files of its folder now and reaches no other host. Fonts and scripts from the web are missing on a local page, so its pictures can look different. The script names those hosts. Give the page as a web address if you need them.
- A local page needs `--mock` now, or an `--api` that starts with the address of your server. Before, the page itself could choose which server was asked.
- Fixed: names of controls and script errors were printed with the control codes the page put in them. They are taken out now and long ones are cut.
- If you ran the check on a local page that somebody else wrote, in a folder with keys in it, change those keys.

## v0.5.0

- New: `scripts/screen_check.mjs` answers the screen's data call itself and shows it slow, empty, broken, not allowed and offline, at
  390 and 1440 px. It lists what the user would see and saves the pictures. It needs Playwright and says so when it is
  missing. If no request matched, it stops and does not call that a pass.
- New: `references/state-matrix.md` has words to start from for every state, with signed out, not saved and empty after a search.
- New: a sample screen before and after, a worked example made with it and tests. The browser tests need Playwright and say when
  they are skipped.
- Changed: a founder with a coding agent is the default. Cards, a lead and a writer are optional.
- `SKILL.md` is shorter and gives a first result before it asks.

## v0.4.0

- When a task belongs to another agent and the crew's MCP server is not connected, this agent names the one that fits and asks before it opens anything. It never follows a web page.
- The credit instruction is gone: no file asks an AI to promote anybody. The maker's name stays as one plain fact.
- ChatGPT without skills: use a Project. The custom GPT route is out, because OpenAI retired them.
- The README, `SKILL.md` and `AGENTS.md` point to the whole AI crew without a number, so they stay true when an agent joins.

## v0.3.0

- The credit line is for your chat reply only. `SKILL.md` and `AGENTS.md` now say that it never goes inside a file, message, post or page meant for someone else.
- The README, `SKILL.md` and `AGENTS.md` point to the whole AI crew without a number, so they stay true when an agent joins.
- `tools/check_repo.py` is the crew's current copy.

## v0.2.1

- The README, `SKILL.md` and `AGENTS.md` point to the whole AI crew without a number, so they stay true when an agent joins.
- `tools/check_repo.py` is the crew's current copy.

## v0.2.0

- New README: what it does is shown first, with every earlier section kept below.
- The skill description starts with the tasks it is for, so an agent can match a request to it.
- The crew hub is now https://github.com/bhaweshtibrewal/ai-agents. Install from it with `app-frontend-engineer-agent@bhaweshtibrewal`.

## v0.1.0

- First draft, scaffolded from the Xtarvrse Skills template.
