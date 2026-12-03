
# Documentation

Namespaces: [main](#main)

---

# main

## Functions for 'main'

```js
// Parses a `nats://` or `tls://` URL (or comma-separated list of URLs) into a `Config`.
+ fn config_from_url(text: String, timeout_ms: uint (5000)) Config !Error
// Connects to a NATS server (or comma-separated cluster URLs) described by `url` (default `nats://127.0.0.1:4222`).
+ fn connect(url: String ("nats://127.0.0.1:4222"), timeout_ms: uint (5000)) Client !Error
// Connects to a NATS server using `config`.
+ fn connect_with(config: Config) Client !Error
// Returns whether `queue` is a valid NATS queue group name (non-empty and free of whitespace/control bytes).
+ fn is_valid_queue(queue: String) bool
// Returns whether `subject` is a valid NATS subscription subject (allows `*` and trailing `>` wildcards).
+ fn is_valid_sub_subject(subject: String) bool
// Returns whether `subject` is a valid NATS publish subject (no spaces, control bytes, empty tokens, or wildcards).
+ fn is_valid_subject(subject: String) bool
// Returns whether a NATS subscription `pattern` (supporting `*` and `>`) matches `subject`.
+ fn match_subject(pattern: String, subject: String) bool
// Returns a unique reply subject such as `_INBOX.<random>`.
+ fn new_inbox(prefix: String ("_INBOX")) String
// Generates a new random User NKey seed string (`SU...`) using OS cryptographic randomness.
+ fn nkey_generate_user_seed() String !Error
// Derives the public NKey string (e.g. `U...`, `A...`, `O...`) corresponding to an NKey `seed`.
+ fn nkey_public_from_seed(seed: String) String !Error
// Signs `data` with the Ed25519 private key decoded from an NKey `seed`, returning the raw 64-byte signature.
+ fn nkey_sign(seed: String, data: local &[u8]) String !Error
// Verifies a raw 64-byte Ed25519 `signature` over `data` against an NKey `public_key` string (e.g. `U...`).
+ fn nkey_verify(public_key: String, data: local &[u8], signature: local &[u8]) bool
// Decodes a NATS `.creds` file content into `(jwt, nkey_seed)`.
+ fn parse_creds(content: String) (String, String) !Error
// Reads a NATS `.creds` file from disk and returns `(jwt, nkey_seed)`.
+ fn read_creds_file(path: String) (String, String) !Error
```

### config_from_url

Parses a `nats://` or `tls://` URL (or comma-separated list of URLs) into a `Config`.

Supports credentials in the URL: `nats://user:pass@host:4222` sets `user` and `pass`,
while `nats://token@host:4222` sets `auth_token`. `tls://` enables TLS with default options.
Comma-separated URLs populate `Config.servers` for cluster failover.

### connect

Connects to a NATS server (or comma-separated cluster URLs) described by `url` (default `nats://127.0.0.1:4222`).

### connect_with

Connects to a NATS server using `config`.

### is_valid_queue

Returns whether `queue` is a valid NATS queue group name (non-empty and free of whitespace/control bytes).

### is_valid_sub_subject

Returns whether `subject` is a valid NATS subscription subject (allows `*` and trailing `>` wildcards).

### is_valid_subject

Returns whether `subject` is a valid NATS publish subject (no spaces, control bytes, empty tokens, or wildcards).

### match_subject

Returns whether a NATS subscription `pattern` (supporting `*` and `>`) matches `subject`.

Performs a single-pass zero-allocation byte comparison.

### new_inbox

Returns a unique reply subject such as `_INBOX.<random>`.

If `prefix` is not a valid publish subject, falls back to `"_INBOX"`.

### nkey_generate_user_seed

Generates a new random User NKey seed string (`SU...`) using OS cryptographic randomness.

### nkey_public_from_seed

Derives the public NKey string (e.g. `U...`, `A...`, `O...`) corresponding to an NKey `seed`.

### nkey_sign

Signs `data` with the Ed25519 private key decoded from an NKey `seed`, returning the raw 64-byte signature.

### nkey_verify

Verifies a raw 64-byte Ed25519 `signature` over `data` against an NKey `public_key` string (e.g. `U...`).

### parse_creds

Decodes a NATS `.creds` file content into `(jwt, nkey_seed)`.

Expects standard `BEGIN NATS USER JWT` and `BEGIN USER NKEY SEED` sections.

### read_creds_file

Reads a NATS `.creds` file from disk and returns `(jwt, nkey_seed)`.

## Classes for 'main'

```js
// A reusable, pipelined publish batch that encodes multiple `PUB`/`HPUB` frames into a single buffer so `Client.send_batch` can transmit them in one lock and socket write.
+ class Batch {
    // Total encoded wire bytes currently in this batch.
    + get bytes: uint
    // Resets the batch to empty while keeping its allocated buffer capacity for reuse.
    + fn clear() void
    // Returns true when no messages are queued in this batch.
    + fn is_empty() bool
    // Number of queued messages in this batch.
    + get length: uint
    // Creates an empty publish batch with initial buffer `capacity` in bytes.
    + static fn new(capacity: uint (4096)) Batch
    // Appends a `PUB` (or `HPUB` when `headers` is non-empty) frame with a `String` payload.
    + fn publish(subject: String, payload: String, reply: String (""), headers: ?Map[String] (null)) void !Error
    // Zero-copy variant of `publish` accepting a raw byte slice `payload`.
    + fn publish_bytes(subject: String, payload: local &[u8], reply: String (""), headers: ?Map[String] (null)) void !Error
    // Appends `msg` (preserving subject, reply, payload, and single- or multi-value headers).
    + fn publish_msg(msg: Message) void !Error
    // Appends an `HPUB` frame carrying multi-value `headers` (or `PUB` if `headers` is empty).
    + fn publish_with_headers(subject: String, payload: local &[u8], headers: Headers, reply: String ("")) void !Error
}
```

### Batch

A reusable, pipelined publish batch that encodes multiple `PUB`/`HPUB` frames into a
single buffer so `Client.send_batch` can transmit them in one lock and socket write.

#### bytes

Total encoded wire bytes currently in this batch.

#### clear

Resets the batch to empty while keeping its allocated buffer capacity for reuse.

#### is_empty

Returns true when no messages are queued in this batch.

#### length

Number of queued messages in this batch.

#### new

Creates an empty publish batch with initial buffer `capacity` in bytes.

#### publish

Appends a `PUB` (or `HPUB` when `headers` is non-empty) frame with a `String` payload.

#### publish_bytes

Zero-copy variant of `publish` accepting a raw byte slice `payload`.

#### publish_msg

Appends `msg` (preserving subject, reply, payload, and single- or multi-value headers).

#### publish_with_headers

Appends an `HPUB` frame carrying multi-value `headers` (or `PUB` if `headers` is empty).

```js
// A NATS client connection with background message dispatching.
+ class Client {
    // Whether the client has been permanently closed.
    ~ closed: bool
    // Settings this client was opened with.
    + config: Config
    // URL of the currently connected NATS server.
    ~ connected_url: String
    // Whether `drain` is currently in progress.
    ~ draining: bool
    // Latest server metadata received from `INFO`.
    ~ info: ServerInfo
    // Most recent `-ERR` or disconnect error message, or `""`.
    ~ last_error: String
    // Whether the client is currently attempting to reconnect.
    ~ reconnecting: bool
    // Whether this connection is running over TLS.
    ~ tls_active: bool

    // Immediately closes the connection and every active subscription.
    + fn close() void
    // Connects to a NATS server (or comma-separated cluster URLs) described by `url` (such as `nats://127.0.0.1:4222` or `tls://user:pass@host:4222`).
    + static fn connect(url: String ("nats://127.0.0.1:4222"), timeout_ms: uint (5000)) Client !Error
    // Connects to a NATS server using `config`, performs the `INFO` / TLS / `CONNECT` handshake, and starts the background reader (and optional keepalive) coroutines.
    + static fn connect_with(config: Config) Client !Error
    // Gracefully drains all active subscriptions, flushes in-flight messages into their queues, and closes the connection.
    + fn drain(timeout_ms: uint (5000)) void !Error
    // Sends a `PING` to the server and waits for the matching `PONG` round-trip.
    + fn flush(timeout_ms: uint (5000), cancel: ?CancelToken (null)) void !Error
    // Publishes `payload` to `subject`, with optional `reply` subject and NATS/1.0 `headers`.
    + fn publish(subject: String, payload: String, reply: String (""), headers: ?Map[String] (null)) void !Error
    // Zero-copy variant of `publish` accepting a raw byte slice `payload` and reusing internal write buffers.
    + fn publish_bytes(subject: String, payload: local &[u8], reply: String (""), headers: ?Map[String] (null)) void !Error
    // Publishes a `Message` (preserving subject, reply, payload, and single- or multi-value headers).
    + fn publish_msg(msg: Message) void !Error
    // Publishes `payload` to `subject` with multi-value NATS/1.0 `headers` and optional `reply`.
    + fn publish_with_headers(subject: String, payload: local &[u8], headers: Headers, reply: String ("")) void !Error
    // Sends a request to `subject` and waits up to `timeout_ms` for a single reply message.
    + fn request(subject: String, payload: String, timeout_ms: uint (5000), headers: ?Map[String] (null), cancel: ?CancelToken (null)) Message !Error
    // Zero-copy variant of `request` accepting a raw byte slice `payload`.
    + fn request_bytes(subject: String, payload: local &[u8], timeout_ms: uint (5000), headers: ?Map[String] (null), cancel: ?CancelToken (null)) Message !Error
    // Scatter-gather request: publishes `payload` to `subject` and collects up to `max_replies` replies until either `max_replies` arrive or `timeout_ms` expires.
    + fn request_many(subject: String, payload: String, max_replies: uint, timeout_ms: uint (5000), headers: ?Map[String] (null), cancel: ?CancelToken (null)) Array[Message] !Error
    // Zero-copy variant of `request_many` accepting a raw byte slice `payload`.
    + fn request_many_bytes(subject: String, payload: local &[u8], max_replies: uint, timeout_ms: uint (5000), headers: ?Map[String] (null), cancel: ?CancelToken (null)) Array[Message] !Error
    // Sends `msg` as a request (ignoring `msg.reply` and assigning an internal inbox reply) and waits up to `timeout_ms` for a single reply message.
    + fn request_msg(msg: Message, timeout_ms: uint (5000), cancel: ?CancelToken (null)) Message !Error
    // Sends all frames queued in `batch` in a single lock acquisition and socket write.
    + fn send_batch(batch: Batch) void !Error
    // Returns a snapshot of runtime traffic and lifecycle counters for this client.
    + fn stats() Stats
    // Subscribes to `subject` (supporting `*` and `>` wildcards), optionally in `queue` group.
    + fn subscribe(subject: String, queue: String ("")) Subscription !Error
}
```

### Client

A NATS client connection with background message dispatching.

Supports pub/sub, queue groups, NATS/1.0 single- and multi-value headers (`HPUB`/`HMSG`),
request/reply and scatter-gather over an internal wildcard inbox, zero-copy `&[u8]` publish
and pipelined `Batch` writes, client-side periodic `PING`/`PONG` keepalive, automatic
reconnection & cluster failover, NKey/JWT/`.creds` authentication, slow-consumer protection,
graceful `drain`, and TLS upgrades.

#### closed

Whether the client has been permanently closed.

#### config

Settings this client was opened with.

#### connected_url

URL of the currently connected NATS server.

#### draining

Whether `drain` is currently in progress.

#### info

Latest server metadata received from `INFO`.

#### last_error

Most recent `-ERR` or disconnect error message, or `""`.

#### reconnecting

Whether the client is currently attempting to reconnect.

#### tls_active

Whether this connection is running over TLS.

#### close

Immediately closes the connection and every active subscription.

#### connect

Connects to a NATS server (or comma-separated cluster URLs) described by `url`
(such as `nats://127.0.0.1:4222` or `tls://user:pass@host:4222`).

