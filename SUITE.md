# Markovski Systems suite structure

One umbrella, separate products. Each product keeps its own repository,
licence and releases so future products slot in cleanly.

**Suite v3 — one version for the whole suite.**

Versioning rule (1 Jan 2027): Markovski Systems versions the *suite*,
not individual products. Scopr, Tripwr and the Demo always carry the
same public version. Patches bump the whole suite together
(v3 → v3.1 → v3.2). The next major, **Suite v4.0**, lands when
Witnesr joins. Internal package builds keep their own numbers in
changelogs; the public version is the suite version.
Big v4 change planned for 2027: **Witnesr** joins the suite as the evidence layer — replayable verdicts, insurance/audit packs, cross-owner neutral records. *Scopr authorizes. Tripwr detects. Witnesr proves.*

| Product | Role | Repo | Version |
|---|---|---|---|
| Scopr | Authorize — authority & claims | markovskisystems/scopr | Suite v3 |
| Tripwr | Observe + Detect — detection & auto-revoke | markovskisystems/tripwr | Suite v3 |
| Witnesr | Prove — evidence layer | coming in Suite v4 (2027) | — |
| Demo / site | Show — trick the AI + Turf War | markovskisystems.github.io | Suite v3 |

Rules: incremental upgrades stay on the current line; a new major
version is reserved for something big, decided by Aleksandar.
Nothing publishes without his check and go-ahead.
