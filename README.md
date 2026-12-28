# Platform Plugins

Signed plugin repository for **Platform** (see the main repository `codehz12/platform`).

- Repository ID: `platform`
- Index URL: <https://raw.githubusercontent.com/codehz12/platform-plugins/main/index.json>
- Signature: `index.json.sig` (Ed25519 detached signature over the exact `index.json` bytes)
- Package URLs are relative to `index.json`.
- Public key: `public-key.txt` (base64 Ed25519 public key, also embedded in main config docs).

## Configure

```toml
[[pluginRepos]]
repoId = "platform"
indexUrl = "https://raw.githubusercontent.com/codehz12/platform-plugins/main/index.json"
publicKeys = ["<contents of public-key.txt>"]
```

Package source in the main repository: <https://github.com/codehz12/platform/tree/main/examples/plugins/echo>.

Current packages:

- `dev.example.echo-1.0.0.tgz` — minimal external plugin and declarative client extension.

## Trust and security

Only install packages you trust. Plugins run as the same Unix user as `platformd`; there is no OS sandbox. The index signature proves the package set came from the holder of the repository key, not that a plugin is safe. The private signing key is stored outside this repository and must be backed up by the maintainer.

## License

Repository metadata and packages are provided under the MITNC-1.1 license; see [LICENSE](LICENSE).
