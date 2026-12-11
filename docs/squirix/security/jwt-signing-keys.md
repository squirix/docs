# JWT Signing Keys

<!-- description: Choose symmetric keys or an OIDC issuer for client tokens and rotate the signing keys safely. -->

Choose who issues application JWTs and how the server learns their signing keys. A static signing key and an
OIDC authority have different rotation procedures.

Squirix authenticates **external clients** (application SDKs, operators, remote `/metrics` scrapes) on the **primary
HTTPS listener** with JWT credentials when auth is enabled. Cache RPCs authenticate their physical connection once;
remote operational HTTP requests retain their bearer-header rules. See [cache connection authentication](connection-authentication.md).
This document covers **JWT signing and rotation** only.

Internode cluster forwarding uses **mTLS**, not JWT. See [internode-mtls.md](internode-mtls.md).

```text
External client  --HTTPS + JWT/OIDC-->  primary listener
Squirix node     <--mTLS (cluster CA)-->  internal listener (no JWT)
```

Environment variable reference: [configuration.md](../configuration.md#environment-variables).

<!-- markdownlint-disable-next-line MD033 -->
<a id="two-external-auth-modes"></a>

## External Auth Modes

Choose between a configured symmetric key and authority-based key discovery. Each server must agree on issuer and
audience for the tokens its clients send.

| Mode | Configuration | Who rotates signing keys |
| --- | --- | --- |
| **OIDC / JWKS (recommended for production)** | `SQUIRIX_JWT_AUTHORITY` + `SQUIRIX_JWT_AUDIENCE` (optional `SQUIRIX_JWT_ISSUER`) | Your identity provider publishes JWKS; Squirix loads keys from authority metadata |
| **Symmetric (dev / small deployments)** | `SQUIRIX_JWT_SIGNING_KEY` + `SQUIRIX_JWT_ISSUER` + `SQUIRIX_JWT_AUDIENCE` | You — shared secret in every node and client that mints tokens |

The symmetric mode accepts one configured key. It has no built-in overlap of multiple active symmetric keys.

<!-- markdownlint-disable-next-line MD033 -->
<a id="blast-radius-symmetric-mode"></a>

## Symmetric Key Exposure

Every node configured with the same symmetric key can accept tokens signed with that key. Treat a leak as affecting all
deployments that reused it. The external signing key does not authenticate peer certificates. Keep external JWT material
and internode mTLS keys separate.

## Production Recommendation

Use an OIDC authority when your deployment needs key rotation through published JWKS. For a symmetric deployment, keep the
key in deployment secret storage, use a separate key per environment, and plan for a coordinated cutover. The public
development key is only for the disposable Compose example.

<!-- markdownlint-disable-next-line MD033 -->
<a id="generate-a-per-environment-symmetric-key"></a>

## Generate Symmetric Keys

Generate at least 32 random bytes for each environment and encode them as base64. Store the output as a secret instead
of checking it in.

```bash
# At least 32 random bytes (example)
openssl rand -base64 48
```

Set the corresponding issuer, audience, and `SQUIRIX_JWT_SIGNING_KEY` on the server. Issue tokens with the matching
settings. See [external authentication settings](../configuration.md#external-authentication).

## Rotating Symmetric Keys

The server loads its single symmetric key at startup. With no overlap window, plan the change as a hard cutover.

1. Prepare a new secret and configure the token issuer to use it at the cutover.
2. Drain or pause callers while restarting nodes on the new secret. Avoid leaving mixed keys behind one client endpoint list.
3. Test a new connection with a token signed by the new key and confirm that a token using the old key is rejected.
4. Resume callers that can obtain new credentials, including scrapers with protected management routes.

Restart closes existing node connections. A client that reopens one must supply a current token. See
[connection renewal](connection-authentication.md#expiry-and-renewal).

<!-- markdownlint-disable-next-line MD033 -->
<a id="rotating-oidc--jwks-keys"></a>

## OIDC Key Rotation

Publish the new verification key before issuing tokens that use it. Leave the previous verification key available while
old tokens are expected to remain usable. Squirix obtains keys from authority metadata and caches them, so verify a new
connection against the new signing key rather than assuming metadata changes are instantaneous.

A cache connection authenticates at its handshake and is subject to its lifetime bounds. Check the
[metadata and renewal behavior](connection-authentication.md#signing-keys-and-authority-metadata) before removing old keys.

<!-- markdownlint-disable-next-line MD033 -->
<a id="separate-secrets-jwt-vs-cluster-mtls"></a>

## JWT and mTLS

Rotate client credentials and peer certificates as two distinct operations.

| Secret / material | Purpose |
| --- | --- |
| `SQUIRIX_JWT_*` | External client authentication on the primary listener |
| `SQUIRIX_CLUSTER_MTLS_*` | Internode machine identity on the internal listener |

Changing an application token key does not rotate the peer trust root. Follow the [mTLS procedure](internode-mtls.md#certificate-rotation-high-level)
for the peer listener.

## Related Documentation

See [Configuration](../configuration.md#external-authentication), [Connection
authentication](connection-authentication.md), and [Container security](../containerization.md#security).
