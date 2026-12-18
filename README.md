# uuid

Pure-Lin RFC 9562 UUID v4 (random) and UUID v7 (time-ordered) generator and parser.

## Installation

```toml
[dependencies]
"lin-community/uuid" = "0.1.1"
```

## Usage

```lin
import uuid

pub fun Main() -> I64 {
	let id4 = uuid.NewV4()
	let id7 = uuid.NewV7()
	Println("v4: ${id4.ToString()}")
	Println("v7: ${id7.ToString()}")
	0
}
```

## License

Apache-2.0