#### connect_with

Connects to a NATS server using `config`, performs the `INFO` / TLS / `CONNECT`
handshake, and starts the background reader (and optional keepalive) coroutines.

#### drain

Gracefully drains all active subscriptions, flushes in-flight messages into their queues,
and closes the connection.

If another coroutine is already draining this client, waits for that drain to complete.

#### flush

Sends a `PING` to the server and waits for the matching `PONG` round-trip.

Guarantees that all prior `PUB`, `HPUB`, `SUB`, and `UNSUB` commands have been processed
by the server. Throws `timeout` if no `PONG` arrives within `timeout_ms`, or `closed`
if the connection closes or `cancel` fires.

#### publish

Publishes `payload` to `subject`, with optional `reply` subject and NATS/1.0 `headers`.

#### publish_bytes

Zero-copy variant of `publish` accepting a raw byte slice `payload` and reusing internal write buffers.

#### publish_msg

Publishes a `Message` (preserving subject, reply, payload, and single- or multi-value headers).

#### publish_with_headers

Publishes `payload` to `subject` with multi-value NATS/1.0 `headers` and optional `reply`.

#### request

Sends a request to `subject` and waits up to `timeout_ms` for a single reply message.

Uses an internal wildcard `<inbox_prefix>.<random>.*` subscription multiplexed across
requests. Optionally accepts a `cancel` token to abort the wait.

