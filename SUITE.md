# Markovski Systems suite structure

One umbrella, separate products. Each product keeps its own repository,
licence and releases so future products slot in cleanly.

**Suite v3 (aligned 31 Dec 2026): every product on the v3 line.**
Big v4 change planned for 2027: new product joins the suite.

| Product | Role | Repo | Version |
|---|---|---|---|
| Scopr | Authorize — authority & claims | markovskisystems/scopr | v0.3.9 |
| CyberGuard | Observe + Detect — detection & auto-revoke | markovskisystems/CyberGuard | v0.3.0 |
| Demo / site | Show — trick the AI + Turf War | markovskisystems.github.io | Demo v3 |

Rules: incremental upgrades stay on the current line; a new major
version is reserved for something big, decided by Aleksandar.
Nothing publishes without his check and go-ahead.
