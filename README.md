# uuid

English | [简体中文](README.zh-CN.md)

Zero-dependency pure-Lin RFC 9562 UUID generator, parser, formatter, and byte/URN conversion library for the [Lin](https://github.com/linlang-dev/lin) programming language (`>=0.22.0`).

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
  - `Parse`, `ParseUrn` (`urn:uuid:...`, case-insensitive), `ParseAny` (canonical or URN), and `IsValid`.
  - `ToString`, `ToUrn`, `FromBytes`, `FromSlice`, and `ToBytes` (16-byte big-endian).
- **Inspection & Helpers**: `Version`, `Variant`, `IsNil`, `Equals`, `UnixMillisToGregorian100ns`, and `GREGORIAN_UNIX_OFFSET_100NS`.
- **Pure Lin**: Zero external dependencies, zero FFI, and zero `unsafe`.

> **Security Note**: MD5 and SHA-1 implemented inside this package are strictly for deterministic RFC 9562 v3/v5 namespace UUID generation and MUST NOT be used for passwords, signatures, or general cryptographic hashing.

## Installation

Add `lin-community/uuid` to your `lin.toml`:

```toml
[dependencies]
"lin-community/uuid" = "0.1.4"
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
- **Core Generators**: `Nil()`, `Max()`, `NewV4()`, `V4(var rng)`, `NewV7()`, `V7(unixMs, var rng)`, `V1(timestamp100ns, clockSeq, node)`, `V6(timestamp100ns, clockSeq, node)`, `V3(ns, name)`, `V3String(ns, name)`, `V5(ns, name)`, `V5String(ns, name)`, `V8(custom)`
- **Namespaces**: `NamespaceDns()`, `NamespaceUrl()`, `NamespaceOid()`, `NamespaceX500()`
- **Parsing & Conversion**: `Parse(s)`, `ParseUrn(s)`, `ParseAny(s)`, `IsValid(s)`, `FromBytes(bytes)`, `FromSlice(slice)`, `UnixMillisToGregorian100ns(unixMs)`
- **`Uuid` Methods**: `ToString()`, `ToUrn()`, `ToBytes()`, `Version()`, `Variant()`, `IsNil()`, `Equals(other)`

## License

Apache-2.0