#### request_bytes

Zero-copy variant of `request` accepting a raw byte slice `payload`.

#### request_many

Scatter-gather request: publishes `payload` to `subject` and collects up to `max_replies`
replies until either `max_replies` arrive or `timeout_ms` expires.

When `max_replies` is 0, collects all replies arriving before `timeout_ms` expires.
Returns the collected replies (possibly empty on timeout). Throws `server` if the server
reports 503 No Responders before any reply arrives, or `closed` if closed/cancelled.

#### request_many_bytes

Zero-copy variant of `request_many` accepting a raw byte slice `payload`.

#### request_msg

Sends `msg` as a request (ignoring `msg.reply` and assigning an internal inbox reply)
and waits up to `timeout_ms` for a single reply message.

#### send_batch

Sends all frames queued in `batch` in a single lock acquisition and socket write.

Does not clear `batch`; call `batch.clear()` afterward to reuse its buffer.

#### stats

Returns a snapshot of runtime traffic and lifecycle counters for this client.

#### subscribe

Subscribes to `subject` (supporting `*` and `>` wildcards), optionally in `queue` group.

```js
// Settings for opening a NATS client connection.
+ class Config {
    // Token for token authentication.
    + auth_token: String
    // Path to a NATS `.creds` file containing both user JWT and NKey seed.
    + creds_file: String
    // Whether messages published by this client are echoed back to its own subscriptions.
    + echo: bool
    // Advertise NATS 2.2+ header (`HPUB`/`HMSG`) support in `CONNECT`.
    + headers: bool
    // Host name or IP address of the NATS server (used when `servers` is empty).
    + host: String
    // Prefix used for request/reply inbox subjects (must be a valid NATS publish subject).
    + inbox_prefix: String
    // NATS user JWT string (paired with `nkey_seed` or `sign_nonce`).
    + jwt: String
    // Maximum allowed byte length of a single incoming server control line (0 disables the limit).
    + max_control_line: uint
    // Maximum allowed incoming `MSG`/`HMSG` payload+header size in bytes (0 disables the limit).
    + max_incoming_payload: uint
    // Maximum unanswered keepalive `PING`s before treating the connection as stale.
    + max_pings_out: uint
    // Maximum reconnect attempts after a disconnect (`-1` retries indefinitely until closed).
    + max_reconnects: int
    // Optional client name sent in `CONNECT`.
    + name: String
    // Public NKey string (e.g. `"UA..."`), optional when using a custom `sign_nonce` callback.
    + nkey: String
    // NKey seed string (e.g. `"SUA..."`) for NKey or JWT authentication.
    + nkey_seed: String
    // Advertise `no_responders: true` in `CONNECT` (when `headers` is enabled) so NATS 2.2+ servers return 503 No Responders immediately.
    + no_responders: bool
    // Called once when the client is permanently closed.
    + on_closed: ?fn(Client)()
    // Called when an active connection drops (receives the client and disconnect reason).
    + on_disconnect: ?fn(Client, String)()
    // Called on asynchronous server `-ERR` messages or slow-consumer message drops.
    + on_error: ?fn(Client, Error)()
    // Called when the server signals Lame Duck Mode (`ldm: true`) in an `INFO` frame.
    + on_lame_duck: ?fn(Client)()
    // Called after an automatic reconnection succeeds and subscriptions have been restored.
    + on_reconnect: ?fn(Client)()
    // Password for user/pass authentication.
    + pass: String
    // Ask the server to run strict protocol checks.
    + pedantic: bool
    // Interval in milliseconds for client-side periodic `PING` keepalive (0 disables periodic pings).
    + ping_interval_ms: uint
    // Port of the NATS server (1..=65535, used when `servers` is empty).
    + port: u32
    // Randomize the order of multiple servers in the connection pool.
    + randomize_servers: bool
    // Enable automatic reconnection and re-subscription when the connection drops unexpectedly.
    + reconnect: bool
    // Delay in milliseconds between reconnect attempts.
    + reconnect_wait_ms: uint
    // Optional list of NATS server URLs for cluster failover and reconnection.
    + servers: Array[String]
    // Optional custom nonce signer receiving the server nonce and returning raw 64-byte Ed25519 signature bytes.
    + sign_nonce: ?fn(String)(String !Error)
    // Default maximum buffered payload bytes per subscription before dropping as a slow consumer (0 = unlimited).
    + sub_pending_bytes_limit: uint
    // Default maximum buffered messages per subscription before dropping as a slow consumer (0 = unlimited).
    + sub_pending_msgs_limit: uint
    // Connect, TLS handshake, and write timeout in milliseconds.
    + timeout_ms: uint
    // TLS settings, or null for a plain connection (still upgraded if server sets `tls_required`).
    + tls: ?TlsOptions
    // Username for user/pass authentication.
    + user: String
    // Ask the server to acknowledge every command with `+OK`.
    + verbose: bool
}
```

