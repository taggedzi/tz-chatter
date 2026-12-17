# Dependency maintenance

Keep dependency updates reviewable and preserve any security backports until an upstream replacement is verified.

## Before updating

1. Inspect this document for any active source patch before changing a lockfile. There is no vendored crate override.
2. Inspect the dependency tree and platform scope. A dependency may be reachable only on Linux, macOS, or Windows through a platform-specific Tauri backend.
3. Read the upstream changelog and advisory before changing a version or removing a patch.

## After updating

Run the applicable checks from the repository root:

```sh
npm ci
npm run test:unit
npm run lint
npm run typecheck
npm run build
cargo fmt --manifest-path src-tauri/Cargo.toml --all -- --check
cargo test --locked --manifest-path src-tauri/Cargo.toml
cargo clippy --locked --manifest-path src-tauri/Cargo.toml --all-targets -- -D warnings
cargo audit --file src-tauri/Cargo.lock
```

For Linux dependency or GTK/Tauri changes, also run the optimized safety regression:

```sh
cargo test --locked --release --manifest-path src-tauri/Cargo.toml -p glib-variant-regression
cargo tree --locked --manifest-path src-tauri/Cargo.toml --target x86_64-unknown-linux-gnu -i glib
```

Review the lockfile diff for unrelated upgrades, run `git diff --check`, and record the versions, advisories, platform checks, and any unavailable environments in `docs/STATUS.md` and `docs/HANDOFF.md`.

## GLib variant iterator

The Linux desktop stack resolves crates.io `glib` 0.22 through Tauri 2.13, GTK 0.19, and WebKitGTK 4.1 bindings 3. RustSec marks RUSTSEC-2024-0429 patched in `glib` >= 0.20.0; `glib` 0.22.11 contains that fix (`let mut p` and `&mut p` in `variant_iter.rs`). There is no `[patch.crates-io]` override and no vendored glib. `glib-macros` 0.22 and `gtk3-macros` 0.19 do not depend on `proc-macro-error`.

The optimized `glib-variant-regression` member depends on `glib` 0.22 and must stay on the same series the application links. Do not add a second glib line or restore the 0.18.5 patch while this stack is in use. Before a later Tauri or GTK upgrade, confirm `cargo tree --locked --manifest-path src-tauri/Cargo.toml --target all -i glib` shows no version below 0.20 and that `proc-macro-error` is absent from the lockfile.
