---
name: user-walkthrough
description: Novice and expert walkthrough. Sends sub-agents to actually operate a web page or prototype in a real browser. The novice only gets a URL and tasks; the expert checks behavior against the spec. Each reports "what I saw" versus "what should happen", surfacing usability problems and spec mismatches that reading the code never reveals. Use when the user says "novice and expert walkthrough", "walk through it as a new user", "test this prototype", "find usability issues", "explore before writing E2E tests", "新手老手走一遍", "用新手視角走一遍", "找易用性問題", or wants to check something is easy to use before shipping. Only finds problems and writes a report; never edits the code.
---

# Novice and expert walkthrough (user-walkthrough)

Idea credit: Cab (CabLate), "Before asking AI to write tests, ask it to be a user first" https://cablate.com/articles/ai-explore-before-writing-e2e-tests . This skill is an independent implementation of that idea.

Core idea: tests written by reading the code only verify what the code says it does. Actually operating the page is what hits a modal covering a button, the most urgent item sorted last, a field you can't see on mobile. The AI walkthrough only digs up problems. What counts as correct, and whether to fix it, is the user's decision.

Reply to the user in the language they use.

## Before you start

1. **Test the latest version.** Check the project's changelog, recent commits or notes, and use file modification times (`stat`) to confirm you are testing the current build. It is easy to finish a walkthrough and then discover a newer build replaced it.
2. **Near a deadline or code freeze?** Only deliver the report. Split findings into "must fix" (broken links, misleading flows) and "just document" (known limitations, FAQ). Don't push to break the freeze.
3. **Local server gotcha.** `python3 -m http.server` does not send `charset=utf-8`, so a single-file HTML page with non-ASCII text in an inline script can render completely blank. Give the sub-agent this fix up front:

```js
await page.route('**/*', async r => {
  if (r.request().resourceType() !== 'document') return r.continue();
  const res = await r.fetch();
  r.fulfill({ response: res, headers: { ...res.headers(), 'content-type': 'text/html; charset=utf-8' } });
});
```

4. **Output location.** Screenshots and one-off scripts go in the project's `tmp/walkthrough-<date>/novice/` and `expert/`. Don't touch existing files.

## Prerequisites

- Node.js (a version supported by the current Playwright release)
- The Playwright package and Chromium where the agents' scripts run: `npm i -D playwright && npx playwright install chromium`

## How many agents

- **Default: two.** One novice, one expert, dispatched in parallel in a single message. A smaller, faster model is enough.
- **When the product has clearly different kinds of users** (for example buyers and sellers), send one novice per main user type, four agents at most. Don't add agents for the sake of it: every extra report has to be verified, and overlapping roles only repeat each other.
- Two agents can't share one browser session (such as a Playwright MCP browser). Have each write its own one-off Node Playwright script, launch its own Chromium, take screenshots, and look at them to decide the next step.

## Novice prompt essentials

- Give a scenario (who they are, why they came), the URL, and 3 to 5 concrete tasks.
- **No reading source code, specs or help pages.** Screen only. Find elements by visible text, role and label; never guess ids.
- Complete the tasks at 1440x900 on desktop, then check the home page and one detail page at 390x844.
- Stuck more than three times on a task: write it down and move to the next task.
- Report: for each task, the steps, what they saw, what they expected, where they got stuck (with screenshot file names); the 3 places they would most likely give up; words they didn't understand; mobile problems. 60 lines max.

## Expert prompt essentials

- Give the spec, help pages and recent decisions or change lists. Source code may be consulted, but judge by what the screen actually does.
- Before destructive checks (double-submit, deleting, changing roles), confirm with the user which test accounts and data are safe to change. Never run them against production data.
- Check: permissions per role, state transitions, calculations (days, overdue, numbering), filters, edge cases (refresh, double-submit, very long input, empty states, modals covering buttons).
- Keep "actually saw" and "spec says should" separate. Anything the spec doesn't cover goes under "needs the user's decision"; don't decide right or wrong yourself.
- Report as a table: scenario, steps, actual, expected (with source), severity (high = a user or reviewer would see the error directly), evidence file. Then list up to 6 core flows worth turning into Playwright tests. 70 lines max.

## After the reports come back (main conversation, required)

1. **Verify it yourself.** Pick the 2 to 3 most severe items from each report and reproduce them by looking at the screenshots or running a small script. Example: a novice reported "the gray button has no hint", but hovering actually showed a tooltip; the novice just never hovered. Passing that on unverified would mislead the user.
2. **Merge and rank** into one table for the user:
   - Worth fixing (causes confusion, blocks people, or shows something wrong)
   - Just document it (deliberate trade-off, prototype limitation)
   - Later
3. When novice and expert disagree (for example the novice says "switching roles changes nothing" while the expert confirms permissions differ), state who is right and why the novice felt that way. The second part is usually the design improvement.
4. The user picks what to fix. After fixes, rerun the same scripts to confirm.
5. Only after the user confirms which behaviors are correct, turn the core flows into real Playwright tests. Writing them earlier bakes today's bugs into the expected results.

## When not to use it

- Pure logic (calculations, format conversion): unit tests are enough.
- Exploration phase where screens change daily: do one walkthrough to log issues, don't write formal scripts.
- The user can't say what "should" happen either: clarify expectations first, or the agents will treat whatever they see as correct.

## More uses

- Portfolio or take-home assignments: turn the results into an answer for "how did you validate this prototype?", or a section on your AI-assisted process.
- You already have a wall of green tests but aren't sure they verify anything: use the expert view against the spec to find gaps.
