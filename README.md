# Salue Public Registry

The public mirror of every artifact a verifier needs to check a Salue ID — the signing keys, the JSON-LD vocabulary, and (later) the daily revocation + supersession bitstring lists.

This repository is the "yours forever" insurance. The primary serving location for these artifacts is `https://salue.id/.well-known/did.json`, `https://salue.id/context/v1.jsonld`, etc. This repo is the second copy: anyone with a Salue ID can verify it cryptographically against the bytes here even if `salue.id` is offline.

## Contents

### `.well-known/did.json`
The DID document for `did:web:salue.id`. Lists every signing key — current and retired — so historical credentials continue to verify forever. See the [W3C DID Core 1.0 spec](https://www.w3.org/TR/did-core/) for the resolution algorithm.

### `context/v1.jsonld`
The JSON-LD vocabulary that defines every `salue:*` term used inside Salue ID credentials. Referenced as the second entry in every credential's `@context` array. SHA-256: `1022d55bfedfa7cf67251385682f8fdca464c380764bdac416d77d7e669b2c80`.

### `keys/salue-credential-signing-key-v1-public.pem`
The raw PEM of the first Salue signing key (id `#key-2026-01`). Ed25519 public key in SPKI format, exactly as returned by AWS KMS `GetPublicKey`. The private half lives in AWS KMS in `eu-west-3` and never leaves.

The multibase form of this same key, as it appears in the DID document, is `z6MkrynkMA6PnGdBzucJdyHRAzL4FGatfHUJHqNj5UQDMdvS`.

### Coming soon
- `revocation/YYYY-MM` — daily-snapshot bitstring credentials (W3C Bitstring Status List 2024).
- `supersession/YYYY-MM` — companion bitstring tracking which credential versions have been superseded.
- `audit/YYYY-MM-DD` — daily Merkle-rooted audit log heads (transparency log).

## How a third party verifies a Salue ID

1. Resolve `did:web:salue.id` → fetch `https://salue.id/.well-known/did.json` (or this repo's copy).
2. Read the credential's `proof.verificationMethod` to find the right key fragment (e.g. `#key-2026-01`).
3. Verify the Ed25519 signature over the RDF-canonicalized credential payload using `eddsa-rdfc-2022`.
4. Fetch both `credentialStatus` bitstring credentials; reject if revoked, surface a "newer version exists" warning if superseded.

A credential issued in 2026 must still verify in 2076. The contents of this repo are append-only forever.

## What's not here

Nothing private. No customer data, no audit-log payloads, no encryption keys, no signing keys' private halves. By design.

## License

The bytes published here are public-domain credential infrastructure: anyone may copy, mirror, or archive them.
