# Parsing and limits

The parser accepts LF, CRLF and CR line endings. A blank line dispatches an
event. Consecutive `data:` fields are joined with a newline. `event`, `id` and
`retry` follow the SSE field rules; invalid `retry` values are ignored and an
`id` containing NUL is ignored.

`max_line_bytes` defaults to 64 KiB and `max_data_bytes` to 1 MiB. Exceeding a
limit changes `state` to `SSE_ERROR` and sets a stable error name. Further
input is ignored, so malformed or oversized input cannot crash the parser.
