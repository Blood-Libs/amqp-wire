# `amqp_wire` (`Blood-Libs/amqp-wire`)

Pure Blood (`v0.0.26`) sans-I/O binary wire codec for **AMQP 0-9-1** with full
**RabbitMQ extensions** (`confirm`, `basic.nack`, `exchange.bind`/`unbind`,
`connection.blocked`/`update-secret`, `x-death`/headers, RabbitMQ `FieldTable`
type tags) and an RFC/RabbitMQ `amqp://` & `amqps://` URI parser.

- **100% pure Blood:** `caps: []`, `0 unsafe`, `0 extern service`, `0` external dependencies (`std` only).
- **Zero-I/O & portable:** runs natively on LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Fast wire paths:** `@derive(Copy)` zero-copy big-endian `Reader` over `[u8]` using `std.bytes.load_u{16,32,64}_be`, single-pass `std.bytes.Bytes` encoder with in-place `u32` length backpatching (`encode_frame_into`), zero-copy `parse_raw_frame` + `frame_len`, and order-preserving `Vec<FieldEntry>` `FieldTable`.

## Installation

Add `amqp_wire` to your `package.blood` or `workspace.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    caps: []
    deps: [
        Dep { name: "amqp_wire", caps: [] }
    ]
}
```

## Quick Example

```blood
namespace example

pub fn demo() fails { amqp_wire.AmqpError } {
    // Parse a RabbitMQ URI
    let uri: amqp_wire.AmqpUri = amqp_wire.parse_uri(
        "amqps://admin:pass@rabbit.internal:5671/prod?heartbeat=30&frame_max=131072"
    )?

    // Encode Protocol Header + Basic.Publish + ContentHeader + Body into one buffer
    let buf: std.bytes.Bytes = std.bytes.Bytes.with_capacity(256u64)
    amqp_wire.encode_frame_into(.ProtocolHeader(amqp_wire.ProtocolVersion.amqp_0_9_1()), mut buf)?
    amqp_wire.encode_frame_into(.Method {
        channel: 1u16,
        method: .Basic(.Publish(amqp_wire.BasicPublish {
            exchange: "orders.topic",
            routing_key: "order.created",
            mandatory: true,
        })),
    }, mut buf)?

    let headers: amqp_wire.FieldTable = amqp_wire.FieldTable.new()
    headers.push("x-tenant", amqp_wire.AmqpValue.long_string_str("br-south"))
    amqp_wire.encode_frame_into(.Header {
        channel: 1u16,
        header: amqp_wire.ContentHeader.basic(14u64, amqp_wire.BasicProperties {
            content_type: .Some("application/json"),
            headers: .Some(move headers),
            delivery_mode: .Some(2u8),
            ..amqp_wire.BasicProperties.empty()
        }),
    }, mut buf)?
    amqp_wire.encode_frame_into(.Body {
        channel: 1u16,
        payload: std.bytes.of_str("{\"order\":42}"),
    }, mut buf)?

    // Streaming incremental decode
    let pos: u64 = 0u64
    let wire: [u8] = buf.view_of()
    while pos < wire.len() {
        match amqp_wire.parse_frame(wire[pos..wire.len()])? {
            .Complete { frame, consumed } => {
                let _ = frame
                pos += consumed
            },
            .Incomplete { .. } => break,
        }
    }
}
```

## Protocol & Feature Coverage (vs `amqp-rs/amq-protocol`)

| Area | Coverage | Notes |
|---|---|---|
| Protocol Header (`AMQP\x00\x00\x09\x01`) | Full | Encode, validate, streaming partial detection |
| Wire Framing (`Method=1`, `Header=2`, `Body=3`, `Heartbeat=8`, `0xCE`) | Full | Incremental `parse_frame`, `parse_frame_with_max`, zero-copy `parse_raw_frame`, `frame_len`, strict `0xCE` & trailing-byte checks |
| Channel & Header Rules (`Frame.validate`, `Frame.check_rule`) | Full | All 6 AMQP 0-9-1 rules + `SoftError` / `HardError` codes (`311..541`) |
| `AmqpValue` / `FieldTable` / `FieldArray` | Full (all 18 tags) | `t, b, B, s/U, u, I, i, l/L, f, d, D, S, A, T, F, V, x` + `ShortString` refusal in tables, `MAX_FIELD_NESTING = 64` anti-stack-overflow |
| `BitFlags` | Full | LSB-first multi-octet packing/unpacking (`BitFlags`, `pack_bits`, `unpack_bits`) |
| `ContentHeader` & `BasicProperties` | Full (14 flags) | `content_type` .. `cluster_id`, bitmask, empty fast-path, extended flags continuation words |
| `Connection` (class 10) | 14/14 methods | `Start`, `StartOk`, `Secure`, `SecureOk`, `Tune` (+ `negotiate`), `TuneOk`, `Open`, `OpenOk`, `Close`, `CloseOk`, `Blocked`, `Unblocked`, `UpdateSecret`, `UpdateSecretOk` |
| `Channel` (class 20) | 6/6 methods | `Open`, `OpenOk`, `Flow`, `FlowOk`, `Close`, `CloseOk` |
| `Access` (class 30) | 2/2 methods | `Request`, `RequestOk` |
| `Exchange` (class 40) | 8/8 methods | `Declare`, `DeclareOk`, `Delete`, `DeleteOk`, `Bind`, `BindOk`, `Unbind`, `UnbindOk` (`METHOD_ID = 51`) |
| `Queue` (class 50) | 10/10 methods | `Declare`, `DeclareOk`, `Bind`, `BindOk`, `Purge`, `PurgeOk`, `Delete`, `DeleteOk`, `Unbind`, `UnbindOk` |
| `Basic` (class 60) | 18/18 methods | `Qos`..`Nack` (including RabbitMQ `Basic.Nack`) |
| `Confirm` (class 85 — RabbitMQ) | 2/2 methods | `Select`, `SelectOk` |
| `Tx` (class 90) | 6/6 methods | `Select`, `SelectOk`, `Commit`, `CommitOk`, `Rollback`, `RollbackOk` |
| AMQP/AMQPS URI Parser & Formatter | Full | `amqp://`, `amqps://`, percent-encoding, IPv4/IPv6/domain, vhost, `frame_max`, `channel_max`, `heartbeat`, `connection_timeout`, `auth_mechanism`, credential-safe errors |
| SASL Auth Helpers | `PLAIN`, `AMQPLAIN` | NUL check for PLAIN, unframed table encoding for AMQPLAIN |
| TCP / TLS Transport (`amq-protocol-tcp`) | Intentionally omitted | Sans-I/O pure codec (`caps: []`) |

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

## License & Credits

Licensed under the **MIT License** (see [LICENSE](LICENSE)).
See [NOTICE.md](NOTICE.md) for upstream `amqp-rs/amq-protocol` (`BSD-2-Clause`) and
AMQP 0-9-1 specification attributions.
