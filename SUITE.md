# Markovski Systems suite structure

One umbrella, separate products. Each product keeps its own repository,
licence and releases so future products slot in cleanly.

**Suite v3 (aligned 31 Dec 2026): every product on the v3 line.**
Big v4 change planned for 2027: **Witnesr** joins the suite as the evidence layer — replayable verdicts, insurance/audit packs, cross-owner neutral records. *Scopr authorizes. Tripwr detects. Witnesr proves.*

| Product | Role | Repo | Version |
|---|---|---|---|
| Scopr | Authorize — authority & claims | markovskisystems/scopr | v0.3.13 |
| Tripwr | Observe + Detect — detection & auto-revoke | markovskisystems/tripwr | v0.3.2 |
| Witnesr | Prove — evidence layer | coming in Suite v4 (2027) | — |
| Demo / site | Show — trick the AI + Turf War | markovskisystems.github.io | Demo v3 |

Rules: incremental upgrades stay on the current line; a new major
version is reserved for something big, decided by Aleksandar.
Nothing publishes without his check and go-ahead.
