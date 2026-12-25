# blood-dns

Pure-Blood DNS wire codec and async resolver implementing RFC 1035, EDNS0 (RFC 6891), DNS over TLS (DoT, RFC 7858), DNS over HTTPS (DoH, RFC 8484), and SRV service discovery (RFC 2782).

Zero `unsafe`, zero FFI, and strictly separated capability boundaries.

> **Status: Pre-alpha (Blood 0.0.22)**
>
> Blood is pre-alpha and APIs may change before 1.0. Blood's `pkg/tls` and `std.crypto` (used by DoT in `pkg/dns` and DoH in `pkg/doh`) are **early pre-alpha and unaudited — do not use DoT or DoH in production**. The pure wire codec (`pkg/wire`) has `caps: []` and uses no TLS.

## Packages and Installation

`blood-dns` is a Blood workspace split along capability boundaries so callers pay only for the capabilities they use:

| Package | Path | Capabilities (`caps`) | What it provides |
|---|---|---|---|
| `dns.wire` | `pkg/wire` | `[]` | Pure RFC 1035 & EDNS0 wire codec, names/compression, records, response validation, `/etc/resolv.conf` parser, SRV priority/weight selection, TTL cache, DoH URL helpers |
| `dns` | `pkg/dns` | `[.Clock, .Fs, .Net, .Random]` | Async resolver, UDP with timeout/retry and TC-bit TCP fallback, TCP framing, DoT (RFC 7858 via `pkg/tls` & `pkg/tls/io`), CNAME chain following, SRV discovery, `/etc/resolv.conf` loader, concurrent batching |
| `dns.doh` | `pkg/doh` | `[.Clock, .Fs, .Net, .Process, .Random, .Scheduler]` | RFC 8484 DoH (`POST` and `GET` `application/dns-message`) over `pkg/http` + `dns.Transport` layer |
| `dns_examples` | `examples` | CLI demo binary | Runnable CLI (`demo`, `lookup`, `dot`, `doh`, `srv`) — excluded when fetching library packages |

### Install

