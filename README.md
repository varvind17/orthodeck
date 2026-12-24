# OrthoDeck — install and use on your iPhone

OrthoDeck is a Progressive Web App: a small website that your iPhone installs like an app. Once it's on your home screen it opens full-screen, works offline, and keeps all study data on the phone.

Files in this folder:

| File | What it is |
|---|---|
| `index.html` | the app screen and styling |
| `app.js` | spaced-repetition engine, sessions, editing, AI chat |
| `sync.js` | Dropbox backup and phone/laptop sync |
| `db.js` | on-device storage (IndexedDB) |
| `cards.js` | the seed deck (1,891 granular cards, one fact each; spine includes Miller's ch. 8) |
| `sw.js` | service worker — makes it work offline |
| `manifest.json`, `icons/` | lets iOS install it as an app |
| `vendor/` | pdf.js — reads PDFs on the phone for the chapter importer |

---

## Part 1 — Put it online with GitHub Pages (one time, ~10 minutes, easiest from a computer)

1. Go to https://github.com and sign in (create a free account if needed).
2. Click **+** (top right) → **New repository**. Name it `orthodeck`, leave it **Public**, click **Create repository**.
3. On the empty repository page click **uploading an existing file**.
4. Drag all six files/folders from this folder into the upload box (`index.html`, `app.js`, `db.js`, `cards.js`, `sw.js`, `manifest.json`, and the `icons` folder). Click **Commit changes**.
   - If the browser won't take the `icons` folder, upload the three PNGs inside it first, then use **Add file → Upload files** again; GitHub keeps the folder name if you drag the folder itself.
5. Click **Settings** (repository tab) → **Pages** (left sidebar).
6. Under **Build and deployment → Branch**, choose `main` and `/ (root)`, click **Save**.
7. Wait a minute, refresh the Pages screen. It shows your address, e.g. `https://YOURNAME.github.io/orthodeck/`. Open it in a browser to check it loads.

Public repository means the *app code* is public. Your study progress, edits, images, chats and API key never leave your phone (unless you turn on Dropbox sync, which copies everything but the keys to your own Dropbox).

## Part 2 — Install on your iPhone

1. Open **Safari** (it must be Safari, not Chrome) and go to `https://YOURNAME.github.io/orthodeck/`.
2. Tap the **Share** button (square with an arrow, bottom of the screen).
3. Scroll the sheet and tap **Add to Home Screen**, then **Add**.
4. Open **OrthoDeck** from your home screen. Open it once while online so it caches itself; after that it works in airplane mode.

## Part 3 — Turn on AI chat (optional)

1. Get an API key at https://console.anthropic.com → **API Keys** → **Create Key**. Copy it.
2. In OrthoDeck tap the gear → **AI chat** → paste the key. It's stored only on the phone (and is not included in backups).
3. On any card tap **Ask AI**. The quick chips (Mechanism, Why not X?, Mnemonic, Quiz me, Related) are one-tap prompts.

Once you've asked about a card, the chat is saved and shows under the answer on the back of that card ("Your AI chat"), collapsed or open as you last left it, with **Continue this chat** to pick it up again. Chats sync through Dropbox with everything else, so a chat started on the phone shows on the laptop after both have synced, and clearing a chat clears it on both.

Chat needs a signal; studying does not. Usage is billed to your key at Anthropic's normal API rates; a typical question costs well under a cent. The default model is set in Settings and can be changed to any current Claude model name.

## Part 4 — Studying

**Scheduler.** OrthoDeck uses FSRS-5 (the algorithm Anki now defaults to) with default parameters and 1-min / 10-min learning steps. Settings → **Target retention** sets how much you want to remember at review time: 90% is the default; raise to 95% in the month before the OITE (more daily reviews), lower afterwards.

**On each card:** Edit, Ask AI, **Flag** (verify / not board-relevant / keeps tripping me / needs rewrite), **Suspend** (drops it from rotation; unsuspend from Browse), Skip. After the answer, a **Related** list shows sibling cards (other grades of the same classification) and cards sharing key terms — tap to open one.

**Siblings are buried:** after you rate "Garden I", the other Garden grades won't appear in the same session, so you learn the fact rather than the sequence. Turn off in Settings.


**Leeches:** a card failed 8 times (adjustable) is tagged and suspended. Browse → **Leeches** lists them; rewrite or unsuspend.

**Cloze cards:** write `The {{c1::deep deltoid}} resists lateral talar shift` in the front. The importer makes these for list-heavy text.

**Daily limit.** Settings → *Cards per day* is one budget for everything you study: new cards, learning cards and reviews. Each card counts once a day, however many learning steps it takes. The budget goes to learning cards first, then due reviews; new cards only come once every due review fits, up to *Max new cards per day*. If more reviews are due than the limit allows, new cards wait until the backlog clears. **Quick 10** and **10 more** are extra study past the limit, and they still show due reviews before new cards.

**Missed a day?** The red **Postpone today's reviews** button on the home screen moves the whole due pile across the next three days, most-at-risk cards first, and respects your daily review cap — if the backlog is bigger than three days at that cap, it spreads over as many days as it needs. Nothing is rated, so stability, difficulty, reps and lapses are untouched: FSRS never learns that a card was hard when the truth was that you were in the OR. (Auto-rating a skipped card as "Hard" would do the opposite — difficulty climbs, intervals shorten, and next month's load goes up.)

