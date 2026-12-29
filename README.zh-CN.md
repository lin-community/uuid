# uuid

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言（`>=0.22.0-rc.1`）的零依赖纯 Lin RFC 9562 UUID 生成、解析、格式化与字节/URN 转换库。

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
"lin-community/uuid" = "0.1.6"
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

在 `Lin 0.22.0-rc.1`（`aarch64-macos`，`--opt speed --samples 5 --time 300ms`）下实测：

| 基准测试 | `0.1.5` 中位数 | `0.1.6` 中位数 | 加速比 | B/op (`0.1.5 -> 0.1.6`) | allocs/op (`0.1.5 -> 0.1.6`) |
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

## 许可证

Apache-2.0
