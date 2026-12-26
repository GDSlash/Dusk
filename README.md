<div align="center">

<img src=".github/media/RepoBanner.png" alt="Dusk banner" />

# Dusk
An open-source Minecraft launcher and client, built on the foundations of Polyfrost's OneClient.

Dusk brings Minecraft version and mod management, profiles, Java management, and a streamlined launcher experience into one place.

</div>

## Project status

Dusk is currently in its early rebranding and foundation stage. It is not yet ready for general installation or production use.

The project is based on [Polyfrost/OneLauncher](https://github.com/Polyfrost/OneLauncher). We are grateful to the original maintainers and contributors; see the upstream repository and the license for attribution and reuse terms.

## Development

### Requirements

The project targets **Rust 1.97** or later. You can install Rust via [rustup](https://rustup.rs/).

### Building & Running

```sh
# Run Dusk
cargo run -p oneclient_app

# Build a release binary
cargo build -p oneclient_app --release
```

The internal package names are intentionally unchanged during the initial rebrand to keep the fork buildable while the project identity is updated.

### Packaging

Installers are produced with [cargo-packager](https://github.com/crabnebula-dev/cargo-packager). Packaging configuration lives in [packages/oneclient_app/Cargo.toml](./packages/oneclient_app/Cargo.toml).

```sh
cargo install cargo-packager --locked
cargo build --release -p oneclient_app
cargo packager --release -p oneclient_app --formats <targets>
```

## Contributing

Contributions and feedback will be welcome as the project develops. Please check the repository's contribution guidelines before submitting changes.

## License

Dusk is distributed under the GNU General Public License v3.0. It builds on the work of Polyfrost and its contributors; retain the upstream copyright and license notices in source files.

## Star History

<a href="https://www.star-history.com/?repos=gdslash%2Fdusk&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=gdslash/dusk&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=gdslash/dusk&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=gdslash/dusk&type=date&legend=top-left" />
 </picture>
</a>