**Cram mode** (home screen) ignores scheduling and shows everything you've seen in a domain — for the last days before the exam.

**After a session** with any misses: **Explain my misses** groups the failed cards by concept and explains the underlying idea (uses your API key).

**Progress** (bar-chart icon): retention, mastered cards, reviews per day, next-week forecast, and **Blueprint vs you** — domains sorted by OITE weight × how far you are from mastering them, so you see where effort buys the most.

### Old notes on studying

- **Home** shows what's due. **Start studying** runs everything due; tapping a domain runs just that domain; **Quick 10** grabs ten cards (including cards not yet due) for a 2-minute gap.
- **Tap** the card or **Show answer** to reveal. Rate with **Again / Hard / Good / Easy** — the little number under each is when you'll see the card next. **Swipe right = Good, swipe left = Again.**
- **Undo** (curved arrow) takes back the last rating. **Skip** sends the card to the end of the session.
- Cards are deliberately granular — one fact per card, a phrase per side — so expect fast reviews and a large daily count. Scheduling is an SM-2 variant with Anki-style learning steps (1 min → 10 min → 1 day; Easy jumps to 4 days). Lapses drop the ease factor. Default 40 new cards/day, adjustable in Settings. **New day starts at** (Settings, default 4 AM) decides when the daily new-card allowance resets, so a late-night session doesn't spend tomorrow's cards.
- New cards are drawn in proportion to the AAOS OITE blueprint (Hip & knee 19%, Pediatrics 12%, Trauma 11%, Basic science 10%, Foot & ankle 9%, Spine 9%, Shoulder & elbow 8%, Hand 7%, Oncology 7%, Sports 7%). Note the blueprint is anatomic: hip/femur/knee fractures and arthroplasty are in "Hip & knee".

## Part 5 — Editing cards and adding images

- **Edit** on any card: rewrite the front/back and add your own photos (de-identified). Photos are resized and stored on the phone only. **Revert to built-in card** undoes your edits.
- **Browse cards** (search box + domain chips) to find any card; **+** adds your own card.
- **Export backup** in Settings downloads a JSON file with progress, edits, your cards and chats. **Import backup** restores it on another phone.

## Part 6 — Find an image for a card

Edit any card → **Search the web for an image**. The search box is prefilled from the card's front.

- **Wikimedia Commons** works with no setup. Results are openly licensed and the credit/licence is shown under the image on the card.
- **Google via Safari (recommended, no setup)**: tap **Open Google Images in Safari**. Long-press the picture you want → **Copy**, return to OrthoDeck and tap **Paste image** (iOS will ask permission the first time). Or choose **Add to Photos** and then use **Add from Photos** on the card. Either way the picture itself is stored on the phone.
- **Google API** needs two things you create once (free, ~5 minutes):
  1. console.cloud.google.com → create a project → **APIs & Services → Library** → enable **Custom Search API** → **Credentials → Create credentials → API key**. Copy the key.
  2. programmablesearchengine.google.com → **Add** → turn on **Search the entire web** and **Image search** → copy the **Search engine ID** (cx).
  3. Paste both into OrthoDeck → Settings → Image search.
  Free tier is 100 searches per day.

Tap a result to see it larger, then **Add to card** and **Save**. Images are stored as links and cached on the phone by the service worker, so they display offline after being added once. If the source site removes the image the card falls back to the thumbnail. Google results are copyrighted — this is for personal study only.

## Part 7 — Make cards from a textbook chapter

