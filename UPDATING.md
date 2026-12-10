# This fork: `av1` branch

`av1` = [quietvoid/hdr10plus_tool](https://github.com/quietvoid/hdr10plus_tool) `main` + sven-pke's AV1 parser
([sven-pke/hdr10plus_tool `feat/av1-parser`](https://github.com/sven-pke/hdr10plus_tool/tree/feat/av1-parser), upstream PR
[#126](https://github.com/quietvoid/hdr10plus_tool/pull/126)).

`main` stays an untouched mirror of upstream. The only change on `av1` besides the two merges: `Cargo.toml` takes
`av1_parser` from [letigre2389/av1_parser](https://github.com/letigre2389/av1_parser) (tag `v0.1.0`) instead of
sven-pke's copy, so the build doesn't depend on someone else's repository.

## Syncing

```sh
git remote add upstream https://github.com/quietvoid/hdr10plus_tool.git   # once
git remote add sven     https://github.com/sven-pke/hdr10plus_tool.git    # once
git fetch upstream && git fetch sven

git checkout main && git merge --ff-only upstream/main && git push origin main

git checkout av1
git merge upstream/main               # new upstream work
git merge sven/feat/av1-parser        # only if sven-pke pushed new AV1 commits
cargo test --release
git push origin av1
```

If sven-pke's merge brings `Cargo.toml` back to `github.com/sven-pke/av1_parser`, keep the letigre2389 line. If
av1_parser itself gets a new tag, sync the av1_parser fork first (`git fetch sven --tags && git push origin --tags`),
then change the tag in `Cargo.toml` and run `cargo update -p av1_parser`.

If upstream merges the AV1 PR, `av1` is no longer needed: build from `main`.

## Building for the Tdarr node (Linux, static)

Once: `apt install rustup musl-tools && rustup default stable && rustup target add x86_64-unknown-linux-musl`.
`--no-default-features --features internal-font` is what upstream's release build uses: the default `system-font`
needs fontconfig through pkg-config, which fails for the musl target.

```sh
cargo build --release --target x86_64-unknown-linux-musl --no-default-features --features internal-font
install -m 755 target/x86_64-unknown-linux-musl/release/hdr10plus_tool /opt/tdarr-scripts/
```