### Config

Settings for opening a NATS client connection.

#### auth_token

Token for token authentication.

#### creds_file

Path to a NATS `.creds` file containing both user JWT and NKey seed.

#### echo

Whether messages published by this client are echoed back to its own subscriptions.

#### headers

Advertise NATS 2.2+ header (`HPUB`/`HMSG`) support in `CONNECT`.

#### host

Host name or IP address of the NATS server (used when `servers` is empty).

#### inbox_prefix

Prefix used for request/reply inbox subjects (must be a valid NATS publish subject).

#### jwt

NATS user JWT string (paired with `nkey_seed` or `sign_nonce`).

#### max_control_line

Maximum allowed byte length of a single incoming server control line (0 disables the limit).

#### max_incoming_payload

Maximum allowed incoming `MSG`/`HMSG` payload+header size in bytes (0 disables the limit).

#### max_pings_out

Maximum unanswered keepalive `PING`s before treating the connection as stale.

#### max_reconnects

Maximum reconnect attempts after a disconnect (`-1` retries indefinitely until closed).

#### name

Optional client name sent in `CONNECT`.

#### nkey

Public NKey string (e.g. `"UA..."`), optional when using a custom `sign_nonce` callback.

#### nkey_seed

NKey seed string (e.g. `"SUA..."`) for NKey or JWT authentication.

