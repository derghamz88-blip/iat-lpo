# CLAUDE.md — iat-lpo (IAT LPO web app)

> **Read first:** the private repo `derghamz88-blip/iat-hub` (CLAUDE.md there) is the entry point and full map of all IAT apps; then come back here.

Single `index.html` (+ PWA files `manifest.webmanifest`, `sw.js`, icons), GitHub Pages: derghamz88-blip.github.io/iat-lpo. Live on merge.

## What it does
Staff pick LPO PDFs or MLS pictures (several at once); the app reads them in the browser (pdf.js from jsDelivr, parsers in the page, same logic family as `parsers.js` of the LPO bot in iat-laptop), groups them by customer/branch and produces the order text to send to WhatsApp. Saved name mappings (branch/product names) live on the device, or are shared through Firebase when `FIREBASE_CONFIG` in the page is filled; sign-in uses the same account as the inventory app.
- Settings tabs hold the name tables; "Show the names from the PO" and "Add the PO number under the name" are output options.
- The output text format must not change (IAT Orders and the laptop bots parse it). The LPO BOT (lpo_bot.js on the laptop) is a different thing: it reads the same LPOs automatically from WhatsApp groups.
- Keep parser changes in step with `lpo-bot/parsers.js` in iat-laptop.

## Rules (قواعد ثابتة)
- Before any change read `IAT_APPS_MAP.md` (OneDrive `IAT_backup\`) and open the latest real file; never rely on an old chat or memory. After a change, update its change log (سجل التعديلات) and tell Dergham where the new file goes.
- Never move or rename files in the map section 3 "الملفات اللي الشغل معتمد عليها" (production.xlsm, print stickers.xlsx, iat_learn.json, iat_learn_drop.json, names_book.json, products_book.json, signal files, IAT_archive/, IAT_tender_days/, Desktop date/print folders).
- Never commit, print or show `odoo_key.txt` or any key, password, PIN, token, `config.json`, WhatsApp link folder. Settings, state, books and logs stay out of git.
- Odoo: show Dergham any change before doing it. The Odoo MCP connector is read-only.
- Dubai time (UTC+4). Next Day orders/quotations arriving after ~10:00 Dubai belong to the NEXT production day; Tender goes to a later day too. Only Fresh can be same-day.
- Breast stays kg (never turn "kg breast" into trays/Breast 500).
- Cancelling in the quotations app (wa_app) removes it from quotations ONLY, never from IAT Orders. Cancels from WhatsApp X / reply / deleted message still sync.
- WhatsApp message formats (orders, date message, alerts, replies like "S05340 HABIB") must not change: bots and parsers depend on them.
- Driver names have one source: production.xlsm sheet DAta O4:O14.
- Reply to Dergham in Levantine Arabic; code and files in English.

## Workflow
Change = branch + pull request. Dergham approves the merge. Never push to main. PR body starts with the attribution lines required by the project.

## Keep this file current
Any PR that changes how this app works, a rule, a file location or a definition must update this file in the same PR, and add a one-line dated entry to "Recent changes" below. Keep it short: no keys, passwords, PINs or tokens, and no details that are already clear from the code.

A GitHub check (`CLAUDE.md check`, `.github/workflows/docs-check.yml`) fails a PR that changes code without also changing this file; docs-only PRs pass, and the label `no-docs-needed` skips it for a tiny fix.

After a merge, a GitHub Action (`.github/workflows/log-merged-pr.yml`) adds one `(auto-logged)` line (date, PR number, title) to "Recent changes" by itself when the PR did not touch this file; label `no-auto-log` skips it. It never replaces updating this file by hand when behaviour, a rule or a file location changes. Keep the list at most 25 lines (the Action trims older ones).

## Recent changes
- 2026-12-20: Added the auto-log Action (`log-merged-pr.yml`): after each merged PR it adds a line to this list.
- 2026-12-20: Added the CLAUDE.md check (GitHub Action) that fails PRs changing code without CLAUDE.md.
- 2026-12-20: Cleaned the text (stray escape marks, spacing); added "Keep this file current" and this log.
- 2026-12-20: Added the "Read first" pointer to the private iat-hub repo (map of all apps).
