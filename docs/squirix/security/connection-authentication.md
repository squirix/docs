# Cache Connection Authentication

<!-- description: Supply JWT credentials when opening a cache connection and plan for token expiry and renewal. -->

Configure the client to obtain a current JWT whenever it opens a physical cache connection. The server validates
that token before admitting cache operations and uses the connection identity for later requests. Plan for
renewal if connections outlive their credentials.

When JWT authentication is configured, Squirix authenticates each physical external cache connection before accepting cache RPCs on it.
The SDK obtains a JWT from `SquirixClientOptions.BearerTokenProvider` during that connection's authentication exchange.
Subsequent RPCs use the identity bound to the connection and do not send a bearer token or repeat its signature verification.
Authorization, the accepted lifetime bounds and the active trust configuration are still checked at each request boundary.

Update SDK and server together. The client presents its bearer token during the binary connection handshake.
Use `--tls` and HTTPS SDK endpoints to encrypt bearer tokens and cache traffic.

## Supply Credentials

Set `SquirixClientOptions.BearerTokenProvider` when creating the session. The client asks for a token each time it opens
an authenticated physical cache connection. Provide a current token for the configured issuer and audience.

The provider must handle concurrent calls and cancellation. Keep it available for the life of the client and scope
it to one identity. See the [configuration example](../configuration.md#remote-client-squirixclientoptions).

Warm-up can prove that TCP is reachable without authenticating. Issue a cache operation to verify the credentials work.

## Expiry and Renewal

The server validates issuer, audience, signature, and token lifetime when the connection authenticates. Admission also
checks that requests are inside the accepted lifetime bounds, including the two-minute clock-skew allowance.

1. While the connection is valid, requests use its authenticated identity.
2. Once authorization expires, the server asks the transport to close gracefully. Requests already admitted can finish.
3. The SDK reconnects and calls the token provider again. Return a refreshed token. A request refused before admission
   for renewal can retry within its existing deadline and retry budget.

A rejected credential on a fresh connection ends the authentication attempt. Fix the token or trust configuration
before retrying. Network failures, TLS failures, and temporary capacity refusals follow their transport policies.
Connection identity does not add command ACLs, per-cache permissions, token introspection, or token revocation.

<!-- markdownlint-disable-next-line MD033 -->
<a id="signing-keys-and-authority-metadata"></a>

## Keys and Metadata

For a static key, change the host configuration and restart so its connections reopen under the new trust settings.
For OIDC, the server uses discovery and cached verification keys. A configured issuer can add another accepted issuer,
but it does not bypass signature validation. Metadata is refreshed independently of individual connections.

A connection that authenticated under older metadata may need to authenticate again when the active configuration
changes. For hosted configuration changes, publish a new options instance rather than mutating one in place.
See [JWT signing keys](jwt-signing-keys.md) for conditions and rotation steps.

## Transport

Use an SDK `https://` URI to encrypt the authentication exchange. A `tcp://` connection sends the JWT in plaintext.
The exchange runs before the first cache request and limits the token to 8192 UTF-8 bytes.

Use a direct connection or a layer-4 proxy that passes the connection and TLS handshake through unchanged. Give
different application identities separate authenticated connections. Individual cache RPCs use the identity already
associated with the connection.

The management routes keep their HTTP rules, and peers use a separate [mTLS listener](internode-mtls.md).

## Related Documentation

Use [external auth settings](../configuration.md#external-authentication) to configure a node and [JWT rotation](jwt-signing-keys.md) to plan how its credentials change.
