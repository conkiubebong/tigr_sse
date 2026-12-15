# Quick start

Use `parse_sse` for a complete byte sequence, or keep an `SseParser` instance
for a network stream split across arbitrary chunks.

```tigr
from sse import SseParser

p = SseParser()
events = p.feed([100, 97, 116, 97, 58, 32, 111, 107, 10])
events2 = p.feed([10])
print(events2[0].data)  # ok
```

The parser does not create sockets, perform DNS, or reconnect. Pair it with
`tigr_http` when those behaviors are needed.