1. On your phone, save the chapter PDF somewhere you can reach from the Files app (iCloud Drive, Downloads, or AirDrop it).
2. In OrthoDeck tap **Make cards from a chapter** (home screen) or Settings → Import.
3. Choose the PDF. The app reads it, shows the page count, and lets you set a **page range** (skip references/index). The extracted text appears in an editable box — delete anything you don't want cards from. Pick the domain (or let the model decide per card) and a density, then **Read and make cards**. The PDF is read on the phone; the text goes to Claude in sections of ~4,500 words, one request each. A 50-page chapter is about 8–10 requests and takes a few minutes — keep the app in the foreground.
4. Every generated card lands in a **review queue**. Tap a card to edit the front/back/domain, then **Accept** (adds it to your deck as your own card), **Discard**, or **Skip for now**. **Accept all** exists but the point of the queue is that you check numbers and classifications against the book first.
5. Accepted cards show under Browse → **Mine** and enter the normal study rotation.

Notes: scanned PDFs with no text layer will not work (you need a PDF where you can select text). The importer needs a signal and uses your API key; cost is roughly a few cents per chapter. The queue survives closing the app and is included in backups.

## Part 7b — Backup and sync with Dropbox

iOS can throw away a PWA's storage if the app sits unopened for weeks, and clearing Safari's data does it immediately. Dropbox sync is the answer to that, and it is also how the same deck follows you onto a laptop.

**One-time setup (about five minutes).**

1. Go to https://www.dropbox.com/developers/apps → **Create app**.
2. Choose **Scoped access**, then **App folder** (not Full Dropbox), and name it `OrthoDeck`. The app can then only ever see `/Apps/OrthoDeck` — nothing else in your Dropbox.
3. On the app's **Settings** tab, under *Redirect URIs*, add the exact address OrthoDeck shows you in Settings → Backup & sync (for example `https://YOURNAME.github.io/orthodeck/`). Add it once for each address you use — the phone and the laptop share one if you use the same URL.
4. On the **Permissions** tab tick `files.content.read` and `files.content.write`, then **Submit**.
5. Copy the **App key** from the Settings tab into OrthoDeck → Settings → **Backup & sync**, and tap **Connect Dropbox**. There is no app secret to copy; the app uses PKCE, which is the browser-safe half of the same flow.

**What gets synced.** Progress, your own cards, your edits, the import queue, daily counts and study settings. API keys are never uploaded. Photos upload once each, as separate files, so a routine sync moves a few hundred kB rather than tens of megabytes.

**How often.** Settings → *Sync automatically*: every open, daily, weekly (the default) or manual only. **Sync now** runs it on demand, and so does the circular-arrows button at the top of the home screen, which spins while it syncs and shows when this device last synced. Dropbox issues a refresh token that does not expire, so after connecting once the phone keeps syncing on its own; you only reconnect if you revoke access.

**It merges, it does not overwrite.** Every record carries the time it was last changed and the newer side wins, per card. So you can review on the phone on the ward, edit cards on a laptop that evening, and sync both without either one wiping the other. Deletes are remembered as deletes, so a card you removed on the laptop does not come back from the phone.

**If the app is wiped.** Reinstall it, put the app key back in, connect, and everything comes back on the first sync — a device with nothing on it simply receives the whole deck.

**Snapshots.** Once a week the current state is also written to `/Apps/OrthoDeck/snapshots/state-YYYY-MM-DD.json`, last ten kept. Settings → **Restore from Dropbox** lists them, so a bad sync or an accidental mass delete can be rolled back to a known-good day. Restoring pulls the backup over the top of the device, so anything newer here is replaced.

Export backup / Import backup still work and are worth doing before anything drastic; sync is the routine safety net, the JSON file is the belt-and-braces one.

## Part 7c — Using it on a laptop

The laptop is not a separate app — it is the same address in a desktop browser, with the same Dropbox account behind it. Open `https://YOURNAME.github.io/orthodeck/`, connect Dropbox in Settings with the same app key, and the deck appears.

At 900px and wider the layout changes: cards browse in two columns, up to 1,200 at a time instead of 300, card and edit panels open as centred windows rather than full-screen sheets, and forms stop stretching across the whole monitor.

**Selecting several cards at once** — the thing a phone is bad at. In **Cards**, click **Select**, then click any cards you want. Then:

- **Suspend / Unsuspend** — pull a block of cards out of rotation, or bring them back
- **Flag as…** — mark a batch to verify, or as not board-relevant
- **Export as deck** — hand a selection to a co-resident
- **Reset progress** — send cards back to new
- **Delete my cards** — only ever touches cards you made yourself; built-in cards in the selection are left alone

