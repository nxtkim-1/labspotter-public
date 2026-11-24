# LabSpotter: architecture and decision record

The constraint: a model's claim and a person's confirmation are different kinds of record, and the system never lets one pose as the other.

## System walk

A 4-second clip goes through the frozen V-JEPA 2 encoder; the shipped head configuration joins the 1024-d encoder features with the checkpoint's 174-d logits (1198-d) and names the exact head file by SHA-256. The head's output is stored as a model claim, never as a finding. A code gate decides what becomes a pending_review alert. The operator's own notes, transcript edits and step taps are recorded separately. Everything lands in an append-only, hash-chained log; restoring a session re-verifies the chain and fails closed on any edit. Freeze/resume snapshots the bench, stores only the hash of the resume token, and blocks on unexplained differences until a person acknowledges them.

## Decision records

### D1. Append-only, hash-chained evidence store

- Problem: a saved session only has value if its history cannot be quietly rewritten.
- Choice: every record is a row in a `log` table whose hash chains to the previous row (sha256 over canonical JSON); rows are never updated (a status change is a new row, latest wins). Each run's head (seq, hash) is also written to an append-only JSONL sidecar, fsynced before the row commits, so truncating the newest rows still leaves a detectable mismatch. `load_run()` verifies both chains and raises on any edit, deletion or reordering (engine/store.py, engine/schema.py).
- Alternative: ordinary mutable tables with timestamps; rejected because edited history is indistinguishable from real history.
- Limits: this proves the record was not altered after writing; it does not prove the recorded event happened when claimed (the README says the same about save times).

### D2. Claims and confirmations are separate record types

- Problem: an action model's suggestion is useful only if a reviewer can tell it apart from what a person actually did.
- Choice: all classifier output is written with prefix `lab_action:` and status `unvalidated_model_claim`; the validated set stays empty, so every step gate stays UNVERIFIED. "No approval is ever written." (chain/action_clip.py module contract.) Transcripts arrive as editable drafts; only a user save makes them entries.
- Evidence: the model suggestion and the later confirmation or correction are preserved as separate records (README, "Keep your judgment separate").
- Not yet measured: the trained head scored 0.512 balanced accuracy on 229 official validation clips across 8 classes (README). Those clips have since been used in development, so this is not a blind test, and the 75% raw-accuracy target is not met. A fresh source-separated holdout is planned.

### D3. Frozen encoder, small replaceable head

- Problem: end-to-end training needs data and compute this project does not have; swapping heads should not mean touching the encoder.
- Choice: frozen V-JEPA 2 SSv2 encoder plus a StandardScaler + logistic-regression head for 8 lab-action classes. The active head is named by `heads/active.json` with its SHA-256; a missing or mismatched head stops the load rather than guessing a default.
- Evidence: measurement history in docs/VIDEO_ACTION_CHAIN.md and DEV_RESULTS_1427.md.
- Limits: CPU inference is about 1 min/clip (module doc); the head was pickled under scikit-learn 1.7.2 and loads on 1.6.1 with a warning (documented).

### D4. Freeze/resume gate fails closed, token stored as hash

- Problem: resuming interrupted bench work is exactly when stale assumptions cause mistakes.
- Choice: `freeze()` snapshots the newest checkpoint and returns a resume token; only the token's SHA-256 is stored, so the database alone cannot resume a run. `gate()` compares what the camera sees with the snapshot: moved, missing, extra tubes and colour difference (CIE76) block until acknowledged; a tube whose label cannot be read is noted unconfirmed and does not block by itself. `ack()` records who acknowledged what, append-only (engine/freeze.py).
- Not yet measured: the camera input (slots, printed numbers, colours) is currently a stub, "will come from SAM and the colour reader; here it is an input", and DE_TOLERANCE is a starting value to tune, not a measurement (module doc).

### D5. Voice and Meta features are narrow, gated, metered

- Problem: a hosted AI feature should not become a general-purpose proxy or an unbounded bill.
- Choice: voice_gate.py accepts only 16 kHz mono WAV up to 30 s, one fixed upstream URL and model, at most 40 calls per launch, billed per whole second at the published $0.18/hour, and is off unless the operator sets both enablement variables. The Meta key is read from the environment per call and never returned, logged or sent to the browser. The agent route is offline by default with a per-run spend cap (`--live` to enable).
- Evidence: the working voice demo used generated test audio through the real transcription route, not a physical-phone microphone test (README says so plainly).

### D6. Accounts without a framework

- Choice: stdlib-only accounts: scrypt password hashing with per-user salt, 32-byte session tokens stored as SHA-256, HttpOnly cookie, per (IP, username) throttling, optional invite code (auth.py).
- Limits: one SQLite file under the runs directory; on a host with an ephemeral disk accounts are lost on redeploy unless LABSPOTTER_RUNS points at a persistent disk (documented). No email, no password recovery.

## Interview questions this doc should let the owner answer

- A row is deleted from the middle of a run's log. Where does the next load fail, and why?
- Why does the validated set stay empty even when the model is confident?
- What exactly leaves the machine when voice is on, and what caps the cost?
