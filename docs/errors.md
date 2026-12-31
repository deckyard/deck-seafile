# Errors

Every failure is a `seafile.SeafileError` (kind `"seafile"`), except a reached
cap: a body over its limit or a paged walk past its page limit is
`Error{kind: "limit"}`, as is a reply nested past the JSON decoder's cap; a
reply that does not come within the timeout is kind `"timeout"`, a connection
closed mid-reply kind `"closed"`, a cancelled task kind `"cancelled"`; and a
server that cannot be reached (refused, reset,
unreachable, no DNS answer, a failed TLS handshake, closed before any reply)
throws the `net.NetError` (kind `"net"`) of the transport, unchanged, with its
`reason`, `op`, `sent` and `replied` fields. A request that was not `sent`
never reached the server. The `status` field holds the HTTP status of a refusal
(0 otherwise). A refusal names the request, the HTTP status and the server's
reason (`error_msg`, `detail`, `error` or
`non_field_errors`):

```text
seafile: GET /api/v2.1/repos/63b9.../file/?p=%2Fmissing: HTTP 404: File /missing not found.
seafile: POST /api2/auth-token/: HTTP 400: Unable to login with provided credentials.
seafile: a path has no empty, . or .. segments, got "/a/../b"
```

Bad input (a relative path, a `..` segment, a library id that is not a UUID,
credentials over `http://` to a host that is not loopback without
`withPlainHttp`) is refused before anything is sent; a transfer link on a foreign origin is refused before the
transfer. An error message names a `/seafhttp/`, share or upload link without its token, and
a URL without its user and password.

A reply that names an entry with an empty name, `.`, `..`, a `/` or a control character is refused
(`listDir`, `mkdir`, `rename`, the uploads): such a name would lead to another
path. So is a listed entry that is not in the folder asked for, or below it in
a recursive listing.

## Limits

Bodies are held in memory: `get` reads the whole file (capped by
`maxBytes`), `put` and `putResumable` send it from a `bytes` value.
