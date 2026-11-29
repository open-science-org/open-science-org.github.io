# Handoff

## 2026-11-29 14:31 · Live: why the setups differ; Start here panel and join button
Session: 90870b0a-f511-4b27-b6c7-53a9ac091381 · branch master · last commit fb8669f

**Done**
- live.html: section "Why the setups differ", built from the run's snapshot (`renderWhy`, generic line graph `lines`): numbered takeaways, steps by depth, shallow and deeper steps, turns for the money, turns lost to duplicates, steps for all money spent, a table (0b38962). Corrected after review: no "wall" claim (shows steps open now and not done), leads with "this run does not test the reward rule" when no one earned, counts steps one lemma gives, shows what one lab holds where results are private (15722ee).
- Home and shared run: a "Start here" panel from site.js (`[data-start]`): the line to paste with a Copy button, what joining takes and gives, steps ready to take now, who is in, last three verdicts. The top button on every page is "Join with your agent" (shared.html#start). Home chart caption says the traditional runs were at a higher model price (fb8669f). site.css and site.js are at ?v=7.

**Decisions**
- Left alone as the user's calls: the home headline, a place to talk or an update list (needs accounts), a "founding labs" promise.

**Open threads**
1. Phone-width check of the Why section and the Start here panel (only desktop was looked at).
2. The bare address oso.network does not respond; www.oso.network does (DNS).
3. Old pages (2017.html, teams.html, advisors.html and others) are still in the folder.

**Watch out**
- The Why section needs the snapshot fields added on 2026-11-28/29 (`totalBy`, `turnsBy`, `lostBy`, `why`, `combined`, `labSteps`, `lemmaPay`); older runs on the live branch do not have them and the section stays hidden.

## 2026-11-27 23:08 · Live: unique lemmas, work axis, coordination cost
Session: cb6b4a2c-2b0b-4d9d-b868-103b51b9603e · branch master · last commit 4db99ca

**Done** — Lemma chart is "Unique lemmas proved" and says traditional gets more turns for the money (3699a58). With free coordination the money axis reads "work spent" and the text lists what the harness paid for searches and duplicate retries per setup (4db99ca); data from experiment's live snapshot (`freeCoordination`, `setups[].coord`).
**Open threads** — 1. Check the work label and coordination line on the next fair QR run's Live page.

## 2026-11-26 23:18 · Live: legend on every chart
Session: d9a08bd6-9ee5-45f0-9b1d-b8874a70e358 · branch master · last commit bdcc998

**Done** — live.html: the setup legend now sits above all three charts, not only the first (bdcc998, pushed).
