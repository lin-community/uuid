# uuid

English | [简体中文](README.zh-CN.md)

Zero-dependency pure-Lin RFC 9562 UUID generator, parser, formatter, and byte/URN conversion library for the [Lin](https://github.com/linlang-dev/lin) programming language (`>=0.22.0-rc.1`).

## Features

- **Full RFC 9562 Version Coverage**:
  - **v1**: Gregorian 100ns timestamp + clock sequence + 48-bit node ID (`V1`).
  - **v3 / v5**: Deterministic namespace-based UUIDs using MD5 (`V3`, `V3String`) and SHA-1 (`V5`, `V5String`).
  - **v4**: Random UUIDs (`NewV4`, `V4`).
  - **v6**: Reordered field-sortable Gregorian timestamp UUIDs (`V6`).
  - **v7**: Unix-millisecond time-ordered UUIDs (`NewV7`, `V7`).
  - **v8**: Custom 128-bit UUIDs with RFC 9562 version/variant bits applied (`V8`).
  - **Sentinels**: `Nil()` (all-zero) and `Max()` (all-`0xFF`).
- **Standard Namespaces**: `NamespaceDns()`, `NamespaceUrl()`, `NamespaceOid()`, and `NamespaceX500()`.
- **Canonical Strings, URNs & Raw Bytes**:
  - `Parse`, `ParseSlice`, `ParseUrn`, `ParseUrnSlice` (`urn:uuid:...`, case-insensitive), `ParseAny` (canonical or URN), and `IsValid`.
  - `ToString`, `FormatBytes`, `FormatInto`, `ToUrn`, `FormatUrnBytes`, `FormatUrnInto`, `FromBytes`, `FromSlice`, and `ToBytes` (16-byte big-endian).
- **Inspection & Helpers**: `Version`, `Variant`, `IsNil`, `IsMax`, `TimestampMillis`, `IsValidRfc9562`, `Compare`, `Equals`, `MonotonicV7`, `UnixMillisToGregorian100ns`, and `GREGORIAN_UNIX_OFFSET_100NS`.
- **Pure Lin**: Zero external dependencies, zero FFI, and zero heap allocations on `NewV4`/`NewV7`/`V3`/`V5`/`Parse`/`FormatInto`.

> **Security Note**: MD5 and SHA-1 implemented inside this package are strictly for deterministic RFC 9562 v3/v5 namespace UUID generation and MUST NOT be used for passwords, signatures, or general cryptographic hashing.

## Installation

Add `lin-community/uuid` to your `lin.toml`:

```toml
[dependencies]
"lin-community/uuid" = "0.1.6"
```

```bash
lin fetch
```

## Usage

```lin
import uuid

pub fun Main() -> I64 {
	let id4 = uuid.NewV4()
	let id7 = uuid.NewV7()
	Println("v4: ${id4.ToString()}")
	Println("v7: ${id7.ToString()}")

	// Deterministic RFC 9562 v5 namespace UUID
	let id5 = uuid.V5String(uuid.NamespaceDns(), "www.example.com")
	Println("v5 URN: ${id5.ToUrn()}")

	// Parse canonical string or URN
	let parsed = match uuid.ParseAny(id5.ToUrn()) {
		.Ok(u) => u
		.Err(_) => return 1
	}
	let raw: Array[U8, 16] = parsed.ToBytes()
	let roundTrip = uuid.FromBytes(raw)
	Println("equal: ${roundTrip.Equals(id5)}")
	0
}
```

## Public API

- **Constants**: `GREGORIAN_UNIX_OFFSET_100NS`
- **Core Generators**: `Nil()`, `Max()`, `NewV4()`, `V4(var rng)`, `NewV7()`, `V7(unixMs, var rng)`, `MonotonicV7`, `V1(timestamp100ns, clockSeq, node)`, `V6(timestamp100ns, clockSeq, node)`, `V3(ns, name)`, `V3String(ns, name)`, `V5(ns, name)`, `V5String(ns, name)`, `V8(custom)`
- **Namespaces**: `NamespaceDns()`, `NamespaceUrl()`, `NamespaceOid()`, `NamespaceX500()`
- **Parsing & Conversion**: `Parse(s)`, `ParseSlice(raw)`, `ParseUrn(s)`, `ParseUrnSlice(raw)`, `ParseAny(s)`, `IsValid(s)`, `FromBytes(bytes)`, `FromSlice(slice)`, `UnixMillisToGregorian100ns(unixMs)`
- **`Uuid` Methods**: `ToString()`, `FormatBytes()`, `FormatInto(sb)`, `ToUrn()`, `FormatUrnBytes()`, `FormatUrnInto(sb)`, `ToBytes()`, `Version()`, `Variant()`, `IsNil()`, `IsMax()`, `TimestampMillis()`, `IsValidRfc9562()`, `Compare(other)`, `Equals(other)`

## Benchmarks

Measured with `lin bench --opt speed --samples 5 --time 300ms .` on `Lin 0.22.0-rc.1` (`aarch64-macos`):

| Benchmark | `0.1.5` Median | `0.1.6` Median | Speedup | B/op (`0.1.5 -> 0.1.6`) | allocs/op (`0.1.5 -> 0.1.6`) |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchUuidV4` | 18.8 ns | **14.3 ns** | **1.31x** | 0 B -> 0 B | 0 -> 0 |
| `BenchUuidNewV4` | 418.2 ns | **88.8 ns** | **4.71x** | 64 B -> **0 B** | 2 -> **0** |
| `BenchUuidV7` | 17.6 ns | **14.8 ns** | **1.19x** | 0 B -> 0 B | 0 -> 0 |
| `BenchUuidNewV7` | 367.3 ns | **165.9 ns** | **2.21x** | 65 B -> **0 B** | 2 -> **0** |
| `BenchUuidV3` | 1.5 us | **427.3 ns** | **3.51x** | 240 B -> **0 B** | 4 -> **0** |
| `BenchUuidV5` | 2.0 us | **519.4 ns** | **3.85x** | 243 B -> **0 B** | 4 -> **0** |
| `BenchUuidToString` | 113.2 ns | **106.4 ns** | **1.06x** | 48 B -> 48 B | 1 -> 1 |
| `BenchUuidFormatInto` | - | **51.2 ns** | - | **0 B** | **0** |
| `BenchUuidToUrn` | 220.6 ns | **117.8 ns** | **1.87x** | 96 B -> 48 B | 2 -> 1 |
| `BenchUuidParse` | 83.6 ns | **54.0 ns** | **1.55x** | 0 B -> 0 B | 0 -> 0 |
| `BenchUuidParseUrn` | 99.8 ns | **74.4 ns** | **1.34x** | 0 B -> 0 B | 0 -> 0 |

## License

Apache-2.0
