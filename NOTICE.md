# NOTICE

`amqp_wire` (`Blood-Libs/amqp-wire`) is an independent, clean-room pure Blood
implementation of the AMQP 0-9-1 (RabbitMQ) sans-I/O binary wire codec, field
table/array type system, content properties, protocol methods, and AMQP URI
parser.

## Upstream Reference Studied

- **Project:** `amq-protocol` (`amqp-rs/amq-protocol`)
- **Repository:** <https://github.com/amqp-rs/amq-protocol>
- **Commit SHA studied:** `f03eb210259ad265e9526178d2082b3e8a220de8` (v10.9.0)
- **Original Copyright:** Copyright (c) 2017-2026, Marc-Antoine Perennou
- **Original License:** BSD 2-Clause "Simplified" License

### Full BSD-2-Clause License Text (`amqp-rs/amq-protocol`)

```text
Copyright (c) 2017-2026, Marc-Antoine Perennou <Marc-Antoine@Perennou.com>
All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the
following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following
disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following
disclaimer in the documentation and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES,
INCLUDING, BUT NOT LIMITED TO THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY,
WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF
THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

## Protocol Specification Reference

- **Specification:** AMQP 0-9-1 with RabbitMQ extensions (`amqp-rabbitmq-0.9.1.json`,
  `confirm`, `basic.nack`, `exchange.bind`/`unbind`, `connection.blocked`/`unblocked`,
  `connection.update-secret`, RabbitMQ `FieldTable` type tags `'s'`, `'l'`, `'x'`).
- **Specification Copyright:** Copyright (C) 2007-2024 Broadcom Inc. and its subsidiaries
  (MIT-licensed machine-readable specification JSON).

This repository contains no code copied verbatim from `amqp-rs/amq-protocol`;
all Blood source files are original implementations written to conform
byte-for-byte with the AMQP 0-9-1 wire specification and are licensed under the
MIT License (see `LICENSE`).
