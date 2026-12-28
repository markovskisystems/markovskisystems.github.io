# Markovski Systems suite structure

One umbrella, separate products. Each product keeps its own repository,
version line, licence and releases so future products slot in cleanly
without mixing into existing ones.

| Product | Role | Repo | Version line |
|---|---|---|---|
| Scopr | Authorize | markovskisystems/scopr | v3 (ahead) |
| CyberGuard | Observe + Detect | markovskisystems/CyberGuard | v2 |
| Demo / site | Show | markovskisystems.github.io | v2 |
| Future product | Prove (Blackbox, reserved) | own repo when built | starts at v1 |

Rules: incremental upgrades stay on the current line; a new major
version is reserved for something big, decided by Aleksandar.
Nothing publishes without his check and go-ahead.
