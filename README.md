# lathe-e2e-addbug-2

A tiny repo with one genuine bug, seeded for EPIC-02-TASK-11's real exit-criteria
validation pass (rerun with the token/cost/replay-link fix applied): `add()` in
`add.py` subtracts instead of adding, and `test_add.py` fails against the real,
currently-broken implementation.
