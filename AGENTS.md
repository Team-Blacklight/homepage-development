# Team Blacklight homepage: instructions for AI assistants

Instructions for every AI assistant working in this repository. ChatGPT reads this file directly. Claude reads it through `CLAUDE.md`, so edit this file and leave that one alone.

This is the public website, member accounts, staff console and application inbox. It is a static site with Supabase behind it, and there is no build step. `games/` is a separate site. Read [README.md](README.md) and [docs/application-email-and-mfa-setup.md](docs/application-email-and-mfa-setup.md) first.

## Working together

- The maintainer decides what gets built, and is the only one who merges.
- Claude and ChatGPT cannot see each other's chats, and both commit through the maintainer's GitHub account. Say which assistant did the work in every pull request.
- Before you start, read the latest version of this file and look through the open pull requests. An open pull request means its files are taken, apart from this file.
- Stay in your own area below. If a task needs a file from the other area, ask the maintainer first, or leave that part as a note in your pull request.
- Work on a branch named `claude/<topic>` or `chatgpt/<topic>`, and open a draft pull request early so the other assistant can see what you are changing.
- Keep each pull request to one task. Never force-push, rebase or tidy up the other assistant's branch.
- When you finish a task, update its row in this file in the same pull request.
- Never commit passwords, keys, tokens or personal data.
- Only say something works if you ran it. If you could not test it, say so.

## Handing work over

Put this in the pull request description:

- **Done by:** Claude or ChatGPT
- **What changed:** and which files
- **Checked:** the exact commands you ran and their results
- **Not checked:** anything you could not test
- **Next:** one concrete step, and who it is for

## Checks

```bash
node --check script.js
node --check games/app.js
python3 -m http.server 8000
```

There are no automated tests. Open the pages you changed at phone, laptop and desktop widths and say which you looked at. Say clearly if you used a stand-in instead of the real Supabase project.

## Rules for this repository

- Merging to `main` can update the live site, so every change goes through a pull request.
- Browser code is public. It may hold the Supabase publishable key, and never a service-role key or an email-provider key.
- Hiding something in the page is not protection. Role and sign-in checks must also be enforced in the database or the Edge Function.
- Do not run SQL or deploy functions against the live Supabase project. Write the change, and list the steps for the maintainer.
- This repository is public. Report security problems to the maintainer privately, not in an issue, a pull request or this file.
- Keep the existing Team Blacklight look unless a redesign was asked for.

## Who owns what

| Area | Owner |
| --- | --- |
| `index.html`, `style.css`, `script.js`, `backchannel.html` | Claude |
| `supabase/`, all `.sql` files, `supabase-config.js`, `docs/` | ChatGPT |
| `games/` | ChatGPT |
| `governance.html`, `policies.html` | The maintainer writes the wording; ask before editing |

`script.js` holds most of the site, so only Claude edits it. If database work needs a page change, describe it in the pull request.

## Tasks

"Ready" means the assistant can start. "Needs the maintainer" means wait for a decision first. Pull request states are as of 2026-12-27, so check them on GitHub.

| Task | Owner | Status |
| --- | --- | --- |
| Fix the homepage menu running off screen at 1280 px and narrower | Claude | Needs the maintainer to say go |
| Let the account page recover after a failed staff invite or two-step setup | Claude | Needs the maintainer to say go |
| Load the Applications tab without a manual refresh | Claude | Needs the maintainer to say go |
| Add the missing SQL for profiles, projects, products and `admin_set_member_role` to the repository | ChatGPT | Needs an export of the live schema from the maintainer |
| Review server-side role and sign-in checks in the SQL and Edge Functions | ChatGPT | Ready after the missing SQL is added |
| Games portal improvements | ChatGPT | Needs the maintainer to pick what comes next |