Add the package you need with `blood pkg add` (using `--path` to select the workspace member, per Blood's monorepo publishing conventions):

```sh
# Pure wire codec only (caps: [], zero runtime dependencies)
blood pkg add github:travisjeffery/blood-dns@v0.1.0 --path pkg/wire

# Resolver + UDP / TCP / DoT / SRV (caps: [.Clock, .Fs, .Net, .Random])
blood pkg add github:travisjeffery/blood-dns@v0.1.0 --path pkg/dns

# DNS over HTTPS transport (RFC 8484 via pkg/http)
blood pkg add github:travisjeffery/blood-dns@v0.1.0 --path pkg/doh
```

When adding `pkg/dns` or `pkg/doh`, approve the requested dependency `caps` (and `grants` for `pkg/http`'s transitive `schedule` dependency if using `pkg/doh`) in your `package.blood` / `workspace.blood`, then run `blood pkg lock`.

## Usage

### Pure Wire Codec (`dns.wire`, `caps: []`)

```blood
let name = dns.wire.Name.parse("example.com")?
let query = dns.wire.Message.query_edns(0x1a2b, name, .A, dns.wire.Edns0 {
    udp_payload_size: 1232
    dnssec_ok: true
})
let bytes = dns.wire.encode(query)?
let decoded = dns.wire.decode(bytes)?
assert decoded == query
```

### UDP / TCP / DoT Resolver (`dns`)

```blood
// Load upstream nameservers from /etc/resolv.conf (falls back to 1.1.1.1 & 8.8.8.8).
let cfg = dns.Config.from_system()
let addrs = dns.lookup_a("example.com", cfg)?

// Query over DNS over TLS (RFC 7858, TLS 1.3 on port 853).
let dot_addr = std.sys.SocketAddr.v4(std.sys.Ipv4Addr.from_octets([1, 1, 1, 1]), 853)
let dot_cfg = dns.Config.with_dot(dot_addr, "cloudflare-dns.com")
let dot_addrs = dns.lookup_a("example.com", dot_cfg)?

// RFC 2782 SRV service discovery (sorted by priority + weighted random selection).
let endpoints = dns.lookup_srv("grpc", "tcp", "example.com", cfg)?
```

### DNS over HTTPS (`dns.doh`, RFC 8484)

`dns.doh.DohTransport` implements the `dns.Transport` service over `http.Client`, so every resolver helper (CNAME chasing, caching, SRV discovery, concurrent batching) works unchanged over DoH — and tests run offline with `http.Client.Stub`:

```blood
// Production: provide `http.Client.Host` or `http.ClientFetch` + `dns.doh.DohTransport`.
let doh_cfg = dns.doh.Config.post("https://cloudflare-dns.com/dns-query")
provide { http.Client.Host, dns.doh.DohTransport(doh_cfg) } {
    let ips = dns.lookup_a_with_transport("api.example.com", dns.Config.default())?
}
```

### TTL Caching and Concurrent Queries

```blood
let cache = dns.new_cache(dns.wire.CacheConfig.default())?
let name = dns.wire.Name.parse("example.com")?

// Serves subsequent calls from cache with decremented TTLs until expiration.
let r1 = dns.resolve_cached(mut cache, name, .A, cfg)?
let r2 = dns.resolve_cached(mut cache, name, .A, cfg)?

// Concurrent batch lookups over `std.tasks.Tasks`:
let results = dns.resolve_many_with_transport([(name, .A), (name, .AAAA)], cfg)
```

## API Overview

### `dns.wire` (`pkg/wire`, `caps: []`)

- **Types:** `Header`, `Flags`, `Opcode`, `RCode`, `RecordType` (`A`, `AAAA`, `CNAME`, `NS`, `PTR`, `MX`, `TXT`, `SOA`, `SRV`, `CAA`, `OPT`, `ANY`, `Unknown(u16)`), `Class`, `Question`, `Record`, `RData`, `Edns0`, `EdnsOption`, `Message`.
- **Names:** `Name.parse`, `Name.from_labels`, `Name.root`, `Name.to_ascii`, `Name.to_fqdn`, `Name.to_lowercase`, `Name.eq_ignore_case`, `Name.canonical_key`, `Name.append`, `Name.encode_compressed`, `Name.encode_uncompressed`, `Name.decode`.
- **Codec:** `encode`, `encode_with`, `encode_into`, `decode`, `decode_prefix`, `encode_tcp_frame`, `decode_tcp_frame`.
- **Validation & Helpers:** `validate_response`, `parse_resolv_conf`, `srv_query_name`, `extract_srv_targets`, `sort_srv_by_priority`, `select_srv_order`, `doh_encode_get_url`, `doh_decode_dns_param`, `Cache` (`Cache.with_key`, `get`, `put`, `evict_expired`, `compute_cache_ttl`).
- **Errors:** `dns.wire.Error`, `dns.wire.ValidationError`.

### `dns` (`pkg/dns`, `caps: [.Clock, .Fs, .Net, .Random]`)

- **Configuration:** `Upstream` (`.Udp`, `.Tcp`, `.Dot`), `Config` (`default`, `with_udp`, `with_tcp`, `with_dot`, `from_resolv_conf`, `from_system`), `load_resolv_conf`.
- **Transports:** `Transport` service, `SystemTransport` layer, `exchange_udp`, `exchange_tcp`, `exchange_dot`, `exchange_upstream`.
- **Resolver:** `resolve`, `resolve_with_transport`, `resolve_cached`, `query_with_transport`, `resolve_many_with_transport`, `new_cache`, `lookup_a`, `lookup_aaaa`, `lookup_txt`, `lookup_mx`, `lookup_srv` (and `*_with_transport` variants).
- **Errors:** `dns.Error`.

### `dns.doh` (`pkg/doh`, `caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler]`)

- **Types & Layer:** `Method` (`.Post`, `.Get`), `Config` (`default`, `post`, `get`), `build_request`, `exchange`, `DohTransport` layer.

## Architecture Notes

- **RFC 1035 Name Compression & Safety:** `Name.decode` enforces bounded decoding inside each record's `RDLENGTH`, rejects forward pointers (`target > cur`), self-pointers, pointer cycles (visited-offset tracking + 128-hop ceiling), out-of-bounds pointers, reserved label prefix tags (`01`/`10`), labels > 63 bytes, and uncompressed expansions > 255 bytes (defeating compression bombs). Header section counts are bounded by packet byte length before preallocation to prevent OOM on crafted headers.
- **RFC 2782 / RFC 3597 SRV Wire Rules:** SRV `target` names are encoded uncompressed per RFC 2782 while tolerating compressed targets on decode. Root `"."` targets are filtered out as "service not available".
- **UDP Reliability & TC Fallback:** `exchange_udp` uses non-blocking sockets with `std.sys.Poll` deadlines, retries on timeout, ignores malformed or ID/question-mismatched datagrams without aborting the wait window, and automatically falls back to TCP (`exchange_tcp`) when a valid reply sets the `TC` flag.
- **HashDoS-Safe Caching:** `dns.wire.Cache` uses `std.SecureMap` (keyed SipHash-1-3) seeded from `std.sys.Random` via `dns.new_cache`, respecting configurable `min_ttl_secs` / `max_ttl_secs` and bounded `max_entries`.
- **Zero `unsafe`:** Every package runs entirely in safe Blood with no `provide { std.Unsafe }` and no C FFI.

## Testing and Verification

Pinned to Blood `0.0.22` in `workspace.blood`.

```sh
blood check
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
blood build dns_examples.main -o ./dns_examples
./dns_examples demo
```

Test suites include:

- **Wire captures & edge cases** (`pkg/wire/src/*_tests.blood`): byte-exact decode/re-encode of known RFC 1035 captures, all record types, EDNS0 extended RCODE/DO/options, compression pointer loop/forward/OOB/expansion-bomb rejections, malformed RDATA, TCP framing, `/etc/resolv.conf` parsing, SRV ordering, and TTL cache expiration/eviction.
- **`pkg/verify` property tests** (`pkg/wire/src/wire_spec_tests.blood`): randomized message round-trips (compressed and uncompressed), arbitrary-byte no-trap fuzzing of `decode`, `Name.decode`, and `decode_tcp_frame`, name-compression round-trips, and DoH GET/TCP framing round-trips.
- **Transport & resolver integration tests** (`pkg/dns/src/*_tests.blood`): live loopback UDP retry + spoofed-ID rejection, UDP-to-TCP fallback on `TC=1`, real end-to-end TLS 1.3 DoT handshake/exchange/SNI-rejection, CNAME chasing/cycle/hop limits, virtual-clock TTL caching, SRV discovery, concurrent `par_map` lookups, and `MemFs` `/etc/resolv.conf` loading.
- **DoH tests** (`pkg/doh/src/doh_tests.blood`): RFC 8484 `POST`/`GET`, transaction ID zeroing/restoration, `application/dns-message` header & status checks, and `DohTransport` integration over `http.Client.Stub`.

## License

MIT License — Copyright (c) 2026 Travis Jeffery. See [LICENSE](LICENSE).
