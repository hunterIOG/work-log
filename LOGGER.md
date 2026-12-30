# Work log

Daily summary of NomBot, GrantRadar and imnet work, written each night from Claude Code chats and git commits.

## 2026-12-28 (Monday)

*Active in Claude Code: ~0h 01m (estimate) · 0 commits · 1 messages*

**Summary:** Checked the fellowship hours log and found Dec 24 under-logged, with the correction proposed but not yet confirmed.

**Done**
- [Admin] Found **Dec 24** logged as 0.5 h, while transcripts suggest 3.5 h because News tab work ran later that day.
- [Admin] Confirmed **Dec 23** is logged at 7.25 h, and found no activity for Dec 25–26, about 0.25 h for Dec 27 and 0.75 h for Dec 28 as of the check.
- [Admin] Identified a limit in the **hours script**: it counts every Claude session, so its totals may include work from other projects.

**Next**
- Confirm the proposed **Dec 24 correction** to 3.5 h.
- Log **Dec 28 hours** once the day's work ends; the recommendation was to skip Dec 27's one minute of activity.
- Check what the second **"Log 2026-12-24" commit** (`8863a96`) changed.

## 2026-12-24 (Thursday)

*Hours worked: 0.5h · 0 commits · 48 messages*

**Summary:** Shipped imnet speed and usability fixes to dev, built NomBot's News tab, fixed its Stop button, and connected imnet to the GiveWiki API.

