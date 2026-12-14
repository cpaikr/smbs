# Working on SMBS

Read [ARCHITECTURE.md](ARCHITECTURE.md) for package boundaries and
[docs/source-contract.md](docs/source-contract.md) for the source's wire format.

- Keep retrieval and parsing in `crates/smbs`. Preserve the distinction between
  daily, monthly average and month-end rates, including their quoted units and
  missing periods. Cover parser changes with fixtures.
- Keep command behavior and export formats in `crates/smbs-cli`. Check JSON
  compatibility, including `metadata.contractVersion`, and affected CSV and
  XLSX outputs when changing the data model.
- Edit `skill/smbs/SKILL.md` and its supporting files here. Check user-facing
  examples against [README.md](README.md) and the CLI.

## Verification

Use loopback fixtures for integration tests. Only disable request pacing for
fixtures. Keep live source checks separate.

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features --locked
cargo test --workspace --all-features --locked
```
