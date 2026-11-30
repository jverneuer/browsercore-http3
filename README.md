# @browsercore/http3

[![npm version](https://img.shields.io/npm/v/@browsercore/http3)](https://www.npmjs.com/package/@browsercore/http3)
[![CI](https://img.shields.io/github/actions/workflow/status/jverneuer/browsercore-http3/ci.yml?label=ci)](https://github.com/jverneuer/browsercore-http3/actions/workflows/ci.yml)

HTTP/3 framing + QPACK over QUIC streams.

## Responsibility

HTTP/3 frame parsing/serialization over typed QUIC streams, QPACK header
compression over unidirectional encoder/decoder streams, the control-stream
SETTINGS exchange, GOAWAY graceful shutdown, and PUSH_PROMISE / CANCEL_PUSH /
MAX_PUSH_ID handling. The package knows nothing about the underlying QUIC
transport: it could be a real QUIC connection, a pipe, or a test double.

## What it does NOT know about

- UDP / QUIC / TLS 1.3 (handled by the QUIC connection abstraction)
- TCP, DNS, or sockets
- HTTP/1.1 or HTTP/2
- Browser fingerprints

## Install

```sh
npm install @browsercore/http3
```

Install it directly when you already have a `QuicConnection` plus an
`EventProvider` and a `Clock`. Otherwise start with
[browsersmith](https://www.npmjs.com/package/browsersmith), the composition root
that wires them together.

## Public API

```ts
import { connectHttp3, GoawayReceivedError } from "@browsercore/http3";

const conn = await connectHttp3({
    quic: quicConnection,
    events: eventProvider, // injected EventProvider (contracts)
    clock,                 // injected canonical Clock (contracts)
});

const res = await conn.request({
    method: "GET",
    scheme: "https",
    authority: "example.com",
    path: "/index.html",
    headers: new Map([["accept", "text/html"]]),
    body: undefined,
});

console.log(res.statusCode, res.body);
await conn.goaway(0n);
await conn.close();
```

## Types

| Export | Kind | Purpose |
| --- | --- | --- |
| `Http3Connection` | interface | Public contract higher layers depend on |
| `connectHttp3()` | function | Wrap a QUIC connection with HTTP/3 |
| `Http3Frame` | discriminated union | Every HTTP/3 frame variant |
| `Http3FrameType` | const object | RFC 9114 frame type ids |
| `Http3StreamType` | const object | QUIC unidirectional-stream type ids |
| `Http3Settings` | const object | RFC 9114 SETTINGS identifiers |
| `QuicConnection` | interface | Injected QUIC abstraction |
| `Http3Error` | class | Base typed error |
| `GoawayReceivedError` | class | Peer sent GOAWAY |
| `PushCancelledError` | class | Peer cancelled a push |
| `FrameParseError` | class | Malformed frame |
| `QpackDecodeError` | class | Malformed QPACK block |
| `SettingsAckTimeoutError` | class | SETTINGS ACK timed out |
| `SettingsViolationError` | class | Peer violated our SETTINGS |
| `ConnectionClosingError` | class | Connection closing: no new requests accepted |
| `ConnectionClosedError` | class | Connection fully closed: in-flight requests rejected |
| `Http3ConnectionImpl` | class | Concrete connection behind `connectHttp3()` |
| `Http3Options` | interface | Options for `connectHttp3` (quic, events, clock, initialSettings, settingsAckTimeoutMs) |
| `Http3Request` | interface | Request on a bidirectional stream (method, scheme, authority, path, headers, body) |
| `Http3Response` | interface | Resolved response (statusCode, headers, body) |
| `QuicStream` | interface | Injected QUIC stream (`write` / `read` / `close`) |
| `QuicCloseReason` | discriminated union | Why a QUIC connection or stream closed |
| `ConnectionId` | branded type | Opaque connection id for logging / correlation |
| `Bytes` | type alias | Wire bytes (`Uint8Array`) |
| `Http3SettingsMap` | type | Resolved SETTINGS map (`Partial<Record<Http3SettingsKey, number>>`) |
| `FrameReader` | class | Reassembles frames from chunked reads; skips GREASE types |
| `Http3UnknownFrame` | interface | Non-GREASE unknown frame (raw type + payload) |
| `HTTP3_UNKNOWN_FRAME_TYPE` | const | Sentinel `type` for `Http3UnknownFrame` |
| `isGreaseFrameType()` | function | RFC 9114 §7.2.8 GREASE frame-type test |
| `qpackEncodeHeaders()` | function | Encode a header map into a static-table-only QPACK block |
| `qpackDecodeHeaders()` | function | Decode a static-table-only QPACK header block |
| `QpackEncoder` | class | Dynamic-table encoder: header blocks + encoder-stream instructions |
| `QpackDecoder` | class | Dynamic-table decoder: header blocks + decoder-stream instructions |
| `QpackDynamicTable` | class | Capacity-bounded dynamic table, oldest-first eviction (RFC 9204 §3.2) |
| `HeaderField` | interface | Name-value field line |
| `HeaderBlock` | type alias | Serialized QPACK header-block bytes |
| `createStreamManager()` | function | I/O-free request/push frame dispatcher over an injected EventProvider |
| `StreamManager` | interface | Dispatch API + EventProvider event surface |
| `Http3Stream` | interface | One request/response exchange (id + completion flags) |
| `encodeVarint()` / `decodeVarint()` | functions | QUIC varint encoding (RFC 9000 §16), with `writeVarint` / `readVarintPayload` / `getVarintEncodedLength` |
| `VARINT_MAX` | const | Maximum varint value (2^62 − 1) |

## Dependency graph

```
@browsercore/http3
  ├─ @browsercore/contracts (EventProvider + Clock interfaces, injected not implemented)
  └─ zod (wire-boundary schema validation, src/schemas.ts)
```

The QUIC connection is injected. `@browsercore/http3` imports only the
`QuicConnection` *type*, never a concrete implementation. The concrete QUIC
implementation lives in a separate `@browsercore/quic` package and
satisfies this interface. HTTP/3 needs no crypto of its own (QPACK is
compression-only, and there is no PING frame).

The only `@browsercore/*` runtime dependency is `@browsercore/contracts`, which
supplies the `EventProvider` and canonical `Clock` interfaces. Both backends
are injected at the composition root (`browsersmith`), and this package supplies
no fallbacks and implements neither; `@browsercore/quic` and
`@browsercore/transport` are devDependencies (reference only: nothing in
`src/` or `tests/` imports them).

## Contract conformance

This package is the polyrepo's sanctioned replacement-implementation proof
pattern: the `QuicConnection` interface (`src/types.ts`) is a *structural*
contract (no `@browsercore/quic` import anywhere in `src/`), proven by an
end-to-end suite that swaps the real QUIC layer for `tests/fake-quic.ts` and
drives full request/response, push, QPACK, and GOAWAY flows over it
(`tests/http3.e2e.test.ts`, `tests/push.e2e.test.ts`). The concrete
`@browsercore/quic` package satisfies the same shape and drops in without
touching protocol code. When another package needs to prove that an injected dependency
can be swapped for an independent implementation, this is the pattern to copy:
structural interface in `types.ts`, zero imports of the implementation package,
fake-implementation e2e proof in `tests/`.

The injected seams (`events: EventProvider`, `clock: Clock`) follow the same
rule: no fallback, no platform globals in `src/`, all time and event backends
supplied by the composition root.

## Position in BrowserCore

```
Application
      │
   @browsercore/http3
      │
   @browsercore/quic
      │
     UDP
      │
      IP
```

Every higher networking layer communicates with the network exclusively through the layers below it.

## Contributing

Contributions are welcome: bug reports, reproductions, docs and code alike. Start with [CONTRIBUTING.md](CONTRIBUTING.md); the full guide lives in the [browsersmith repo](https://github.com/jverneuer/browsersmith/blob/main/CONTRIBUTING.md). New contributors can start with the [`good first issue`](https://github.com/jverneuer/browsercore-http3/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) label. For security issues, use [SECURITY.md](SECURITY.md), never a public issue.

## License

MIT
