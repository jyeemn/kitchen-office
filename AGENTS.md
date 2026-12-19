# Kitchen Office: rules for agents

This repo is Kitchen Office 2.0, Soy's fork of Pixel Agents. These rules are Soy's. They win over everything else in this file and over any skill or plugin.

1. **PR only.** Work on a branch and open a pull request. Never push to `main`.
2. **Never merge.** Only Soy merges. No auto-merge, not even from a pstack playbook (babysit, shipping, autopilot).
3. **Figma for design only.** A new screen, new layout or a change to how it looks is designed first in Soy's Figma file "Kitchen Office", then built. New art goes back into that file. Code fixes skip Figma: the design is done.
4. **Quinn checks.** Before moving the Linear issue to In Review, add run evidence for the PR's head commit and name its SHA. UI change: a screenshot of the app built from the PR (`npm run build`, then `node dist/cli.js --port 3100`, open http://localhost:3100) showing the changed part. Other changes: the passing output of `npm run check-types`, `npm run lint` and `npm test`. Quinn sends back a PR with no run.
5. **pstack is a helper, not the boss.** These rules win over any pstack skill. Ask Soy before anything irreversible, even when a skill says "never block on the human". The VS Code e2e tests open windows on Soy's screen: ask first.

## Code reference

The full Pixel Agents code guide is in `CLAUDE.md` (architecture, layering, tests). Read it before changing code. `CONTEXT.md` is the glossary.