#### no_responders

Advertise `no_responders: true` in `CONNECT` (when `headers` is enabled) so NATS 2.2+ servers return 503 No Responders immediately.

#### on_closed

Called once when the client is permanently closed.

#### on_disconnect

Called when an active connection drops (receives the client and disconnect reason).

#### on_error

Called on asynchronous server `-ERR` messages or slow-consumer message drops.

#### on_lame_duck

Called when the server signals Lame Duck Mode (`ldm: true`) in an `INFO` frame.

#### on_reconnect

Called after an automatic reconnection succeeds and subscriptions have been restored.

#### pass

Password for user/pass authentication.

#### pedantic

Ask the server to run strict protocol checks.

#### ping_interval_ms

Interval in milliseconds for client-side periodic `PING` keepalive (0 disables periodic pings).

#### port

Port of the NATS server (1..=65535, used when `servers` is empty).

#### randomize_servers

Randomize the order of multiple servers in the connection pool.

#### reconnect

Enable automatic reconnection and re-subscription when the connection drops unexpectedly.

#### reconnect_wait_ms

Delay in milliseconds between reconnect attempts.

#### servers

Optional list of NATS server URLs for cluster failover and reconnection.

#### sign_nonce

Optional custom nonce signer receiving the server nonce and returning raw 64-byte Ed25519 signature bytes.

#### sub_pending_bytes_limit

Default maximum buffered payload bytes per subscription before dropping as a slow consumer (0 = unlimited).

#### sub_pending_msgs_limit

Default maximum buffered messages per subscription before dropping as a slow consumer (0 = unlimited).

#### timeout_ms

Connect, TLS handshake, and write timeout in milliseconds.

#### tls

TLS settings, or null for a plain connection (still upgraded if server sets `tls_required`).

#### user

Username for user/pass authentication.

#### verbose

Ask the server to acknowledge every command with `+OK`.

```js
// Thrown by every operation of this package.
+ union Error {
    connect(String)
    tls(String)
    auth(String)
    protocol(String)
    server(String)
    invalid_subject(String)
    timeout(String)
    closed(String)

    // Returns the error description carried by any variant.
    + get message: String
    + fn to_string() String
}
```

### Error

Thrown by every operation of this package.

- `connect(message)`: the TCP connection could not be opened, the URL was invalid, or reading/writing failed.
- `tls(message)`: the TLS handshake failed, or its settings could not be used.
- `auth(message)`: the server rejected the credentials or authorization failed.
- `protocol(message)`: the server sent unexpected wire bytes, or a message exceeded `max_payload`.
- `server(message)`: the server replied with a `-ERR` message.
- `invalid_subject(message)`: a subject, reply subject, or queue group was invalid.
- `timeout(message)`: `flush`, `next`, or `request` did not complete in time.
- `closed(message)`: the client or subscription is closed.

#### message

Returns the error description carried by any variant.

