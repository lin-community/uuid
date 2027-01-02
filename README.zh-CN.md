# uuid

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言（`>=0.22.0`）的零依赖纯 Lin RFC 9562 UUID 生成、解析、格式化与字节/URN 转换库。

## 核心特性

- **完整覆盖 RFC 9562 版本**：
  - **v1**：格里高利历 100ns 时间戳 + 时钟序列 + 48 位节点标识（`V1`）。
  - **v3 / v5**：基于 MD5（`V3`、`V3String`）与 SHA-1（`V5`、`V5String`）的确定性命名空间 UUID。
  - **v4**：随机 UUID（`NewV4`、`V4`）。
  - **v6**：字段重排可按字典序排序的格里高利历时间戳 UUID（`V6`）。
  - **v7**：基于 Unix 毫秒时间戳有序生成的 UUID（`NewV7`、`V7`）。
  - **v8**：自定义 128 位 UUID 并自动写入 RFC 9562 版本与变体位（`V8`）。
  - **哨兵值**：`Nil()`（全 `0`）与 `Max()`（全 `0xFF`）。
- **标准命名空间**：内置 `NamespaceDns()`、`NamespaceUrl()`、`NamespaceOid()` 与 `NamespaceX500()`。
- **规范字符串、URN 与原始字节**：
  - `Parse`、`ParseSlice`、`ParseUrn`、`ParseUrnSlice`（大小写不敏感 `urn:uuid:...`）、`ParseAny`（同时接受规范格式与 URN）及 `IsValid`。
  - `ToString`、`FormatBytes`、`FormatInto`、`ToUrn`、`FormatUrnBytes`、`FormatUrnInto`、`FromBytes`、`FromSlice` 与 `ToBytes`（16 字节大端序）。
- **属性检查与辅助函数**：`Version`、`Variant`、`IsNil`、`IsMax`、`TimestampMillis`、`IsValidRfc9562`、`Compare`、`Equals`、`MonotonicV7`、`UnixMillisToGregorian100ns` 与 `GREGORIAN_UNIX_OFFSET_100NS`。
- **纯 Lin**：零第三方依赖、零 FFI，且 `NewV4`/`NewV7`/`V3`/`V5`/`Parse`/`FormatInto` 全链路零堆分配。

> **安全说明**：本包内置的 MD5 与 SHA-1 仅用于确定性 RFC 9562 v3/v5 命名空间 UUID 生成，严禁用于密码存储、数字签名或通用密码学哈希。

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/uuid" = "0.1.8"
```

```bash
lin fetch
```

## 使用示例

```lin
import uuid

pub fun Main() -> I64 {
	let id4 = uuid.NewV4()
	let id7 = uuid.NewV7()
	Println("v4: ${id4.ToString()}")
	Println("v7: ${id7.ToString()}")

	// 确定性 RFC 9562 v5 命名空间 UUID
	let id5 = uuid.V5String(uuid.NamespaceDns(), "www.example.com")
	Println("v5 URN: ${id5.ToUrn()}")

	// 解析规范字符串或 URN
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

## 公开 API

- **常量**：`GREGORIAN_UNIX_OFFSET_100NS`
- **生成器**：`Nil()`、`Max()`、`NewV4()`、`V4(var rng)`、`NewV7()`、`V7(unixMs, var rng)`、`MonotonicV7`、`V1(timestamp100ns, clockSeq, node)`、`V6(timestamp100ns, clockSeq, node)`、`V3(ns, name)`、`V3String(ns, name)`、`V5(ns, name)`、`V5String(ns, name)`、`V8(custom)`
- **标准命名空间**：`NamespaceDns()`、`NamespaceUrl()`、`NamespaceOid()`、`NamespaceX500()`
- **解析与转换**：`Parse(s)`、`ParseSlice(raw)`、`ParseUrn(s)`、`ParseUrnSlice(raw)`、`ParseAny(s)`、`IsValid(s)`、`FromBytes(bytes)`、`FromSlice(slice)`、`UnixMillisToGregorian100ns(unixMs)`
- **`Uuid` 方法**：`ToString()`、`FormatBytes()`、`FormatInto(sb)`、`ToUrn()`、`FormatUrnBytes()`、`FormatUrnInto(sb)`、`ToBytes()`、`Version()`、`Variant()`、`IsNil()`、`IsMax()`、`TimestampMillis()`、`IsValidRfc9562()`、`Compare(other)`、`Equals(other)`

## 性能基准

在 `Lin 0.22.0`（`aarch64-macos`，`--opt speed --samples 3 --time 100ms`）下实测：

| 基准测试 | `0.1.8` 中位数 | ± | 吞吐量 | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchUuidV4` | **15.5 ns** | 1.1% | - | 0 B | 0 |
| `BenchUuidNewV4` | **90.4 ns** | 0.3% | - | 0 B | 0 |
| `BenchUuidV7` | **16.1 ns** | 1.0% | - | 0 B | 0 |
| `BenchUuidNewV7` | **172.0 ns** | 0.5% | - | 0 B | 0 |
| `BenchUuidV3` | **436.1 ns** | 0.6% | - | 0 B | 0 |
| `BenchUuidV5` | **525.3 ns** | 0.1% | - | 0 B | 0 |
| `BenchUuidToString` | **107.4 ns** | 1.0% | 319.5 MB/s | 48 B | 1 |
| `BenchUuidFormatInto` | **56.0 ns** | 1.4% | 613.2 MB/s | 0 B | 0 |
| `BenchUuidToUrn` | **128.0 ns** | 0.8% | 335.4 MB/s | 48 B | 1 |
| `BenchUuidParse` | **63.1 ns** | 0.8% | 543.8 MB/s | 0 B | 0 |
| `BenchUuidParseUrn` | **87.4 ns** | 3.0% | 490.8 MB/s | 0 B | 0 |

## 许可证

Apache-2.0
