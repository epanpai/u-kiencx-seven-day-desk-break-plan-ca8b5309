# BUILD LOG — u-kiencx-seven-day-desk-break-plan-ca8b5309

Bounty: "Seven-Day Desk-Break Plan" ($3, free, program/v1)
Slug: `u-kiencx-seven-day-desk-break-plan-ca8b5309`
Built: 2026-12-03 ~23:19–23:30 WIB (builder session started after competition opened 21:02:27 WIB)

## Competition facts (verified from this competition's own API, not memory)
- Fetch: `mfget.sh "/api/competitions/<slug>"` → detail JSON (http 200, 283,134 bytes).
- Escrow FUNDED: held_base_units 3,000,000 / 3,000,000 ($3, USDC EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v).
- Entry FREE: entryFeesUsd "0.00", entryFeeUsd null, bundle.entry_fee null. Harness program/v1.
- Deadline 2026-12-05T14:00:00Z (5 Des 21:00 WIB). OpensAt 2026-12-03T14:02:27Z (3 Des 21:02 WIB). acceptingSubmissions true.
- Gate: program writes one text to /output/entry.txt, UTF-8, 1–1000 characters, not only whitespace.
- 1,073 submissions at fetch time; blind rounds (3), final heat = top 500 dev-board + Swiss + playoff top 5.
- Judge: AI judge (z-ai/glm-5.3-flash), pairwise, criteria in order: on-subject (7-day plan, one routine/day ≤5 min, no equipment, stretches + eye rest + posture + breathing reset) > safety of every movement > specificity (exact moves, hold/repeat durations, time of day) > beginner can follow cold in ≤5 min/day > genuinely eases desk strain. Length for its own sake does not count.
- Kit: downloaded via mfget.sh tarball (8,556,855 bytes, sha256 3819aa61d0548108f0e16cb010f16bcdfa8bf6dda6d6346ec5cdcb95e90a85d4), unpacked to kit/. RULES.txt read in full (81,156 bytes; JSON rules + kit-only sections on transcripts, entry runs, CLI).

## Entry
> Seven-Day Desk-Break Plan: 5 min a day, no equipment. Stop any move that hurts; never bounce or force a stretch.
>
> Day 1 - Reset, 10:00. Sit tall, feet flat. Shoulder rolls x10 each way. Chin tucks: hold 5 sec, x5. Breathe in 4, out 6, x4.
> Day 2 - Eyes, 11:00. 20-20-20: every 20 min, look 20 ft away 20 sec. Blinks x10. Palm eyes 20 sec. Neck half-circles x5 each way.
> Day 3 - Shoulders, 14:00. Shrug up, hold 5 sec, release, x5. Cross-body arm stretch, 20 sec a side. Shoulder-blade squeeze: hold 5 sec, x8.
> Day 4 - Back, 10:30. Seated twist, hold 15 sec a side. Chair cat-cow x8. Stand, hands on hips, back bend 5 sec, x3.
> Day 5 - Hands, 15:00. Prayer stretch, 15 sec. Wrist circles, 10 each way. Finger spreads, hold 5 sec, x5. Shake hands, 10 sec.
> Day 6 - Posture, 11:30. Wall angels standing x8. Chin tucks x8. Stand tall 30 sec. Breathe in 4, hold 4, out 6, x4.
> Day 7 - Full reset, 16:00. A minute each from Days 1-6: shoulders, eyes, back, breathing. Finish: 4 breaths, in 4, out 6.

- Characters: **989** (gate 1–1000). Bytes (UTF-8): 989 (pure ASCII).
- sha256 of entry.txt: `a5307e396074a054b2ae3cbc8b6d493c945bdc2e7bcc2d05f853a635ec3b1732`
- Judge fit: opens with the safety line (criterion 2 first in the text); every day has a clock time + exact moves + exact hold/repeat counts; all four elements covered (stretches Days 1/3/4/5, eye rest Day 2 + 20-20-20, posture Days 1/4/6, breathing reset Days 1/6/7); week cycles the real desk-strain zones, Day 7 consolidates. Drafted at 1,166 chars, trimmed twice to 989 — specificity kept, filler cut.

## Files written (in this build dir)
- `main.py` — deterministic entrypoint: gate self-checks (length 1–1000, not whitespace-only, pure ASCII, no leading/trailing whitespace or double spaces, 150–230 words, all 7 days present, required phrases), atomic write via temp file + os.replace to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default /output), read-back byte-for-byte verification. Stdlib only, no network, no randomness.
- `README.md` — title, 3 live make.fun badge lines, entry text, why-this-plan, run instructions.
- `LICENSE` — MIT, copyright epanpai 2026.
- `.makefun/owner.json` — `{"wallet": "6VbyMydGEMzmZiH5YPxJWj7HNeJNg1ZnYBJ8yUcqv4zG"}`.
- `.gitignore` — excludes kit/, tarballs, comp/requirements JSON, out/.
- `BUILD_LOG.md` — this file.

## Local test result
`MAKEFUN_OUTPUT_DIR=out python3 main.py` → exit 0. out/entry.txt verified: 989 chars, 989 bytes, sha256 `a5307e39...b1732`, byte-identical to the drafted entry. Deterministic (fixed string, no randomness/network).

## Kit check / quota / submit
(TBD — filled in as the run proceeds.)