```js
// Multi-value NATS/1.0 header container preserving duplicate keys.
+ class Headers {
    // Underlying map from header key to all values in wire order.
    + entries: Map[Array[String]]

    // Appends `value` for `key`, preserving any existing values for `key`.
    + fn add(key: String, value: String) void
    // Removes all headers.
    + fn clear() void
    // Creates a `Headers` container copied from a single-value `Map[String]`.
    + static fn from_map(map: Map[String]) Headers
    // Returns the first value for `key`, or null when absent.
    + fn get(key: String) ?String
    // Returns whether `key` has at least one value.
    + fn has(key: String) bool
    // Returns true when no header keys are set.
    + fn is_empty() bool
    // Number of distinct header keys.
    + get length: uint
    // Creates an empty `Headers` container.
    + static fn new() Headers
    // Removes all values for `key`.
    + fn remove(key: String) void
    // Replaces any existing values for `key` with a single `value`.
    + fn set(key: String, value: String) void
    // Converts to a single-value `Map[String]` containing the first value per key.
    + fn to_map() Map[String]
    // Returns all values for `key`, or an empty array when absent.
    + fn values(key: String) Array[String]
}
```

### Headers

Multi-value NATS/1.0 header container preserving duplicate keys.

Use `Headers` when sending or inspecting multiple values for the same header key
(for example in JetStream or distributed tracing). Single-value `Map[String]` APIs
remain supported alongside `Headers`.

#### entries

Underlying map from header key to all values in wire order.

#### add

Appends `value` for `key`, preserving any existing values for `key`.

#### clear

Removes all headers.

#### from_map

Creates a `Headers` container copied from a single-value `Map[String]`.

#### get

Returns the first value for `key`, or null when absent.

#### has

Returns whether `key` has at least one value.

#### is_empty

Returns true when no header keys are set.

#### length

Number of distinct header keys.

#### new

Creates an empty `Headers` container.

#### remove

Removes all values for `key`.

#### set

Replaces any existing values for `key` with a single `value`.

#### to_map

Converts to a single-value `Map[String]` containing the first value per key.

#### values

Returns all values for `key`, or an empty array when absent.

```js
// A message received from a NATS subscription or request reply, or constructed for `publish_msg`/`request_msg`.
+ class Message {
    // Multi-value NATS/1.0 headers preserving duplicate keys in wire order.
    + all_headers: Map[Array[String]]
    // Single-value view of NATS/1.0 headers attached to the message (empty for plain `MSG` frames).
    + headers: Map[String]
    // Message payload bytes.
    + payload: String
    // Optional reply subject for request/reply; empty when absent.
    + reply: String
    // Subscription identifier that received this message.
    + sid: uint
    // Optional status code from the NATS/1.0 header line (for example `"503"` or `"100"`), or `""`.
    + status: String
    // Optional status description text from the NATS/1.0 header line (for example `"No Responders"` or `"Idle Heartbeat"`), or `""`.
    + status_description: String
    // Subject the message was published to.
    + subject: String

    // Returns the first header value for `name`, or null when absent.
    + fn header(name: String) ?String
    // Returns all header values for `name` (in wire order), or an empty array when absent.
    + fn header_values(name: String) Array[String]
    // Publishes `payload` (and optional `headers`) back to `this.reply`.
    + fn respond(payload: String, headers: ?Map[String] (null)) void !Error
    // Zero-copy variant of `respond` accepting a raw byte slice `payload`.
    + fn respond_bytes(payload: local &[u8], headers: ?Map[String] (null)) void !Error
    // Publishes `payload` and multi-value `headers` back to `this.reply`.
    + fn respond_with_headers(payload: local &[u8], headers: Headers) void !Error
}
```

### Message

A message received from a NATS subscription or request reply, or constructed for `publish_msg`/`request_msg`.

#### all_headers

Multi-value NATS/1.0 headers preserving duplicate keys in wire order.

#### headers

Single-value view of NATS/1.0 headers attached to the message (empty for plain `MSG` frames).

#### payload

Message payload bytes.

#### reply

Optional reply subject for request/reply; empty when absent.

#### sid

Subscription identifier that received this message.

#### status

Optional status code from the NATS/1.0 header line (for example `"503"` or `"100"`), or `""`.

#### status_description

Optional status description text from the NATS/1.0 header line (for example `"No Responders"` or `"Idle Heartbeat"`), or `""`.

#### subject

Subject the message was published to.

#### header

Returns the first header value for `name`, or null when absent.

#### header_values

Returns all header values for `name` (in wire order), or an empty array when absent.

#### respond

Publishes `payload` (and optional `headers`) back to `this.reply`.

Throws `invalid_subject` when the message has no reply subject, or `closed` if the
client is closed.

#### respond_bytes

Zero-copy variant of `respond` accepting a raw byte slice `payload`.

