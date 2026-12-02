# sn46-recall

The miner proxy's completion memory: the attempts it finished in the last 20 minutes, so a router
that crashed before its settlement reached disk can ask for them and settle them itself. Pure.

- `Recall`: a fixed-size ring in the order attempts finished. `record` adds a `Completion` and
  returns its sequence number; `page(router, since_ms, after, now_ms)` answers one router
  instance's completions, with the sequence number as the cursor.
- `entry(envelope, served, finished_at_ms)`: a `Completion` built from the envelope the proxy
  accepted, so it carries the billing fields and the bounds that limit what a lost attempt is paid.
- A full ring evicts its oldest entry and counts it (`evicted`); entries older than `KEEP_MS` are
  not answered; everything is lost on a restart (accepted).

## Build and test

```sh
cargo test
cargo +nightly fuzz run ring_model
```

Full house checks: `scripts/check-rust-quality.py --root <this clone>` from the v2 workspace.

Used by `sn46-miner-proxy`; the router reads it through the hop (`sn46-hop` in `v2-sn46-shared`).
Decisions: ADR 0006 (leases and spool), 0013 (hop crate and stream).
