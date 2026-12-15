# tigr_sse

Incremental, sans-IO Server-Sent Events parsing for Tigr. It implements the
WHATWG event-stream field rules over `list[int]` byte chunks and leaves HTTP
transport and reconnect scheduling to the caller.

## Install

```powershell
daomai install tigr_sse
```

## Quick start

```tigr
from sse import parse_sse

events = parse_sse([100, 97, 116, 97, 58, 32, 104, 105, 10, 10])
print(events[0].data)  # hi
```

See [the documentation](sse/docs/README.md) for incremental parsing and
limits.

## Capabilities

- `SseParser`: incremental UTF-8/event-stream parsing with multiline `data`,
  `id`, `event` and `retry` fields.
- `parse_sse`: bounded complete-buffer convenience parser.

Runtime: DaoMai/Tigr on Windows x64; no third-party module dependencies. The
module does not open HTTP sockets, schedule reconnects or enforce TLS.