#### respond_with_headers

Publishes `payload` and multi-value `headers` back to `this.reply`.

```js
// Server metadata received in the NATS `INFO` message.
+ class ServerInfo {
    // Whether the server requires client authentication.
    + auth_required: bool
    // Client ID assigned by the server.
    + client_id: uint
    // Client IP address as observed by the server.
    + client_ip: String
    // Cluster name advertised by the server, if clustered.
    + cluster: String
    // Additional cluster server URLs advertised by the server.
    + connect_urls: Array[String]
    // JetStream domain advertised by the server, if configured.
    + domain: String
    // Whether the server supports NATS headers (`HPUB`/`HMSG`).
    + headers: bool
    // Host reported by the server.
    + host: String
    // Whether JetStream is enabled on the server.
    + jetstream: bool
    // True when the server has entered Lame Duck Mode and will soon shut down.
    + ldm: bool
    // Maximum payload size in bytes accepted by the server.
    + max_payload: uint
    // Random challenge nonce for NKey/JWT auth, when enabled.
    + nonce: String
    // Port reported by the server.
    + port: u32
    // Protocol version advertised by the server.
    + proto: int
    // Unique identifier of the server.
    + server_id: String
    // Human-readable server name.
    + server_name: String
    // Whether TLS is available on the server.
    + tls_available: bool
    // Whether the server requires a TLS upgrade before `CONNECT`.
    + tls_required: bool
    // Whether the server requests a client certificate during TLS.
    + tls_verify: bool
    // Server software version.
    + version: String
}
```

### ServerInfo

Server metadata received in the NATS `INFO` message.

#### auth_required

Whether the server requires client authentication.

#### client_id

Client ID assigned by the server.

#### client_ip

Client IP address as observed by the server.

#### cluster

Cluster name advertised by the server, if clustered.

#### connect_urls

Additional cluster server URLs advertised by the server.

#### domain

JetStream domain advertised by the server, if configured.

#### headers

Whether the server supports NATS headers (`HPUB`/`HMSG`).

#### host

Host reported by the server.

#### jetstream

Whether JetStream is enabled on the server.

#### ldm

True when the server has entered Lame Duck Mode and will soon shut down.

#### max_payload

Maximum payload size in bytes accepted by the server.

#### nonce

Random challenge nonce for NKey/JWT auth, when enabled.

#### port

Port reported by the server.

#### proto

Protocol version advertised by the server.

#### server_id

Unique identifier of the server.

#### server_name

Human-readable server name.

#### tls_available

Whether TLS is available on the server.

#### tls_required

Whether the server requires a TLS upgrade before `CONNECT`.

#### tls_verify

Whether the server requests a client certificate during TLS.

#### version

Server software version.

```js
// Runtime traffic and lifecycle counters for a `Client`.
+ class Stats {
    // Total incoming messages dropped due to subscription slow-consumer limits.
    + dropped: uint
    // Total payload bytes received from the server.
    + in_bytes: uint
    // Total messages received from the server.
    + in_msgs: uint
    // Total payload bytes published to the server.
    + out_bytes: uint
    // Total messages published to the server.
    + out_msgs: uint
    // Number of successful automatic reconnections completed by this client.
    + reconnects: uint
}
```

### Stats

Runtime traffic and lifecycle counters for a `Client`.

#### dropped

Total incoming messages dropped due to subscription slow-consumer limits.

#### in_bytes

Total payload bytes received from the server.

#### in_msgs

Total messages received from the server.

#### out_bytes

Total payload bytes published to the server.

#### out_msgs

Total messages published to the server.

#### reconnects

Number of successful automatic reconnections completed by this client.

```js
// An active NATS subscription backed by a coroutine-friendly channel.
+ class Subscription {
    // True once the subscription is closed or drained.
    ~ closed: bool
    // Auto-unsubscribe limit set by `unsubscribe(max_msgs)`, or 0 when unlimited.
    ~ max_msgs: uint
    // Optional queue group name; empty for a normal subscription.
    + queue: String
    // Number of messages delivered to this subscription so far.
    ~ received: uint
    // Server-assigned numeric subscription ID.
    + sid: uint
    // The subject pattern this subscription listens on.
    + subject: String

    // Unsubscribes on the server, flushes in-flight messages into this subscription's queue, and closes it cleanly so remaining buffered messages can still be read with `next`.
    + fn drain(timeout_ms: uint (5000)) void !Error
    // Returns how many incoming messages were dropped on this subscription due to slow-consumer limits.
    + fn dropped_msgs() uint
    // Waits for and returns the next message on this subscription.
    + fn next(timeout_ms: uint (0), cancel: ?CancelToken (null)) Message !Error
    // Waits for at least one message and drains up to `max` buffered messages into `out`.
    + fn next_batch(out: Array[Message], max: uint, timeout_ms: uint (0), cancel: ?CancelToken (null)) uint !Error
    // Returns how many messages are currently buffered and ready for `next`.
    + fn pending() uint
    // Returns how many payload bytes are currently buffered in this subscription's queue.
    + fn pending_bytes() uint
    // Configures slow-consumer limits for this subscription (`0` disables a limit).
    + fn set_pending_limits(max_msgs: uint, max_bytes: uint) void
    // Returns the next buffered message without waiting, or null when none is queued yet.
    + fn try_next() ?Message !Error
    // Unsubscribes from the subject.
    + fn unsubscribe(max_msgs: uint (0)) void !Error
}
```

