# valk-nats

Pure-Valk [NATS](https://nats.io) messaging client for [Valk](https://valk-lang.dev), built on `valk.net`, `valk.sync`, `valk.json`, and `valk.crypto`. Zero `@unsafe` code and no external C or OS dependencies beyond Valk's standard library.

Requires Valk 0.10.0 or newer.

## Install

```
vman install github.com/0xlorenz/valk-nats
```

## Features

- NATS wire protocol v1 (`INFO`, `CONNECT`, `PUB`, `SUB`, `UNSUB`, `MSG`, `PING`, `PONG`, `+OK`, `-ERR`) with bounded wire-reader DoS protection (`max_control_line`, `max_incoming_payload`, checked frame-length arithmetic)
- NATS/1.0 single- and multi-value headers (`HPUB` / `HMSG`, `Headers`, `Message.header_values`, `status`, `status_description`) and `no_responders: true` (503 No Responders)
- Exact, `*`, and `>` wildcard subscriptions with zero-allocation subject matching and queue groups
- Request/reply (`request`, `request_msg`, `Message.respond`) and scatter-gather (`request_many`) over a multiplexed wildcard inbox with configurable `inbox_prefix`
- High-performance safe APIs: zero-copy `local &[u8]` (`publish_bytes`, `request_bytes`, `request_many_bytes`, `respond_bytes`), reusable pipelined `Batch` writer (`Client.send_batch`), internal write-buffer reuse, and `Subscription.next_batch`
- Slow-consumer protection (`set_pending_limits`, `pending_bytes`, `dropped_msgs`) and `Client.stats()` traffic/lifecycle counters
- Client-side periodic `PING`/`PONG` keepalive timer (`ping_interval_ms`, `max_pings_out`) and `flush(timeout_ms, cancel)` round-trip synchronization
- Multi-server cluster failover (comma-separated URLs, `Config.servers`, `INFO.connect_urls`), automatic reconnection & re-subscription (`reconnect: true`), Lame Duck Mode (`ServerInfo.ldm`), and lifecycle callbacks (`on_disconnect`, `on_reconnect`, `on_error`, `on_lame_duck`, `on_closed`)
- Authentication: user/password, token, NKey (`nkey_seed`), decentralized JWT & `.creds` files (`jwt`, `creds_file`), and custom `sign_nonce` callbacks
- TLS upgrades (`tls://`, server `tls_required`, custom CA bundle, SNI host, and mutual TLS client certificates)
- Standard `valk.sync.CancelToken` cancellation on blocking operations (`next`, `next_batch`, `request`, `request_many`, `flush`), graceful `drain()`, and immediate `close()`

## Simple API Example

```rust
use nats

fn main() {
    let client = nats.Client.connect("nats://127.0.0.1:4222") ! panic(E.message)
    defer client.close()

    // Subscribe and publish with headers
    let sub = client.subscribe("orders.*") ! panic(E.message)
    client.flush() ! panic(E.message)

    client.publish("orders.created", "{\"id\":42}", "", .{ "X-Trace" => "t-1" }) ! panic(E.message)
    let msg = sub.next(2000) ! panic(E.message)
    println(msg.subject + ": " + msg.payload + " trace=" + (msg.header("X-Trace") ?? ""))

    // Request / reply
    let svc = client.subscribe("math.double", "workers") ! panic(E.message)
    client.flush() ! panic(E.message)
    let worker = co serve(svc)

    let reply = client.request("math.double", "21", 2000) ! panic(E.message)
    println("result: " + reply.payload) // 42

    svc.unsubscribe() ! panic(E.message)
    await worker
    client.drain() ! panic(E.message)
}

fn serve(sub: nats.Subscription) {
    let req = sub.next(2000) ! return
    let n = req.payload.to_int() !? 0
    req.respond("" + (n * 2)) _
}
```

## High-Performance API Example

Use `publish_bytes`, pipelined `Batch` + `send_batch`, and `Subscription.next_batch` to eliminate per-message buffer allocations and amortize socket writes and channel wakeups:

```rust
use nats

fn send_and_receive_batched(client: nats.Client, sub: nats.Subscription) !nats.Error {
    let batch = nats.Batch.new(4096)
    let payload = ByteBuffer.new(64)

    let i: uint = 0
    while i < 100 {
        payload.clear()
        payload.write("event-")
        payload.write_uint_ascii(i)
        batch.publish_bytes("telemetry.ingest", payload) !>
        i++
    }

    // One lock acquisition and one socket write for all 100 frames
    client.send_batch(batch) !>
    batch.clear() // Reuse backing buffer on the next batch

    // Drain queued messages in chunks into a reusable Array
    let msgs = Array[nats.Message]{}
    let received: uint = 0
    while received < 100 {
        msgs.clear()
        received += sub.next_batch(msgs, 32, 2000) !>
    }
}
```

## Configuration, Cluster Reconnect, TLS, and NKey/JWT Auth

Connect with a URL (or comma-separated cluster URLs), or pass a `Config` for full control:

```rust
let client = nats.Client.connect_with(nats.Config {
    servers: .{ "tls://nats-1.example.com:4222", "tls://nats-2.example.com:4222" }
    name: "order-service"
    creds_file: "/etc/nats/service.creds" // JWT + NKey seed
    echo: false
    reconnect: true
    max_reconnects: 60
    reconnect_wait_ms: 1000
    ping_interval_ms: 30000
    max_pings_out: 2
    tls: nats.TlsOptions {
        ca_file: "/etc/ssl/nats-ca.pem"
    }
    on_disconnect: fn(_c: nats.Client, reason: String) {
        println("Disconnected: " + reason)
    }
    on_reconnect: fn(c: nats.Client) {
        println("Reconnected to " + c.connected_url)
    }
    on_lame_duck: fn(_c: nats.Client) {
        println("Server entered Lame Duck Mode")
    }
}) ! panic(E.message)
```

## API Reference

See [docs/api.md](docs/api.md) (summary) and [docs/api-full.md](docs/api-full.md) (full reference).

## Development

- `make test` — run the self-contained test suite (uses an in-process NATS server)
- `make lint` — lint `./src` with `--deny-warnings`
- `make example` — run `example/main.valk` against a local NATS server
- `make docs` — regenerate `docs/api.md` and `docs/api-full.md`
