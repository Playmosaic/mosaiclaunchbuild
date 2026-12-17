# Mosaic Launcher

Custom launcher and first-run installer for https://playmosaic.fun/. The
`mosaiclauncher` submodule pins the source used by both programs. Initialize
it with `git submodule update --init --recursive`.

Set `EQUIL_BUILD` to the release number and build `MosaicLauncher` with
`cargo build --locked --release`. Build the `Mosaic` installer using
`cargo build --locked --release --manifest-path prestarter/Cargo.toml`.
GitHub Actions produces Windows, Linux and macOS artifacts.

The signed release, artifact objects and website downloads are published on the
Mosaic server. Treat `public_keys` as the installed launcher's trust anchors.
Keep the private signing key on the server.
