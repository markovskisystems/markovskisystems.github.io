# Markovski Systems suite structure

One umbrella, separate products. Each product keeps its own repository,
licence and releases so future products slot in cleanly.

**Suite v4.6 — one version for the whole suite.**

Versioning rule (1 Jan 2027): Markovski Systems versions the *suite*,
not individual products. Scopr, Tripwr, Witnesr and the Demo always carry the
same public version. Patches bump the whole suite together
(v4 → v4.1 → v4.2). Suite v4 lands with Witnesr joining
as the evidence layer. Internal package builds keep their own numbers in
changelogs; the public version is the suite version.
**Witnesr** is the evidence layer — hash-chained verdict ledger, replay, evidence packs, cross-owner neutral records. *Scopr authorizes. Tripwr detects. Witnesr proves.*

| Product | Role | Repo | Version |
|---|---|---|---|
| Scopr | Authorize — authority & claims | markovskisystems/scopr | Suite v4.6 |
| Tripwr | Observe + Detect — detection & auto-revoke | markovskisystems/tripwr | Suite v4.6 |
| Witnesr | Prove — evidence layer | markovskisystems/witnesr | Suite v4.6 |
| Demo / site | Show — Apple-style product site: Home + Scopr/Tripwr/Witnesr pages + real-data replay | markovskisystems.github.io | Suite v4.6 |

Rules: incremental upgrades stay on the current line; a new major
version is reserved for something big, decided by Aleksandar.
Nothing publishes without his check and go-ahead.