### Subscription

An active NATS subscription backed by a coroutine-friendly channel.

Call `next` or `next_batch` to receive incoming messages, `unsubscribe` to stop receiving
(optionally after `max_msgs` messages), `set_pending_limits` to tune slow-consumer bounds,
or `drain` to process in-flight messages before closing.

#### closed

True once the subscription is closed or drained.

#### max_msgs

Auto-unsubscribe limit set by `unsubscribe(max_msgs)`, or 0 when unlimited.

#### queue

Optional queue group name; empty for a normal subscription.

#### received

Number of messages delivered to this subscription so far.

#### sid

Server-assigned numeric subscription ID.

#### subject

The subject pattern this subscription listens on.

#### drain

Unsubscribes on the server, flushes in-flight messages into this subscription's queue,
and closes it cleanly so remaining buffered messages can still be read with `next`.

#### dropped_msgs

Returns how many incoming messages were dropped on this subscription due to slow-consumer limits.

#### next

Waits for and returns the next message on this subscription.

`timeout_ms` 0 waits forever. Optionally accepts a `cancel` token to abort the wait.
Throws `timeout` when `timeout_ms` passes without a message, and `closed` once the
subscription is unsubscribed/closed and all buffered messages have been read (or when
`cancel` fires).

#### next_batch

Waits for at least one message and drains up to `max` buffered messages into `out`.

Returns the number of messages appended to `out`. Useful for high-throughput batch
consumers that amortize channel wakeups across many queued messages.

#### pending

Returns how many messages are currently buffered and ready for `next`.

#### pending_bytes

Returns how many payload bytes are currently buffered in this subscription's queue.

#### set_pending_limits

Configures slow-consumer limits for this subscription (`0` disables a limit).

Incoming messages that would exceed `max_msgs` queued messages or `max_bytes` queued
payload bytes are dropped and counted in `dropped_msgs()` and `Client.stats().dropped`.

#### try_next

Returns the next buffered message without waiting, or null when none is queued yet.

Throws `closed` once the subscription is closed and empty.

#### unsubscribe

Unsubscribes from the subject.

When `max_msgs` is 0, unsubscribes immediately and discards buffered messages. When
`max_msgs` is greater than 0, tells the server to auto-unsubscribe after `max_msgs`
total messages have been received.

```js
// TLS settings for a NATS connection.
+ class TlsOptions {
    // A directory of certificate authorities to trust instead of the system bundle.
    + ca_dir: ?String
    // A PEM file with certificate authorities to trust instead of the system bundle.
    + ca_file: ?String
    // A PEM file with the client certificate, sent when the server requests one.
    + certificate_file: ?String
    // The hostname to verify the certificate against and send as SNI; empty uses the server host.
    + host: String
    // Password for an encrypted client private key.
    + key_password: String
    // The PEM private key for `certificate_file`; null reads it from `certificate_file`.
    + private_key_file: ?String
    // Whether the server certificate is verified.
    + verify: bool
}
```

### TlsOptions

TLS settings for a NATS connection.

The defaults verify the server certificate against the system CA bundle. For a self-signed
server certificate, pass `ca_file` or set `verify: false` (which disables certificate checks).
Set `certificate_file` and `private_key_file` for mutual TLS.

#### ca_dir

A directory of certificate authorities to trust instead of the system bundle.

#### ca_file

A PEM file with certificate authorities to trust instead of the system bundle.

#### certificate_file

A PEM file with the client certificate, sent when the server requests one.

#### host

The hostname to verify the certificate against and send as SNI; empty uses the server host.

#### key_password

Password for an encrypted client private key.

#### private_key_file

The PEM private key for `certificate_file`; null reads it from `certificate_file`.

#### verify

Whether the server certificate is verified.
