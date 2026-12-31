# Changelog

All notable changes to `amqp_wire` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- Pure Blood (`v0.0.26`, `caps: []`, `0 unsafe`, `0` external dependencies) sans-I/O binary wire codec for AMQP 0-9-1 and RabbitMQ extensions.
- Protocol Header (`"AMQP\x00\x00\x09\x01"`) parser/validator and encoder.
- Incremental streaming frame codec (`parse_frame`, `parse_frame_with_max`, zero-copy `parse_raw_frame`, zero-alloc `frame_len`, single-pass `encode_frame_into`, `encode_frame`) with strict `0xCE` frame-end verification, trailing-byte rejection, and AMQP channel-rule validation (`Frame.validate`, `Frame.check_rule`, `SoftError`, `HardError`).
- Full RabbitMQ `AmqpValue` / `FieldTable` / `FieldArray` codec covering all 18 wire tags (`t`, `b`, `B`, `s`/`U`, `u`, `I`, `i`, `l`/`L`, `f`, `d`, `D`, `S`, `A`, `T`, `F`, `V`, `x`) with `MAX_FIELD_NESTING = 64` recursion guard and LSB-first `BitFlags` packing/unpacking.
- `ContentHeader` and `BasicProperties` codec supporting all 14 standard properties and continuation words.
- Full encode/decode support for all 66 methods across 8 AMQP 0-9-1 + RabbitMQ classes (`Connection`, `Channel`, `Access`, `Exchange`, `Queue`, `Basic`, `Confirm`, `Tx`), including `ConnectionTune.negotiate`.
- RFC / RabbitMQ `amqp://` & `amqps://` URI parser & canonical formatter with IPv6/IPv4/domain support, percent-decoding, credential-safe errors, and SASL `PLAIN`/`AMQPLAIN` payload helpers.
- 30+ unit and seeded `std.Tape` property/fuzz tests passing cleanly on BIR VM with `0` lint findings.
