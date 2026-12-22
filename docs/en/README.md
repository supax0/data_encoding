<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# data_encoding

**Base64, base32, hex, PEM, DER, CBOR, MessagePack and varints**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

The encodings that carry binary data through text, files and network protocols. Decoders are strict: input that breaks the format is refused with an error, never guessed at.

## Features

- Text encodings: base64, base64url, base32 and hexadecimal
- Binary object formats: CBOR (RFC 8949) and MessagePack
- Certificate and key encodings: PEM (RFC 7468) and strict DER
- Unsigned, signed and zigzag variable-length integers
- Streaming base64 and hex, and adapters for the standard readers and writers

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add data_encoding
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `data_encoding.base64` | `ترميز_البيانات.قاعدة64` | Base64 and base64url |
| `data_encoding.base32` | `ترميز_البيانات.قاعدة32` | Base32 |
| `data_encoding.hex` | `ترميز_البيانات.سداسي` | Hexadecimal |
| `data_encoding.pem` | `ترميز_البيانات.بي_إي_إم` | PEM blocks |
| `data_encoding.der` | `ترميز_البيانات.دي_إي_آر` | Reading and writing DER elements |
| `data_encoding.cbor` | `ترميز_البيانات.سيبور` | CBOR |
| `data_encoding.msgpack` | `ترميز_البيانات.ماسج_باك` | MessagePack |
| `data_encoding.varint` | `ترميز_البيانات.فارنت` | Variable-length integers |
| `data_encoding.codecs` | `ترميز_البيانات.مرمزات` | Encoding and decoding through readers and writers |

## Notes

- CBOR and MessagePack are read item by item; they do not build a document in memory.

## Dependencies

Installed automatically: [datetime](https://github.com/supax0/datetime)

## License

[MIT](../../LICENSE)
