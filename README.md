# ct-hosted-config — Tinfoil Containers config for the CT hosted runtime

This public repo exists because Tinfoil's verification chain requires the
`tinfoil-config.yml` to be PUBLIC: Tinfoil measures it at each release tag and
publishes the measurement to the Sigstore transparency log. The Docker image it
pins is referenced by `@sha256:` digest, so the image source may stay private.

**Contents policy: configuration only — zero secrets, zero client data, ever.**
Secrets are released at boot to the enclave via our own attestation-gated keyserver
(Tinfoil private-secrets beta), never through this repo.

## Files

- `tinfoil-config.yml` — the measured workload config (digest-pinned image, resource
  shapes measured into the release — create/deploy cannot override them)
- `.github/workflows/tinfoil-release.yml` — tag + dispatch release flow per Tinfoil docs

## Verification

Anyone can verify a running instance:

```
tinfoil attestation verify -e <host> -r <this-repo>@<tag>@sha256:<image-digest>
```

Debug-mode instances cannot attest (built-in negative control).

## CT context

Codex Triad (Electric Silver Technologies LLC) runs a confidential private-AI
offering: per-request signed receipts, fail-closed client-side verification,
client-held exit kits. This container is the second-source hosted runtime candidate
(primary = Phala dstack). Status and verdicts: see the CT project wiki.

---
*Status 2026-12-15: the template is committed with the image digest UNFILLED
(`FILL__…` placeholders) and NO release tags exist — Tinfoil measures at tags, so no
false measurement is possible. The digest pins after the pilot Hermes image builds
(P-steps in the CT build book); only then does v1.0.0 get tagged and measured.*
