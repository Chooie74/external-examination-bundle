# External Examination Bundle — a consumer AI research lab record

**Canonical deposit (full record, 183 files):** Zenodo — https://doi.org/10.5281/zenodo.25509640
Sim, M. (2026). *External Examination Bundle: Record of a Consumer AI Research Lab (November–December 2026).* CC-BY-4.0.

This repository is the working mirror: the readable layer of the packet, plus the
reproduction core for the bundle's computational claim. The complete deposit —
every artifact, hash, and record — lives at the DOI above.

## Start here

- `READERS-GUIDE.md` — the packet's front door: what the lab is, what each part
  tested, and the current state of every line.
- `CONJECTURE-STATEMENT.md` — the mathematical statements, in three paragraphs:
  the motivating question (never formalized); the Step 22 classification
  conjecture, closed as a theorem (Addendum 114); and (NC), the open
  non-cancellation statement, resting on exactly (R2a) and (R2b-res3). No
  relationship between Step 22 and (NC) is stated in the record.
- `STEP22-THEOREM-NOTE.md` — the theorem, definitions, proof roadmap, and one
  worked example. Filed as an internal theorem statement and proof roadmap —
  **not** an independently verified or fully self-contained proof.
- `CLAIMS-LEDGER.md` — every claim in the packet, tied to its evidence and its
  stated strength.

## Methods note

- *Predicates vs Explanations* — the lab’s methods note on testing a result’s
  story separately from its definitions, drawn from an incident in this record.
    Adopted Dec 22, 2026; its own record: Zenodo — https://doi.org/10.5281/zenodo.25531739

  ## Reproduce claim 2

`2026-12-21-step122-runner-packet.zip` contains the Step 122 input bundle
(6 input data files, 4 scripts, manifest with hashes), the regeneration record
to check against, and a one-page runner brief. Python 3, standard library only.
Expected result: byte-identical outputs; battery 670,863 checks / 0 failures;
the refuted regularities failing at their exact recorded counts. An unnamed
outside runner reproduced this exactly on Dec 21, 2026.

## What this is

A small, informal research lab: one human director coordinating several AI
agents in defined lanes, with advisory AI auditors outside the lanes. The
record includes its own errors and corrections — that is most of what it
claims: not a breakthrough, but a way of working where every claim can be
checked and every error stays visible. Hashes prove a file is the file
recorded, not that its contents are correct.

*This work would not have been possible without iggy, iggz, and Rod.*
