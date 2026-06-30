# zza-flclash-omnigent

Local integration files for running Omnigent on this machine with FlClash-managed proxy startup.

These are personal machine-level integration assets, not upstream Omnigent core files.

Included files

- `.local/bin/omnigent-preflight`
- `.local/bin/reset-omnigent`
- `.config/systemd/user/flclash-omnigent.service`
- `.config/systemd/user/README-flclash-omnigent.md`

Original live paths on the machine

- `/home/zza/.local/bin/omnigent-preflight`
- `/home/zza/.local/bin/reset-omnigent`
- `/home/zza/.config/systemd/user/flclash-omnigent.service`
- `/home/zza/.config/systemd/user/README-flclash-omnigent.md`

Purpose

- Starts Omnigent after FlClash proxy readiness.
- Works around `ALL_PROXY=socks://...` issues for local Omnigent management calls.
- Cleans stale daemon metadata and `local_server.pid` state.
- Provides a manual reset path for the local host/server pair.
