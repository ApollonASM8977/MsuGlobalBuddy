# AGENTS.md — MsuGlobalBuddy

**Read first.** The owner's rules for every project (mandatory checklists, synchronisation at the start and end of every session, standing rules) are in `AGENTS-master.md`, in the owner's private repository `agents-rules`, cloned at `~/agents-rules` on each of the owner's computers and loaded automatically by the global `~/.claude/CLAUDE.md`. Apply them before anything else. If they are not in your context, read `~/agents-rules/AGENTS-master.md` first; if you cannot, ask the owner before working. This file only holds what is specific to this project.

## This project

- **What it is**: MSU Global Buddy+, a buddy-matching application for international students (web and Android APK).
- **Category**: Personnel; public repository: nothing private may be written in it (no secret, no private matter).
- **Stack**: React 18 + TypeScript + Vite, Radix UI, Capacitor 8 (Android).
- **Install, run, test**:
  - `npm install --ignore-scripts`, `npm run dev`; `npm run build`, then `npx cap sync android` to rebuild the Android project.
  - The `android/` folder on the mini-PC is generated and NOT committed: never add it by mistake (`git add` only the files you changed).
- **Branches**: work and test on `stg`; `main` is production and only receives work the owner has validated, merged from `stg` on the owner's OK. A push to `main` deploys: nothing.
- **Folder**: mini-PC `D:\My Project\Personnel\MsuGlobalBuddy`; on another computer, `~/agents-rules/sync-all.cmd` clones it in the same place under that computer's root.
- **Where we are**: `README.md`; create `docs/agent/HANDOFF.md` (and the other traces of the master file) as soon as real work starts here.
- **Rules learned on this project**: none yet.
