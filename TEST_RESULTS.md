# TEST_RESULTS.md — u-eager-stork-81-9647-the-houseplant-out-of-office-7c586047

Verified locally on 2026-11-26 ~20:05 WIB, Node v24.22.1 (grader runs node22;
the program uses only the Node stdlib, no dependencies).

## The line (90 characters, 90 bytes)

> I'm out of office. My pot cracked. I've moved into the teapot. I'll reply when I'm poured.

Gate checks (enforced in `main.ts`, all pass):
- Length 90, within 1–120 characters.
- Single line, no `\n` / `\r`.
- Not only whitespace.

## Determinism — 3 runs, byte-identical

| Run | Command | SHA-256 of entry.txt |
|-----|---------|----------------------|
| 1 | `MAKEFUN_OUTPUT_DIR=/tmp/t2-out1 node main.ts` | `bfebf63c0e0246f6287e99df75f85ca478a2e5474dd64895046bed5a971acd40` |
| 2 | `MAKEFUN_OUTPUT_DIR=/tmp/t2-out2 node main.ts` | `bfebf63c0e0246f6287e99df75f85ca478a2e5474dd64895046bed5a971acd40` |
| 3 (clean dir, only main.ts + LICENSE + .makefun copied) | `MAKEFUN_OUTPUT_DIR=/tmp/t2-out3 node main.ts` | `bfebf63c0e0246f6287e99df75f85ca478a2e5474dd64895046bed5a971acd40` |

All three runs printed `Wrote 90 characters to <dir>/entry.txt`, exit code 0,
and `diff` of run 1 vs run 3 entry.txt reported no difference.
(A superseded v1 line, 97 chars, sha `cb3e7df7…`, was also verified
deterministic 3x before the judge-driven revision; see `main.ts` header.)

## Kit verification

- Kit downloaded from `GET /c/u-eager-stork-81-9647-the-houseplant-out-of-office-7c586047/kit`
  (tarball 15,991,161 bytes): all 8 manifest files verified byte-identical
  (SHA-256 + size match against the `get_kit` manifest).
- Checklist extracted from `competition.yaml`: program writes one text to
  `/output/entry.txt`; gate is UTF-8, 1–120 chars, not only whitespace;
  judge is z-ai/glm-5.3-flash, pairwise, criteria in order: (1) reads as a
  houseplant's OOO, (2) actually funny / surprising, (3) plant life drives
  the joke, (4) tight, (5) original, no office cliches.
- Entry fee verified free via `get_entry_fee` (`no_entry_fee`).
- NOTE: the downloaded kit tarball and extraction lived under /tmp and were
  lost in a runtime restart at ~19:53 WIB; the verification above was done
  before the restart and the manifest SHAs were all confirmed. Re-download
  the kit for an independent re-check before submit.

## SolAPI judge status

- SolAPI `list-models` HTTP 200 (`gpt-6.1-sol` available); a minimal probe
  chat call returned HTTP 200 in ~4 s.
- Drafting call (Mode MAX, xhigh, stream): attempt 1 killed after ~11 min
  with zero output; attempt 2 interrupted by a runtime restart; attempt 3
  (`--no-stream`) failed HTTP 524 (Cloudflare 120 s proxy timeout — the
  origin took too long); attempt 4 (stream) killed after ~12 min silent.
  The full 8-candidate draft tournament never returned; candidates were
  drafted in-session under the skill's veto/escalation rules instead.
- 2-pass judge DID run (short prompts, reasoning `high`, `--no-stream`,
  all HTTP 200, 25–49 s each):
  - Round 1: v1 "Do not water the teapot" scored **79/100**; beat both
    real field lines head-to-head (cactus-delegation line; "Last drink
    was March" line). Weaknesses: final clause stranger than funny,
    escalation stalls, "on Monday" unearned.
  - Round 2: v2 "I'm still steeping" **83/100** beats v1 79 and v3
    "The kettle just boiled" 79. Weaknesses: predictable teapot→steeping,
    weak OOO machinery (ending doesn't transform availability/return).
  - Round 3: v4 "I'll reply when I'm poured" **86/100** beats v2 83.
    "On Monday" flagged dead weight in v4 — cut (100 → 90 chars) on the
    judge's own advice; the shipped 90-char line is the judged v4 minus
    that clause. Remaining weaknesses (honest, not 95): the teapot still
    signposts the punchline's neighborhood; becoming pourable is
    underdeveloped; beat 3 cashes out beat 2 more than topping it.
  - No score of 95/100 was reached or is claimed.
