# Module map

## Capabilities

| Capability | Public API | Verified target |
| --- | --- | --- |
| Incremental SSE parsing | `SseParser` | windows-x64 |
| Complete-buffer parsing | `parse_sse` | windows-x64 |

The public import is `sse`; install with `daomai install tigr_sse`.

## Scope

This module ports the protocol parsing portion needed by an SSE client. It is
sans-IO: callers provide received bytes and decide how to open, retry and
close an HTTP connection.

## Upstream references

- WHATWG HTML Server-sent events, event-stream interpretation:
  https://html.spec.whatwg.org/multipage/server-sent-events.html
- `launchdarkly/rust-eventsource-client`, dual MIT/Apache-2.0. Used as a
  reference for client-facing event fields and retry state, not copied.
- `tmaxmax/go-sse`, MIT. Used as a reference for spec-compliant parser
  behavior, multiline data and bounded event input, not copied.

The implementation is written for Tigr's byte-list runtime and contains no
copied upstream source. See `LICENSE-UPSTREAM` for license notices.
