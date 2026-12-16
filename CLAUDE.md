# Softshell Studios site: notes for Claude

Public GitHub Pages site (https://softshell-studios.github.io/). Everything here is
public, so never add personal names, addresses, phone numbers or account details.
README.md lists the pages and how publishing works.

## Rules

- **Only the owner commits and pushes**, using the studio identity (see README).
  Don't run git commit or push, and don't offer to.
- **Never delete files** without asking first.
- Plain HTML plus `assets/site.css`. No build step, no third-party scripts, fonts or
  trackers.
- **Brand names:** keep text brand-free ("your robot", "the robot's maker"). Brand and
  model names belong only in an explicit compatibility list.
- Privacy and terms pages: bump the "Effective" date on every change, and keep them in
  line with each app's Play Console answers (Data safety, App access).

## State (2026-12-16)

- Remora Check is now part of the Remora app (its free home screen). `/remora/privacy/`
  covers the check and the Play Billing unlock (15 December 2026; licence keys removed).
  Done 2026-12-16 (merge-plan phase 4): `/remora-check/` says the check is now part of
  Remora, `/remora/` describes the free check, demo and one-time unlock, the home page
  has one Remora card, and the nav links Remora and `/remora/compatibility/`.
  `/remora-check/privacy/` is unchanged (old URL); it's a policy page, so any change
  needs a new effective date.
- `/remora/terms/` is live from 15 December 2026, linked from `/remora/` and the footers.
  It names only "Softshell Studios": the owner keeps personal details off the site.
  If an LLC is formed, name it there and set a new effective date.
- No custom domain yet.
