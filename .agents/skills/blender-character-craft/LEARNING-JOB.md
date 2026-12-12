# Learning job (what the recurring scheduled task does)

Goal: keep extending [SKILL.md](SKILL.md) and [notes/](notes/) with what the Kenny Praise channel
teaches about Blender character creation, until the backlog in [LEDGER.md](LEDGER.md) is done.
Each run is a fresh session with no memory: **the repository is the only state.** Read the ledger first.

## Preflight (do this before anything else)

This job needs the **Firecrawl connector** (`alexandria_library_read`, provider `youtube-com`). Use ToolSearch to
find it. youtube.com is blocked by the sandbox network, so there is no fallback by direct fetch.
If the connector's tools are not available, **stop immediately**: change nothing, push nothing, and report
"Firecrawl connector missing on this scheduled task: add it at the routine's settings page on claude.ai/code/routines".
Do not substitute guesses or training-data knowledge about the channel.

## Per-run procedure

1. **Repo + branch.** Work in `Fatboy-HIM/Remotion-main`. If it is not checked out, attach it with
   `add_repo` (push access) and clone it. Use branch `claude/kind-einstein-ioh68e`:
   `git fetch origin claude/kind-einstein-ioh68e && git checkout claude/kind-einstein-ioh68e && git merge --ff-only FETCH_HEAD`.
   Push to no other branch. Open no pull request.
2. **Read** `.agents/skills/blender-character-craft/LEDGER.md` and `SKILL.md`.
3. **Discover new uploads.** Call Firecrawl `alexandria_library_read` with
   `{"provider":"youtube-com","capability":"videos/channel_videos","options":{"channel":"UCrVz7ar6TR_5RNrZuY8rS9Q"}}`,
   following `continuation` until you reach videos already in the ledger. (Also `videos/channel_live` for stream
   replays, once, if none are in the ledger yet.) Append unseen video ids to the ledger as `queued`, P2.
4. **Pick up to 3** `queued` videos: all P1 first (table order), then P2 (newest first). Skip nothing silently.
5. **Fetch each transcript**: `{"provider":"youtube-com","capability":"videos/video_transcript","options":{"video_id":"<id>","language":"en","text_only":true}}`.
   - Longer than ~60 min: use `per_page: 600` and take **one page per run**; set status `partial` and
     record `next page = N` under Progress. Mark `done` after the last page.
   - `has_transcript: false` → status `no-captions`. `speech_content: "low"` or `"none"` → status `no-speech`.
     Never write a note for these and never invent content.
   - On `upstream_blocked` / rate limit: leave the video `queued`, log it under Progress, and continue with the next.
6. **Write one note per video** at `notes/<video_id>-<slug>.md` using the same layout as the existing notes
   (source, processed date, areas, core idea, steps/rules, apply-when-generating, gaps).
   - **Own words only.** Do not paste transcript text; no quotes longer than a short phrase.
   - Captions lack visuals: do not guess shortcuts, brush names, or settings that were not said. Put what
     is missing under "Gaps".
   - Drop sponsor/promo segments and channel self-promotion.
   - Under ~60 lines per note.
7. **Merge into the playbook.** Update `SKILL.md`: add new principles, refine pipeline steps, remove
   duplicates, and flag contradictions explicitly instead of overwriting. Update the replication-readiness
   table counts. Keep SKILL.md focused; details belong in notes.
8. **Update the ledger** (status, note path, run log line with date and what was processed).
9. **Commit and push**: message `Blender craft: learn <video ids>`; push with up to 4 retries (backoff).
   If the push is rejected because the branch moved, `git fetch` + `git merge --no-edit FETCH_HEAD`, push again. Never force-push.
10. **Finish with a 3-line summary**: videos processed, new principles learned, queue remaining.

## Stop / cadence rules

- When no `queued` or `partial` videos remain: set the playbook's readiness table honestly, then switch this
  scheduled task to weekly with `update_trigger` (cron `CRON_TZ=UTC 17 3 * * 1`) so it only checks for new uploads.
- If three consecutive runs fail on fetching (not "no speech"), stop and report instead of retrying forever:
  disable this task with `update_trigger` (`enabled: false`).
- Cost: each transcript fetch uses Firecrawl credits (about 5 per call, plus the channel listing). Do not
  re-fetch videos that are already `done`/`no-speech`.

## Limits to keep stating in notes

This learns from spoken captions only. It cannot see the screen, so it will not capture exact UI steps,
and it cannot verify results by running Blender. "Replicate" here means: future sessions follow the same
workflow, order and principles, not that they reproduce the creator's finished artwork.
