# koli-hex


Hexadecimal text for any bytes held in a `str`, the counterpart of the Rust crate `hex`.

| Signature | Meaning |
|---|---|
| `encode(s: str) -> str` | two lowercase digits for each byte |
| `decode(s: str) -> str!` | accepts lowercase and uppercase digits |

Errors are `odd length N` and `invalid character at byte I`. Positions start at 0.

## Example

```koli
use hex

fn main() {
    print(hex.encode("koli"))
    let text = hex.decode("6B6F6c69") else err {
        print(err)
        return
    }
    print(text)
    hex.decode("6b6g") else err {
        print(err)
    }
}
```

```output
6b6f6c69
koli
invalid character at byte 3
```

## Use it

This library is part of [koli](https://github.com/tempestrimuru0/koli) 0.2 and later: write `use hex` at the top of the file. There is nothing to download.

To change it for your project, copy `hex.koli` next to your program and write `use "hex.koli"`.

This file is written in koli alone. The version included in koli 0.2.2 gives the same results and is faster.

## Test

`koli run tests/hex.koli` must print the text of `tests/hex.out`.

## License

[MIT](LICENSE)
