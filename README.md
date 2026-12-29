# setup-fwdi

Official GitHub Action for installing the native Rust Forward Intelligence CLI (`fwdi`) with fail-closed SHA-256 release verification and optional keyless GitHub Actions OIDC authentication.

## Usage

### Install Latest Verified Release

```yaml
steps:
  - uses: fwdi-ai/setup-fwdi@main
  - run: fwdi --version
```

### Pin Version & Authenticate via Keyless GitHub OIDC

```yaml
permissions:
  contents: read
  id-token: write

steps:
  - uses: fwdi-ai/setup-fwdi@main
    with:
      version: v0.2.3
      client-id: ${{ vars.FWDI_CLIENT_ID }}
      org-id: ${{ vars.FWDI_ORG_ID }}
  - run: fwdi auth whoami
```

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `version` | `latest` | Release tag from `fwdi-ai/fwdi-rs` (e.g. `v0.2.3` or `latest`). |
| `verify-checksum` | `true` | Fail-closed SHA-256 verification against the published `.sha256` release artifact. |
| `client-id` | `""` | Optional Forward Intelligence service account client ID for keyless GitHub Actions OIDC login. |
| `auth-url` | `https://auth.fwdi.ai` | Forward Intelligence OIDC issuer / token endpoint base URL. |
| `grid-url` | `""` | Optional control plane URL override. |
| `base-url` | `""` | Optional inference API URL override. |
| `org-id` | `""` | Optional Forward Intelligence organization ID. |
| `github-token` | `${{ github.token }}` | Token for GitHub Release API resolution. |

## Outputs

| Output | Description |
| --- | --- |
| `version` | Resolved `fwdi` CLI release tag. |
| `binary-path` | Absolute path to the installed `fwdi` binary. |

## License

Apache-2.0