**Select all shown** takes whatever the current search and domain chips are showing, so "everything in Spine flagged as verify" is two clicks and then one action.

While studying: **space** reveals, **1–4** rate, **u** undoes, **s** skips.

## Part 7d — The question bank

**Question bank** on the home screen writes board-style multiple-choice questions from cards already in your deck, using your API key.

**Ten a day by default**, aimed by default at the sections costing you the most: accuracy over the last 30 days ranked against OITE weight, so a weak section worth 19% outranks an equally weak section worth 7%. Until you have answered about ten questions there is no accuracy to rank, so it ranks on blueprint weight alone and says so. The gear on the Questions screen sets the count (5 to 30), the style (mixed, vignettes, applied, or direct recall) and whether sections are chosen automatically or by you.

**Where the options come from.** Each question is built around one target card, and the model is given that card plus up to eight siblings — classification grades of the same system, cards sharing key terms, and the cards written either side of it in the deck, which are usually the same subject. Distractors are drawn from those siblings wherever one makes a genuinely tempting wrong answer, so a miss teaches a second real card. The model writes an option only when no sibling works, and those are marked **written** in the explanation. The line above the source cards tells you how many of the five came from your deck.

**Every option gets a rationale**, right and wrong, and the source cards are listed underneath — tap one to open the card. A question is only as accurate as the cards behind it, so if a card is wrong, fix it once and every future question built from it is right.

**Ask about this question** opens the same chat you have on cards, but it already knows the stem, the options, which one you picked, the answer key and the source cards. "Why not my answer?" needs no setup.

**Missing a question lapses its card** — the card behind it is rated Again and comes back in tomorrow's review, so the question bank feeds the scheduler rather than keeping a second set of progress. Turn it off in the gear if you would rather questions stayed separate.

**Review missed** replays the questions you got wrong, up to 20 at a time.

**If a set fails to generate**, the Questions screen shows exactly what the model sent back — which model answered, why it stopped, and the raw reply — under "What the model actually sent back". Most failures are the model ignoring the JSON format or spending its whole token budget thinking; the app retries once with a stricter instruction, salvages whatever complete questions are in a cut-off reply, and only then gives up. If the reply shows thinking blocks and no text, change the model in Settings.

Questions are generated fresh for each set, which costs roughly a cent for ten, and the last 200 are kept so you can revisit misses without seeing the same stems again. They need a signal; studying does not. Questions sync to Dropbox with everything else.

## Part 8 — Sharing decks

Settings → **Share a deck**: pick "My own cards", your edited built-in cards, or a whole domain, then **Export deck file**. Send the file to a co-resident; they use **Import a deck file** and the cards join their rotation as their own cards (duplicates skipped, no progress carried).

## Part 9 — Updating the app later

If an installed phone ever gets stuck on an old version, Settings → About → **Force update** throws away the cached copy of the app and downloads it again. Your cards, progress, edits and photos live in a different store and are not touched by it.

If you change any file (e.g. add cards to `cards.js`), also change `CACHE_VERSION` in `sw.js` (e.g. `orthodeck-v2`) before uploading to GitHub, or installed phones will keep the old cached copy. The app checks for a new version whenever it comes back to the foreground (an installed PWA is resumed from the app switcher, not reloaded, so a check that only runs on page load may never run), at most once every ten minutes. When it finds one it shows a bar at the bottom that stays until you tap **Reload** or dismiss it, and it activates the new version straight away, so the next time you open the app cold you are on the new build whether or not you tapped anything. Settings → About → **Check for updates** forces a check and tells you which build you are running.

The app shows the bar only when the version is genuinely different. It compares the version string rather than simply noticing that a worker installed, so re-installs of the same build (which iOS does on its own when it evicts the cached script) stay silent.

When adding cards to `cards.js`, add them at the **end** of a domain block. Card IDs come from their position, so inserting in the middle would shift progress onto the wrong cards.

## Caveats

- The seed deck was written as a study aid, not a clinical reference. Numbers and thresholds drift between sources and years — verify anything you'd act on.
- iOS can evict a PWA's stored data if the app isn't opened for several weeks and the phone runs low on space. Export a backup now and then.
- Built: FSRS scheduler with target retention, seed deck (1,891 one-fact cards), per-card editing/images, AI chat, chapter importer with review queue, web image search (Commons/Google), Dropbox sync and backup, desktop layout with multi-select, one-tap postpone, and a question bank with per-option explanations and chat. Not built: subspecialty "advanced" tiers and the curated "What's new" PubMed feed.