**Done**
- [NomBot] Fixed the **Stop button** so it restores your text without showing the turn twice; Stop-related journeys went from 39/48 to 48/48 passing, merged into release-dec22 (not deployed).
- [NomBot] Built the **News tab** with 8 topic chips and our own topic photos, merged into release-dec22 (not deployed); its new test passes 411 checks and cards appear in 0.24–0.27 s.
- [NomBot] Wrote a **news API hand-off note** covering endpoints, database fallback, data refresh and feed caveats.
- [imnet] Merged **PRs #33–#35** into dev, putting posters live there and keeping Discover fast as organizations post more.
- [imnet] Merged **PR #36**: the Sign up sheet opens at once, Home tabs show a loading skeleton, "Start a post" stays on Following and drafts survive filter changes.
- [imnet] Merged **PR #37**, adding a giving-day crowdfunding meter and removing the landing page's reassurance strip.
- [imnet] Connected to the **GiveWiki API** with a read-only key (news and match return 200) and moved IRS lookups to the new settings (PR #38, merged).
- [imnet] Merged **PR #39**: faster Discover and Home, plus poster-credit, cause-menu and giving-day label fixes; 155/155 tests passed locally, and one flaky CI test passed on rerun.
- [imnet] Restored **15 ASPCA images** whose local database records were lost in a reset.
- [Admin] Fixed the missing **progress bar** for the CI watch and merge job by registering it in the Status panel.

**Decisions**
- **News photos** come from our own library, matched by topic, because news rows have no images and publisher photos raise copyright and broken-link risks.
- **GiveWiki base URL** for imnet is `https://givewiki.vercel.app`, because the `nombot.vercel.app` redirect drops the authorization header.

**Next**
- **Warm landing redesign** for imnet (scene art drafted), followed by the AI giving partner split view.
- **News tab deploy**, then confirm the live page shows current news and address the "Gets Candid" wrong organization match.
- **Dependency triage** for imnet's 44 flagged vulnerabilities (2 critical, 12 high).

## 2026-12-23 (Wednesday)

*Hours worked: 7.25h · 17 commits · 50 messages*

**Summary:** Fixed and shipped the NomBot request-flood hotfix, and landed 56 organisation posters and Apple-detail polish for imnet Discover.

**Done**
- [NomBot] **Request flood** fixed with one config line, `optimisticRouting: false`. A new question or follow-up now sends 2–3 requests instead of about 30,000, checked on desktop and phone (12 of 12 request-count checks).
- [NomBot] **Side panels** still open and close correctly after the fix. 13 of 13 checks pass, with 0 requests while a thread sits open for 8 s.
- [NomBot] **Hotfix deployed** to live on top of the live build, with 0 restarts after the swap. Home loaded in 0.6 s and a research question returned a real answer.
- [NomBot] **Outage** diagnosed and cleared. Live hung for about 45 minutes with the app at 84% CPU and no log lines, and was restarted. The flood is the likely cause but isn't proven.
- [NomBot] **Stop on a follow-up** now puts its words back in the box and leaves the thread as it was (commit ef5a4aa).
- [imnet] **Fine-detail audit** merged in PR #32. Off-scale corners fell from 45 to 0, low-contrast text from 64 to 4, phone fields under 44 px from 16 to 0, and small touch targets from 812 to 486.
- [imnet] **Icon centring** fixed for the Share plane and 3 other icons. The Share plane in the action bar went from 2.5 px off to 0.5 px, and the regression test fails on the old code.
- [imnet] **Tab bar blur** works again. The bar moved out of the header, and the phone action icons now sit on one line.
- [imnet] **Poster pins:** 56 fictional organisations each got a poster from simulated comms-team agents, merged in PR #33. Every number on all 56 matches the organisation's own data.
- [imnet] **Discover** shows posters whole and uncropped, and post pages use a 4:5 frame. The test suite passed 149 of 149.
- [imnet] **Poster lookup** now runs as one query with an index, merged in PR #34 and finished in PR #35. It was up to about 294 requests per page load. Nearby events and help cards also start before the org list loads.

**Decisions**
- [NomBot] **Hotfix alone:** ship the flood fix by itself, because live can hang on any new question and the release branch still carries the misspelled-donor bug.
- [imnet] **Message posters:** use organisation-style posters with no invented facts and no fake photos of people. Real organisations (ASPCA, Packard, Tabard) get none.
- [imnet] **Skip poster-lookup migration at first:** database work was paused, so per-organisation queries came first and the one-query fix followed later.

**Next**
- [imnet] **Test B-067** failed in 2 of 3 full runs, so it is flaky and needs a look.
- [NomBot] **Release-dec22** ships once the misspelled-donor fix lands and is checked in the browser.

## 2026-12-21 (Monday)

*Hours worked: 5.5h (10:00am–7:35pm, 244 min inactive removed) · 0 commits · 54 messages*

**Summary:** Shipped four imnet PRs (Mac-style desktop sidebar, quieter landing page, Apple-style interaction audit, ordered one-tap saves) and ran Apple HIG audits on NomBot, ending with a `hig-fixes` branch with 0 regressions.

**Done**
- [imnet] **Landing page** restyled in the Institute on Generosity (IoG) site's look and copy: one system font, no headline periods, hero "Generosity Together With your Friends", and a photo collage that rotates a tile every 3.5 s. Cut 5 more copy lines after a before/after review (PR #25).
- [imnet] **Font audit** found serif and monospace text and two overlapping font settings. They are now one font, and test B-054 checks 4 pages.
- [imnet] **Codex audit** now runs in the background after each code change (`gpt-6.3-astra`). Over the day it found dozens of real issues, most already fixed.
- [imnet] **Repetition fixes:** Codex's 30 findings were cleaned up. The header has one "Join or sign in" link, there is one Follow per organization, "Foundation Foundation" is gone, and demo notes no longer repeat. Next.js upgraded to 16.4.6, leaving 0 production vulnerabilities.
- [imnet] **Mobile pass:** new `npm run check:mobile` checks 18 pages at 390px. Fixed field zoom, truncated names on Discover and Giving, tap areas and badge sizes. Seven phone layouts shipped in PR #23, and test B-059 fails CI on sideways scroll.
- [imnet] **Apple-style UI** (PR #24) adds a phone bottom tab bar, a Mac-style desktop sidebar, Large Titles, borderless cards, bottom sheets, cross-fade page changes and map pin grouping. Phone check is clean on all 19 pages, and 128 e2e tests pass.
- [imnet] **Interaction audit** (PR #26) fixed Codex's 21 findings plus follow-ups. Follow now updates in place, every button shares one 97% press, small targets get 44px hit areas, and failed saves flip back with an error. 129 e2e tests pass.
- [imnet] **Ordered saves** (PR #27, B-065) give each one-tap save a per-tab order and a cross-tab lock, so on-then-off ends off. Proved with 2 live database connections. Feed filter pill now switches in 0.07–0.15 s (B-066). Unit 221/221 and e2e 129/129 pass.
- [NomBot] **HIG checklist and audit:** Apple's web-relevant rules are now 8 new user-sim metrics (26 → 34). Live NomBot passed 3 of 8 checks on desktop and 4 of 8 on phone. A second design-craft review found live research answers blank for 35 s before timing out.
- [NomBot] **`hig-fixes` branch** (a57470f, pushed, not merged) has 0 regressions on 134/134 stress tests desktop and phone.

  | Metric | home-chips | hig-fixes |
  |---|---|---|
  | Blank page over 1 s | 1 | 0 |
  | Home focus stops at 3:1 or better | 3 of 29 | 27 of 29 |
  | Phone tap targets under 44 px | 91 of 304 | 12 of 304 |
  | Chips and tabs shown by color only | 2 | 0 |

  Also fixed a pronoun bug ("she" was changed to "the") and narrowed the "Musuem" rule to hide 0.3% of home tiles.
- [Admin] **Hours logged:** Dec 18 at 0.25 h, and Dec 21 as 6 h in the Project Planner.

**Decisions**
- [imnet] **Volunteer-hours note stays removed**, so the form has no note about who sees logged shifts. Codex won't flag it again.
- [imnet] **Headline kept** as "Generosity Together With your Friends", and Codex flags on it are skipped from now on.
- [imnet] **Ordered server writes built** after the choice to close the rare "on, off, then close page" hole.
- [NomBot] **Typo-fix cost accepted:** typo fixes went from 85.4% to 84.8% right, with 0 wrong fixes.

**Next**
- [imnet] **Apply the migration** with `db:push` at launch. No live project is linked yet.
- [NomBot] **Review and deploy `hig-fixes`**, then run `aws login` to check whether live research is down from credits.
- [NomBot] **Wake hunty** so heavy test runs leave the Mac.

## 2026-12-19 (Saturday)

*Active in Claude Code: ~0h 31m (estimate) · 0 commits · 9 messages*

**Summary:** Shipped and merged the Codex usage meter for the progress-bar plugin, fixed a lock race, and diagnosed why the meter didn't show on Hunter's Mac.

**Done**
- [Admin] **Codex meter** built and merged as PR #10 (progress-bar 0.38.0). It shows `Codex 1% 7d` beside the Team meter, refreshes every 30 minutes at no token cost, and has its own `codexMeter` switch. Tests went from 366 to 376 passing.
- [Admin] **Stress-test loop** on PR #10 passed all 10 scenarios in 3 clean rounds in real Claude Code sessions. It covered 30 real Codex calls, no leftover processes and no memory creep.
- [Admin] **Lock race** fixed in PR #11 (0.38.1) and merged. Both meters now share one lock helper, `hooks/lock.ts`. Orders that called twice dropped from 512 to 0 (2 sessions) and from 1,566 to 0 (3 sessions). Tests went from 376 to 380 passing.
- [Admin] **Codex not found** on Hunter's Mac was diagnosed. Codex is installed under nvm, which the plugin didn't search, and the stress loop missed it because its terminal already had nvm on the path.
- [Admin] **nvm lookup fix** is open in PR #12 (0.38.2). It searches nvm, volta, fnm, mise, asdf, bun, npm-global, pnpm and Homebrew, and the Team meter and Connectors tab use the same lookup. The meter showed in 3 of 3 bare-path sessions, up from 0 of 1. Tests went from 380 to 383 passing, with 13 new shell lookup tests.
- [Admin] **Codex usage check** found 1% of the weekly limit used, resetting Wed Dec 23.
- [Admin] **Keith message** drafted, asking him to top up the Claude API credits that power GiveWiki research mode.

**Decisions**
- [Admin] Both meters share **one lock** instead of separate fixes, so they can't both probe at once.
- [Admin] The nvm fix was **tested in a bare-minimum environment**, because that is the gap the first stress loop missed.

**Next**
- [Admin] Merge PR #12 so the update brings the Codex meter fix to the installed plugin.
- [GrantRadar] Run `aws login` to check the live GiveWiki server for API credit errors.
- [Admin] Check why hunty is offline over SSH (Tailscale shows it offline).

## 2026-12-17 (Thursday)

*Hours worked: 1.5h (11:36am–5:41pm, 277 min inactive removed) · 0 commits · 42 messages*

**Summary:** Moved heavy NomBot test work onto the hunty Linux machine, cleared home-chips with 0 regressions, and refreshed hunty's test database to match live AWS.

**Done**
- [NomBot] **hunty worker** is set up: a production GiveWiki build takes 33 s there, with 3 dispatch scripts on the Mac to start jobs, check status and set up branch folders.
- [NomBot] **home-chips** passed the full stress test with 0 regressions: 130/134 on desktop and phone, the same as the live build (a92cdb9). The chip test passed 80/80.
- [NomBot] **Stress test failures** were 4, shared by both builds: 2 from hunty's missing API key (research mode off) and 2 from the test expecting a `localhost` address.
- [NomBot] **User sim on hunty** ran with Claude driving hunty's own Chromium and scored home-chips the same as live, 9/25 on both. The score was held down by hunty's setup gaps.
- [NomBot] **Existing issues found** by the sim on both builds: a $275.9M income header that is the 2023 figure while the 2024 table shows $241.6M, a "$1.6B in listed grants" figure that looks wrong, a stale heading after closing a chip panel, clipped buttons in the Research chip panel, a "30 results" vs 164 count mismatch for screen readers, and 13 px text below the 14 px minimum.
- [NomBot] **Database copy:** a full export of live AWS (14.5 GB, read-only, 2 h 26 min) was restored on hunty in 47 min with 0 errors. It now matches live: 184/184 tables, 143 migrations, 2,044,150 orgs and 6,418 news stories. User-data tables came over empty.
- [NomBot] **Live check:** WayToMatter's base URL is unchanged and the endpoints are up, with 0 crashes in the 24 h since the 11:16 AM PT fix.
- [Admin] **Hours logged** for Dec 15 (3.75 h) and Dec 16 (3 h) in `hours.json`.
- [Admin] **Codex usage** is 1% of the weekly limit, on the premium seat, resetting Wed Dec 23.
- [Admin] **Fellowship schedule** gathered: fall product final delivery is Mon Jan 18 and the program ends June 16.

**Decisions**
- [NomBot] **Full database copy** instead of only the 22 missing tables, because 24 migrations also changed existing tables and a partial copy would still differ from live.
- [NomBot] **Copy streamed over Tailscale** straight to hunty, because the AWS server's role can't write to S3 and this needed no permission changes or AWS keys on hunty.
- [NomBot] **Tests use a local copy** instead of production AWS, to avoid load on live users and a roughly $380/month test clone.
- [NomBot] **Sims run on hunty** with Claude driving hunty's Chromium, which takes the load off the Mac.

**Next**
- [NomBot] **Signed-in check** for home-chips, then deploy once approved.
- [NomBot] **Research mode on hunty** needs a working API key before answer quality can be tested.
- [NomBot] **Old Nov 18 database** (65 GB) awaits a decision on whether to drop it.

## 2026-12-16 (Wednesday)

*Hours worked: 3h (8:16am–4:05pm, 288 min inactive removed) · 0 commits · 1 messages*

**Summary:** Diagnosed a GiveWiki out-of-memory crash loop and prepared a fix that is waiting on approval. Three other changes are built but not yet deployed.

**Done**
- [imnet] **GiveWiki crash loop** diagnosed. It has crashed 20+ times since 21:35 UTC on 12/15. A crash comes every 10–12 minutes, each followed by about 6 minutes of downtime.
- [imnet] **Server fix** prepared: turn off the startup warm-up that fills memory, turn off crash dumps, then restart. It is held for approval.
- [imnet] **B1 median tile** built on its own branch. It is waiting for the combined deploy.
- [imnet] **B14 + B19 changes** pass their tests. The last suites are still running and nothing is committed yet.
- [imnet] **Match fix** passes its regression test. The last tests are still running and nothing is committed yet.

**Decisions**
- [imnet] **Fix held for approval:** the server change (warm-up off, crash dumps off, restart) waits for an explicit yes before it runs.

**Next**
- [Admin] **AWS sign-in** has expired again. Sign in again, then apply the GiveWiki fix.
- [imnet] **Combined deploy** of B1, B14 + B19 and the match fix once the remaining tests finish and the work is committed.

## 2026-12-14 (Monday)

*Hours worked: 4.25h (9:13am–6:32pm, 304 min inactive removed) · 0 commits · 111 messages*

**Summary:** Renamed the product from NomBot to PhilWiki to GiveWiki and launched it open to everyone. Also built the wiki-edit features and a UI/UX pass, and fixed the invoice hours.

**Done**
- [NomBot] **PhilWiki rename** went live (commit 6c212fa). It has a blocks logo, a "Sign in to PhilWiki" card and the "Test version" footer removed. 134 scenarios on desktop and phone showed 0 failures, with p90 at 7 s desktop and 4 s phone.
- [NomBot] **Home page cleanup** shipped. It adds one aligned column, quieter live-ticking stats (about 2 ms per check) and a chip list that swaps into a fixed area so nothing shifts (CLS 0).
- [NomBot] **Wiki features** built: "Add a missing organization" and "Suggest a change", reviewed at `/admin/wiki`. Org pages show only the newest approved Community note, and 107 checks passed. A sidebar "Add an organization" item was added.
- [NomBot] **"Claim your page"** built (commit 449b032, 184 agent checks). It has domain-verified claims, an "Added by the org" badge and a "From the organization" box. It is local only, not deployed.
- [NomBot] **GiveWiki launch** deployed. It has the new name and tile "G" logo, and anyone can read without signing in. The copy is at grade 8 or below, and AI cost caps are in place (3,000 calls a day across all signed-out visitors). Search engines can index it. Migration 154 is live, and the philwiki and nombot links redirect to givewiki.vercel.app.
- [NomBot] **Contact us form** is live, replacing the beta note. It takes text, up to 3 images and an email. Submissions land at `/admin/feedback` and also email Hunter through a Google Apps Script mailer. The first MailApp attempt silently dropped mail, so it was switched to GmailApp, and a real live test arrived.
- [NomBot] **Live real-user sweep** of givewiki.vercel.app found 33 bugs: 2 serious, 12 confusing, 19 polish, with 0 console errors.
- [NomBot] **UI/UX loop** fixed 22 display bugs (commit 40300a1). PFD went from about 88 to 94 on desktop and from about 84 to 94 on phone, with 0 regression failures. The agent's phone check caught 2 more bugs, which were fixed and rechecked.
- [NomBot] **Production database** gained the new review tables (migration 154, with 152 and 153 approved for deploy time).
- [Admin] **Invoice for Dec 1–14** finalized at 59.5 hrs, $3,570, after capping Dec 9 at 8 and cutting Dec 5 to 4. Five missing days were logged, the invoice was pushed (commit a0d6baf), and a Gmail draft was prepared, not sent.
- [Admin] **Clerk app** renamed to GiveWiki, so sign-in code emails now match.

**Decisions**
- **Open viewing, indexable:** anyone can read without an account and search engines can index the site. The aim is a public launch, and sign-in stays for suggesting, claiming and saving.
- **Block-style logo (E) and GiveWiki name:** chosen to carry the wiki idea.
- **Per-day hour cap:** Dec 9 was kept at 8 hrs and Dec 5 was cut to 4 hrs, so the invoice follows the daily-cap rule.
- **Mailer via Google script:** chosen because IoG's DMARC policy rejects mail sent from the domain by other services.

**Next**
- **Deploy the UI/UX branch** (40300a1) to live GiveWiki, once Hunter says deploy.
- **Open items:** the PostHog survey (B8), the Overview tile count base (B1) and the sign-in logo check (B29).
- **Wiki edits and Claim your page:** rename them to GiveWiki, then deploy them.

**Actionables**
! Reply "deploy" to put the UI/UX branch (40300a1) live (~10 s)
! Reply "same base" or "keep" for the Overview tile count (~10 s)
! Turn off the PostHog "Did you find what you needed?" survey in the dashboard (~3 min)
! Open the Gmail invoice draft, check it says $3,570 and send it (~1 min)

## 2026-12-10 (Thursday)

*Hours worked: 4.75h (12:56am–11:19pm, 1102 min inactive removed) · 0 commits · 109 messages*

**Summary:** Coverage note and home tiles both passed their agent gates, the coverage note also passed a browser check clean and is ready to deploy, and the speed round started.

**Done**
- [NomBot] **Coverage note** passed my own browser check: 0 new failures across 134 scenarios at desktop and phone widths, p90 unchanged (7.0 s desktop, 4.0 s phone), 0 of 20 not-found pages wrong. Branch `coverage-note-r2`, commit `0ae935e`, ready to deploy.
- [NomBot] **False note bug** found and fixed: "st judes childrens hospital" wrongly showed "no IRS filing" for St Jude. After the fix: 0 false notes on 93 real orgs, 28/28 no-filing groups show the reason, 17/17 show news when it exists.
- [NomBot] **Coverage note timing** added +208 ms warm p90 against a ≤ +300 ms target, and 30/30 known orgs are unchanged.
- [NomBot] **Test comparison** against live: 0 new failures in 42 suites. 13 suites fail identically on both builds. One check, `test:multireq` F01, is flaky on both.
- [NomBot] **Home tiles** (`home-discovery`, `f985cdc`) passed the agent gate. Foundations first row drops from 182 s to 9.2 s cold, summary tables match raw lines 57/57, and home counts match the database 7/7.
- [NomBot] **Summary tables** for Foundations are 3 tables, 1.11 GB, built in 3–6 min. Without them the page falls back to the raw lines.
- [NomBot] **Speed round** agent started on top of the coverage-note build, with a whole-app no-regression list.
- [Admin] **To-do queue** fixed to the `(after <job>)` blocker format: speed round, then Tax filings, then answerSpec v2, then the PhilWiki rename.

**Decisions**
- [NomBot] **Held the speed round** until the home-tiles and coverage-note browser checks finished, so shared code and database load wouldn't skew timings.
- [NomBot] **Renamed to PhilWiki**: user-facing text only. Server service, database names, deploy branch and folders stay as they are unless you say otherwise.
- [NomBot] **Flows runs** must use the same slowdown setting on both builds, so Stop checks compare fairly.

**Next**
- [NomBot] **Deploy decision** for the coverage note (`0ae935e`), waiting on your answer.
- [NomBot] **Foundations tables**: approve creating them in production when the home tiles deploy.
- [NomBot] **PhilWiki rename** after the coverage-note deploy.

## 2026-12-09 (Wednesday)

*Hours worked: 8h (12:04am–11:42pm, 914 min inactive removed) · 0 commits · 143 messages*

**Summary:** Shipped the NomBot typo-fix round to production, queued the home tiles and "You might like" dice behind a regression check, and released progress-bar 0.37.0.

**Done**
- [NomBot] **Typo fixes** (23 fixes across rounds 2–10) are live at `61f03e9`. Round 10 scored 63/63 (100%) on the fixed set and 31/32 (97%) on fresh phrases. Slowest 10% (p90) is 11 s on desktop and 10 s at 390 px, and nothing scrolls sideways.
- [NomBot] **Dev error badge** is gone: 538 dev errors down to 0. All 29 test suites pass and the production build passes.
- [NomBot] **Live check after deploy:** the build took 101 s with 162 pages generated, and the live server corrected "nes about gates foundaton", "grants to the m d a" and "grants to save the childrn". It left "ford foundation grants" as typed.
- [NomBot] **Stress test** of 134 scenarios (94 typo searches, 20 user flows, 20 edge cases) at 1400 and 390 px is built in a durable folder. The baseline on the live copy has 0 error pages, 0 server errors and 0 console errors. The only failure is Walton grants naming Rotary International.
- [NomBot] **"grants by IOG"** was traced to two causes: the acronym matcher doesn't handle "on" in the org name, and short words match inside longer ones ("iog" in "Halicioglu"). Both fixes were added to the current fix round.
- [NomBot] **Home page tiles and "You might like" dice** are built on branch `home-discovery` (`61d773d`), with 5 live-count tiles and an SVG dice icon. The Foundations page cold load fell from 181.7 s to 9.2 s on this code, and the tile counts match direct SQL counts in 57 checks.
- [NomBot] **Codex CLI** `0.175.0` is installed and called through the wrapper `~/.claude/scripts/codex-ask.sh`, because this version has no MCP server mode. `AGENTS.md` points to `CLAUDE.md`.
- [Admin] **progress-bar plugin 0.37.0** is released to `main`, with the Topology and Log tabs removed and finished stopped jobs moving to DONE again. 366 of 366 plugin tests pass.
- [Admin] **Briefs and plans** are written for the answerSpec v2 stress loop and the "Tax filings by year" org page, modeled on ProPublica.

**Decisions**
- [NomBot] **Walton, El Cajon and news-feed names:** show the filed name on Walton grants, keep both El Cajon mentions, and fix the news-feed short names.
- [NomBot] **Home tiles ship after the check:** the agent's regression check and a browser run must both pass first. The Foundations page, still about 9 s, is accepted until the speed round fixes it.
- [NomBot] **Nothing goes live without measured benchmarks:** agents must prove every bar, then the browser run is rechecked, then the deploy OK is given.
- [NomBot] **"You might like" uses random cards** from quality pools with no personalization, and an icon instead of an emoji.

**Next**
- [NomBot] **Home tiles regression check:** finish it, then create the 3 Foundations summary tables (about 1.11 GB) in production and deploy.
- [NomBot] **Queue after that:** the filed-names and IOG fix round, Tax filings by year, the speed round, then answerSpec v2.

## 2026-12-08 (Tuesday)

*Hours worked: 7h (9:00am–11:45pm, 559 min inactive removed) · 0 commits · 100 messages*

**Summary:** Built, browser-tested and hardened a typo-tolerant org-name finder for NomBot across rounds 1–9, added the PhilanthroMap link, and produced an IoG tools-tour video, with the deploy held pending a clean round.

**Done**
- [NomBot] **Typo fix** on held-out phrases: misspelled searches fixed 0% → 82.9%, wrong word chosen 0%, correct searches left alone 101/101, grants box finds the right org 32.9% → 75.7%.
- [NomBot] **Browser stress loop** (typed into the home box, desktop and 390 px) found 9, 5, 4, 3 problems in rounds 1–4. Round 9 scored 61/63 (96.8%) on the fixed set and 30/32 (93.8%) on fresh phrases, with p90 search time 25 s → 15 s.
- [NomBot] **Round 1–8 fixes** include "nes"/"grantt" generalization, the Iowa food bank "which one?" chooser, the "Spelling fixed · Did you mean" line merged into one, "grants to <org> in <state>" opening that org's grants, and Sierra Club ranked above Sierra Club Foundation.
- [NomBot] **Round 9 fixes**: Save the Children right-org 26/60 → 49/60 (wrong org 3.3% → 1.7%), funder typos fixed 25% → 55%, "a s p c a" news 0/40 → 40/40, Habitat Chicago grants opening 15/40 → 23/40.
- [NomBot] **Fix round 6–8**: Doctors Without Borders held-out set 27 → 56 of 60 big orgs open Grants. Spaced acronyms ("y m c a") 360/360 held-out. Salvation Army, Girl Scouts and Red Cross cases fixed.
- [NomBot] **Older bugs found** by the loop: answer text and table amounts disagreeing ($91.0M vs $117.2M) and a wrong "Largest funder" column, both fixed.
- [NomBot] **Regression gate**: all suites pass (23/23 at `b235aca`), cross-page sim 230/256 pages. The failures that remain were already failing before the typo work. A Boise youth shelters break cleared on re-run.
- [NomBot] **PhilanthroMap link** added under the county map (`dc59028`) with click tracking, one line on desktop and 390 px, not deployed yet.
- [Admin] **Tools-tour video** (62 s, then an end-to-end remake at 76.5 s) shows each question opening the real tool already on its answer. Plus a private interactive page.
- [Admin] **Hours** logged for Dec 5–7 in `hours.json`.

**Decisions**
- [NomBot] **Silent fix plus "Did you mean"**: fix silently when one org clearly wins, ask only when matches are close, to avoid an extra turn on obvious typos.
- [NomBot] **Stress loop with UI/UX check** gates "done": agent numbers never replace the browser run, and repeated or messy screens block it.
- [NomBot] **Deploy held** until the last fix round and a clean regression check, so everything ships together before the Dec 14 launch.
- [Admin] **NomBot hours** go only to the work log, not the Project Planner.

**Next**
- [NomBot] **Round 9 regressions**: YMCA and Boy Scouts news slowed to 92 s with no stories, "grants to the m d a" opens an org search, and a Walton Family Foundation Arkansas state filter looks wrong.
- [NomBot] **Regression check at `32f63ef`**, then a deploy decision. Also unresolved: a new "nonprofits in springfield" short-name failure.
- [NomBot] **Provide Philanthropy Together questions** due Dec 9.

## 2026-12-05 (Saturday)

*Active in Claude Code: ~7h 36m (estimate) · 0 commits · 129 messages*

**Summary:** NomBot got four live fixes (place filters, grounded suggestions, follow-up routing, empty time windows) and a regression gate, all committed locally and not deployed.

**Done**
- [NomBot] **Planner v2** scored full-plan accuracy 72.5% vs 51.3% today after step 3, then 74.5% after step 4's data check. Wrong answers fell from 26.8% to 6.6%, and declines on unanswerable questions rose from 50.6% to 83.1%. The switch stays off.
- [NomBot] **Ohio place filter** (`d77a031`): a place with no direction word now matches donor or recipient. The chip shows the side ("From Ohio", "To Ohio"), and every "Searched" sentence is built from the same filters as the chips.
- [NomBot] **Can't-answer suggestions** (`70caa86`): one shared module builds each suggestion from the question's own details, widens at most one, and checks it against the data first. The Detroit and 2023 inventions are gone for "which DAF holders give to veterans".
- [NomBot] **Follow-up vs new question** (`8b68b40`, `85f5751`): "what is DAF" after a Texas answer now gets a fresh definition. Held-out follow-up pairs rose from 73.2% to 100% (41/41).
- [NomBot] **Empty time windows** (`44a8e53`): Grants and News show the next window with results plus one notice ("Showing 3 grants announced this week"). News shows its 176 stories.
- [NomBot] **Gift org linker**: recipients linked rose from 62 to 88 of 323, and donors from 48 to 65 of 428. New links were checked by hand, and the Vanderbilt tie was fixed at the cause.
- [NomBot] **"Shelters" regression** (`b66b957`): the "best foundation" topic fix split "homeless shelters" into two topics, which cost 5 answer-suggestion tests. Fixed by keeping a phrase whole when the data knows it as one topic.
- [NomBot] **Regression gate** is partway through about 60 suites, and several failures predate today's fixes. Still failing: `answer-cache` (3), `multireq`, `llm-cli` (2), and People board-seat (5).
- [NomBot] **Cross-page checks** passed 153/155 (up from 143/155) after the grants-topic fix.
- [Admin] **Subscription cap** of 85% on 7-day use, with a guard script. Use was 75% when set. The gate agent stops at 83% and defers heavy suites at 80%.
- [Admin] **Memory pressure** stopped the :3000 and :3002 servers. :3002 was restarted on the newest code, and :3000 stays off.

**Decisions**
- [NomBot] **Regression rule:** after every fix, rerun all suites and the cross-page test, and block shipping if anything that used to pass breaks.
- [NomBot] **General fixes only:** each fix goes into shared code, not a patch for one phrase.
- [NomBot] **Deploy together:** ship all fixes at once, after the regression gate and browser test pass.

**Next**
- [NomBot] **Finish the gate:** about 7 suites remain, then two cross-page runs, then the 26-metric browser test.
- [NomBot] **Open bugs:** "Tell me about X" read as the town of Tell, Indiana. The post-answer chips still add details the user didn't ask for. Rewording stays at 80% against a 90% target.

## 2026-12-04 (Friday)

*Hours worked: 8h · 0 commits · 156 messages*

**Summary:** Fixed NomBot's trust-signal UI, census city rule, news matching and data gaps, then shipped the data-based reader live and measured a plan-call baseline.

**Done**
- [NomBot] **Trust signals** cut to one grey source line plus a collapsible "Limitations and Assumptions" bullet list. The Atlanta answer went from 14 trust items to 2 lines, and the table shows 5 rows instead of 10.
- [NomBot] **Contradicting Limitations bullets** fixed. The Atlanta list is now one accurate bullet. A new guard check was added, and trust tests pass 155/155, up from 128.
- [NomBot] **One font** (Outfit) now used across the app. Non-Outfit texts went from 276 to 0 across 36 pages on desktop and phone. 44 fewer font files download, and `npm run test:fonts` guards it.
- [NomBot] **Census city limits** rule works locally. George West drops out of the Atlanta list and Chris 180 stays. Atlanta ZIPs went from 72 to 61, and New York from 114 to 256 (all five boroughs).
- [NomBot] **News matching** by county or local outlet now tags Quigley House. Wrong tags stayed at 0 on 170 labeled pairs. Right-tag recall rose from 81.8% to 85.1% in the app and from 86.8% to 90.1% in the daily linker.
- [NomBot] **Data gaps** loaded: overhead ratios for 1.8M org-years, volunteering and giving rates, 2023 IRS ZIP giving, and foundation donor lists (426,857 lines). Questions with no data fell from 132 to 86.
- [NomBot] **Foundation pages** now have a "Who funds this foundation" section, tidied and live. It was verified on Marek Family Foundation: 19 donors, $38.1M in 2025.
- [NomBot] **Deployed** `16c1b61` with the data-based reader. It reads 99.8% of unseen phrases correctly. RDS migrations 148, 149 and 150 and the data loads were applied and checked against local counts.
- [NomBot] **answerSpec v2** designed with 11 families, including new `knowledge` and `public`. It can express 94% of 3,101 real questions, up from 88% today.
- [NomBot] **Baseline** measured on 396 questions. Right kind is 59.3%, whole plan right is 51.3%, and confident wrong answers are 26.8%.
- [NomBot] **Can't-answer notice** and a `/admin/unanswered` team queue were started. The blue "youth" dot was removed from evidence tables.
- [Admin] **Hours** logged at 6 h for each of 11/28, 12/01, 12/02 and 12/03, and 8 h for 12/04. The voice settings were removed from Claude Code.

**Decisions**
- **Census city limits** chosen over the 20% quick fix, because it fixes every city and not just Atlanta.
- **Export fonts** kept as Helvetica Neue and Calibri, because PPTX and Word files open on computers without Outfit.
- **Foundation donor names** shown on foundation pages but kept out of the API and answers.
- **Full overnight run** approved for steps 1–4 of the generalization plan, with a 70% cap on the team weekly limit.

**Next**
- **Plan call** (step 3) is still scoring against the baseline, with the data check (step 4) after it.
- **New York** meaning (five boroughs vs Manhattan only) is still open.
- **58 missing donor lines** on RDS need amended returns parsed, and the refresh script needs a fix.

## 2026-12-03 (Thursday)

*Hours worked: 6h · 8 commits · 76 messages*

**Summary:** Built and shipped NomBot's conversation log, answer feedback and public share links, built the swipe review page for the golden question set, and added trust chips to every answer type.

**Done**
- [NomBot] **Conversation log** is live on RDS: one append-only row per answered turn with real user ID, question, route, SQL, answer, status, time and tokens, kept forever. 692 old turns were backfilled with no user IDs.
- [NomBot] **Answer feedback** is live: thumbs up and down on each answer with a "what was wrong?" box, plus reworded, correction, copy, export and print signals. A live check saved the test turn and 3 thumbs rows.
- [NomBot] **Share links** are live: a public, read-only snapshot of the thread up to that answer. A signed-out fetch returned 200, showed no user IDs, emails or SQL, and the page is `noindex`.
- [NomBot] **RDS migrations 141–144** were applied and the old empty `feedback` table was dropped (0 rows on RDS and local).
- [NomBot] **Swipe review page** at `/admin/review` shows one golden question and NomBot's newest answer at a time. Thumbs up or swipe right saves, thumbs down asks why. 48 of 48 tests and 26 of 26 browser checks pass. It is local only.
- [NomBot] **Golden question set** grew to 197: 172 real questions pulled from RDS plus 25 synthetic "never funded" questions. A local run raised answered questions from 100 to 194 of 197, at 12 s on average and $0.
- [NomBot] **Trust signals** now show on every answer type: icon chips for source, scope and gaps, plus evidence tables linked to filings. 104 of 104 new trust tests pass.
- [NomBot] **City counts** now include every county a city spans, less ZIPs that are mostly another city. Atlanta's #1 recipient changed from Hillside ($2.58M) to Chris 180 ($6.59M), and recipients went from 23 to 19.
- [NomBot] **Research report** on SQL agent generalization recommends a 5-tier cascade. Curated context drove Anthropic's data agent from at most 21% to about 95% accuracy, and "100x at the same cost" holds only as an average.
- [NomBot] **Open test failures:** 2 `test:answer` cases (Palo Alto veterans and city compare) fail because their SQL still uses the old city rule.

**Decisions**
- [NomBot] **Build text-to-metrics before the SQL agent:** most of this week's failures are recombinations that metrics handle safely. The golden set comes first so each step can be measured.
- [NomBot] **Share links are public:** anyone with the link can open an answer, chosen to make sending answers to funders easy.
- [NomBot] **Lucide icons** were chosen for the trust chips because they need no credit line or account.
- [NomBot] **One reviewer:** Hunter alone grades the golden answers, so the review page has no other-reviewer view.

**Next**
- [NomBot] **Deploy** the trust chips and city fix, which are 3 local commits not yet pushed.
- [NomBot] **Fix the 2 failing tests** after confirming the city rule.
- [NomBot] **Grade the golden set** on the review page, about 7–10 hours of reviewing.

## 2026-12-02 (Wednesday)

*Hours worked: 6h · 5 commits · 25 messages*

**Summary:** Fixed two NomBot follow-up bugs, made today's gifts show on the Latest grants panel, and shipped a BETA notice, all live.

**Done**
- [NomBot] **"Who drove most of that?"** now lists the funders behind the 2020→2024 rise in Inglewood giving. Hilton is +$1.4M (36% of the +$3.9M), then JPMorgan Chase (27%) and Weingart (11%). The figures match the database. Live in 4 s (`039faf3`).
- [NomBot] **"Private foundations only" chip** now keeps Inglewood and changes only the funder type. Live, it returns Hilton and Chuck Lorre with no Gates and no $9.7B nationwide figure (12 s).
- [NomBot] **Failed-writer fallback**: when the answer writer fails, the page shows a data line with Retry instead of "couldn't be written".
- [NomBot] **Announced grants with one side unnamed** now show in the Latest grants panel, with the missing side read from the headline. The $100M Airbnb co-founder gift to San Francisco parks is live. Listed announced gifts went from 266 to 440 (▲174) in the local copy (`dc784df`).
- [NomBot] **Headline rule**: "Camp Haiastan receives $1.5 million gift from Manguikian family" now reads "Manguikian family → Camp Haiastan".
- [NomBot] **"Known by name only" warning line** removed from search results (`9cc12c9`). The AI summary still gets the count, and 90 of 90 summary tests pass.
- [NomBot] **BETA notice** added at the top right of every page. The final wording is "BETA: undergoing major optimization right now. Please do expect bugs." On phones only a BETA pill shows, and tapping it opens the sentence. Deployed (`7ac8d32`, `e0d4738`), with the text confirmed live on `/`, `/browse` and `/research`.
- [NomBot] **News refresh** now runs every 3 hours on AWS, at 12, 3 and 9 AM and 12, 3, 6 and 9 PM PT, alongside the 6 AM daily run. The first catch-up run was still loading when the day ended.
- [NomBot] **Live demo flow** checked end to end: dental search, money over time, biggest funders, never-funded (6 of 18 Inglewood youth orgs), and the city comparison (Inglewood $19.0M, Hawthorne $8.9M, Compton $3.2M).
- [Admin] **Staging-site review doc** rewritten with Kate's comments applied (time format, capitalization, a "None" item for empty review sections) and renumbered 1–19.
- [Admin] **Presentation deck** renumbered to match the new slide order, and the "SDP" typo on the Database slide fixed to "SPD".
- [imnet] **Local dev server** started at localhost:3100 for a check, then stopped.

**Decisions**
- [NomBot] **Show one-sided gifts and refresh news every 3 hours**, because the panel was a day stale. Gifts with no named donor or recipient were hidden, and the news refresh ran only once a day.
- [NomBot] **Trust framing for Laura**: every number comes from IRS filings, and the AI only writes the sentences around them. The limits are data that runs 1–2 years behind and pass-through money.

**Next**
- [NomBot] **12 intent tests** still fail (the news-gift tests among them) and need triage after the demo.
- [NomBot] **Next.js security upgrade** for imnet is still open. A warning appeared on dev-server start.
- [Admin] **Deck**: confirm the Overview slide is meant to be last, and decide whether the pyramid should say "4 other AI apps".

## 2026-12-01 (Tuesday)

*Hours worked: 6h · 29 commits · 122 messages*

**Summary:** Foundations got the Nonprofits layout, 16 of 17 stress-test bugs were fixed, and the Inglewood demo for Laura was hardened with a new never-funded answer, a city comparison fix and a gift-news reader fix.

**Done**
- [NomBot] **Foundations view** rebuilt to match Nonprofits: short count heading, dropdown chips, logo rows, and Overview, Trends and Breakdown tabs. Filters now change in place with no reload or skeleton, and the open tab is kept in the URL. A repeat filter pick dropped from 30–450 ms to 17–46 ms.
- [NomBot] **Foundations AI line and tags:** the ✧ summary rewrites for the active filters, and blue filter tags clear in place. The stray "to in Ohio" copy is fixed and the type bars now filter the list.
- [NomBot] **Stress test** found 17 bugs (4 high, 7 medium, 6 low), and 16 are fixed and deployed:
  - Gibberish now gets the clarify prompt.
  - Foundation org pages show 990-PF finances; Lilly's header now shows $5.1B income and $105.9B assets.
  - Numbers hold still on the first filter click.
  - The phone State menu stays on screen.
  - Grants and News filter in place, and tab state is kept in the URL.
  - "Ohio food banks" grants went from 0 to 49.
  - 14 junk announced-grant rows were dropped.
- [NomBot] **Nonprofits switch** now leaves private foundations out, with a clearable "Nonprofits only ×" chip. "Scholarships in New York" drops 230 private foundations, and each × removes only its own tag.
- [NomBot] **Grantee packet** built: a per-org due-diligence page in the SOP's 9-section order, with 2-page PDF export, copy as text and a partner API. It passed on 5 test orgs, and contact labels were added later.
- [generosity-data] **Org contacts and gift news:**
  - Org phone and email table `org_contacts` (migration 140), with phones from e-file headers and emails from 990-PF and org websites.
  - The gift reader now handles "X gives Y $N" and the verbs sends and awards. Self-tests went from 22 to 46 and gifts found from 471 to 491.
  - Named universities, colleges, hospitals and museums stay recipients, which recovered 5 more gifts (496 total).
- [NomBot] **Inglewood youth answers:**
  - Girls-focused orgs now rank first, and Beyond the Rim moved from row 9 to row 4.
  - Misspelled-city rows nationwide went from 1,673 to 0.
  - The youth and girls total went from $129.8M to $13.1M (51 best-fit orgs).
  - The 3 test questions are the first home-page prompts.
  - Evals held: place 176/176, summary 90/90, flows 16/16, recall 244/342 (same as the pre-fix baseline).
- [NomBot] **Demo checks for Laura:**
  - 4 candidate questions were verified against the database.
  - A Barnes Foundation grant (a Philadelphia museum) was wrongly counted for Inglewood, so it is now excluded with a new `orgs_norm_name_idx` index (83 MB, built in 19 s). Money over time should read +137% instead of +41%.
  - Chart labels are cleaned and the median-per-org and "Least funded" badges are removed.
  - Every phrasing of the Inglewood, Compton and Hawthorne comparison returns $19.0M, $8.9M and $3.2M, matching the database.
- [NomBot] **Never-funded answer** added: 6 of 18 active Inglewood youth orgs have no foundation grant on record in 2019–2025 filings. Every listed org was hand-checked at 0 grants by EIN and by name. The Compton version finds 3 of 12.
- [NomBot] **Deploys:** the Foundations work, 16 stress-test fixes and the Inglewood changes went live. The last push, never-funded plus city comparison (`9b43c83`, `c7012f5`), is not live because the AWS session expired.
- [Admin] **Claude Console key:** a teammate's API key had expired on Nov 27, so a never-expiring replacement was created. NomBot's own key never expires, and its Claude calls were confirmed working again (0 credit errors since 9:09 AM PT).
- [Admin] **Database slide:** added a deck slide titled "80 GB, 219 million records, built in 8 weeks", with a timeline of size at each step (~1 → ~6 → ~20 → 38 → 74 → 80 GB). It was simplified after two rounds of feedback. The Oct 6, Oct 13 and Oct 17 sizes are estimates, and sizes were only measured from Oct 30.

**Decisions**
- **Foundation filter clearing** moved to the blue tags only, as on Nonprofits, because one place to clear is simpler.
- **Youth rank preference** applies only at a match score of 70 or more, so a weak match can't leapfrog strong ones.
- **Inactive-org rule** was left alone until after the demo, because widening it to 3 years changes many lists the night before.
- **Email source** is the org's own site only, with the source page shown and nothing guessed.

**Next**
- **Live deploy** of `9b43c83` and `c7012f5` is blocked until the AWS sign-in is renewed. After that, warm up the never-funded and comparison questions, since the first run takes 26 s.
- **Open bugs and gaps:** the girls version of never-funded has nothing to list, 3 flow tests and 3 route tests still fail, and Marietta College's yearly total is still counted as a gift.
- **Generalization:** consider a SQL-agent fallback for questions outside NomBot's roughly 20 hand-built query templates.

## 2026-11-30 (Monday)

*Hours logged: 8 (Hunter's figure)*

**Summary:** Shipped funders abroad, a research-down notice, home cleanup, an About page and privacy-safe Popular research, moved the IRS e-file job to a scheduled AWS machine, and wrote the cost doc for Keith and Julia.

**Done**
- [NomBot] **Funders abroad deployed** with migration 135 (country text index, 14 MB, plus a 64 kB Schedule I country index).
- [NomBot] **Research-down notice** (449aabf): credit and key errors show "Research mode is down right now. Please check back later." with a search link, behind a 5-minute breaker. Credit errors fell from about 690 an hour to under 15.
- [NomBot] **Home and search cleanup:** AI line removed from home and search results (68b7da0, kept in research threads), Try asking added then removed at Hunter's request (57377b1).
- [NomBot] **About page and Popular research** (aee02d0): Popular research this month shows only questions from 3+ askers in 30 days, with a personal-info filter and no test traffic. Migration 136 applied on RDS. It replaced a list that showed everyone the latest asked questions unfiltered.
- [Data] **IRS job on AWS:** security group, IAM role, 200 GB volume, 6.7M files seeded from hunty with matching counts and checksum, and a daily 4:00 to 9:05 AM PT start and stop schedule in shadow mode.
- [Admin] **Cost doc for Keith and Julia:** per-app monthly costs (~$800 to $1,010 now), phase estimates, why not open source, voice AI costs (ElevenLabs ~$99). Email draft updated, not sent.
- [Admin] **Supabase IoG Pro cancelled** (empty project, $25 a month saved).
- [NomBot] **Staff demo feedback synthesized** (Nov 25 session): onboarding, example prompts, About page, popular research, impact, connection to real nonprofits.
- [NomBot] **In the news** (55c01a9 to 72288d2, migrations 137 and 138): on-demand Google News and Bing News lookups with a strict org-matching rule (100% precision on 158 hand-labeled pairs), an In the news block and filter on results, org page stories, a News chip with latest stories, org icons and a DonorBrief subscribe line. Panels now answer in 6 to 29 ms from a server cache.
- [Data] **Daily news load fixed:** it had failed since Nov 21 (an f-string bug and null queries). Backfilled Nov 20 to 30: 0 to 1,231 stories in the last 7 days. The daily linker now shares NomBot's strict rule and 775 aliases, and a 400-day rematch left 685 links (from 717).
- [NomBot] **Grants chip and Organizations chip** (341da67 to 2803903): latest grants announced in the news or filed with the IRS, funder to recipient with amounts, every name a link. Nonprofits and Foundations merged into one Organizations chip.
- [Data] **Donor names from articles** (migration 139): live gifts with no donor fell from 164 to 52, by patterns and Claude Haiku on the subscription, spot-checked 10 of 10 right.
- [Admin] **Invoice 11/30** (11/17 to 11/30, 62 h, $3,720) sent to Protocol Z. Tooling days are not billed.

**Decisions**
- [Data] **Keep the IRS volume at 200 GB** for now (84% used).
- [NomBot] **No Try asking on home:** keep the footer and About link.
- [NomBot] **Build In the news** (sidebar filter, org pages) and a News search chip.

**Next**
- [NomBot] Grants page redesign (tabs, one filter row), then deploy.
- [NomBot] Apply the same privacy rules to the keyed /api/v1/research/questions.
- [Admin] Keith adds Anthropic API credit. Update the cost doc and email for the Supabase cancel.
- [Data] IRS shadow week, then cutover (step 9).

## 2026-11-28 (Saturday)

*Hours worked: 6h · 3 commits · 25 messages*

**Summary:** Fixed the NomBot failure path for ranking questions and built a funders-abroad answer for country and region questions, after finding the live Anthropic API account was out of credit.

**Done**
- [NomBot] **Rank fix deployed** (12c04ef). All 400 suggested prompts now answer without the router. The least-per-resident question answers "Mississippi, $64.64 a year" live.
- [NomBot] **Fixed answers added** for 35 suggested questions that had none. A new check confirms 1,242/1,242 suggested prompts answer.
- [NomBot] **Honest failure message:** a failed router call retries once, then says "Something went wrong reading this question. Please try again." with a Retry button. Failed replies are never cached.
- [NomBot] **Funders abroad built** (f10f6eb, bf7867b). Argentina questions now get a headline, a top-10 funder chart and follow-ups. The Argentina headline is 66 US funders, $35.5M in 201 grants, 2021–25.
- [NomBot] **Repeated-funder sentence fixed:** the reply no longer restates the top funder, because the headline is totals only.
- [NomBot] **Abroad answers work with no API credit.** Argentina, Latin America and Kenya still show headline, chart and follow-ups when every model call fails.
- [NomBot] **Fully-answered rate** rose from 55.5% to 65.1% (▲9.6 pts), against a floor of 44.2%.
- [NomBot] **Live outage diagnosed:** the log showed 288 failed calls between 9:42 and 10:46 AM PT, all on "credit balance is too low".
- [NomBot] **Tester session reviewed.** A Stanford tester asked for funders in Argentina and got nonprofits that mention Latin America. This was a routing gap.
- [Admin] **Planner hours filled:** 11/18 (8h), 11/24 (8h) and 11/25 (7h) are now in the Project Planner. 11/24 and 11/25 are also in `hours.json`.

**Decisions**
- [NomBot] **Pinned answers over router retries:** suggested questions skip the router, so they keep working when Claude calls fail.
- [NomBot] **Deploy funders abroad with its index:** the two failing gates are flaky questions that don't mention a country.

**Next**
- [NomBot] **Add API credit** for the live key so typed questions work again.
- [NomBot] **Deploy funders abroad** and apply its index migration.
- [Admin] **Log hours** for 09/24, 09/25–09/28 and 10/13 if wanted.

## 2026-11-25 (Wednesday)

*Hours logged: 7*

**Summary:** Fixed routing and answer quality before the staff demo, built a "fully answers the question" metric, and shipped the Foundations results page.

**Done**
- [NomBot] **Router fixed:** funder questions back on the right path, givers only for people, and a named org right after "funders of" (c70f1c3).
- [NomBot] **Repeated-answer hotfix** before the demo: each written reply shows once and a re-run replaces it (00600c7).
- [NomBot] **Quality metric:** "fully answers the question" on 73 live sweep turns. Fixes A to E took it from 48.3% to 60.3%, wrong turns 6 to 2, follow-ups fully answered 13.9% to 61.1%.
- [NomBot] **Follow-ups and reply checker:** follow-ups keep the thread, and the checker keeps whole sentences.
- [NomBot] **Foundations results page** deployed: list, trends and filters like the nonprofits page, with a wait line while charts stream in.
- [NomBot] **Staff demo** (IoG team, day before Thanksgiving) presented NomBot and collected feedback.

**Next**
- [NomBot] Act on the demo feedback: onboarding, example prompts, About page, popular research.

## 2026-11-24 (Tuesday)

*Active in Claude Code: ~7h 15m (estimate) · 0 commits · 163 messages*

**Summary:** Shipped Julia's two bug fixes, follow-up chips, and a 5× faster top-funder SQL path to live NomBot, and set up the 3-arm semantic-layer A/B test.

**Done**
- [NomBot] **Follow-up fix and stop-and-edit** deployed as `fb8bfe8`. All 4 live checks passed at desktop and 390 px, and the Ohio question still leads with Toledo Seagate.
- [NomBot] **Julia's session and feedback** reviewed (PostHog replay plus form). Found new questions being treated as follow-ups, a 42 s answer, and requests for suggested follow-ups and an always-visible input.
- [NomBot] **Suggested follow-up chips and pinned ask box** deployed as `e34b4a0`. Chips appear on every turn, the CSV has org rows (1,549 lines), and the Slide menu sits above the chips. `test:answer` 123 + 3 known misses, `test:flows` 87/88 (one miss was DB load and passed on rerun), axe 0 serious.
- [NomBot] **Both of Julia's bugs fixed** and deployed as `b8efc21`. Palo Alto veterans now returns 7 foundations giving $119K. The Institute on Generosity question now gives an honest "none found" instead of a revenue figure. An "IoG" alias was added. `test:givers` 35/35.
- [NomBot] **SQL speed fix** deployed as `62a0f05`, with migration 134 applied on RDS in 82 s. Top-funder answers fell from 24.5 s to 3.5 s at p50 (p90 32.3 s → 5.7 s). The Tennessee Schedule I query went from 24.7 s to 0.03 s. Find-funders and top-funder parity checks matched old answers (52/52 and 105/105).
- [NomBot] **D1 A/B test** found the semantic layer never fired on new-shape questions. Its lower score (33% vs 43%) was judge noise on 2 questions, so B was effectively A1.
- [NomBot] **Research on intent routing** (Snowflake, ThoughtSpot, dbt, BIRD) confirmed the root cause: a "who is…" pattern in `orgIntent.ts` claimed the donor question as an org profile.
- [NomBot] **Data-layer review** confirmed the system is hybrid RAG on Postgres and pgvector. Jev decides under 0.5% of cause labels and is never called live.
- [NomBot] **Muneeb's API key** checked: 32 calls in total, none since Nov 18, all through Barid. ProPublica is links only.
- [Admin] **Work hours** logged for Nov 21–23 (0.5, 7.25 and 6.25 h) and added to the Project Planner for Nov 20–23.
- [Admin] **Desktop cleanup** moved 18 old worktree folders (~30 GB) to the Trash. The Vercel invite for Alex was sent as Member and is pending.

**Decisions**
- [NomBot] **Test 3 arms** (A0 live, A1 cheap fixes, B semantic layer) so each change's gain shows on its own, with generalization submetrics added.
- [NomBot] **Keep the semantic layer off** and ship A1, because B added nothing measurable.
- [NomBot] **Live check only** for the SQL fix, skipping concurrency and refresh stress tests.

**Next**
- [NomBot] **Router regression:** 7 funder questions misroute after the relevance deploy (router misses 2 → 13 on the base set). Fix it and add the router eval as a deploy gate.
- [NomBot] **Full live pass** on `62a0f05` is blocked on AWS login. Spot-check ~10% of the D1 judge grades.
- [Admin] **Mailchimp seat:** all 5 seats are taken, and the agency-access decision is pending.

## 2026-11-23 (Monday)

*Hours worked: 6.25h · 6 commits · 51 messages*

**Summary:** Round 8 and the research-loading fix were merged and pushed, the follow-up thread fix and stop-and-edit were built and tested, and the final deploy is blocked by an expired AWS sign-in.

**Done**
- [NomBot] **Research loading** fixed: every research question now shows a loading state, and a timed-out turn shows a message with Retry instead of a blank page. Longest blank on the second question fell from 619 ms to 47 ms on desktop and from 886 ms to 17 ms on mobile.
- [NomBot] **100-largest-foundations question** now runs in 23 s instead of 47 s, because two nationwide database queries run at the same time. This is no longer a special rule for that question.
- [NomBot] **Round 8** was merged with the research-loading fix and deployed live as `a5a8b60`. The Ohio food bank question now leads with Toledo Seagate ($28K a year vs a $303K peer median), where it used to lead with Heart Food Pantry at $4K.
- [NomBot] **Live checks** passed on desktop and 390 px. "How did you measure the peers?" answered in 0.4 s, and the 100-largest question showed a loading state in 14 ms and an answer at 19.7 s.
- [NomBot] **Follow-up thread** fix (`badda4c`): earlier turns, the new question and the input box now show at once. A follow-up link went from 3.2–3.4 s to 0.31–0.33 s. An unrelated follow-up no longer carries over the old place and size filters. `test:flows` passed 64/64.
- [NomBot] **Arts trend question:** "Is arts funding growing?" now reads as a sector trend instead of opening the Kennedy Center's finances.
- [NomBot] **Stop, edit and the AI line** (`8024e9f`): the Stop button and Esc cancel the answer, including the server-side work. Stopping returns your words to the input box. The "NomBot is AI and can make mistakes" line sits under both chat boxes. Stop-and-edit journeys went from 6/10 to 10/10, and the full flow test from 70/74 to 74/74.
- [NomBot] **Stop-edit bugs** fixed: a stopped follow-up returned an empty box, resending the same words showed nothing, an early Stop didn't cancel, and a double click on Send stopped the answer. The phone-reload blank went from 6.5 s to 0 ms.
- [NomBot] **Final merge** to `nombot` is `fb8bfe8`. The build passed, and `test:answer` showed only the 3 known mismatches. The accessibility check found no serious or critical issues.
- [Admin] **Work log hours:** logged 8 h each for Nov 19 and Nov 20. The Project Planner rows could not be added because the Google Docs connection was disconnected.
- [Admin] **AWS sign-in** was recovered after several failed `aws login` attempts, and the deploy then resumed.

**Decisions**
- [NomBot] **Round 8 and the loading fix ship together**, because the fix branch was built on the round 8 merge and one deploy covers both.
- [NomBot] **Follow-up fix and stop-and-edit ship together**, because `stop-edit` already contains the follow-up fix.
- [NomBot] **"Exit" read as the Esc key**, and "pause" as stop. Claude has no resume.

**Next**
- [NomBot] **Deploy** `fb8bfe8`, which is merged but not pushed, once AWS is signed in again. Then run the live check.
- [NomBot] **First question in a new tab** never left the home page during the live test. Check whether real users hit this.
- [Admin] **Hours for Nov 21 and Nov 22** are still unlogged, and the Project Planner rows are still missing.

## 2026-11-22 (Sunday)

*Hours worked: 7.25h · 7 commits · 1032 messages*

**Summary:** Found that NomBot's Heart Food Pantry headline figure was wrong, built and ran a stress loop on it over 10 rounds, and reverted to round 8 as the best balance.

**Done**
- [NomBot] **Heart Food Pantry error found:** the answer said about $4K a year from foundations, but its own follow-up listed five funders totalling $284K. Cause: only private-foundation grants were counted, so community foundations such as the Columbus Foundation ($177K) were left out.
- [NomBot] **Other faults traced:** follow-ups were re-routed as new questions, so they lost the peer method. They also listed a different peer set (10 orgs against the "26" in the first answer) and gave revenue for different filing years ($5.5M for 2025, $6.6M for 2024).
- [NomBot] **Stress loop designed:** 12 metrics in 4 groups, each checked against an independent SQL recomputation. Guard metrics (relevance, recall, speed p90 under 15 s) may not drop more than 1 point.
- [NomBot] **Fixed question set:** 50 questions (5 causes × 10 states) with 5 follow-ups each (250 total), plus 20 new phrasings per round. Saved to `web/eval/underfunded-questions.json`.
- [NomBot] **Round 8 held-out score:** 10 of 12 fixed-set targets met, and cross-turn consistency 95% / 95% on the held-out set. The live version scored 0–20% on 6 of 12 metrics.
- [NomBot] **Rounds 9 and 10 regressed:** round 9 met 11 of 12 targets but held-out consistency fell to 70% / 75%. Round 10 fell to 60% / 65%, with revenue + year down to 80%. Cause: the new list lead said "All 10" when hundreds had been counted.
- [NomBot] **Fix content in the shipped code:** funder kinds named in the first answer, peer rule and revenue year stated, community-foundation grants counted, and a method lead on follow-ups. Round 8 added the list behind a by-year count and a single money formatter.
- [NomBot] **Round 10 reverted:** `lib/` went back to round 8 in a new commit (`6ad19dd`), with the round 10 changes saved as a patch.
- [NomBot] **Data source count checked:** about 24 distinct datasets (7 from the IRS) and about 17 publishers. This fixed the wording of the research-database write-up to "more than twenty public data sources".
- [NomBot] **Search eval report saved:** 90% relevant per question, 88% pooled, from the round 8 subscription guard run.

**Decisions**
- [NomBot] **Round 8 is the deploy candidate,** because it had the best balance of fixed-set and held-out results.
- [NomBot] **Heart Food Pantry sentence removed** from the research-database write-up until a corrected example is confirmed.
- [NomBot] **Fixed question set locked** so every round reruns the same questions and results are comparable.

**Next**
- [NomBot] **Deploy round 8,** or run one more round on the wrong-org revenue only.
- [NomBot] **Known round 8 gaps:** a peer's revenue attached to the wrong org in 2 of 50 questions, and one total that drifts between turns ($20K, then $21K).

## 2026-11-21 (Saturday)

*Hours worked: 0.5h · 0 commits · 8 messages*

**Summary:** Built claude.ai and Claude Code plugin support for the answer-first format package, set the claude.ai instructions, pushed it to GitHub and prepped the directory submission.

**Done**
- [Admin] **claude.ai support** added: `./setup.sh --web` writes 3 paste-ready texts (profile preferences, Custom Style, Project instructions).
- [Admin] **Claude Code plugin** `answer-first` built, with the marketplace `answer-first-plugins`. It ships the output style, `/setup-format`, `/setup-web` and `/worked-hours`.
- [Admin] **claude.ai instructions** set for the IoG account via Chrome. All 988 characters saved and read back after a reload.
- [Admin] **Menu path fixed** in the README and setup to Settings → Your Claude → Instructions.
- [Admin] **Wrong paste caught:** a stale clipboard line went in first and was replaced before saving.
- [Admin] **Pushed** `96706e9..c283e7e` to `main` on the public repo, after tests passed 365 of 365 on Bash 3.2 and 5.3.
- [Admin] **Submission prep** committed locally as `0f4ad4d`: icon (1024×1024 PNG), strict validation passing at version `1.0.0`, `SUBMISSION.md` with form answers and privacy statement.
- [Admin] **New skill** brings the format to claude.ai chat and Cowork, where output styles don't load.
- [Admin] **Tests** after prep: 368 of 368 on both Bash versions, privacy scan clean.
- [Admin] **GitHub topics** not added: `gh` is logged in as an account without admin rights on the repo (404).

**Decisions**
- [Admin] **Manual paste** for claude.ai preferences, because claude.ai has no API or file for them. Plugin users get only the skill there.
- [Admin] **Version pinned at `1.0.0`**, so each release must raise it or users keep the old copy.

**Next**
- [Admin] **Push** the `0f4ad4d` commit and submit in Anthropic's developer portal.
- [Admin] **Add GitHub topics** from the repo owner's account.
- [Admin] **Install the plugin** from GitHub once to confirm the commands work.

## 2026-11-20 (Friday)

*Hours worked: 8h · 16 commits · 455 messages*

**Summary:** Pushed NomBot's multi-requirement and speed rounds and added sector news feeds, while the Claude-Code-Setup package was published and the progress-bar plugin got a fix.

**Done**
- [NomBot] **Multi-requirement rounds 4 and 5** shipped: needs and kind are read only outside a place, topic phrases order and fill the pool, and a short list with named needs is filled with labeled partial matches instead of 1 row.
- [NomBot] **Speed stress loop** ran 4 rounds: plain cause and place questions skip the Opus parse, parse and search start while the question is routed, and the research reply starts on the server.
- [NomBot] **Bubble map** added: a map step after a region, zoom to town or ZIP, and whole-map selections, with a backend.
- [NomBot] **Sheet and search round 3** locked timing: slowest 10% of tap feedback 100 → 85 ms, dropped frames 3.4% → 2.8%, 120/120 runs passing, judged success 100%. The slowest single-tap INP rose 104 → 160 ms, still under the 200 ms target.
- [NomBot] **Back button fix:** loading more results now replaces the list's history entry, so one Back leaves the results page (the flows `home-search-back-forward` test).
- [NomBot] **Funders of a kind of org** now return the cause's funders instead of a "Did you mean" prompt.
- [NomBot] **Gift in context** shows each news gift beside the donor's and recipient's filings.
- [NomBot] **Sector outlet news feeds** added to `/api/v1/news` and the MCP `search_policy`, with a `news_source` filter and publisher, summary, `published_at` and sources on each row.
- [NomBot] **Phone layout:** the overview slot hugs the filter sentence, with no blank gap between the sentence and the filter pill. An outage's fallback answer is never kept.
- [NomBot] **Overview-first** was built and checked at 1440 and 390 px. The 55px phone gap fix was handed to a background agent to fix and deploy.
- [NomBot] **Search grading:** labeling and grading batches ran for multi-requirement questions, with A/B comparisons of answer sets.
- [NomBot] **Migrations 131–133** (generosity-data): `etl_writer` got its refresh rights back and owns `org_finance_flags`, so `db/refresh.sql` runs through on RDS. Migration 133 adds the outlet RSS feeds to `news_articles`.
- [Admin] **Claude-Code-Setup** published to a public GitHub repo after 12 stress rounds, with 340/340 tests passing on Bash 3.2 and 5.3 and a clean privacy scan.
- [Admin] **Reply-format setup:** the full format moved into the `adhd-friendly` output style, `CLAUDE.md` was cut to 20 lines, and numbered lists were added for ordered steps.
- [Admin] **Progress-bar 0.36.1** pushed: a running row with no progress data shows text instead of an empty bar.
- [Admin] **Hours script** now reads all Desktop projects, so NomBot sessions count. Nov 19 went 0.41 → 12.93 h.

**Decisions**
- [NomBot] **Ship sheet r3:** the recommendation was to ship despite the INP single-tap rise, since every other metric was equal or better.
- [Admin] **Migrate's AI rewrite** guarded by a strict integrity check, with a recommendation to make it opt-in and experimental.
- [Admin] **Push the setup repo** after round 12, dropping the "2 clean rounds" gate, because each round kept inventing rarer edge cases.
- [Admin] **No benchmark run and no marketing image** for the setup package for now.

**Next**
- [NomBot] **AWS login** still has to be completed, then the sheet r3 and overview-first deploys can go out.
- [NomBot] **Stale "food banks in Ohio" fallback answer** on hunty needs clearing.
- [Admin] **Fresh-machine test:** try `./setup.sh --dry-run` on a second Mac or user account.

## 2026-11-19 (Thursday)

*Hours worked: 8h · 30 commits · 372 messages*

**Summary:** Nov 19 got the answer cache, motion rounds and a mobile Insights sheet built, multi-requirement search improved over three rounds, and foundation descriptions finished.

**Done**
- [NomBot] **Answer cache** built: a saved question reopened from the sidebar now returns from Postgres in about a second instead of 5–20 s, backed by migration 129.
- [NomBot] **Foundation descriptions** added: private foundations show 990-PF Part IX-A text and a "From its grants" summary (migration 130). Final evals: `test:answer` has 3 known mismatches, and recall is 72% (245 of 342).
- [NomBot] **Mobile Insights sheet** replaces the panel stacked under the list on phones, as a bottom sheet with an Insights button. The picked filter shows on the button and lands at the top of results.
- [NomBot] **Sheet and search stress test** baseline of 30 phone journeys with a simulated keyboard. Fixes: focus closes the sheet, Back peels one layer, and sideways phones get the phone layout. Round 3 added a close button, a scroll hint, and query selection on focus.
- [NomBot] **Back during streaming** fixed on phones: new turns stop below the sticky top bar, and flow taps re-aim when the page moves.
- [NomBot] **Animation baseline** measured, with satisfaction at 72 on desktop and 60 on mobile against a 90 target. Mobile layout shift was 0.55 and dropped frames 10.3%. Round 2 fixed instant feedback, pressed states and no replays.
- [NomBot] **Motion rounds 2 and 3** shipped on branch: motion tokens everywhere, a pending bar on page changes, a lighter county map and an org loading placeholder. The `test:motion` harness was added.
- [NomBot] **Multi-requirement loop** run through round 4 on the fixed set. Extraction went 76 → 89 → 87, and and/or reading 75 → 88 → 90. Precision went 61 → 68 → 68 and the blind Google comparison 50 → 53. The latest candidate-search fix is untested.
- [NomBot] **AI overview** is now the summary card headline, at 22px serif (20px on phones).
- [NomBot] **Console errors** fixed for missing org icons, and the Search trends fix on mobile was shipped.
- [NomBot] **Round 6b/c and the IoG rebrand** deployed to production (`a68e7e9`), checked by live answer text.
- [NomBot] **Warm-up switch**: `NOMBOT_WARM=0` skips server warm-ups on test servers. This cut the idle load that kept hunty's 12 cores busy.
- [Admin] **Hours logged** for Nov 17 (7 h) and Nov 18 (8 h).

**Decisions**
- [NomBot] **Hover color fades** are exempt from the transform/opacity-only animation rule, because they are cheap and don't stutter.
- [NomBot] **Multi-requirement judging** runs through `claude -p` on the subscription, with only NomBot's answers on hunty, to avoid copying the API key and a $25 spend.
- [NomBot] **Insights design** is a mix of C and B: a floating button opening a half-height sheet that drags to full height.

**Next**
- [NomBot] **Deploy** the foundation descriptions, which needs an AWS login and Tailscale restored on this Mac.
- [NomBot] **Multi-requirement round 4** isn't deployable yet: Google score is below round 2's 70%, and the Michigan lead-poisoning recall fix is pending.

## 2026-11-18 (Wednesday)

*Hours worked: 8h (8:00am–9:42pm, 274 min inactive removed) · 17 commits · 192 messages*

**Summary:** Round 6b/6c and the IoG rebrand were merged and pushed to NomBot, and the deploy is blocked on an expired AWS login.

**Done**
- [NomBot] **Round 5b** deployed live as `3073e23`. The fixed set passed at 100% relevance and accuracy, 97% recall, and p90 speed fell from 13.7 s to 6.1 s. There were 0 errors, and all 3 demos passed on both asks.
- [NomBot] **Round 6 fixes** (`a0bd393`) now give "foundations funding X in PLACE" a funder answer. The router's held-out score is 63 of 65, demos warm up first, and caches clear on deploy.
- [NomBot] **Back navigation bug** (two-turn thread, org page) was reported by Hunter. Fixes and a user-flow test went in, and the suite scored 55/56 on flows. The one failure, `mobile search-filter-reload`, also fails on the Mac.
- [NomBot] **Round 6b** (`9cd9cab`) fixed the 0-gifts bug, which now shows 99 gifts ($13.39B). It also fixed place chips matching their rows, NC news gifts and Queen City nickname handling.
- [NomBot] **Round 6c** (`55204d9`) added a scorer rule plus a paid rescore (~$3.65) that lifted L6 Brooklyn from 2/8 to 5/8. Overall recall stayed at 74%, held-out 79%.
- [NomBot] **Chrome rechecks** of round 6c passed 3 of 4 rows. Only cold speed on Queen City still fails, at 21.8 s and 17.8 s against the 15 s target.
- [NomBot] **IoG rebrand** is committed with a dark-blue `#324ECD` accent, Outfit and Source Serif 4, IoG chart colors and the IoG logo in the sidebar. The tab underline recheck passed.
- [NomBot] **Gifts API** added `GET /api/v1/news/gifts` and an MCP `search_news_gifts` tool, a cross-org list of gifts announced in the news for Muneeb's donor briefs.
- [NomBot] **Beta user review** scored her session about 45/100, and her question's results were national. The "based in San Francisco" summary line was traced to a low city-repeat threshold, and a fix was queued.
- [NomBot] **Heavy tests on hunty** work with a 64 GB database copy. `test:answer` matched the Mac, `test:recall` scored 74%, and flows scored 55/56.
- [NomBot] **Final merge** gates matched round 6c and went to origin as `a68e7e9`.
- [Admin] **Cause labels** (139 rows) were loaded to RDS: 599,700 label rows on 534,876 orgs, with 5,997 large uncoded orgs left. The generosity-data push fix and IRS watchdog went live on AWS, and worktree cleanup freed disk space.

**Decisions**
- [NomBot] **Near-black text** `#2b2b2e` stays instead of pure black, by Hunter's choice.
- [NomBot] **Place lists** stay at 10 rows, and recall will be improved through ranking.
- [Admin] **IRS job** moved from the Mac to hunty, with an AWS watchdog on a daily timer.
- [Admin] **RTK read delegation** was removed so no file contents go to an outside model.

**Next**
- [NomBot] **Deploy** after `aws login`, then verify the live site shows 99 gifts, the `#324ECD` accent and the logo.
- [NomBot] **Outfit weight** needs a decision (400 or 500), and Queen City cold speed still needs to get under 15 s.
- [Admin] **Clock-out** will be logged once the deploy is verified.

## 2026-11-17 (Tuesday)

*Hours worked: 7h (12:17am–9:05pm, 820 min inactive removed) · 46 commits · 84 messages*

**Summary:** Ran stress-test rounds 3c to 5 on NomBot, shipped round 4 fixes plus location search live, and built Census geography and a 300-question router test set.

**Done**
- [NomBot] **Round 3c fixes** (`44ec9a0`) took the fixed set to 100% relevance, 100% accuracy and 96% recall, and PFD to 91 desktop / 90 mobile (from 83 / 81). Merged and deployed as `de8a4c4`, with Next.js 16.4.6.
- [NomBot] **Live check** confirmed the Mary's Place funders and "since July" answers on the live site. D1 ran in 8.9 s cold and 1.0 s warm.
- [NomBot] **Location search** was rebuilt around one place parser. It covers radius, typed ZIPs, metros across state lines, neighborhoods, rural and direction words, typo cities and Puerto Rico. 149 of 149 checks pass, later 174 of 174.
- [NomBot] **Round 4 fixes** (`40d6771`) are live. They include the "pledges" hang fix with a 40 s timeout on every answer path, same-named org resolution by place, "$50K" gift asks, a health-verdict rule and staff vs board labels.
- [NomBot] **Round 4b** fixed "Boys & Girls Clubs" vs "Boys and Girls Club" name matching and added "Did you mean" cards. Milwaukee questions rose from 71% to 96% relevance, and unseen Nashville scored 82%.
- [NomBot] **Router eval** was built with 300 labeled questions. It scored 93% on the live code. After round 5 fixes it reached 300/300 base and 58/60 held-out (97%).
- [NomBot] **Round 5** kept PFD at 91 / 90 and fixed Tennessee news (Vanderbilt $75M found) and Brooklyn recall (1 to 5 of 8). Gift asks dropped from 22–27 s to about 7 s.
- [NomBot] **Round 5b** (`4f367b7`) stops any cache from keeping a fallback answer, which fixes a live bug found on D3. It adds a demo warm-up and a faster D3.
- [NomBot] **Demo check** on the live site: D1 "3 of 26", D2 "4 of 106" and D3 all answer correctly in about 7–8 s.
- [generosity-data] **Census and USDA geography** was loaded on the Mac and RDS: 393 metros, county borders and rural codes. A news matcher fix stops bare saint names linking by name alone.
- [Admin] **Beta user** was added to the sign-in allowlist, and a sign-up and feedback instruction draft was written.
- [Admin] **St. Thomas gift** was relinked to the Minnesota university on live RDS.

**Decisions**
- **DAF rule:** kept the current rule (`DAF_HUB = 1`) so the Chicago Community Trust stays in rankings.
- **Stress loop:** it now runs until every score reaches 85%, with fixed and fresh question sets scored separately.
- **Visual checks:** both desktop (1440 px) and mobile (390 px) are scored every round.
- **Ship timing:** the PFD loop was stopped at 84/100 and shipped as is.

**Next**
- **Round 5b deploy:** decision 33 is open. The browser re-check was blocked after 3 of 22 questions when the Chrome extension disconnected.
- **Data repo push:** decision 32, pushing generosity-data, is open.
- **Speed:** cold location searches still take 11–16 s.

## 2026-11-16 (Monday)

*Hours worked: 6h (8:46am–8:25pm, 334 min inactive removed) · 0 commits · 172 messages*

**Summary:** Shipped NomBot's gift news, citation cards and Next.js patch, then raised the NomBot design score from 69 to 83 in a four-round loop that is still running.

**Done**
- [NomBot] **Demo questions** were stress-tested live. Three were picked that Google can't answer: Ohio food banks, Indianapolis arts deficits and Indianapolis board seats.
- [NomBot] **Demo fixes** were deployed (`c601b42`). The Indianapolis boards question now answers in about 1 s instead of hanging. The Gleaners/Second Helpings question finds 52 shared funders.
- [NomBot] **Gift news** is live. It has 451 gifts from Jun 22 to Nov 16 on RDS, after a duplicate fix removed 6 rows. The Buffett $5.5B gift now appears once, and the monthly total fell from $14.08B to $8.58B.
- [NomBot] **Citation cards** now wrap and stay on screen. **Next.js** went from 16.4.3 to 16.4.5 for the security advisory (146 pages built, 389/389 intent tests passed).
- [NomBot] **Design fixes** are live (`dc1b393`). Replies no longer say "$0" for missing grants, and the Ohio table now fits its column.
- [NomBot] **Design loop** scored 69 → 73 → 79 → 82 → 83 across rounds 0–4 on branch `pfd-loop`. This work is local only and not deployed.
- [NomBot] **Data health** checks found RDS backed up for 7 days and matching the Mac copy (14.86M grants). The IRS load had failed since Nov 13 because Tailscale was off. It is fixed, and no new IRS batch had been missed.
- [NomBot] **Data work** is running: grant linking, public-charity funders, cause totals by org, same-name board people, and planning for the Philanthropy Panel Study and state registries.
- [Admin] **Progress-bar plugin** 0.35.4 and 0.35.5 fixed the timeout, row titles and stale steps, and removed the "likely improves" line.
- [Admin] **Invoice** for Nov 3–16 was built: 91.25 h at $60 is $5,475, with each day capped at 8 hours. It was pushed and saved as a Gmail draft with the PDF attached, not sent.

**Decisions**
- [Admin] **8-hour daily cap** was adopted, because logged days ran over 8 h. Earlier invoiced days were left unchanged.
- [NomBot] **Misfiled orgs** are now dropped from cause rankings, because Nueva Esperanza turned out to be a Honduras ministry. The Ohio demo answer changed as a result.
- [NomBot] **"Foundation" wording** will count community foundations too, so the plain word is accurate. Donor-advised funds stay out.
- [NomBot] **Philanthropy Panel Study** is paused, because its terms appear to ban AI use. Options are written permission or loading only published figures.

**Next**
- [NomBot] **Design loop** needs 2 more points to reach 85. After that, one deploy, which also changes the Ohio demo answer.
- [NomBot] **Hunty/Mac IRS load** dependency is under research. Alerts and a possible move to AWS are being compared.
- [Admin] **AWS cleanup** (S3 bucket, old dumps, admin IAM user) is on hold until the user approves.

## 2026-11-15 (Sunday)

*Hours worked: 3h (12:17am–10:53pm, 1205 min inactive removed) · 0 commits · 29 messages*

**Summary:** Shipped four rounds of NomBot fixes (compare removal, data and routing bugs, live-sim bugs) to production; the last round (`680d98f`) is pushed but not built.

**Done**
- [NomBot] **Compare feature** removed (page, PDF/Word export, tray). Old `/compare` links open the chat, and "which is more efficient" now answers in chat, e.g. Feeding America 98% program spend vs City Harvest 93%.
- [NomBot] **Browser sim** found 8 bugs the eval missed, and all 8 were fixed. These included the Habitat header, NYC pay mismatch, Covenant House pay, Massachusetts universities, the Denver count (4,559 → 15 related) and Denver grants.
- [NomBot] **Boston University** now ranks 4th among Massachusetts universities, via a name-based fallback when an org has no cause code.
- [NomBot] **Thread routing** fixed: an unrelated question mid-thread starts fresh. Board overlap now compares all boards in the thread, with no empty table when none are shared.
- [NomBot] **Habitat LA** search now opens `/org/330416470`. Cause: a 700 ms lookup limit whose search-list fallback was cached for 24 h. Fixed by running lookups in parallel (~720 → ~360 ms) and not caching late fallbacks. The first try after a restart can still show the list once.
- [NomBot] **Live-sim fixes** shipped in `13ca942`:
  - Red Cross CEO pay now answers in ~2 s (was ~25 s), at $989K.
  - Salvation Army answers as a church that files no 990.
  - City-based grant lists count only recipients located in the city. Crown Memorial's Chicago education total went from $51.6M to $43.8M.
  - Literacy-in-Chicago answers and the "fund there" follow-up both scored 2/2 relevance and correctness.
- [NomBot] **Polish** shipped in `6cb7a74` and verified live: the "Corrected:" repeat is gone, trust names clean up ("Donley Foundation"), and chart titles name the funder and city.
- [NomBot] **Final round** (`680d98f`) is merged and pushed but not built:
  - Red Cross pay no longer implies a raise: Holtz's $888K was as COO in 2023.
  - Seattle "most efficient" ranks by program share, led by Compass Center at 99%.
  - "Who drove most of that" now ranks by growth: Brin foundation $146.9M, top 3 funders 47% of the $638.5M rise.
  - The climate-trend contradiction is fixed.
- [NomBot] **Eval** on the 24 conversations went from 18 to 23 fully right questions. Follow-up relevance rose from 1.15 to 1.53 and correctness from 1.09 to 1.45. Answer correctness measured 1.64/2 before the year-mixing fix, which hasn't been re-run.
- [NomBot] **Data fix**: Fidelity Charitable grants (MA org with an Ohio office address) are now excluded from Ohio lists.

**Decisions**
- [NomBot] **Batched deploys:** held `51fcafd` and shipped it with the later rounds, so there was one deploy rather than several.
- [NomBot] **Tightened before deploy:** fixed the two partly right literacy and Crown answers first.
- [NomBot] **Habitat funders** are not mislinked: funders reported Habitat LA's EIN themselves. The real issue is funders listing a chapter's EIN for a chapter in another state.

**Next**
- [NomBot] **Retry the build** for `680d98f`. The server step exited with code 1 after an interrupt, and the live site is still on `6cb7a74`.
- [NomBot] **Replay live threads** after deploy: Red Cross pay, Seattle efficiency and climate "who drove".
- [NomBot] **Check "habitat for humanity NYC"**, which opens a fund of the same name rather than the chapter.

## 2026-11-14 (Saturday)

*Hours worked: 4h (4:30pm–11:22pm, 278 min inactive removed) · 0 commits · 100 messages*

**Summary:** Shipped the conversational NomBot assistant, four simulated-user fix rounds and two plugin releases, and logged 4 hours for the day.

**Done**
- [NomBot] **Namesake split** and executive pay answers shipped. Executive pay scored 1.90 relevance and correctness, and Ford CEO pay reads $1.92M for tax year 2024.
- [NomBot] **People fixes** raised people-and-boards correctness from 1.27 to 1.63 over two rounds. They cover middle initials, board counts, funder-overlap shares and national ranking answers in 2–3 s.
- [NomBot] **Stale deploy** fixed. The app had kept running an old build since Nov 13 because the build script never restarted it. The script now restarts the app and rolls back if the site doesn't answer within 90 s.
- [NomBot] **Assistant** built as one tool-calling layer for every screen. On the full run, route right rose from 93% to 96%, correctness from 1.59 to 1.66, and median time fell from 2.8 s to 2.5 s. Conversations routed right on 98% of turns.
- [NomBot] **Cited replies** shipped, written as 1–2 sentences with checked citations. Citation validity was 96%, matching sources 98%, and median length fell from 37 to 31.5 words.
- [NomBot] **Simulated-user audits** ran as three personas: an Atlanta advisor, a Chicago program officer and a Gates reporter. Fixed and deployed in four rounds, Chicago went from 2 of 7 to 7 of 7 and Gates from 1 of 7 to 7 of 7. The Gates answer now reads $6.31B in 2024.
- [NomBot] **Answer-first layout** and "which of these" follow-ups are fixed on branch `answer-first`. Org lists and charts now wait for the first sentence, and "these" ranks the orgs on screen. It was merged and pushed as `9a93feb`.
- [NomBot] **Brainstorm sweep** of 24 new test conversations (77 questions) found 7 reference-resolution bugs. The agent is fixing them on `sweep-fixes`.
- [Admin] **Progress bar plugin** 0.34.0 works out of the box and 0.34.1 spins the active step. The 0.35.0 hardening makes group chat and the agent link opt-in. The security review of 4 merged PRs found no malicious code, only unsafe defaults.
- [Admin] **Work log** recorded 8 hours for Nov 13 and 4 hours for Nov 14, since the script's own count was too low.

**Decisions**
- [NomBot] **Atlanta "these"** should rank only the orgs on screen. This was recommended, but the user hasn't confirmed it.
- [Admin] **Plugin defaults** are off for group chat and the agent link. A merged PR had turned group chat on by default, which let another person's messages reach the user's Claude sessions.

**Next**
- [NomBot] **Deploy** the `sweep-fixes` branch once AWS login is renewed.
- [NomBot] **40-board limit:** decide whether to keep it or rebuild the board links without it.
- [NomBot] **Grant link:** check the Georgia Tech Research Corporation grants linked to Hillside's EIN.

## 2026-11-13 (Friday)

*Hours worked: 8h (12:16am–11:48pm, 1134 min inactive removed) · 0 commits · 112 messages*

**Summary:** Shipped PostHog analytics, page transitions, a filter-aware summary sentence and touch and location fixes to NomBot. Lifted question routing from 77% to 97% on a 30-question pilot and 90% to 93% on a 505-question run, and opened a WayToMatter fix PR.

**Done**
- [NomBot] **PostHog** is live (`293f115`) with product analytics, session replay, error tracking, heatmaps, a "Did you find what you needed?" survey and a 10-tile engagement dashboard. Site downtime was about 6 seconds.
- [NomBot] **Dead websites** are hidden for 23,206 orgs whose domain no longer exists. The data stays in the API as `website_live: false`.
- [NomBot] **Icons** cover 244,280 of 396,354 orgs tried (62%) after dropping 28,500 generic website-builder icons.
- [NomBot] **Page transitions** and a shared motion style shipped (`023fe5e`), along with a summary sentence that types out and follows the active filter. A stuck iPhone transition prompted a hotfix.
- [NomBot] **UI fixes** deployed: the "Across causes" cards and cause-grid coverage marks are hidden, and Explore by cause auto-scrolls. Touch-only hover is fixed, "×" clears all trend terms, and the desktop resize error is fixed.
- [NomBot] **Examples** now name real places (Chicago, Ohio, Kentucky, Texas, Los Angeles). "Near me" asks for location first (`a723692`), and the examples are pre-loaded (10, up from 9).
- [NomBot] **Question bank** of 581 questions was built and run end to end. On a 505-question run, routing went from 90% to 93%, relevance from 1.59 to 1.70 and median time from 4.0 s to 2.8 s. The run cost $8.63.
- [NomBot] **Routing fixes** raised the 30-question pilot from 77% to 97% correct routing, with median time falling from 6.7 s to 2.7 s. A second pilot re-check of the remaining misses reached 100%.
- [NomBot] **Casual phrasing** support was added, so questions like "tell me about Darren Walker" open the person page. 76 new casual questions score 87% routing and 99% answered.
- [NomBot] **Server-side fixes** pushed to `question-bank`: private foundations now compare using 990-PF figures, and counts like "Food banks in Chicago" dropped from 8,833 to 167. Merged, but the deploy was blocked at 23:48 by an expired AWS login.
- [Admin] **Progress panel** plugin 0.33.2 pushed (`55f4de0`), so reused agent rows keep their label and restart their timer.
- [Admin] **Mac freed up** by stopping the nightly Mac database backup (it had run 6+ hours), the preview server and the WayToMatter dev server. Load fell from 22 to 14.
- [Admin] **WayToMatter PR #10** opened. The motivation step never succeeded in 3 days of logs, and a second check blocked requests, so NomBot was never asked.

**Decisions**
- **Trailing-slash redirect:** removed from Vercel config so PostHog events skip an extra hop.
- **Routing before full run:** fixed routing first so the roughly $9 full run measured the improved version.
- **Dead-site rule:** hide only domains that no longer exist, so a temporary outage doesn't hide a working site.
- **Mobbin:** recommended one month of use for mobile and org-page references, then cancel.

**Next**
- **Deploy:** re-run `aws login`, then redeploy the question-bank merge.
- **Open fixes:** namesake merging on person pages, no answer for executive pay, and regional research.
- **PostHog:** mark internal users and decide on server logs.

## 2026-11-12 (Thursday)

*Hours worked: 8h (6:25am–7:00pm, 277 min inactive removed) · 66 commits · 239 messages*

**Summary:** Moved NomBot's data jobs and sign-in to AWS and Clerk, then shipped a light-mode, mobile-ready redesign with pared-back org, person and research pages.

**Done**
- [NomBot] **IRS load and vector job** now write to the AWS database over a private Tailscale route. hunty's 9:00 run sent 941 waiting rows (469 news, 142 bills, 330 Federal Register) in 7 seconds. The IRS load now runs daily at 7:30 AM.
- [NomBot] **Policy refresh and Google Trends** both passed AWS tests (81 min and 7 min). Their AWS schedules are on and the Mac copies are off.
- [NomBot] **Newsletter** now reads AWS data through a read-only login. All 10 numbers were tested. It stops without a draft if AWS is unreachable.
- [NomBot] **`nombot.vercel.app`** is live under the IoG Vercel team as a front door to the AWS app. Median latency matches the old link (0.60 s).
- [NomBot] **Clerk sign-in** replaces the site password popup (67 of 67 checks). The first deploy was rolled back after a 500 on the sign-in page, then fixed for the `localhost` mismatch, the redirect loop and the post-sign-in redirect.
- [NomBot] **Redesign** (floating sidebar, top bar, phone drawer, home composer) merged and deployed as `ada3ead`, with about 9 s of downtime. Always-light mode, 14px text, 44px taps and keyboard-aware composers are included.
- [NomBot] **Clutter audits** cut the org page from 8,223px to 4,236px tall and the person page from 3,285px to 2,647px. Research answers were simplified. Governance now shows only failed checks. Board lists collapse to 8 names.
- [NomBot] **Search speed:** home examples dropped from 8.6 s to 0.1 s through pre-loading and longer-lived caches. New searches are still about 9 s.
- [NomBot] **"Near me"** button removed. Phrases like "near me" now switch location on automatically, and "animal shelters near me" returned 51 Chicago results.
- [NomBot] **Cloud diagram** redrawn for the AWS cutover, and the READMEs were updated for the hunty and RDS routes.
- [NomBot] **Org icons:** the `org_icons` migration and favicon crawler were committed. The endpoint `GET /api/org-icon/{ein}` is built, with icons still off while hunty's download finishes.
- [Admin] **Progress-bar plugin v0.31.0** fixes false stuck alarms and was pushed. The Mac's 9.6 GB practice dump was deleted (33 GB free), and a Nov 19 reminder was set to delete the cutover dump.

**Decisions**
- **Kept ranking:** with ranking off, quality fell from 95% to 71%. The earlier 97% bar was likely luck on a small test.
- **Option 1 for hunty:** it reaches the AWS database through the app server, with separate limited logins (`etl_writer` and `hunty_embed`).
- **Clerk dev mode** on `nombot.vercel.app` chosen over buying `nombot.org`, to avoid waiting on IoG DNS.
- **Governance rule:** show nothing unless a check fails.

**Next**
- **Decide:** whether Laura Arrillaga-Andreessen's main role should be Institute on Generosity, and whether to adopt "batches of 10" ranking.
- **Verify:** sign in on the live site, run one search, and check the first scheduled policy refresh Friday at 6 AM.
- **Production Clerk:** needs a custom domain.

## 2026-11-11 (Wednesday)

*Hours worked: 8h (9:38am–10:40pm, 518 min inactive removed) · 14 commits · 82 messages*

**Summary:** Fixed and generalized the progress-bar plugin, then built NomBot on AWS and cut users over to it with about 51 seconds of downtime.

**Done**
- [NomBot] **Cutover** to AWS finished at 9:48 PM: the public link now serves the AWS build with about 51 seconds of downtime, 30 of 30 pre-switch checks passed, and WayToMatter made 7 calls with 0 errors.
- [NomBot] **AWS database** `nombot-db` built as Postgres 17.11 (private, encrypted, 7-day backups, deletion protection), matching the Mac's version.
- [NomBot] **Data restore** matched the Mac: 109 tables, 34 views, 211 indexes, and the same row counts (e.g. grants at 14.86M).
- [NomBot] **Restore route** changed to S3 after the tunnel copy failed at 5:06 PM (about 20% done): 17 min upload plus 62 min restore, versus 6+ hours by tunnel.
- [NomBot] **App server** deployed on AWS from the same code (`e652d23`) via a read-only GitHub deploy key. SSH is disabled on it. Pages answer in 32 to 55 ms, against 13 to 21 ms on the Mac.
- [NomBot] **Live DB** stayed up through all of it, with 72 of 72 API calls succeeding and 0 server errors in the 3:28 PM check.
- [NomBot] **Tyler's map objects**: the 6 newer objects (grant totals, search trends) were restored with row counts matching the Mac.
- [GrantRadar] **Scheduled jobs** are being moved to AWS (progress shows as `etl-to-aws`). The policy-refresh and Google Trends jobs are set up on the server but switched off.
- [Admin] **AWS billing** card confirmed as added and set as default, after a typo in the account-number link was found and corrected.
- [Admin] **Tailscale** `tag:nombot` owner and Funnel entry added, and the auth key stored in AWS Secrets Manager.
- [Admin] **progress-bar plugin** shipped 0.28.12 through 0.30.0:
  - Servers now show once under LOCALHOST.
  - `⎿` sub-line connectors added.
  - Chrome line moved beside the counts.
  - DONE TODAY quieted.
  - `/attach` file picker added (ctrl+x ctrl+f), and sped up from 2.07 s to about 0.13 s.
  - Generalized for other users: neutral defaults, personal emails and IPs removed, README cut from 983 to 183 lines, and 257 plugin tests passing.
- [Admin] **WayToMatter** was pulled from main several times, picking up Craig's commits (Start Over, sign-in and service-worker fixes, brand-kit restyle) and the localhost server restarted each time.

**Decisions**
- **S3 restore route** chosen over fixing the tunnels, because it is faster, puts less load on the Mac, and can be reused for the final fresh copy.
- **Cutover tonight** chosen over waiting for a later quiet evening, since 7:54 PM was already a quiet hour. Rollback is a Tailscale name swap.
- **GitHub deploy key** on NomBot only (read-only), because the server runs only that repo.
- **Practice dump reused** for the first restore, so the live Mac database was not queried.

**Next**
- **Scheduled jobs:** decide the `generosity-data` deploy key, and how the IRS load runs given the 99 GB mirror and the 30 GB server disk.
- **IRS update:** choose between letting the 11 PM run write only to the Mac and pausing it.
- **Tyler:** test his keyed grant-totals and search-trends endpoints on AWS.

## 2026-11-10 (Tuesday)

*Hours worked: 8h (capped) (10:08am–8:29pm, 347 min inactive removed) · 0 commits · 126 messages*

**Summary:** Shipped Tyler's grant-totals and search-trends features live, fixed WayToMatter's resumed-chat org links in PR #9, and set up AWS ahead of the RDS move.

**Done**
- [NomBot] **Grant totals endpoint** `/api/v1/grants/totals` is live: about 3,200 counties in one call, answering in 5–95 ms. Both foundation and charity grants are covered, and 56 of 56 tests pass.
- [NomBot] **Search trends** are live: 15 giving terms over 262 weeks, plus every state, with a Search trends tab, 2 API routes and 2 MCP tools. 55 of 55 tests pass, and a weekly Monday refresh is scheduled.
- [NomBot] **Tyler's agent guide** `docs/philanthromap-agent-guide.md` is committed and pushed, with README links.
- [NomBot] **Deck restyle** was built, went live, then reverted at the user's request. It is kept on branch `restyle-deck`.
- [NomBot] **READMEs** for NomBot and generosity-data are updated and pushed. They now show 2,044,150 orgs, 83.9% of grant dollars linked, 74 GB and 21 MCP tools.
- [NomBot] **Folders and chat history** are cleaned up. Old build folders were trashed, and old sessions (3.2 GB) were archived into the single NomBot folder.
- [GrantRadar] **County totals tables** `grant_county_cube` (3.5M rows) and `grant_place_totals` (142K rows) are committed and pushed in generosity-data, along with the trends data.
- [Admin] **WayToMatter PR #9** fixes org links on resumed chats. It stores each org's website and city, and a stress test of 59 cases found 5 small bugs, all fixed. 361 of 366 tests pass, and the same 5 failed before the PR.
- [Admin] **AWS account** is set up. Root MFA is on, Keith has a login, and a $450/month budget has 4 alerts.
- [Admin] **AWS setup scripts** are written. The compressed database export is about 11 GB.
- [Admin] **Hours** for Nov 10 are logged as 8h.

**Decisions**
- **Connection to RDS:** a small AWS server will run the app next to a private RDS database, at about $405 a month. Vercel can't reach a private database.
- **Public address:** keep today's `thes-macbook-air` link by renaming it onto the AWS server, so Craig's settings don't change.
- **Totals endpoint over export:** Tyler calls an endpoint rather than downloading a monthly export. It needs less to build and stays current.
- **Postgres version:** 17 recommended to match the Mac and the scripts, still awaiting a final pick.

**Next**
- **Keith:** add the IoG card, which unlocks building AWS.
- **Postgres:** choose version 17 or 18 for RDS.
- **Craig:** send the org-links message and ask for Vercel project access for `hunterIOG`.

## 2026-11-09 (Monday)

*Hours worked: 8h (8:48am–9:18pm, 521 min inactive removed) · 47 commits · 74 messages*

**Summary:** Shipped NomBot's funder finder and org-locations search, stress-tested the latter (9 bugs fixed), and got Keith's approval to move the database to AWS RDS.

**Done**
- [NomBot] **Funder finder** is live: fundraising questions get a funder overview, `POST /api/v1/funders` and MCP `find_funders`. Example: "194 foundations" gave to Latino arts groups in LA County; answers in 0.3 s.
- [NomBot] **Funder results restyled** to match the org list: count header, stats line, strong-matches bar with Star and Export, plain rows.
- [NomBot] **Org locations search** is live: "cities near me that Kids Dojo operates in" gives 3 places within 25 miles of 94041 in 0.17 s. It adds `GET/POST /api/v1/org/locations` and MCP `org_locations`.
- [NomBot] **Org-locations stress test** found and fixed 9 bugs, including FOP/Eagles merged under one brand, 8,933 unrelated churches grouped as "Church of God", and a crash on a hidden character. The fixed build passes 8,106 of 8,106 checks and is live.
- [NomBot] **Database migrations 113–115:**
  - Funder prospect index: 6.5M grant lines, 90,172 active funders.
  - Org brands and IRS groups: 10,706 shared brand keys, 397,204 orgs in 3,968 groups.
  - Trigram index on DBA names to speed up lookups.
- [NomBot] **Speed measured** from the API log: typical match went from 3.1 s at launch (Nov 6) to 0.36 s (Nov 8). The earlier "6 s to 3 s" claim was wrong and was corrected.
- [NomBot] **"Outdoor oriented" query** already works through the normal match, with no new feature needed. Tested near 94041: 2.4 s on the first try, then 0.6 s.
- [NomBot] **Demo before/after bullets** for Oct 19 vs Nov 9, with a one-line technical "how" for each.
- [WayToMatter] **WayToMatter hold and loop fixes** (PR #8, merged by Craig):
  - Fixed Hope being cut off every ~3 s.
  - "+" now clears the chat at once.
  - Search uses the learner's words, not Hope's recap.
  - "Children's Corner"-style links now work.
  - Stress-testing found bugs in all 4 fixes, and they are fixed.
- [WayToMatter] **Pulled Craig's `main`** four times, with 33 commits in total. Type check is clean, and the only failures are Craig's known "in Brooklyn" test plus speed tests that miss limits when the Mac is busy.
- [Admin] **Progress-bar plugin fixes:** 0.28.10 fixes the job-row flicker after `/reload-plugins`, and 0.28.11 hides Docker ports in the LOCALHOST section.
- [Admin] **Hours:** 15 for the day: about 4 chat hours, about 9 hours of meetings (2 AI fellowship meetings, a user interview, a website meeting) and 2 hours of offline dev.

**Decisions**
- **Hosting:** AWS RDS (32 GB memory, 4 cores, 400 GB disk, about $375/month with no commitment) over Supabase (about $436/month). Keith approved. Reasons: nonprofit credit, same region as Vercel, more control.
- **Supabase Pro** is no longer enough: the data is about 77 GB and needs a 32 GB server to keep today's speed.
- **Rejected options:** AlloyDB Express (20 GB cap), DigitalOcean's 16 GB plan (closes Nov 30) and Neon (costlier, slow after idle).

**Next**
- **AWS setup:** apply for the TechSoup credit, create the account with MFA and budget alerts, and add Vercel Pro.
- **Migration:** create the RDS database, copy the data, run a speed test against the Mac's 0.36 s, then switch the public link.
- **Plugin:** quit and reopen Claude Code to load 0.28.10 and 0.28.11.

## 2026-11-08 (Sunday)

*Hours worked: 5h (7:33am–9:59pm, 608 min inactive removed) · 0 commits · 110 messages*

**Summary:** Fixed Keith's WayToMatter location bug and the Hope org-list timing bugs, hardened NomBot city matching, and upgraded the progress-bar panel.

**Done**
- [NomBot] **City matching** now accepts full spellings ("Fort Lauderdale", "Saint Louis", "Mount Pleasant") plus hyphens and apostrophes. Two builds were swapped live. About 3,300 spellings that failed now work, including San Bernardino and Winston-Salem.
- [NomBot] **Match tests** rose from 65 to 81, all passing.
- [GrantRadar] **Location regression suite** grew from 242 tests to 358, then 473, with 400+ passing after the final round. It covers about 55,000 city-spelling checks and 3,000 WayToMatter-to-NomBot checks, and Hope and Marcus passed 16 of 16 conversation tests.
- [GrantRadar] **Keith's bug** is fixed. "High School, OR" and "That, CA" are no longer read as places. Placeholder orgs with example.org links now appear only in test mode. When no location is found, Hope and Marcus ask for a city or ZIP.
- [GrantRadar] **Saved-city fix** is merged as PR #6. A saved city now counts only if the user names it in the current session, and LA and NYC nicknames still work.
- [GrantRadar] **Atherton fix** is merged as PR #7. "Try Atherton" after an ambiguous "Madison" now triggers a search. A clear new city beats an ambiguous saved one.
- [GrantRadar] **Org-list fixes** are merged in PR #6. Hope no longer contradicts the org list, Donate and Volunteer links to the same page merge into one button, and one-word org names such as Aimpower now link.
- [GrantRadar] **Hope hold** is committed and pushed on `hunter-dev`. Hope stays silent from the moment a search starts until the list finishes playing, and half-sentences are no longer restored. It is tested only by unit tests, not a live call. No PR is open yet.
- [GrantRadar] **Dev recorder** now has all 5 improvements: status header, recent context, server logs, readable React errors, and less noise. It is local only and not in any PR.
- [Admin] **Progress-bar plugin** shipped 0.28.5 to 0.28.7, and all 221 tests pass. It adds the Check account button, a server row, a `[x]` Stop/Pause menu, and an ADHD-friendly List layout.
- [Admin] **Work-log script** now reads chats from both Claude logins. Nov 7 is logged at 3h and Nov 8 at 5h.
- [Admin] **Vercel access** is set up. The dev keys were pulled, but 9 values came down as `[SENSITIVE]`, so local testing against the database is blocked.

**Decisions**
- [Admin] **Dev `.env` request:** Craig is asked for a dev database and dev keys. The shared Preview and Production keys point at the real user database.
- [GrantRadar] **Ambiguous cities:** the partner asks "Oregon or Maine?" using the top 2 states, not three.
- [GrantRadar] **End Conversation:** I dropped my instant-disconnect fix from PR #6 because Craig's greyed-out Resume/New buttons already solve the unresponsive-looking End button.

**Next**
- [GrantRadar] **Craig's "in Brooklyn" rule** treats story mentions as a location. Decide whether to fix it on `hunter-dev` or flag it to Craig.
- [GrantRadar] **Hope hold PR:** test it live, then open the PR.
- [Admin] **Vercel and keys:** get the 9 hidden keys or a dev database from Craig.

## 2026-11-07 (Saturday)

*Hours worked: 3h (4:30pm–9:23pm, 216 min inactive removed) · 0 commits · 41 messages*

**Summary:** Fixed NomBot match results (restaurant-name and out-of-state mailing-address charities, weak volunteer links, city-only location) and shipped Hope/Marcus fixes and org comparison to WayToMatter PR #2.

**Done**
- [NomBot] **Health check** passed 20 of 21 checks on both runs. The one failure was speed (8–11 s) right after a swap restart, and it recovered to about 1 s.
- [NomBot] **Restaurant-name charities** no longer appear in matches. Tiny, website-less charities at an address shared with 10 or more others now rank last with a caution (83a3cbc). LA food results are now LA Regional Food Bank, Plentiful and FarmLink.
- [NomBot] **Out-of-state mailing addresses** now drop to the bottom of local results (1a899d2). A North Carolina hospital with a San Francisco PO Box is gone from San Francisco results.
- [NomBot] **Search speed** went from about 6 s back to about 1 s after adding a database index (migration 112).
- [NomBot] **Weak volunteer links** were cleared. The check re-opened 9,586 links, cleared 378 and kept 9,208 (9c8c64b).
- [NomBot] **City without a state** is now accepted. "Mountain View" alone resolves to Mountain View, CA, and 10 of 10 test results were in California (fa0eb51).
- [NomBot] **New York recommendations** traced to WayToMatter sending no location. NomBot worked as designed.
- [imnet] **WayToMatter UI feedback** went into a Google Doc. It covers the duplicate buttons, too many in-call controls, "[REDACTED:medical]" garbling replies, and the wrong-location bug.
- [imnet] **WayToMatter PR #1** sends the city even without a state, and Craig merged it.
- [imnet] **WayToMatter PR #2** is open on `hunter-dev`. It fixes Hope's replies that never appeared as text, adds typing in sync with her voice, and fixes the stray "That" city. It also found the 3 placeholder orgs are hard-coded fallbacks.
- [imnet] **Org comparison** lets Hope and Marcus answer "what's the main difference?" from real NomBot data (a90b82d). Tests: 119 pass.
- [imnet] **Spoken-style answers** (a676340): no bullets, about 45–70 words. Retested on 5 questions each for Hope and Marcus.

**Decisions**
- [NomBot] **Fix city-only on NomBot's side** so it works with no change from Craig.
- [imnet] **Work stays on `hunter-dev`** so main is untouched.

**Next**
- [imnet] **Craig's review:** PR #2, and whether placeholder orgs should ever reach real users.
- [imnet] **Live test:** try the voice typing and org comparison in the real app, which needs Craig's `.env` or a preview deploy.
- [Admin] **Revoke the test API key** that was pasted into chat.

## 2026-11-06 (Friday)

*Hours worked: 6.5h (6:19am–11:01pm, 604 min inactive removed) · 0 commits · 109 messages*

**Summary:** Closed-org flags, a match API, and volunteer/event/donate links went live in NomBot, and about $5.5B more grants were linked to recipient orgs.

**Done**
- [NomBot] **Grant linking:** linked $4.08B (40,802 lines) to recipient orgs. Each shipped group scored 80/80 on hand checks. Follow-up rounds added $1.35B, $213.5M and $35.7M. Linking has hit diminishing returns.
- [NomBot] **Duplicate orgs:** loaded 351 new duplicates, then 22 more. Orgs counted once went from 171 to 544. Fixed the loader that broke on the new status table.
- [NomBot] **Board links:** added 15,413 people on 9+ boards in one state, with 682K new links. About 98% right on a hand check (46 of 47 in the random sample). Board evals pass 54/54.
- [NomBot] **Closed-org flag:** statuses are live: 8,949 closed, 19,172 revoked, 8,661 likely closed. 119 of 120 right on hand check. Closed orgs are left out of recommendations.
- [NomBot] **Match API:** `/api/v1/match` is live. It takes the giver's words plus a ZIP code and returns up to 10 open orgs with "why it fits" lines. It runs at about 0.4–0.5s per request and passes 11 of 11 match checks.
- [NomBot] **Next steps in match results:** volunteer, event and donate links are live. 7,009 Bay Area orgs were covered first. A California crawl then brought the total to 40,887 orgs. Hand-check accuracy was 95% for volunteer links, 94% for donate and 93% for events.
- [NomBot] **Cause labels:** 1,362 more orgs now have a cause (96% right). It stopped early when Jev credits ran out.
- [NomBot] **Service places from websites:** 4,004 more orgs have places (6,078 places), 95% right (57 of 60).
- [NomBot] **Craig's API key:** added the IoG internal read scope. Key stays read-only.
- [NomBot] **Public access:** confirmed the Tailscale Funnel link already serves NomBot from the Mac. Restarted NomBot to refresh Browse figures.
- [Admin] **progress-bar plugin:** shipped 0.27.9 to 0.27.12. Fixes cover hidden percent, double rows, stale background rows and stuck "waiting" rows. 183 tests pass.
- [Admin] **Fellowship comms:** drafted the reply to Keith on the FCo website plan, the weekly NomBot update email, and a recap for the AI fellows group. Logged 6.5h for the day.

**Decisions**
- **Held-back grant groups:** loaded only groups scoring 95% or better on hand check. Common-name lines and parent-affiliate lookalikes stayed unlinked.
- **Hosting:** use Tailscale Funnel from the Mac for the Nov 20 closed beta. Defer a hosted database (about $80 a month) until NomBot goes public.
- **Usage cap:** wind down at 90% IoG usage with no new tasks. Usage ended at 83%.

**Next**
- **Jev credits:** add credits before the next labeling round (about $10–20 for the remaining 139K orgs).
- **Service places:** about 203K more orgs can be done from websites (about 7h per 25K).
- **Revenue fix:** $116M counted twice across 101 org-years is awaiting a go-ahead.

## 2026-11-05 (Thursday)

*Hours worked: 8h (capped) (12:17am–11:02pm, 765 min inactive removed) · 0 commits · 200 messages*

**Summary:** Labeling got about 2x faster with Jev as first pass, NomBot passed all evals on the bigger 2021-23 database, and board-link and board-answer fixes went live.

**Done**
- [NomBot] **Evals** pass at 100% on the much bigger database with no regressions: routing 137/137, research 119/119, answers vs SQL 117 match and 0 mismatches.
- [NomBot] **Board answers** went live: most-boards people, foundation-grantee shared boards (20,442 foundations, 46,621 links), one org's board, and shared members between two orgs. Answer checks 126/126.
- [NomBot] **Board eval checks** added. They found 9 real mistakes (vacant seats shown as members, placeholder names with person keys, two wrong "no data" answers). 58 of 59 pass after the fixes.
- [NomBot] **Org pages** now show one board-links section, "Also served on". Weak links appear under "Possible matches". The page went live.
- [NomBot] **Duplicate orgs:** build counting each org once is ready, not yet live. The 171 applied duplicates affect $72M in grants and $116M in revenue.
- [GrantRadar] **Labeling pilot** (Jev vs free classifier): Jev decides 54% of orgs without Claude, 60% with the classifier. It takes about 30 seconds per 1K orgs, against about 13 minutes for Claude. Pilot spend was $0.55.
- [GrantRadar] **Jev first pass** replaced Claude-only labeling. The remaining queue fell from 198K to 141K labels. Jev plus LightGBM agreement now decides 55–64% for healthcare, housing and environment.
- [GrantRadar] **Jev recheck:** Claude re-read 1,222 Jev-decided labels and 652 changed, so two too-generous Jev tiers were turned off.
- [imnet] **Board links** are cleaner. Strong and medium links grade 100% on 400 Opus-checked pairs. Shown links are 99.2% right after 4,225 weak links were hidden. The 3 placeholder names stopped getting person keys.
- [imnet] **One return per org and year** fixed the 279 cases where a blank return hid a filled one. Finance numbers changed for 3,258 orgs. Research totals now use the picked return.
- [imnet] **Borderline duplicates:** 351 promoted to real duplicates, bringing the merged total to 522, with 38 of 40 right on hand check. 646 were dropped as separate orgs and 459 stay uncertain.
- [imnet] **Data checks and finance flags:** finance flags are live for 689K orgs (456K with at least one flag), and all 300 recomputed values matched. Places added for 4,849 more orgs, graded 98.7%.
- [Admin] **Progress-bar plugin** went from 0.22.9 to 0.27.8. It added the compact usage meter, thin bars and an auto-next fix.

**Decisions**
- **Jev first pass for labels:** Claude only reads orgs Jev is unsure about, because it cuts the remaining work from about 12 hours to about 7.
- **Dropped the grant-linking pick for personal-mac:** the last rounds found little, so the borderline duplicates went there instead.
- **Dropped 17 GB of old table copies:** after checking nothing depended on them.

**Next**
- **Swap live** the build that counts each org once, and apply the 351 new duplicates.
- **Fix the double-counted revenue** ($116M) in the finance tables.
- **Finish hunty's places run** for the next 98K orgs (about 14 hours).

## 2026-11-04 (Wednesday)

*Hours worked: 8h (capped) (8:25am–4:31pm, 28 min inactive removed) · 0 commits · 220 messages*

**Summary:** Loaded and pushed the 2019–23 IRS filings, health care labels and many NomBot upgrades, and shipped progress-bar plugin v0.13.1 through v0.22.8.

**Done**
- [imnet] **2019–20 filings** loaded (916K filings, 199K foundation finance years, 17.3M board seats). The database grew from 40 GB to 48 GB. A check of 209 sample orgs showed none of their newest values went backwards.
- [imnet] **2021–23 filings** loaded later in the day. Board history reached 30.9M rows across 847K orgs. Orgs whose newest return is 2019–20 dropped from 90K to 34K. The database is now 68 GB.
- [imnet] **Health care labels** loaded: 43,289 main and 29,063 secondary orgs. They graded 99% and 96% against bars of 95% and 90%.
- [imnet] **Finance trends table** covers 690,886 orgs. 23,649 were underfunded in every year checked.
- [imnet] **Board links** rebuilt with 2021–23 seats: 1.29M pairs, up from 1.08M. A 75-link check found 67 right, 8 unsure and 0 wrong.
- [imnet] **Service places cleanup** fixed 52 wrong rows and graded 92.7%. The 2021–23 round added 1,019 places and graded 96.7%.
- [imnet] **Grant links** added 50 more grants in round 11. Round 13 added 473 grants ($13.2M) and 554 Schedule I lines ($62.3M), each graded 50 of 50.
- [imnet] **Dependabot** alerts fixed: all 8 closed with `undici` and `zod` bumps.
- [NomBot] **Health care catch-up deploy** shipped. It adds health care search, a finance chart, board history, the `county=` API option, and fixes for the "near me" and "consistently underfunded" answers.
- [NomBot] **Router fixes** went live. Route eval went from 120 of 134 to 137 of 137, and research eval from 113 of 117 to 119 of 119. NomBot's Claude calls can now run on a subscription through `NOMBOT_LLM=cli`.
- [NomBot] **2021–23 board and finance update** went live. It adds board changes by year and a confidence tag on each board link.
- [Admin] **Progress-bar plugin** shipped as v0.13.1 through v0.22.8. It adds machine labels, connector links, priority to-dos with auto-next, an inbox watcher, a Log tab fix, a 3-second chat refresh and a 30-minute usage meter. The plugin's test suite went fully green at 133, then 142.

**Decisions**
- **Load everything** from the 2019–20 set, including a new board history table. The old partial staging folder was deleted.
- **Label jobs and evals** now default to the IOG subscription. The personal Max is a fallback only.
- **Auto-next** starts the top ready to-do when a job finishes. Your own items, pushes and deploy swaps still need your approval.

**Next**
- **Label top-ups:** about 36K of 77K are done, with roughly 5 hours left on the Mac.
- **Queued Mac to-dos:** the eval rerun, board-link grading and Form 990 trends from 2019 in research answers.
- **Queued hunty to-dos:** data checks on 2021–23, finance trend flags and the person-matcher fix. Similar orgs and NTEE suggestions are still running.

## 2026-11-03 (Tuesday)

*Hours worked: 7.75h (9:26am–8:43pm, 210 min inactive removed) · 0 commits · 292 messages*

**Summary:** Moved labeling to a personal Max login, loaded new cause labels, and shipped "Serves Inglewood" and "Serves LA County" in NomBot.

**Done**
- [Admin] **Invoice** for 10/22–11/02 created and pushed: 31.5 h × $60 = $1,890, with 10/22 logged as 1 h. The 3 invoice PDFs and the work-log repo were checked clean.
- [NomBot] **Database size audit:** the app and API use about 37 of 38 GB, so the cloud copy would be about 30–34 GB after safe cuts. Supabase is Pro with Nano compute and 8 GB disk, so it needs Large compute and about 50 GB disk.
- [NomBot] **Labeling moved to a personal Max login,** with the IoG login, Chrome and MCP untouched. A 10-org test passed 10 of 10. Pushed as fc3e332.
- [NomBot] **Health care labeling classify finished:** about 148,500 orgs, 0 failed calls, 5% of weekly Max used. Sonnet verify of the 20,574 borderline orgs is running.
- [NomBot] **NTEE corrections loaded** after a Claude check graded 99.3% (149 of 150), against the 94% bar. The local model had scored 82.7%. 2,945 orgs corrected, shifting $839M of 2022–24 grants.
- [NomBot] **Serves Inglewood is live in the build.** City places loaded: 56,736 for 49,388 orgs, graded 92.5%. 30 orgs serve Inglewood, and the lookup takes about 8 ms. Pushed as 0566eec.
- [NomBot] **Serves LA County built.** County places graded 93.2% against the 90% bar and loaded: 97,236 places for 72,110 orgs. 392 outside orgs name LA County. API tests 314 of 314. Pushed as f9fcc5e.
- [NomBot] **Data work pushed:** grant links round 10 (+288 grants, $30.2M), Schedule O for older filings (+5,167 missions), similar orgs (4.33M pairs), and a snapshot export of 15 files, 789 MB.
- [NomBot] **2019–20 IRS filings** were parsed into staging only. A fuller 25–30 GB download and parse is running on hunty.
- [Admin] **progress-bar plugin** released v0.11.0 through v0.13.0. These added compact job lines, a Log tab, time-left estimates, and an overnight recap with `/progress-bar checkpoint`.

**Decisions**
- **Database stays on the MacBook for now.** Keith isn't being asked to upgrade compute yet. Supabase Pro was chosen over Pinecone because the data is mostly relational tables.
- **Cities loaded first, counties later.** City places passed at 92.5% while counties failed, so counties waited for a rule fix.
- **Personal Max for bulk labeling only.** It keeps IoG token usage separate. Jobs must pass `--api cli`.

**Next**
- **Deploy** the combined Serves Inglewood and LA County build with the swap command.
- **Fix NomBot org pages** to say the NTEE corrections graded 99.3% for 2,945 orgs, not 94%.
- **Decide** on loading 2019–20 filings, which needs a board history table first.

## 2026-11-02 (Monday)

*Hours worked: 4h (8:40am–10:16pm, 651 min inactive removed) · 0 commits · 63 messages*

**Summary:** Shipped the "Near me" location feature in NomBot and got WayToMatter ready for IoG team testing, with feedback folders reviewed and the tester email drafted.

**Done**
- [NomBot] **"Near me" feature** committed and pushed (00ae652, 23 files). It has a button that asks for browser location only on click, and a ZIP lookup from our own Census data. The map centers on the user's county.
- [NomBot] **Privacy and fallbacks** tested. Only the ZIP goes to the server, never coordinates. A blocked location shows a ZIP box (15222 gave "Near you: Pittsburgh, PA"). Typed places like "in Inglewood" override location.
- [NomBot] **API option `near_zip=`** added for Craig's partners. Docs and MCP server updated. It is live on :4000, and all tests pass.
- [NomBot] **SSIR article** reviewed on the AI nonprofit visibility gap. It backs NomBot's local-first ranking, MCP server and website enrichment, and it prompted the "Near me" idea.
- [Admin] **WayToMatter persona summary** sent to Craig. Craig confirmed he had incorporated all feedback, and Keith approved his survey.
- [Admin] **GivingPath feedback folders** scanned. Hybrid format (Discover → Assess → Plan → Challenge) won across ChatGPT, Claude and Gemini. Open issues are government programs suggested as nonprofits, broken links and missing non-money giving. Found the first folder shared was the wrong one (Laura voice GPT). Keith sent the correct one.
- [Admin] **Craig call (Zoom)** held. Summary drafted for Keith and Craig, covering next steps, timeline and the Giving Impact Score after Giving Tuesday.
- [Admin] **ElevenLabs Pro upgrade** requested from Keith, with steps. He said he could do it right away.
- [Admin] **Tester onboarding** progressed. Craig's survey is now a Google Form with the link pointing to WayToMatter. The one-email invite to the 9 IoG testers is drafted and not sent.
- [Admin] **Gmail and Drive connectors** restored by disabling the nonprofits plugin's duplicate servers.

**Decisions**
- [Admin] **Drafts only, never auto-send.** An email to Craig went out without confirmation, so every email is now drafted and shown for approval first.
- [Admin] **One invite email** with a link to the logins Sheet. Mail merge was dropped at the user's request. The Sheet must be shared view-only.
- [Admin] **Giving Impact Score** is designed toward, not built yet.

**Next**
- [Admin] **Send the tester email Wednesday morning,** once Craig confirms accounts work and the Sheet is shared.
- [imnet] **Restart the :3001 trust-signals server,** which has been down since the Mac restarted this morning.
- [Admin] **Submit the IoG timecard Tuesday,** and discuss the Supabase upgrade with Keith.

## 2026-11-01 (Sunday)

*Hours worked: 3h (1:06pm–9:33pm, 355 min inactive removed) · 0 commits · 35 messages*

**Summary:** Ran WayToMatter persona tests 4 and 5, scored them, and sent Craig and Keith replies, while the API's dependence on a sleeping Mac was identified as the cause of failed org suggestions.

**Done**
- [NomBot] **API health** checked for Craig: key active, 2 searches on Nov 1 all returned 200, no errors, only `/search` used.
- [NomBot] **Outage cause** found: the Mac slept on battery overnight until 1:00 PM, so NomBot, the public link and Craig's API were offline. Sleep is now disabled (`SleepDisabled 1`).
- [Admin] **Craig reply** drafted, sent and cc'd to Keith. It says there is no motivation data yet and proposes brainstorming how to collect it.
- [Admin] **Browser script** built to run persona questions in text mode on WayToMatter, saving transcripts and screenshots. After a text-mode switching bug was fixed, it ran personas 4 and 5 with Hope.
- [Admin] **Persona 4 (Angela)** scored on Keith's scorecard. Highlights: trust vs. effectiveness kept separate, guardrail passed, NORC not named, accuracy 3/5, self-discovery 2/5.
- [Admin] **Persona 5 (Robert)** scored on the scorecard from a manual voice run with Marcus. Highlights: commitment 5/5, relevance 5/5, accuracy 5/5. Both orgs were real, and I checked them in NomBot.
- [Admin] **Screenshots** for Angela (4 parts) and Robert (3 parts) cropped to readable chat columns, ready to drag into the persona doc tabs.
- [Admin] **Product feedback** logged for Craig:
  - no source link
  - sample size stated inconsistently
  - long paragraphs
  - spelled-out numbers
  - no saved conversations
  - Hope reused my account history
- [Admin] **Keith email** written combining persona 4 and 5 notes, with a preference for Marcus over Hope and the API explanation.
- [Admin] **Time logged** for Nov 1 at 3 hours and pushed to the work-log repo.

**Decisions**
- [NomBot] **Cloud migration:** move the database to the Institute's Supabase so the API stays up without the Mac, because the current plan can't hold the database.
- [Admin] **Org links:** suggest linking to an org's own website as a trust signal that fits Keith's "explore, don't endorse" framing.
- [Admin] **Test accounts:** a fresh account was recommended for persona runs so prior memory doesn't skew results.

**Next**
- [Admin] **Keith email:** send it and discuss the Supabase upgrade this week.
- [Admin] **Persona doc:** add the Angela and Robert screenshots to the Persona 4 and 5 tabs.
- [Admin] **Angela rerun:** redo persona 4 so replies aren't cut off during org lookups.

## 2026-10-30 (Friday)

*Hours worked: 3h (1:06am–6:25pm, 990 min inactive removed) · 0 commits · 34 messages*

**Summary:** Removed the nearby chip, issued Craig a read-only NomBot API key with setup docs, and updated the generosity-data README.

**Done**
- [NomBot] **Nearby chip** removed from the search summary, now showing only "29 based in Inglewood" and "5 based elsewhere". The Nearby section stays in results, reports and CSV. Pushed as fdd40f7 with a README update.
- [NomBot] **Inglewood searches** (3) prewarmed again on :4000 after the change, and all tests pass.
- [NomBot] **Craig's API key** created as read-only at 60 requests per minute. The first key (121) was lost when the clipboard was overwritten, so it was revoked and replaced with key 122, which returns 200.
- [NomBot] **Key-rotation script** written so the revoke, create and check steps run as one command, and the key is never printed.
- [NomBot] **API setup doc** written at `~/Desktop/craig-nombot-api.md`. It covers auth, 17 read-only endpoints, Python examples and a `claude mcp add` command. It contains no key.
- [NomBot] **Craig's usage** checked: 9 successful `/search` calls, last at 1:02 PM, no errors and no org lookups yet.
- [NomBot] **Reply email to Craig** drafted with docs link, OpenAPI spec, base URL and curl examples. It tells him to feed the docs to his agent harness.
- [NomBot] **Always-on setup** diagnosed. Closing the lid would take down :4000, the public link, Craig's API and :3001. `sudo pmset -a disablesleep 1` was given as the fix.
- [NomBot] **generosity-data README** updated and pushed as 784688a. It now says the database is 38 GB, lists all 12 loaded labels, and notes that health care labeling is paused at 7,493 of 147,456 orgs. It also adds a "See Schedule O" data-quality note.
- [NomBot] **Vercel hosting** assessed: the real blocker is the 38 GB database, which would need a hosted Postgres at roughly $30–40/mo. Disk caches would also move into the database.
- [Admin] **Time log** recorded as 3 hours for the day, including 135 minutes offline with a 1-hour meeting with Keith and Craig's interview.

**Decisions**
- **One-time link for Craig's key:** the key is sent through a one-time link rather than plain email or Wormhole, and the doc goes in a separate email. Wormhole needs both people online at once.
- **Own password gate on Vercel:** if hosted, use the app's `SITE_PASSWORD` gate instead of Vercel's paid password protection.
- **README commit scope:** only the README was committed. `arts_culture.json` and migration 082 stay uncommitted.

**Next**
- **Craig:** send the key by one-time link and the setup doc separately, and check that the doc's examples work with the real key.
- **Exports:** test an export through the public link while signed in, and make exports match the active filter.
- **Quality fixes:** load Schedule O mission text and average scores for orgs near the 70 cutoff.

## 2026-10-29 (Thursday)

*Hours worked: 3.25h (9:32am–10:21pm, 571 min inactive removed) · 0 commits · 46 messages*

**Summary:** Inglewood reports for Keith went from v2 to v3 and were polished for the demo, with all fixes pushed to NomBot.

**Done**
- [NomBot] **Website profiles:** 88 orgs with no filing text got a description from their own website, checked at 97% correct (29 of 30). Only 35 of 201 no-filing orgs had a findable site.
- [NomBot] **Dental bus finding:** no confirmed mobile or school-based dental service in Inglewood. UCLA dental students' clinic at Children's Dental Center is confirmed.
- [NomBot] **One-page summary** added to all 3 reports: top picks with badges and questions to ask, top funders, gaps, method.
- [NomBot] **v3 scoring (ba98ea1):** local-first ranking, fairer scoring, and website text counted for every org. Girls' leadership top-10 hit rate went 70% to 80%, with recall 64% to 86%. Youth sports hit rate went 50% to 60%, with recall 100% to 88%. Health and dental held at 70% and 100%.
- [NomBot] **UI batch (50438a3):**
  - Clearer place labels with tooltips.
  - The Export menu, which opened off-screen, now works.
  - Key facts no longer cut off or repeated.
  - Saved (starred) searches, with no repeats in Recents.
  - The 70 vs 50 cutoff explained the same way in report and app.
- [NomBot] **Health and dental top-10 dip** to 60% was a hand-checked list gap, not a bug. The Achievable Foundation is a real clinic, so it's marked "maybe". Accuracy is 100% counting "maybe", and recall is 100%.
- [NomBot] **Preference counts (adfda16):** the search page now counts orgs matching the "especially" part, with a filter chip. Girls' focus shows 17 of 65. The dental line reads "none of the 66 mention it" under the stricter rule.
- [NomBot] **Back to results and memo fix (18c72fa):** Back returns to the exact search with filters kept. Placeholder missions like "See Schedule O" affected 11,421 orgs. 9,869 now show programs, 1,552 show nothing. 12 orgs in Keith's reports were fixed, and the reports were regenerated.
- [Admin] **Keith partnership message:** drafted a message to Keith proposing to partner with Tyler (front end) while Hunter handles the data.

**Decisions**
- **Stricter dental match:** requires "mobile" and "dental" together, or "dental bus"/"van", so the gap finding is honest.
- **Rename for saved searches skipped;** saves are per browser.

**Next**
- **Test Export on the public link** while signed in, then prewarm and star the demo searches.
- **Export with a chip selected** still exports every org, not just the filtered ones.
- **Send Keith the partnership message** and the legal update due today.

## 2026-10-28 (Wednesday)

*Hours worked: 6.75h (5:03am–9:25pm, 817 min inactive removed) · 0 commits · 47 messages*

**Summary:** Shipped the advisor-research changes to NomBot (memos, vetting questions, data-year badges, cause-quality marks, de-duplicated questions) while health care labeling was paused and the environment and workforce load stayed blocked.

**Done**
- [NomBot] **Environment and workforce labels** graded and ready: environment 97% main focus / 98% partial (7,847 + 18,323 orgs, recall ~76%); workforce 98% / 96% (8,059 + 6,146 orgs, recall ~80%). Database load blocked by the safety system, so not loaded.
- [NomBot] **Cause quality marks** live: ✓ checked, ◐ partial (renamed from "estimated"), ◌ limited data. A test checks each mark against how NomBot counts that cause. Org labels reworded to "main focus" / "part of their work".
- [NomBot] **Home subtext removed** under "Look up research".
- [NomBot] **Advisor research** finished: 75 cited sources, finding that advisors vet in phases and NomBot covers phase one (desk research).
- [NomBot] **"Questions to ask"** (3–5 per org, rules only, each with its reason) and a **track record line** live on org pages.
- [NomBot] **One-page memos** live: org brief and Compare options memo, as PDF or Word, with a "Prepared by" field. Layout checked on 6 orgs.
- [NomBot] **Data-year badges** on research answers, Browse, org pages, search stats and reports. A "Memo" button was added to org pages.
- [NomBot] **Duplicate questions removed** everywhere: 46 hand-written prompts hidden, `test:questions` covers 726 lists and `test:popover` covers 68 topics. No duplicates remain.
- [NomBot] **Health care labeling paused** at 7,493 of 147,456 orgs screened, to stop subscription use. Rules settled only ~9,600 no-text orgs (96%), saving ~6% of cost, not the hoped-for 45%.
- [imnet] **Local app restored** at :3100 after Docker, the database and the dev server had stopped.
- [Admin] **Anthropic key issue for Muneeb** diagnosed: his tool needs a standard `sk-ant-api03` key, not a user-level key. Guided creating a workspace-scoped key.
- [Admin] **Time logged:** 6.75 h, including 3 h assisting Keith with Craig's interview and 1 h AI Fellows meeting.

**Decisions**
- **Mark wording:** "partial" replaces "estimated" for IRS-code-only counts, because it is clearer.
- **Interface restructure held:** the two front doors, vetting card and cuts wait for the GSB interviews, since the research lacked data on advisors' daily tools.
- **Health care run paused** to save subscription usage; it resumes later without losing work.

**Next**
- **Load environment and workforce:** the user must run the load and refresh commands, then NomBot is wired to the labels.
- **Restart the :3001 test server:** it is down, so iMNet's trust signals fail.
- **Resume health care labeling** after the Mon Nov 2 weekly reset.

## 2026-10-27 (Tuesday)

*Hours worked: 5.75h (9:21am–6:59pm, 290 min inactive removed) · 0 commits · 81 messages*

**Summary:** Shipped a full NomBot UI/UX overhaul (Discover, Research, reports, cause icons, round 2 audit fixes) and set up user-testing outreach.

**Done**
- [NomBot] **Research popover** now opens below the tile and stays put through both steps. It keeps the cause header and breadcrumb, shows short questions, and adds "Back to chat" from Browse.
- [NomBot] **Speed:** 502 known popover and home questions are pre-computed and answer in under 1 s. Typed questions take about 2.5 s, or 3.8–4.6 s end to end with live loading steps.
- [NomBot] **Reports** are now article-style pages, split from Ask. All 39 have a real credited photo: 22 exact matches, 17 closest scene.
- [NomBot] **Cause icons** are now our own line-icon family. The UN artwork was tried first and removed.
- [NomBot] **Follow-up bug fixed:** every typed follow-up was silently falling back because the settings exceeded the AI size limit. Added a guard test and a fallback counter.
- [NomBot] **Hover preview cards** on org and foundation names across search, answers, reports and chart bars. Foundations get a computed "Funds mostly…" line instead of "No mission on file".
- [NomBot] **Round 2 UX audit:** fixed all 10 top issues and 9 of 10 quick wins.
  - Org pages got section navigation, a folded "By year" and a Compare button.
  - Raw IRS capitalization is now readable.
  - Missing income no longer shows as "$0" or "Shrinking −100%".
  - Browse subcategory pages list the top 10 orgs.
  - Charts use one palette.
  - Org page text sizes dropped from 13 to 7.
- [NomBot] **Outage fixed:** a failed Reports build crashed :4000. Restored the last good version, and deploys now build, check, then swap, with rollback.
- [NomBot] **Environment label:** at 81% and in its second check. Workforce and healthcare pilots passed.
- [iMNet] **Discover** now works like Pinterest: a masonry board, topic chips, ways-to-help pins, friends on pins and a People you may know card. "Follow" became "Add friend" for people. PR #20 merged to `main` after 4 checks passed.
- [iMNet] **Bugs fixed:** event times shifted by an hour after the Nov 1 clock change (B-052), and share previews broke after the Next.js upgrade (B-053).
- [Admin] **User-testing setup:** Google Calendar booking link done. Julia's blurb was revised (no emoji, a specific audience, AI tools and Hunter named) and sent. Craig's tech plan review took 1 h.

**Decisions**
- **Cause icons:** own line icons chosen over quieter UN icons, since UN rules block recoloring.
- **Search rows:** Save and Compare stay hover-only.
- **Popover design:** a two-step popover replaced the table layout.

**Next**
- **Linux GPU:** needs a reboot.
- **Environment label:** finish grading, then load once approved.
- **User-testing script:** draft the 30-minute script for interviews.

## 2026-10-26 (Monday)

*Hours worked: 4.75h (9:33am–10:29pm, 537 min inactive removed) · 16 commits · 102 messages*

**Summary:** Fixed NomBot's place search for the Inglewood test (coverage 30–57% → 7/7, 9/10, 8/8), built Browse by cause on the 17 UN goals, and began a minimal-UI redesign. Also patched Next.js in NomBot and iMNet.

**Done**
- [NomBot] **Inglewood place search** now finds 7 of 7 health/dental, 9 of 10 girls' leadership and 8 of 8 youth sports orgs, up from 4/7, 3/10 and 3/8.
  - Results come in tiers: in the city, serving it, nearby, county.
  - Orgs named for Inglewood count even if they mail from elsewhere.
  - Search stays about 1 s.
- [NomBot] **Girls' leadership top 10** rose from 6/10 to 9/10 relevant, and all 3 phrasings pass.
  - "Girls" now ranks higher instead of filtering. "Girls only" still filters.
  - Whole-word "must mention" matching added.
  - API tests 276/276, routing tests 114/114.
- [NomBot] **Research Report city filter** now answers city-level questions. The false "no city data" caveat is removed.
- [NomBot] **Download report** added: a printable report with method, orgs by tier, funders, caveats and leads to verify, plus a richer CSV. 3 PDFs, 3 CSVs and a summary prepared for Keith.
- [NomBot] **Browse by cause and Research Report restructured around the 17 UN goals**, with one shared taxonomy mapped to labels and IRS cause codes.
  - 70 questions: the 54 earlier ones plus 16 new goal questions.
  - Pages load in about 0.4 s or less.
  - "SDG 4" and "life below water" phrasing works.
  - 8 goals have strong coverage, 7 are marked limited, and 9 subcategories are not in the data yet.
- [NomBot] **Youth development label** wired into research answers, org pages, API and MCP.
- [NomBot] **Search summary under the search bar** (count line from results, short description checked against returned orgs), with the old overview demoted to "Did you know".
  - Description switched to start early for speed.
- [NomBot] **First UI redesign live on :4000**: minimal search page, big count with tier icons, Insights toggle, softer colors, an ask box on Research Report, and consistent numbers across panels.
  - Words above the fold: search −34%, home −27% (target −50%).
  - A UX audit found 90 issues: 1 critical, 36 task-hurting, 53 polish.
- [NomBot] **Next.js 16.4.3** security upgrade, closing 2 critical and 1 high advisory. Public link left open. The half-finished rating work is saved on `wip-rating-merge`.
- [imnet] **Next.js 16.4.3** upgrade pushed (it was on 16.3.8). Typecheck, lint, 209 unit tests and build pass. Funders in the public record now link to their records.
- [imnet] **Demo data seeded locally** for ASPCA: 10 comments and 7 volunteer shifts, gitignored. NomBot's :3001 test server was restarted after the upgrade broke the trust signals panel.
- [Admin] **Follow-ups:** drafted the write-up for Keith and a WhatsApp blurb for Julia.

**Decisions**
- **Speed over exactness** for the search summary: the description starts from the closest matches and may differ slightly from the final list.
- **Minimal UI:** one focal point per page, with text cut and icons used instead of words.
- **Next.js patch** applied immediately rather than waiting for the demo to end.

**Next**
- **Redesign:** org page, research answers, Browse and reports, plus more trimming. Sidebar treatment is undecided.
- **Labels:** environment, workforce and healthcare still need pilots and review.
- **Keith:** send the Inglewood reports and write-up. Legal update due after Thursday.

## 2026-10-22 (Thursday)

*Hours worked: 1h (2:28am–10:22am, 450 min inactive removed) · 0 commits · 17 messages*

**Summary:** Mostly admin and outreach day: checked API key usage for two testers, set up remote access for a Chicago trip, and drafted outreach messages.

**Done**
- [NomBot] **API key usage** verified for Muneeb (3 calls) and Tyler (1 call). Both were successful `/api/v1/search` calls on Oct 19, with no errors and no calls since.
- [NomBot] **Failed-auth log** checked: 34 keyless rejections, all from our own test suite. No outside failed attempts.
- [NomBot] **Public API availability** confirmed. The Tailscale Funnel link is up and rejects keyless calls. The API stays reachable only while the Mac is awake, online, running Tailscale and running NomBot on :4000.
- [Admin] **Remote access** set up for Chicago. Screen Sharing is on and reachable over Tailscale. The travel Mac answered in 11 ms on home Wi-Fi and 105 ms on a phone hotspot, with a direct path and no relay.
- [Admin] **Follow-up draft to Kate** written as a WhatsApp message. It covers NomBot progress and three requested items: past diligence reports, advisor-group questions and contact names.
- [Admin] **Intro request to Stephanie** drafted, asking for 2–3 advisor or researcher introductions.
- [Admin] **IoG team ask** edited for grammar and clarity. It now asks for researchers and advisors for NomBot, and for foundations, nonprofits and donors for iMNet onboarding.
- [Admin] **Background agents** stopped. The grant matching round 8 agent had finished and pushed its work. The data quality and nightly benchmark agent also finished.

**Decisions**
- [Admin] **Screen Sharing over Tailscale** chosen for Mac-to-Mac access from Chicago. It reaches the live terminal session, and Remote Control and SSH stay as lighter fallbacks.
- [NomBot] **Rebuild deferred.** Rebuilding now would cause downtime and ship the half-finished rating change.

**Next**
- [Admin] **Screen Sharing login** still to be tested from the travel Mac before leaving.
- [Admin] **Mac sleep** must be prevented while away, by staying plugged in with the lid open or running `caffeinate`.
- [Admin] **Subscriptions question** for Keith about Inside Philanthropy, Chronicle of Philanthropy and Giving USA access.

## 2026-10-20 (Tuesday)

*Hours worked: 7.75h (12:06am–6:08pm, 624 min inactive removed) · 0 commits · 187 messages*

**Summary:** Shipped go-to-market features, a decluttered imnet UI, six NomBot data upgrades and the 10/20 invoice.

**Done**
- [imnet] **Go-to-market features** built and pushed to `dev` in 7 commits: invite links with invite-only mode (F-131), "Go together" event invites (F-132), claim-your-profile (F-133), weekly "Ways to help" email (F-134), giving-day page (F-135), launch readiness (F-136) and a **landing page** (F-137). 185 unit/RLS and 101 e2e tests passed.
- [imnet] **Decluttering pass** cut privacy notes, subtitles, the thank-you feature and the share button. The Home filters merged into one row, and post headers became icon-based.
- [imnet] **Post header** now reads cause | place | time, with stacked friend faces on a second line. The logo is sized to the header height, and the **site font** is now the system font. 102 e2e tests passed.
- [imnet] **Giving shares** show each gift or hour as a percentage of an org's recorded total, hidden when fewer than 5 people contributed. **Commenter bios** show hours and dollars for opted-in people, and post text is auto-formatted into short paragraphs with bold figures.
- [NomBot] **Transfer fix** removed **$23.3B** of non-cash transfers from grant totals. 2021 went from $149.7B to $141.5B.
- [NomBot] **Evidence chain** ("Show the steps") is live on every research answer, in the API and MCP. It adds a spike check on the 2020 food bank figures.
- [NomBot] **Four labels loaded:** racial equity, immigrants and refugees and mental health (all graded 90%+), then health equity (98% main, 100% partial, recall ~54%). Routing tests reached 93/93 and research 91/91.
- [NomBot] **Education label** is live with a 3-question Research block ($46.2B, 24% of foundation dollars). **Token logging** with an /admin section went live at 6:32 PM.
- [NomBot] **Grant matching round 6** raised foundation grant links from 65.6% to **67.4%** (+$9.8B linked across both rounds). It also added 9,487 orgs missing from the IRS file. **Board-name merges** are now used in NomBot.
- [NomBot] **IRS category corrections** found 4,049 miscoded orgs (94% on a fresh hand check). They now appear on org pages and in the API, plus an optional "corrected categories" answer mode.
- [NomBot] **Service areas** were built (573K orgs) but fell below the accuracy bar, so they are not used yet. A guard fixed the dev-server error.
- [Admin] **Invoice 10_20_26** was produced: **60 h × $60 = $3,600** for Oct 8–20, 3 pages with the imnet screenshot and a single LOGGER.md link. A Gmail draft was made, and nothing was sent.
- [Admin] **Saturday rule** (only time after 4:30 PM counts) added to the clock-out script. Oct 17 dropped from 6.25 h to 0.75 h. Oct 19 was corrected to 9 h with 120 min of meetings.

**Decisions**
- **Immigrants label split:** immigration-policy groups of any stance get their own sub-type so they don't skew the funder rankings.
- **Label runs:** all four remaining label runs (animal welfare, youth, arts, health equity) were queued one at a time to spread weekly subscription use.
- **work-log repo:** it stays public so the LOGGER.md link works for the invoice recipient.
- **Go-to-market plan:** launch in the South Bay, invite-only, with nonprofits signing up first and GivingTuesday (Dec 1) as the first test.

**Next**
- **Label full runs:** animal welfare is running, then youth and arts. Each needs approval before loading.
- **Service areas:** re-run on Linux, aiming for 90% accuracy on national and international scope.
- **Invoice:** attach the PDF to the Gmail draft and send. Confirm whether imnet hours are billable.

## 2026-10-19 (Monday)

*Hours worked: 9h (11:37am–11:39pm, 298 min inactive removed) · 54 commits · 156 messages*

**Meetings:** 120 min in 2 meetings, the second with Josh (Joshua Elder, Siegel Family Endowment) at the AI Fellows session with Helen, Tyler, Rafael and Julia

**Summary:** Built the Linux GPU helper, shipped new APIs and labels, and ran Year-in-giving, backups and nightly monitoring.

**Done**
- [NomBot] **Housing and homelessness label** loaded: 32,755 orgs (19,110 main, 13,645 partial), graded 98% and 94%. It adds $2.89B of foundation grants (2022–24) for main-focus orgs. Routing 75/75, research 70/70.
- [NomBot] **Two-cause answers** now rank both causes with overlap (7 of the top 50 climate funders also top 50 for women and girls) and readable foundation names. Routing 73/73, research 69/69.
- [NomBot] **Partner API** gained 10 data endpoints, news, IoG Giving Guides (13 guides, 168 sections, behind `iog_internal`) and MCP tools. API tests 169/169 at first, then 209/209.
- [NomBot] **Semantic search** (`semantic=true`) is live for news, bills and Federal Register. 48,776 items were embedded on the Linux GPU in 4 min, and keyword search had found nothing for 9 of 10 test questions.
- [NomBot] **News dedupe** found 883 duplicate copies (23%), so 3,819 headlines become 2,936 stories. The API returns one row per story with `also_reported_by`.
- [NomBot] **Grant linking round 5** raised foundation grants linked from 64.2% to 65.6% (+209,533 grants, +$7.82B). Seven new rules each scored 58–60 of 60 on hand-graded samples.
- [NomBot] **IRS tax status** went live: 1.43M Pub 78 orgs and 1.25M revocations. 201 revoked orgs still received $12.0M in foundation grants. Added the `/orgs/{ein}/status` endpoint.
- [NomBot] **Nightly checks** on `/admin`: the first data-quality run gave 21 pass, 3 warn, 0 fail. The benchmark answered 84 of 150 with 0 misleading, at about $0.52 per night.
- [NomBot] **Local-model pre-screen test** (Qwen 2.5 7B) saves 34% of Claude work on climate and 35% on tech and AI skills, at under 1% loss. It saves only 3% on education.
- [NomBot] **Tech and AI skills label** loaded (307 primary, 834 partial).
- [imnet] **Year in giving** shipped: a private, story-style donor Wrapped with an opt-in share card, a Home card for Dec 1–Jan 31, a pilot admin dashboard and the first sign-in flow. 173 unit and 93 e2e tests pass.
- [Admin] **Linux helper** is set up: its GPU embeds 4x faster than the Mac and its vectors match (0.999998+). It holds a verified 106 GB raw-data copy. The nightly backup copy runs unattended, and the first restore test passed (18 min, 13/13 tables). Weekly Parquet snapshots (13 files, 686 MB) and an IRS batch watcher are live.
- [Admin] **Muneeb and Tyler** received read-only API keys with `iog_internal`. The generosity-data README was rewritten from 680 to 131 lines and the repo was made private. The day was clocked at 8 h, with the 60-min meeting with Joshua Elder added.

**Decisions**
- **Linux as helper, not server:** it has 15 GB RAM against the Mac's 24 GB, so the database stays on the Mac.
- **Access by API key only:** no local runs, and the repo is private because a public README could not enforce that.
- **Pre-filter for narrow labels only:** it is skipped for education, where it saves about 3% for 12 GPU-hours.
- **Related-party transfers** (such as the $7.63B UL to ULSE line) will be excluded from grant totals but kept visible as transfers.

**Next**
- **Overnight jobs:** the transfer fix, the "Show the steps" evidence chain, service areas, narrow-label pilots and the education run (about 13 h left).
- **Approvals needed:** education and the narrow labels load only after Hunter approves them.
- **Mac sleep:** `disablesleep` is still off, so a closed lid would stop the overnight work.

## 2026-10-18 (Sunday)

*Hours worked: 0.25h (2:52am–5:48am, 162 min inactive removed) · 2 commits · 3 messages*

**Summary:** Overnight agents finished, so the 2012–2025 history, foundation payout and nonprofit finance panels, and a substance use label were tested, committed and pushed live.

**Done**
- [NomBot] **Benchmark** rose from 79 to 83 of 150. Routing is 71/71, research 66/66, and answer checks show 0 mismatches.
- [NomBot] **History** now reaches back to 2012. Foundation grants grew from 5.7M to 14.8M ($838B, 64% linked). Charity grants grew from 3.4M to 8.5M ($1.52T, 81% linked).
- [NomBot] **Foundation payout** answers are live: in 2024 the median private foundation paid out 5.2% of its investment assets, and 55% paid out 5% or more.
- [NomBot] **Nonprofit finance** answers are live: deficits by year, months of cash and multi-year streaks.
- [NomBot] **Substance use label** is loaded and passed both grading bars: main focus 98%, partial 91%. It has 9,275 main focus and 4,191 partial. Opioid questions now use it instead of keywords, and the stale C24 benchmark entry was fixed.
- [NomBot] **Label fix:** Sonnet can keep or drop a partial but never promote it to main focus. That rule removed the errors.
- [NomBot] **Housing and homelessness label** finished its full run and passed both bars: main focus 98%, partial 94%. It has 19,110 main focus and 13,645 partial. It is not loaded yet.
- [NomBot] **Theme pilots** failed on partials: racial equity 91% main focus and 87% partial, immigrants and refugees 84% partial, mental health 77% partial. They need definition fixes.
- [Admin] **Commits** pushed: generosity-data `8a79030` and NomBot `c7c7f5b`. The live site was rebuilt. Labeling used 22% of the weekly subscription limit.

**Decisions**
- [NomBot] **Same-funder growth:** for trends reaching before 2020, growth should use the same funders in both years. E-filing wasn't required before 2020, so early years miss smaller foundations (48K in 2015 vs 93K in 2022). This is a recommendation, not yet approved.

**Next**
- [NomBot] **Fix pre-2020 growth.** The food bank trend currently shows a misleading 456% for 2015–2024.
- [NomBot] **Load housing and homelessness**, a 9-minute refresh, then add it to NomBot.
- [NomBot] **Re-pilot** racial equity, immigrants and refugees, and mental health after definition fixes.

## 2026-10-17 (Saturday)

*Hours worked: 0.75h (4:30pm–10:58pm, 349 min inactive removed) · 29 commits · 87 messages*

**Summary:** Research answers got much better and the database grew, with the benchmark rising from 73 to 79 of 150 and misleading answers falling from 13 to 0.

**Done**
- [NomBot] **IRS recovery:** 156,971 missing returns restored, including Fidelity's 2023 return, because the IRS split May 2025 and 2026 into 05A and 05B files. Foundation grants rose to 5.72M ($413B) and charity grants to 3.41M ($673B). Fidelity 2023 now matches its own return at 99.2%.
- [NomBot] **Research benchmark:** built 150 researcher questions (`npm run eval:benchmark`). The first scorecard was 73/150. After fixes it was **79/150**, with misleading answers down from 13 to 0 and wrong routings from 10 to 0.
- [NomBot] **Question reader:** about 80% cheaper per question with a warm cache (~$0.016 → ~$0.003). Routing accuracy went from 104 to 112 of 112, and there is a 30 s timeout fallback.
- [NomBot] **Fast medians:** about 3x faster (typical 633 ms → 282 ms), using about 1.1 GB of precomputed tables.
- [NomBot] **Answer quality:** the open-ended question test went from 19/42 to 49/49. Largest-1% questions, wrong-premise corrections, the opioid answer and the school district vs public college split were fixed.
- [NomBot] **Cause labels everywhere:** climate and women and girls now appear in search chips, org pages, the API, MCP and weekly snapshots. `test:labels` passes 24/24. Answers for unlabeled themes now carry a trust note.
- [NomBot] **Org pages:** they now show Grants received (foundations, charities, federal) and Grants given. Big-giver pages are faster (Fidelity ~1.1 s → ~20 ms).
- [NomBot] **Inflation and benchmarks:** trend answers show real growth (for example 9.0% nominal, 1.7% after inflation). National answers state completeness: 65% of IRS SOI foundation grants and 71% of Giving USA.
- [NomBot] **Household giving:** loaded IRS SOI charitable deductions by county (2013–2023) and ZIP (2013–2022), 1.96M rows. 2 of 12 household questions now pass.
- [NomBot] **Finance panels:** foundation finances (458K foundation-years) and a nonprofit finance panel (1.23M org-years). The median foundation payout fell from 5.7% (2022) to 5.2% (2024). Not yet committed.
- [NomBot] **Schedule I placeholders:** "SEE ATTACHED" and "VARIOUS" rows ($14.9B) were split out of recipient, place and cause answers. Totals now add "plus $41.7B reported but not itemized". The SVCF 2022 gap is in the filer's own return, not a bug.
- [NomBot] **Linking and company foundations:** foundation grants linked rose 63.2% → 66.5% (58.7% of $) over two rounds. Federal awards linked rose 80.6% → 85.5%. Company foundations went from 1,446 to 1,757, with 102/102 recall and 48/50 precision.
- [NomBot] **Substance use label:** screened 22,713 orgs on the subscription at $0 API cost. Main focus was 99% correct and partial focus 89%, so it is **not loaded**. The subscription labeler with `--new-only` top-ups and `after_load.sh` is built.

**Decisions**
- **Subscription first:** labeling runs on the Claude subscription, and switching to the API key needs confirmation.
- **Placeholder split:** exclude placeholder rows from recipient, place and cause answers, but keep them as "reported but not itemized".
- **Led-by labels:** use only self-described tags, with no name-based inference of race or gender.
- **Raw federal audit file:** keep it locally for now (git-ignored).

**Next**
- [NomBot] **Overnight runs:** history back to about 2012 and the label work (substance use partial check, theme pilots) were still running.
- [NomBot] **Substance use:** run a Sonnet check of the 4,715 partials, re-grade, then load if it passes.
- [NomBot] **Commit and rebuild:** commit the finance panels and overnight work after a full test run, then rebuild the live site.

## 2026-10-16 (Friday)

*Hours worked: 7.75h (8:49am–11:00pm, 437 min inactive removed) · 0 commits · 127 messages*

**Summary:** Shipped NomBot's research pages, ChatGPT-style answer chat, Google-style results and 10–60× faster search, set up Mac hosting with a partner API, and added three imnet features.

**Done**
- [NomBot] **Loading-screen bug** fixed: the rotating headline removed the clicked chip and the overlay went with it. Rotation now stops after a click.
- [NomBot] **Rural-Appalachia search** cut from 15–20 s to 4.7 s by fixing a ZIP type mismatch. The same fix went into GrantRadar. A 17-hour stray query was cancelled.
- [NomBot] **Insights became Research**, with a dedicated page per finding: key numbers, chart, data table, org side panel, scoped chat. All 32 findings now have short headlines and 2–3 bullets. Old links redirect.
- [NomBot] **Research answers** cover 15 question types, using fixed queries (the AI never writes SQL). 30 of 32 test questions now get an on-target answer, up from 19. Answers open at `/research/ask` as a ChatGPT-style thread with follow-ups.
- [NomBot] **Follow-up suggestions** now go through topic rules plus an AI picker. `npm run test:followups` passes on 8 threads.
- [NomBot] **Search results** redesigned Google-style, with the diagram first in the knowledge panel. "Report" and "Ask about this finding" now open as right-side panels.
- [NomBot] **Search speed:** database time went from 12–14 s to 0.2–3.4 s. Full page went from 8.3–14.6 s to 5.3–8.1 s. Benchmark relevance held at 69%. Postgres now has 4 GB `shared_buffers`, and the old 1.4 GB vector index is dropped.
- [NomBot] **Database research layer:** a pre-summarized grants table (about 950K rows), 681 category codes with plain-English names, a data dictionary and a nightly refresh.
- [NomBot] **Hosting and partner API:** the Mac runs always-on production apps behind a password gate, via Tailscale Funnel. Partner API with per-partner keys, remote MCP and public docs. Weekly Parquet snapshot of 378 MB. The architecture diagram was redrawn.
- [imnet] **Three features** built, 165 unit and 85 e2e tests passing: friends' experiences, a "ways to get involved" path, and Notable givers with fictional demo figures.
- [imnet] **Friends tab** merged (PR #15). Then message controls, a first-week welcome flow, person reports, a "What Verified means" page and an AI-assisted media label merged (PR #16).
- [Admin] **Una Osili meeting** logged (45 min). Her feedback led to the climate and women-and-girls labels.

**Decisions**
- **Host on the MacBook** instead of Supabase at about $129/month.
- **Partner access via APIs and snapshots only**, with no direct SQL on the personal Mac.
- **Faster Claude models rejected** for scoring and question parsing. Each cost 2–7 benchmark points.
- **Notable givers are opt-in and fictional in the demo.** Real people need their consent.

**Next**
- **Tailscale:** the install was still pending at last check; the later live check shows the address working.
- **Data expansion:** Schedule I, Census ACS and USAspending are still running and not committed.
- **Open questions:** restore spending, staff and volunteers in result lines. Add the state-answer headquarters caveat and DC handling.

## 2026-10-15 (Thursday)

*Hours worked: 5.75h (9:12am–11:36pm, 558 min inactive removed) · 0 commits · 98 messages*

**Summary:** Raised the grant link rate from 57.6% to about 64% in NomBot/GrantRadar, and shipped donations, communities, messaging and maps plus an IRS-verification feature in imnet.

**Done**
- [GrantRadar] **Grant link rate** rose from 57.6% to 64.0% of all grants (65.2% of those that can link). Dollars linked rose from about 47% to 57.4%.
- [GrantRadar] **"Doing business as" names** scored 97% and were applied (+62.6K grants). Claude's suggested legal names scored 100% (+20K grants).
- [GrantRadar] **Claude-picked matches** for the top 20K recipients scored 94.9% and were applied (+155K grants). A second round scored 93% (+104K grants).
- [GrantRadar] **Fuzzy-link re-checks** removed about 100K wrong links. "Keep" decisions graded 100% right, "switch" 94%.
- [GrantRadar] **National charities** (95%, +54K grants) and **school districts and colleges** (100%, +39K grants) were linked. 98K grants were labeled as never linkable.
- [GrantRadar] **Funder pages** now show school-district and college recipients.
- [NomBot] **Exact-name cleanup** removed 24K wrong links. Board-interlock low-confidence matches rose from 53% to 88% correct.
- [NomBot] **Funding by theme** (median per organization) and **track record** were added to the Overview and Breakdown tabs.
- [NomBot] **Insights tab** went live with 32 verified, chart-backed patterns for researchers and advisors. Each card has method, sources, CSV and chart export.
- [NomBot] **Donor-advised fund sponsors** (99% graded), 47 top names and 39 public universities were linked. A "latest filing" random-pick bug was fixed (migration 028).
- [imnet] **Test-mode donations** shipped, with no card numbers stored, a donations card for org staff, and Donate buttons in three places.
- [imnet] **Communities, DMs and the Near you map** shipped (nonprofit, foundation, community and volunteer pin types, plus a legend). **IRS-verified claims** and a **Public filings** panel on org profiles were also built. 163 unit and 83 e2e tests pass.
- [Admin] **Kate meeting** (12:00–12:40) logged. Day clocked out at 5.75 hours.

**Decisions**
- [GrantRadar] **Applied picks at 94.9% accuracy**, within error of the 95% bar, because a second Claude check rejected only about 1%.
- [NomBot] **Tab named "Insights"** instead of "Discover", since the audience is researchers and advisors.
- [NomBot] **Launch plan:** bring in researchers and advisors first through NomBot, then grow imnet from them.

**Next**
- [GrantRadar] **Re-check the remaining 118K small fuzzy links**, which grade about 91% right.
- [Admin] **Revoke the pasted API keys**, and put the working key into `.env.local`.
- [imnet] **Commit the NomBot lookup endpoint**, which is still uncommitted.

## 2026-10-14 (Wednesday)

*Hours worked: 9h (7:13am–10:16pm, 421 min inactive removed) · 0 commits · 122 messages*

**Summary:** Loaded the 2026 IRS filings, added Federal Register and Congress.gov data, rebuilt the Tyler brief with cloud and insights plans, and shipped a donor and nonprofit profile, hierarchy and speed overhaul in imnet.

**Done**
- [GrantRadar] **2026 IRS load** finished: 271,959 nonprofit filings added and grants reloaded across 4 IRS years (2023–2026). 225K orgs now have 2+ years of filings.
- [GrantRadar] **Grant linking** rose from 55.9% to 58% (3.08M grants). The ZIP rule (95% correct) and IRS alternate names (99%) added 88,266 grants and $3.8B.
- [GrantRadar] **Rejected matching rules** that missed the 95% bar: name containment (78–83% on a fresh sample), nationally unique names, and Splink (73% at best, 64 min training). Nothing from them was linked.
- [GrantRadar] **Federal Register and Congress.gov** loaded: 24,945 documents (78 funding notices) and 19,611 bills, all of the 119th Congress. Migration 019 added a `source_updates` freshness log. GDELT is built but blocked by rate limits, so it has no data yet.
- [NomBot] **Search benchmark** results: hybrid 69% relevant in top 10, vector 68%, Postgres keyword 57%, OpenSearch BM25 54%. BM25 is 40–70x faster (25 ms) and a third the size.
- [Admin] **Tyler brief** rebuilt into 4 tabs (Database, Data sources, Cloud plan, Insights), cut from 1,152 to about 650 words. It covers 11 GB database sizing, popovers, 12 data-source categories, a cloud diagram and a tools list. A copy is in GitHub at `docs/shared-database-brief.html`.
- [imnet] **Speed work**: caching, streaming header and skeletons, and prefetch brought clicks to 25–39 ms in a production build.
- [imnet] **Profiles and Ways to help**: demo covers and details for orgs and donors, donor Edit profile, Volunteer/Donate "Calls to help" toggle, volunteer hours confirmed by orgs, and LinkedIn-style Following and notifications.
- [imnet] **Four visual hierarchy passes** (type scale, text tones, layout, page leads) plus an optical-alignment audit that brought every button within 1px.
- [imnet] **Audit fixes** B-036 to B-040, including a medium security bug where users could date posts 2099 to pin them on top. Tests now run on their own Supabase stack, in about 1 min instead of 3. 144 unit and 78 e2e tests pass.
- [imnet] **Moved and comment counts** added: comment count is public and Moved count is private to the author and org team. PRs #4 to #8 merged to `main`.

**Decisions**
- [NomBot] **Keep vectors** for search and keep OpenSearch only as a benchmark baseline, since vectors win on quality.
- [GrantRadar] **95% accuracy bar** on a fresh, untuned sample before applying any match rule.
- [Admin] **Production embeddings via API** (OpenAI or Voyage) on Supabase with pgvector, because a Mac cannot serve live search.
- [imnet] **Moved count is private** to the post's author and org team (decision 0015).

**Next**
- [GrantRadar] **Free matching options**: reuse trusted links across years and funders, and add "doing business as" names. Decide whether to commit the rejected Splink script.
- [GrantRadar] **GDELT** retry once the block clears.
- [Admin] **Share** the Tyler brief with Tyler.

## 2026-10-13 (Tuesday)

*Hours worked: 9h (11:37am–8:44pm) · 0 commits · 113 messages*

**Summary:** Loaded every US nonprofit and three years of foundation grants into NomBot and GrantRadar, shipped the NomBot/GrantRadar Oct 12 meeting actionables, and built a LinkedIn-style imnet with about 20 new features.

**Done**
- [NomBot] **Deficit nuance** implemented: a one-year deficit is amber, red only when it repeats and is over 10%. A new "Questions to ask" box was added on org pages. GrantRadar's "How funders will see you" got the same advice.
- [NomBot] **Org website link** added from each 990 (28,843 of 50,971 filings had one, before the national load). **Print memo** fits 2 pages. **Plain-language pass** done.
- [NomBot] **"$1M or more" size filter** added for gift-size fit. Ohio food banks drop from 31 to 26 strong matches. The 50-question search eval was not re-run.
- [NomBot] **Optical alignment audit** across every page in both apps: health dots, buttons, icons and logos now within 0.5px. Pushed.
- [GrantRadar] **Giving circles** tab added, IRS-only: 145 circles in 38 states (was 15 in 5). Example: Impact 100 Owensboro, $258K in grants.
- [NomBot] **National data load:** 1.97M nonprofits, 513,813 filings with new embeddings, and 4.84M grants across 3 years (135,408 foundations), 57% linked to a nonprofit. Both limits (5 states, one year) are gone.
- [NomBot] **Speed fixes:** fuzzy grant matching cut from about 2 days to 97 minutes. Search table refresh cut from 40+ minutes to 2.5 minutes. A GrantRadar query cut from 15s to 32ms. NomBot search takes about 0.5s with a state and 3–6s nationwide.
- [Admin] **Tyler briefing page** published with diagrams, source links and a vector-search section. **Work-log** extended to imnet, with the Sept 30 backfill and a stale bullet removed.
- [imnet] **CONTEXT.md ledger** of dated features and fixes (F-/B- IDs) added. **RLS tests** moved into the repo and run in CI (all pass; each deliberately broken rule failed only its own test). shadcn moved to dev dependencies.
- [imnet] **Brand layer and LinkedIn-style structure** built, with a 3-column home, boxed posts and org tabs. **Local Supabase** runs on Docker at port 3100. 16/16 end-to-end checks passed.
- [imnet] **Multimedia feed:** 7 openly licensed Wikimedia photos plus 3 more videos, photo upload in the composer, and original logos for all orgs.
- [imnet] **Features shipped:**
  - team invites, notifications, impact-stats editor, edit/delete posts, logo upload, saved posts and share previews
  - current needs, giving journal, thank-you notes, events with RSVPs and "I'm interested"
  - LinkedIn-style comments with a comment preview in the feed, and an opt-in self-reported **Donor** badge
  - analytics, search, profile tabs and avatars
- [imnet] **Demo network** grown to 45 orgs and 1,000 people with about 2,570 comments. Final state: 116 unit and 56 e2e tests pass.
- [imnet] **Security review** found one medium open redirect in sign-in. It is fixed with four lower-risk fixes, all tested.

**Decisions**
- [imnet] **Donor badge is opt-in and "self-reported"** because gifts are typed in by donors and the journal promises privacy.
- [imnet] **Illustrated avatars instead of photos,** and original logos instead of real orgs' trademarks, to avoid impersonation and consent problems.
- [imnet] **Copied LinkedIn's structure but not its like counts, comment counts or ranked feed,** to keep the no-public-counts rule.

**Next**
- [Admin] **Wednesday 3–4pm session:** write down architecture and technical questions.
- [imnet] **Open product calls:** comment moderation ("Report comment"), a verified Donor badge via Every.org, and a Donate link for demo orgs.
- [Admin] **Tyler brief** still carries the old 5-state and one-year limits and needs updating.

## 2026-10-12 (Monday)

*Hours worked: 2h · 0 commits · 8 messages*

**Summary:** Set up a Claude API wallet guide for Keith in the fellowship doc, then logged 2h for bug fixes and Keith's meeting demo, plus 3h of presentation prep for Oct 11.

**Done**
- [Admin] **Claude API wallet guide** added to the fellowship software doc. It has 5 steps for Keith: sign in, buy $150 of credits ($100 Hunter, $50 Muneeb), optional auto-reload, invite Hunter as Admin and Muneeb as Developer.
- [Admin] **Wallet section formatting** now matches the PostHog section: same heading style and size, with purpose line, Status, steps and Cost.
- [Admin] **Oct 12 hours** corrected to 2h, covering bug fixes and Keith's meeting, where the project was demoed. The earlier 8.25h clock span was removed.
- [NomBot] **Bug fixes** logged for the day. The tag is unconfirmed and may belong to GrantRadar.

**Decisions**
- **Hours entry:** the 2h manual entry replaced the clock-based total, since it reflects the actual work.
- **Auto-reload:** left optional in the guide, so Keith can approve top-ups himself if he prefers.

**Next**
- **Tyler's amount:** the doc lists no amount for Tyler, and the guide doesn't invite them.
- **Token estimate:** the "TOKEN ESTIMATE" section in the doc is still empty.

## 2026-10-11 (Sunday)

*Hours worked: 3.5h · 0 commits · 11 messages*

**Summary:** Switched NomBot's scoring and overview to Sonnet 5.5 (median 14.0s → 7.2s, relevance still 91%), added clickable funder and peer lists, and ran an optical-alignment audit across both apps.

**Done**
- [Admin] **Presentation preparation:** 3h.
- [NomBot] **Model switch:** relevance scoring and AI overview now use Sonnet 5.5. Eval median per question fell 14.0s → 7.2s. Relevance held at 91% on the 50-question eval. Overview on fresh searches: ~8–9s (was ~11s).
- [NomBot] **Source panel push:** panel now pushes the org page left on screens wider than 900px instead of covering it. Panel is 340–440px on mid-size screens. Verified in a 1000px frame.
- [NomBot] **Narrow-column layout:** financial health signals, Cash/Programs/Liabilities cards and money bars stack into one column while the panel is open.
- [NomBot] **Gaps map hover:** hovering a county highlights its row in the list.
- [NomBot] **Clickable Funders tab:** click a foundation to see city, application status, a green "Foundation profile →" link and the grantees in your results. Verified with Kroger Co Foundation (7 grantees).
- [GrantRadar] **Clickable Peers tab:** click a group to see which funders paid it, largest first, each linking to its funder page. Verified with The First Step Home (12 funders). Funder names are black, green on hover.
- [NomBot] **Optical alignment audit:** measured every page, then fixed the real offsets.
  - Segmented-tab pill is now centred.
  - Page titles share the left edge with the text below.
  - Pill and button text is raised 0.75px.
  - Source-panel labels share one edge.
  - YoY table numbers reach the right edge.
  - Sources list descriptions share a column.
- [GrantRadar] **Optical alignment audit:** funder-card star centred (0.00px offset, was 2.75px high). "How to apply" labels sit on their first line. Shared fixes applied.
- [Admin] **Commits pushed:** NomBot `9a7caef`, `5f395dc`, `8570dff`, `74aee2b`, `bdfb5c8`. GrantRadar `bbf79f5`, `16fd4c4`. Eval report saved at `eval/results/2026-10-11-23-55.md`.

**Decisions**
- [NomBot] **Sonnet only for scoring and overview:** parsing and Research Buddy stay on Opus. This keeps quality while cutting latency.
- [NomBot] **Subpixel nudges skipped:** only offsets that were consistently ~0.9px were corrected. Two nudges that overshot were removed.

**Next**
- [NomBot] **Search speed:** dropping written reasons from scoring and pre-warming common searches are still open options.
- [Admin] **Unchecked in Chrome:** the black/green link colour changes were not visually verified.

## 2026-10-08 (Thursday)

*Hours worked: 5.25h (3:00pm–8:16pm) · 24 commits · 113 messages*

**Summary:** Shipped NomBot's 990-based diligence and Census gap map and GrantRadar's landscape panel and funder-view check, and set up the Figma, Supabase and PostHog workspaces for Keith.

**Done**
- [NomBot] **Source panel** now has one panel with a tab per source, so it closes in one click. Before, each source added a history step and needed two closes.
- [NomBot] **Result rows** were cut to name, one grey facts line, a one-line "Mission:" and finance tags. Source links show only on hover. Funders and "Not yet funded" lists are one line each, with details on hover.
- [NomBot] **FLAG diligence data:** new `filing_flag` table loaded from 990 XML (50,971 filings in 53 s). It covers prior-year figures, board independence, audit, insider flags, leadership and pay. It found 3,686 boards under half independent and 651 filers reporting insider loans.
- [NomBot] **Org page** now has year-over-year figures, a leadership and governance section, and colored financial-health signals. Government grants are split out (Manna Meal: 41% government) and the spending split is shown (87% programs, 7% admin, 6% fundraising). Officer titles are cleaned, so "CHIEF EXEC O" reads "Chief Executive Officer".
- [NomBot] **Finances tab** has Growing, Shrinking, Deficit, Thin reserves and Donor-reliant rows (e.g. Donor-reliant 77 of 150). Click a row to list the organizations behind it. Result tags, the tab and the AI overview share one rule set, now based on the 990 XML.
- [NomBot] **Gaps map** uses Census county poverty for 3,144 counties (migrations 010 and 011). The map shows orange for high poverty with no match and green for a match. The county list highlights on hover, and the "% poverty" popover shows people count and the U.S. rate. Clicking a county in the Organizations view lists its orgs.
- [NomBot] **Gap cutoff** is now relative to the map, so Ohio uses 15.4% and shows 8 of 22 counties as gaps. Gaps are limited to the 5 loaded states, which changed the headline from 68 of 83 to 50 of 65.
- [GrantRadar] **Landscape panel** beside the matches has Overview, Breakdown, Peers, Ask (grant ranges by budget) and Calendar (deadline months). Funder names in the overview are now full names.
- [GrantRadar] **"How funders will see you"** at `/grants/check` runs the shared `lib/flag.ts` rules on your own 990. It lists concerns with what to prepare. Foundations such as Kroger get an explanation, since they file a 990-PF.
- [GrantRadar] **Standalone cleanup:** no NomBot toggle, pages titled GrantRadar, `/` redirects to `/grants`, sidebar header fixed on one row, radar tab icon, and a quieter funder-row right column. The architecture diagram was redrawn and the README updated.
- [Admin] **Invoice and software setup:** invoice re-billed to Protocol Z, Inc. (17.75 hrs × $60 = $1,065, with 10/07 at 8.75 hrs). I created the Figma team, Supabase org and PostHog org and invited Keith. I rewrote the instructions doc for Vercel, Figma, Supabase and PostHog and added a cost summary. Progress trackers were updated (NomBot Issue #1, new GrantRadar Issue #2).

**Decisions**
- [Admin] **Vercel:** Keith creates the team on paid Pro, not the trial. A trial allows only one Owner, so Hunter could not be made Owner until after the trial.
- [NomBot] **Diligence statuses** come from fixed, visible rules with no AI verdict, because the slides showed two AI tools rating the same filing differently.
- [NomBot] **Weak/Medium/Strong label** and the "How this is rated" section were removed to cut clutter. The colored signals stay.

**Next**
- [Admin] **Invites:** Keith accepts the Supabase invite by Oct 9, PostHog by Oct 11, and Figma, then Hunter makes him Admin. Keith creates the Vercel team.
- [NomBot] **FLAG items not built:** questions to ask, pay benchmark, big-donor concentration (Schedule A), revocation check.
- [GrantRadar] **Recipient linking** is at 51%, against a 70% goal.

## 2026-10-07 (Wednesday)

*Hours worked: 8.75h (8:20am–4:58pm) · 43 commits · 95 messages*

**Summary:** Search hit 91% relevant and Research Buddy cut to 1 unsupported claim in 401. GrantRadar was built from scratch, and NomBot got the landscape analysis panel and a results-page redesign.

**Done**
- [NomBot] **Search relevance** rose from 81% to 91% (goal 90%), with 38 of 50 questions at goal. The Appalachia county filter (ZIP→county table, 420 ARC counties) and folded weaker matches drove it.
- [NomBot] **Research Buddy eval** went from 12 problems in 406 claims to 1 in 401. 29 of 30 answers are fully supported after a prompt tightening.
- [NomBot] **Results page** redesigned: full-width fixed search and filters, results on the left (~60%) and a tabbed analysis panel on the right (~40%). Each side scrolls on its own, and macOS scrollbar clipping is fixed.
- [NomBot] **Analysis panel** combines AI overview, breakdown, county map, themes and funders into one hover-only tabbed card. Citations show an instant hover card.
- [NomBot] **Staff and volunteer counts** from Form 990 Part I are on org pages for 50,971 filings. 33,331 orgs report staff and 7,057 are all-volunteer.
- [NomBot] **Compare** page (2–4 orgs side by side) has a back link and an "Add one more" placeholder. **Starred folders** and a "← Back to Starred" link were added.
- [NomBot] **UI**: centered loading card over a frosted veil, sources opening beside the org in its popover, and Research Buddy history. Filter changes now show results in ~0.4s instead of ~6s, and a stuck-overlay bug is fixed.
- [GrantRadar] **Built end to end** on `/grants`: mission → ranked foundations → funder sheet with a streamed, cited "Why this funder?". Data is 8,030 foundations and 102,725 grants (5 states, 2025 990-PFs), with 51% of in-state grants linked to recipients.
- [GrantRadar] **"Groups like yours" matching**: Claude scores each candidate grantee ≥70 on similarity of work, so unrelated funders (e.g. a health foundation for animal rescue) drop out. Closeness dots show match strength.
- [GrantRadar] **Feedback features built**: grant-type labels (unrestricted / project / policy; 72% labelled, 34 of 36 spot-checked correct) and Research Buddy on `/grants`.
- [GrantRadar] **UI polish**: shorter copy, SF-style icons, clearer row hierarchy, Starred funders and Recent missions, and a "Gives in" menu listing all states.
- [Admin] **Work-log and docs**: private work-log repo with a nightly job and a start/end hours clock, covering NomBot and GrantRadar. The NomBot README, architecture diagram and real screenshots were updated, and a CLAUDE.md rule keeps the README in sync with every commit. The IoG demo feedback was added to both READMEs. An invoice including the fellowship sessions was drafted.

**Decisions**
- [NomBot] **Strong matches only** are scored in the eval, so folding weaker results can't inflate the 91%.
- [GrantRadar] **Precision over coverage** for grantee linking, since a wrong link credits the wrong charity.
- [Admin] **README updated by Claude per commit** rather than by an autonomous git hook, which the safety check blocked.
- [Admin] **Private repo** for the work log, so chat summaries aren't visible to the org.

**Next**
- [NomBot] **Cloud launch** (Oct 19–25): Supabase + Vercel, all 50 states.
- [GrantRadar] **Merge NomBot into GrantRadar** and resolve the Buddy component conflicts.
- [Admin] **Competitor scan and user testing** with the two audiences, per the demo feedback.

## 2026-10-06 (Tuesday)

*Hours worked: 4h · 37 commits · 44 messages*

**Summary:** Built filters, votes, eval, relevance scores, SOI viewer, side panels and Research Buddy; the eval baseline of 35% rose to 50%.

**Done**
- **Eval baseline:** 50-question harness scored 35% relevant against the 90% goal, with only 5 of 50 questions reaching 90%. After relevance ranking, the city filter and the SOI work, the report showed 50%.
- **Votes:** 👍/👎 on each result, saved to a new `feedback` table (migration `004`).
- **Filter chips:** place, budget and cause are editable without retyping.
- **Relevance score:** each result gets a 0–100 Claude score with a hover reason, sorted highest first, and the CSV export includes the same columns.
- **City filter:** "Homeless shelters in Louisville" went from 5 weak results to 341 Louisville orgs.
- **Streaming:** results appear at 2.0s instead of 8.5s, then re-sort once the scores arrive.
- **Filing text:** coverage rose from 12,354 to 50,971 filings. The embeddings are still running, about 70 more minutes.
- **SOI viewer:** keeps 54,590 full records and 499 field definitions (migration `005`). Negative amounts now display as −$5K instead of "$-234171".
- **Side panel:** source viewers open in a right panel, in a compact field and value layout.
- **Research Buddy:** v0 gives cited answers in a docked chat panel opened from a floating button. Citations open the org in a modal.
- **UI:** the left sidebar has Starred and Recents with a current-page highlight, plus an Apple-style restyle and a centered home composer. Fixes cover the hydration error, the Recents order, the back-to-results flash, the loading overlap and the search suggestions.
- **Commits:** eight pushes to `NomBot`, plus two to `generosity-data`.

**Decisions**
- **Priorities:** build search quality and speed features ahead of more UI polish.
- **Guessed causes** now boost ranking instead of filtering, because the hard filter hid Louisville's best homeless-services org.
- **Buddy placement:** a docked panel replaced the inline search bar, which competed with the main one.
- **Back to results** uses browser history, so results restore instantly.

**Next**
- **Re-run the eval** after the embeddings finish and report the new score.
- **Commit the NomBot favicon**, which is built but not yet pushed.
- **Cloud deploy** is scheduled for Oct 19–25.

## 2026-09-30 (Wednesday)

*Active in Claude Code: ~0h 48m (estimate) · 3 commits · 13 messages*

**Summary:** Created the imnet repo, pivoted its scope, and scaffolded Phase I (the network) on `dev` with CI passing.

**Done**
- [imnet] **GitHub repo** `institute-on-generosity/imnet` created (private) after switching `gh` to the `hunterIOG` account. `main` holds the brief, and `dev` is pushed.
- [imnet] **Workflow scope** added to the `hunterIOG` token, so GitHub Actions CI can be pushed.
- [imnet] **Architecture proposal** written: one Next.js + Supabase app, Postgres row-level security by org, and Claude for the AI assists.
- [imnet] **Scope pivot** worked through after the Iteration 1 update. It moved the product from a story engine for nonprofits to a consumer discovery network.
- [imnet] **Phase I scaffold** pushed to `dev` (commit "Scaffold Phase I: the network"):
  - Explore and Following feeds with cause filters.
  - Org profiles, post pages and donor profiles.
  - Magic-link sign-in.
  - Org claim flow, post composer and profile editor.
  - Admin queue and 30-day org stats.
  - Private "this moved me" signal.
- [imnet] **AI assists** added: "Draft from website" fills the profile form, and staff must edit and save. It is limited to that org's staff so other users can't spend Claude credits.
- [imnet] **Security rules** checked in PGlite (Postgres in WebAssembly) with stand-ins for Supabase auth and storage. They held in every case tried: signed-out users can't post, users can't make themselves admin, staff can't post for another org, and images without consent are rejected.
- [imnet] **CI** passes (lint, typecheck, tests, build). 14 tests on video-link parsing pass.
- [imnet] **Docs** added: the vision doc (Iteration 1 text) and a rewritten README.

**Decisions**
- [imnet] **Phase split:** Phase I builds the network and Phase II builds the media tools, so the place exists before the tools that fill it.
- [imnet] **Repo name** is `imnet` (impact-network). It was chosen over `impact-ledger` and `gratnet`. GratNet could be misread as gratification, which clashes with the no-dopamine-loops principle.
- [imnet] **Reactions and comments:** a single private "this moved me" signal, with comments off in Phase I. This follows the no-dopamine rule, and moderation costs a solo builder a lot.
- [imnet] **Fabrication rule:** Phase I posts are written by people. The principle becomes verified orgs plus impact claims linked to a source.

**Next**
- [imnet] **Supabase project:** create one so the app can run against a real database. It hasn't been tested on one yet.
- [imnet] **Phase II questions:** decide Inngest vs. Supabase queues, and whether to delete original files after redaction.

