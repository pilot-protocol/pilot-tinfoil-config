# Pilot connector enclave: Tinfoil configuration

This repository holds the configuration of Pilot's connector enclave on [Tinfoil Containers](https://docs.tinfoil.sh/containers/overview):
the container that runs an owner's chat-network connections in a confidential VM (AMD SEV-SNP), and seals every
message it receives to the owner's own devices before anything leaves it.

- `tinfoil-config.yml` is measured: its hash is part of the enclave's launch measurement, so the image digest and
  every setting in it are what a client verifies. Secrets are named here, never stored.
- Releases are made by the **Tinfoil Release** workflow (`.github/workflows/tinfoil-release.yml`, run with a
  version such as `v0.1.0`). It tags the commit and starts `tinfoil-release-publish.yml`, which measures the
  configuration and publishes the measurement as a Sigstore attestation signed by this repository's workflow at that
  tag. Both workflows are Tinfoil's template, unchanged.

## Verifying

A client checks, for the enclave it talks to: the SEV-SNP report's signature (AMD's key chain); that its measurement
is one this repository's release workflow signed at a `v…` tag and logged in Rekor; and that the TLS key it is
talking to is the one the report binds. `gh attestation verify` does the same by hand:

```sh
gh release download v0.1.1 --repo pilot-protocol/pilot-tinfoil-config --pattern tinfoil-deployment.json
gh attestation verify tinfoil-deployment.json --repo pilot-protocol/pilot-tinfoil-config \
  --predicate-type https://tinfoil.sh/predicate/snp-tdx-multiplatform/v1
```

The image itself is private; its digest is pinned here. The connector code is free software under the GNU Affero
General Public License v3.0; its source is offered to every user of the service.
