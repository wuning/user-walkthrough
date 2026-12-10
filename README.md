# user-walkthrough: Novice & Expert Walkthrough for Claude Code

[![License: MIT](https://img.shields.io/badge/License-MIT-0066FF.svg)](./LICENSE)

> **Before you ask AI to write tests, ask it to be a user first.**
> A Claude Code skill that sends two agents into a real browser: a novice who only knows the URL, and an expert who checks against your spec. · [繁體中文說明](./README.zh-TW.md)

---

## Why

Tests written by reading the code only check what the code *says* it does. Real usage is where you hit a modal covering the submit button, the most urgent item sorted last, or a field you can't reach on mobile.

This skill makes Claude:

1. **Send a novice** with a scenario, a URL and 3 to 5 tasks. No source code, no spec. Screen only, desktop and mobile.
2. **Send an expert** with your spec, checking roles, states, calculations and edge cases.
3. **Verify the worst findings itself** before telling you, so one agent's misunderstanding doesn't become your to-do.
4. **Hand you one ranked table**: worth fixing, just document it, later. You decide what is correct.

It never edits your code. It finds problems and writes a report.

## Install

Requires [Claude Code](https://claude.com/claude-code), Node.js, and Playwright in the project you want to test:

```bash
git clone https://github.com/wuning/user-walkthrough ~/.claude/skills/user-walkthrough
cd your-project
npm i -D playwright
npx playwright install chromium
```

To use it in one project only, clone into that project's `.claude/skills/user-walkthrough` instead. Update with `git pull`.

## Use

In Claude Code, say something like:

- "Do a novice and expert walkthrough of http://localhost:5173"
- "Walk through this prototype as a new user and find usability issues"
- 「新手老手走一遍這個原型」

Give it the URL, who your users are, and your spec if you have one. Screenshots and throwaway scripts go in your project's `tmp/walkthrough-<date>/`.

## Wishes & Bug Reports

This is a small side project and I read every issue.

- **Want a feature?** [Make a wish](https://github.com/wuning/user-walkthrough/issues/new?template=feature_request.yml): tell me what you were trying to do.
- **Something broken?** [Report a bug](https://github.com/wuning/user-walkthrough/issues/new?template=bug_report.yml) with your Claude Code version and what you were testing.

English or Chinese are both welcome.

## Credits

The idea comes from Cab (CabLate)'s article [叫 AI 寫測試之前，先叫它當一次使用者](https://cablate.com/articles/ai-explore-before-writing-e2e-tests). This skill is an independent implementation, refined on real prototype reviews.

## More small tools

- [Aerie](https://github.com/wuning/aerie): a mobile viewer and PWA for your Eagle library.
- [Homing](https://github.com/wuning/homing): drop files on a Mac icon and AI renames them or files them into the right folder.

## License

[MIT](./LICENSE). Copyright (c) 2026 Evelyn Wu.
