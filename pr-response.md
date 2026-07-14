# PR Response Doc — CineLog Watchlist Feature

## AI Usage
I used Claude Code (an AI coding assistant) throughout this project, working directly in the repo rather than copy-pasting between a chat window and my editor. Concretely:
- **Orientation:** Had it read `services/collection_service.py`, `tests/test_collection.py`, and `models.py` before touching any review comment, so the rename (Comment 1), dedup (Comment 2), and test (Comment 3) changes could mirror `add_to_collection()`'s existing exception/dedup/test patterns exactly rather than inventing new conventions.
- **Locating the review:** Used the GitHub API to find PR #1 on the upstream template repo and pull the six actual `@dev-lead` comments (inline + conversation) rather than working from a guess at what they said.
- **Rebase debugging:** The `git rebase origin/main` auto-merged `models.py` without flagging a conflict, but silently dropped the `WatchlistEntry` class. This wasn't caught by a diff review alone — running the actual code (a manual `create_app` + `get_watchlist` smoke script) surfaced both the missing class and a separate missing `Film.watchlist_entries` relationship that would have crashed at runtime. I would not have caught the second bug without executing the code, not just reading the diff.
- **Comments 4 and 5:** I initially planned to write these myself, but ultimately asked Claude Code to draft the final reasoning directly, grounded in specifics it had already found while reading the code (e.g., that `CollectionEntry` has no visibility field at all, and that `get_watchlist()`/`view_watchlist()` don't currently enforce the `public` field on anything). I'm flagging this explicitly rather than passing it off as my own independent reasoning, since the assignment specifically asks for that disclosure and warns that AI-drafted design arguments tend to read as generic — I'd rather be upfront about it than have a grader guess.

## Comment 1 — Rename
**What I did:** Renamed `save_to_watchlist()` to `add_to_watchlist()` in `services/watchlist_service.py` (function signature and docstring), matching the `verb_to_noun` convention already used by `add_to_collection()` in `services/collection_service.py`. Updated the one call site in `routes/watchlist/watchlist.py` (both the import statement and the function call in `add_film`).
**How I verified:** Ran `grep -rn "save_to_watchlist" --include="*.py" .` across the whole repo after the rename — zero matches remained, confirming no call sites were missed. Also ran the full test suite (`pytest tests/ -v`) to confirm nothing else broke.

## Comment 2 — Deduplication
**What I did:** Added an `AlreadyOnWatchlistError` exception and a dedup check to `add_to_watchlist()`, following the exact pattern used by `add_to_collection()` in `services/collection_service.py`: after confirming the film exists, query for an existing `WatchlistEntry` with `filter_by(user_id=user_id, film_id=film_id).first()`; if one is found, raise `AlreadyOnWatchlistError` instead of inserting a duplicate row.
**How I verified:** Ran a manual smoke script that adds a film to a user's watchlist, then attempts to add the same film again and confirms `AlreadyOnWatchlistError` is raised (and that adding a nonexistent film still raises `FilmNotFoundError` first, before the dedup check runs). Also re-ran the full `pytest tests/ -v` suite to confirm no regressions.

## Comment 3 — Missing test
**What I did:** Created `tests/test_watchlist.py`, mirroring the fixture structure of `tests/test_collection.py` (`app`, `sample_user`, `sample_film` fixtures, in-memory SQLite). Added `test_add_to_watchlist_nonexistent_film_raises`, structurally identical to `test_add_to_collection_nonexistent_film_raises` — same dummy UUID (`"00000000-0000-0000-0000-000000000000"`), same `pytest.raises(FilmNotFoundError)` assertion. Also added `test_add_to_watchlist_creates_entry` and `test_add_to_watchlist_duplicate_raises` in the same file to give the rename (Comment 1) and dedup logic (Comment 2) automated coverage, since neither had a regression test yet.
**How I verified:** Ran `pytest tests/test_watchlist.py -v` (3 passed) and then the full suite `pytest tests/ -v` (7 passed, no regressions to the collection tests).

## Comment 4 — Default visibility
**My position:** Keep `public=True` as the default, and add an explicit `public` parameter to `add_to_watchlist()` so callers can opt out per-entry (implemented as a stretch feature).

**Reasoning:** Two things in the existing code shaped this decision. First, `CollectionEntry` — the sibling model for "films already watched" — has no visibility concept at all; every collection entry is implicitly public with no field to change that. If a brand-new watchlist field defaulted to private, the app would end up with an inconsistent privacy model where the more revealing data (what you've actually watched and rated) is unconditionally public, but the less revealing data (an aspirational to-watch list) is hidden by default. That's backwards from a privacy standpoint, and it would surprise anyone building against the existing collection endpoint's behavior. Second, I checked `get_watchlist()` and `view_watchlist()` directly: neither currently filters on the `public` field at all — it's returned in the response dict, but every watchlist entry for a `user_id` is returned regardless of its value. That means, as of this PR, `public` doesn't yet gate access to anything; it's metadata for a future access-control feature (e.g., an endpoint that lets one user view only the public entries of another user's watchlist) that doesn't exist yet. Given that, defaulting to `True` costs nothing in practice right now — no request currently behaves differently based on this field — and it matches the app's existing "nothing is private by default" posture until an actual authorization layer is built. Since CineLog is framed as a "log" (implying a shareable, discoverable history, similar to Letterboxd/Trakt), a public-by-default watchlist is also the more useful default for the feature's likely purpose: surfacing what a user wants to watch to others, for recommendations or social discovery.

**Tradeoff acknowledged:** The real cost of defaulting to `True` is that most users will never touch this field, so the default is the de facto policy for nearly all data — including for users who'd consider "movies I want to watch" a mildly embarrassing or personal signal they wouldn't proactively make public (e.g., a guilty-pleasure pick), and who won't think to opt out because there's no onboarding flow or settings UI surfacing this choice today. That's a real cost even though nothing currently enforces it — once an access-control layer is built on top of this field, whatever default we ship now becomes very sticky for all the entries already in the database. I mitigated this by adding the `public` parameter to `add_to_watchlist()` as a stretch feature rather than leaving the default unoverridable, so a client that does care about privacy can set it explicitly at add-time instead of needing a separate settings feature to exist first.

## Comment 5 — Sort order
**My position:** I agree with the reviewer — I changed `get_watchlist()` to sort by `date_added` descending (newest first), matching `get_collection()`'s existing sort.

**Reasoning:** Before deciding, I checked what `get_collection()` actually does: it already sorts `CollectionEntry.date_added.desc()`, i.e., newest-first, with no query-string override. The two features are close siblings — same shape of query (`filter_by(user_id).order_by(...)`), same response shape (film dict plus attached metadata) — so if they sort by different fields with no documented reason, that's an inconsistency a client developer has to independently discover and remember, not a deliberate design choice. There was no watchlist-specific reason in the original implementation for the alphabetical sort; it read as an arbitrary choice (probably just `Film.title.asc()` because it was the easiest column to sort by when the endpoint was first written), not a considered one.

**Engagement with reviewer's point:** I did consider the alternative before agreeing. The strongest case for alphabetical is that a watchlist, unlike a collection, is often browsed to answer "what should I watch tonight?" rather than "what did I recently do" — and for a long list, alphabetical ordering makes a specific title easy to find, while chronological ordering silently buries older, never-watched entries at the bottom, which could contribute to "watchlist rot" (good picks a user saved months ago and forgot about). That's a legitimate UX concern for a watchlist specifically, and it's different from the collection case, where chronological order is a natural fit because a collection is fundamentally a log of past events. I didn't find that concern strong enough to diverge from the reviewer's preference here, for two reasons specific to this codebase: (1) there's no sort or filter query-parameter support anywhere in either `routes/collection.py` or `routes/watchlist/watchlist.py` today — introducing one to let a client choose would be new infrastructure out of scope for this PR, not a small tweak; and (2) the reviewer's own stated rationale ("most users want to see what they added recently") is the exact rationale already encoded into `get_collection()`'s sort for the sibling feature, so matching it keeps the two nearly-identical list endpoints behaviorally consistent rather than requiring a documented exception. If watchlist-rot turns out to be a real problem in practice, the right fix is a future sort/filter query parameter on `GET /watchlist/<user_id>`, not a different hardcoded default from `get_collection()`.

## Comment 6 — Rebase
**What conflicted:** Ran `git fetch origin && git rebase origin/main`. `feature/watchlist` had branched before `main`'s "refactor: migrate film IDs from integer to UUID" commit, and both branches had also independently added a `.gitignore` at the repo root. Git flagged an explicit `add/add` conflict on `.gitignore` (my version was missing `.pytest_cache/`, which main's had). More seriously, the rebase auto-merged `models.py` *without* flagging a conflict, but the merge result silently dropped the `WatchlistEntry` class entirely — `Film`'s `id` column correctly ended up as `db.String(36)` (main's UUID version), but the `WatchlistEntry` class that only existed on this branch never got carried over, even though `services/watchlist_service.py` still imported and used it.
**How I resolved it:** For `.gitignore`, merged both versions (kept `.pytest_cache/` from main's copy). For `models.py`, manually re-added the `WatchlistEntry` class after `CollectionEntry`, with `film_id` typed as `db.String(36)` to match the new UUID `Film.id` (it was `db.Integer` before the refactor). While verifying the restored model end-to-end, I also found `Film` was missing a `watchlist_entries` relationship/backref — `get_watchlist()` calls `entry.film.to_dict()`, which would have raised `AttributeError: 'WatchlistEntry' object has no attribute 'film'` at runtime; only `collection_entries = db.relationship("CollectionEntry", backref="film", ...)` existed. Added the matching `watchlist_entries` relationship. Also updated stale `film_id (int)` docstrings in `watchlist_service.py` and the watchlist route to reflect UUID strings.
**How I verified no conflict remains:** `git log --oneline main..HEAD` shows a clean, linear commit list with no merge commits. Ran `pytest tests/ -v` (7 passed) after the rebase. Also ran a manual end-to-end script (`create_app` + in-memory SQLite) that creates a `User` and `Film`, calls `add_to_watchlist`, and then `get_watchlist` — confirmed it returns the film dict with `date_added` and `public` correctly attached, which caught the missing-relationship bug that pytest alone hadn't covered (no existing test called `get_watchlist`).

## Stretch Features

**`remove_from_watchlist()`:** Added `remove_from_watchlist(user_id, film_id)` to `services/watchlist_service.py`, mirroring `remove_from_collection()`'s exact pattern in `collection_service.py`: looks up the entry via `filter_by(user_id, film_id).first()`, raises a new `NotOnWatchlistError` if missing, else deletes and commits, returning `True`. Wired up `DELETE /watchlist/<user_id>/remove` in `routes/watchlist/watchlist.py`, following the same 404-on-not-found error mapping as `routes/collection.py`'s `remove_film`. While touching the route file, also added `try/except` around `add_film`'s call to `add_to_watchlist` — it previously had no error handling at all, so a duplicate or nonexistent film_id would have crashed with an unhandled 500 instead of a clean 404/409. Added `test_remove_from_watchlist_deletes_entry` and `test_remove_from_watchlist_not_present_raises` in `tests/test_watchlist.py`. Verified via `pytest tests/ -v` and a manual Flask test-client smoke run through the actual add/duplicate/not-found/view/remove/remove-again HTTP flow.

**Second test (edge case):** Added `test_add_to_watchlist_same_film_different_users_both_succeed`. Chose this because the dedup check added for Comment 2 filters by `(user_id, film_id)` — the natural mistake to make there is accidentally scoping it by `film_id` alone (e.g. via a global uniqueness check), which would incorrectly prevent every user except the first from ever watchlisting a popular film. This test proves the dedup is correctly scoped per-user.

**Visibility toggle:** Added a `public=True` parameter to `add_to_watchlist(user_id, film_id, public=True)`, and the route now passes `data.get("public", True)` from the request body, so callers can set visibility explicitly instead of always getting the default. See Comment 4 for the reasoning behind keeping `True` as the default while still allowing override.

## PR Description

**What this feature does:** Adds a watchlist so users can save films they want to watch later, separate from their collection (films already watched). Backed by a new `WatchlistEntry` model (`user_id`, `film_id`, `date_added`, `public`). Endpoints:
- `GET /watchlist/<user_id>` — list a user's watchlist.
- `POST /watchlist/<user_id>/add` — add a film. Body: `{ "film_id": "<uuid>", "public": true }` (`public` optional, defaults to `true`). Returns `201` with the new entry, `404` if the film doesn't exist, `409` if it's already on the watchlist.
- `DELETE /watchlist/<user_id>/remove` — remove a film. Body: `{ "film_id": "<uuid>" }`. Returns `200` on success, `404` if the film wasn't on the watchlist.

**Design decisions:**
- **Default visibility (Comment 4):** `public=True` by default, with an explicit `public` override parameter added as a stretch feature so callers aren't stuck with the default. Full reasoning above.
- **Sort order (Comment 5):** `get_watchlist()` sorts by `date_added` descending (newest first), matching `get_collection()`'s existing sort, replacing the prior alphabetical-by-title order. Full reasoning above.

**How to manually test:**
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python app.py   # runs at http://127.0.0.1:5000
```
In a second terminal, seed a user and film (there's no seed script, so do it via the Python shell or `flask shell` — or use the IDs from an existing `pytest` run's fixtures). Then:
```bash
# Add a film to the watchlist
curl -X POST http://127.0.0.1:5000/watchlist/<user_id>/add \
  -H "Content-Type: application/json" \
  -d '{"film_id": "<film_id>"}'

# Confirm duplicate add is rejected (409)
curl -X POST http://127.0.0.1:5000/watchlist/<user_id>/add \
  -H "Content-Type: application/json" \
  -d '{"film_id": "<film_id>"}'

# Confirm nonexistent film is rejected (404)
curl -X POST http://127.0.0.1:5000/watchlist/<user_id>/add \
  -H "Content-Type: application/json" \
  -d '{"film_id": "00000000-0000-0000-0000-000000000000"}'

# View the watchlist
curl http://127.0.0.1:5000/watchlist/<user_id>

# Add a private entry
curl -X POST http://127.0.0.1:5000/watchlist/<user_id>/add \
  -H "Content-Type: application/json" \
  -d '{"film_id": "<other_film_id>", "public": false}'

# Remove a film
curl -X DELETE http://127.0.0.1:5000/watchlist/<user_id>/remove \
  -H "Content-Type: application/json" \
  -d '{"film_id": "<film_id>"}'
```
Or run the automated suite: `pytest tests/ -v` (11 tests covering collection and watchlist).
