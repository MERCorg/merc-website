# Model-based testing messages

This page specifies the wire format of the protocol between an MBT tool and a
test adapter: the transport, the encoding of actions, every message with its
fields and direction, and the rules by which the MBT tool processes
observations and answers them. It is the reference for implementing a new
adapter or a new tool side, and describes protocol version `0.2` (draft). It
assumes the roles, the session lifecycle and the testing loop of
[Model-based testing protocol](mbt-protocol.md).

## Transport

The protocol runs over a WebSocket (RFC 6455). The adapter listens on an
endpoint configured out of band, such as `ws://host:port/mbt`, and the MBT
tool connects to it; one connection carries one session. Every message is a
UTF-8 text frame holding exactly one JSON object, with no content after it. A
receiver answers a frame that is not valid JSON, or not an object, with an
`error` of code `malformed_message` and closes the connection.

Every message has a string field `type`. Requests and reported observations
carry a sender-chosen string `id`; acknowledgements, warnings, errors and
replies carry the `id` they answer in `in_reply_to`. A receiver ignores
unknown fields, for forward compatibility, and answers an unknown `type`
with an `error` of code `unknown_type` but otherwise ignores the message and
keeps the connection open.

## Action encoding

A single action is an object with the mCRL2 action name and its arguments as
an ordered list of strings; an action without parameters has an empty list:

```json
{ "name": "a", "args": ["3"] }
```

A multi-action is a list of single actions, of length 1 for a single action:

```json
[ { "name": "a", "args": ["3"] }, { "name": "b", "args": ["true"] } ]
```

An mCRL2 multi-action is a multiset, so the order of the list carries no
meaning for matching. Implementations canonicalise a multi-action before
comparing, for instance by sorting on `(name, args)`, and preserve the
received order for logging.

Arguments are untyped on the wire. Two multi-actions match when their
canonical forms are equal as strings, so both peers produce the same string
for the same data value. The recommended canonical form is the output of the
mCRL2 pretty printer after rewriting with the data equations of the LPS. An
adapter that writes `"1"` where the tool produces `"1 + 0"` causes a false
non-match.

Quiescence is not a multi-action. It has its own message and its own field in
`enabled`, so that it cannot be confused with a user action named `delta`.

## Messages

The table lists every message type; the subsections give the fields.

| `type` | direction | answered by |
|---|---|---|
| `hello` | both | `hello` from the adapter |
| `heartbeat` | both | nothing |
| `close` | both | nothing |
| `reset` | adapter to tool | `reset_ack` |
| `get_enabled` | adapter to tool | `enabled` |
| `input` | adapter to tool | `ack` or `error` |
| `output` | adapter to tool | `ack`, or `warning` then `ack` or `error` |
| `quiescence` | adapter to tool | `ack` or `error` |
| `ack`, `warning`, `error` | tool to adapter | nothing |

### Handshake

Once the connection is open, the MBT tool sends `hello`, naming itself and
the LPS it has loaded:

```json
{
  "type": "hello",
  "role": "mbt_tool",
  "protocol_version": "0.2",
  "tool": { "name": "merc-mbt", "version": "1.0.0" },
  "lps": { "identifier": "system.lps", "hash": "sha256:..." }
}
```

The adapter replies with its own `hello`, which fixes the configuration of
the session:

```json
{
  "type": "hello",
  "role": "adapter",
  "protocol_version": "0.2",
  "adapter": { "name": "plc-adapter", "version": "0.3.1" },
  "config": {
    "tau_closure_depth": 1000,
    "early_output_timeout_ms": 1000,
    "heartbeat_interval_ms": 5000,
    "heartbeat_timeout_ms": 15000
  }
}
```

The fields `type`, `role` and `protocol_version` are required in both
directions; the others are recommended. After both `hello` messages the
session is *ready*, and a message of another type sent earlier is answered
with `not_ready`. A `hello` received once the session is ready is answered
with `invalid_request` and otherwise ignored. A tool that cannot honour the configuration answers with
`unsupported_config`, and one with an incompatible version with
`protocol_mismatch`, and closes the connection.

| field | type | default | meaning |
|---|---|---|---|
| `tau_closure_depth` | integer $\geq 0$ | 1000 | the bound $k$ on $\tau$-steps of Definition 2 |
| `early_output_timeout_ms` | integer $\geq 0$ | 1000 | time an output stays in the early set before it is rejected; 0 is strict IOCO |
| `heartbeat_interval_ms` | integer $\geq 0$ | 5000 | maximal silence of a peer before it sends a message |
| `heartbeat_timeout_ms` | integer $\geq 0$ | 15000 | silence after which a peer is considered lost |

### Session control

`{ "type": "heartbeat" }`, with an optional integer `seq`, may be sent by
either peer once the session is ready. From then on, each peer sends some
message at least every `heartbeat_interval_ms`, and considers the other lost
after `heartbeat_timeout_ms` without one.

`{ "type": "reset", "id": "r-1" }` returns the MBT tool to the initial state
of the LPS. The tool discards its queue and its early set without answering
their entries, and replies with `{ "type": "reset_ack", "in_reply_to": "r-1" }`.
The adapter puts the SUT in the corresponding initial state.

`{ "type": "close", "reason": "test complete" }` ends the session, with an
optional `reason`. The adapter is the usual sender. A run is aborted by a
`close` whose `reason` describes the failure, such as
`"aborted: conformance failure"`; there is no separate abort message. The
receiver completes the messages it has already started to process and then
closes the WebSocket.

### Query

`{ "type": "get_enabled", "id": "q-1" }` asks for the enabled sets of the
current state set. The tool answers:

```json
{
  "type": "enabled",
  "in_reply_to": "q-1",
  "inputs":  [ [ {"name": "login", "args": ["3"]} ], [ {"name": "read", "args": ["0"]} ] ],
  "outputs": [ [ {"name": "ack", "args": ["3"]} ] ],
  "quiescence": false
}
```

The fields `inputs`, `outputs` and `quiescence` are the sets
$\mathit{in}_k(S)$, $\mathit{out}_k(S)$ and the value $\delta_k(S)$ of
Definition 3, for the state set $S$ after every message received before this
`get_enabled`. The order within each list is unspecified.

### Observations

The adapter reports what happened at the SUT with three messages. An `input`
reports a stimulus that the adapter has delivered to the SUT, which is
assumed to have succeeded. An `output` reports a multi-action observed from
the SUT. A `quiescence` reports that the adapter's silence timer has expired;
the duration of that timer is outside the protocol.

```json
{ "type": "input",  "id": "i-42", "multi_action": [ {"name": "login", "args": ["3"]} ] }
{ "type": "output", "id": "o-17", "multi_action": [ {"name": "ack", "args": ["3"]} ] }
{ "type": "quiescence", "id": "o-18" }
```

### Replies

The tool answers each observation as described under
[Processing](#processing), with one of:

```json
{ "type": "ack", "in_reply_to": "i-42", "kind": "input" }
{ "type": "warning", "in_reply_to": "o-17", "code": "output_early",
  "message": "output not currently enabled; held in early set" }
{ "type": "error", "in_reply_to": "q-1", "code": "not_ready",
  "message": "get_enabled sent before hello" }
```

The `kind` of an `ack` is `"input"`, `"output"` or `"quiescence"`. An `ack`
is sent after the state set has been updated, so its receipt guarantees that
the state set reflects the observation. An `error` that answers no particular
message omits `in_reply_to`. The `code` is machine-readable and the `message`
is free text.

| code | meaning |
|---|---|
| `malformed_message` | the frame is not valid JSON or not an object |
| `unknown_type` | the `type` is not recognised |
| `protocol_mismatch` | the `protocol_version` values are incompatible |
| `unsupported_config` | the tool cannot honour the configuration |
| `not_ready` | the message arrived before the handshake completed |
| `invalid_request` | the message is not valid in the current session phase, such as a second `hello` |
| `lps_unavailable` | the tool could not load the LPS |
| `input_not_enabled` | the reported input is not enabled; an adapter error |
| `output_unprocessed` | an early output expired; a conformance failure |
| `quiescence_unexpected` | quiescence was reported where an output is required; a conformance failure |
| `internal` | any other failure of the tool |

The list is not exhaustive. The only warning code is `output_early`.

## Semantics

The observable actions of the LPS are partitioned into inputs
$\mathit{Act}_{\mathrm{in}}$ and outputs $\mathit{Act}_{\mathrm{out}}$, and
every other action is renamed to $\tau$. The partition is not exchanged on
the wire; both peers read it from a file in the format of an `lpsactionrename`
file, with an `input` and an `output` section in place of the rename section:

```
var v: Nat; w: Bool;
input
  w -> a(w, v);
  b(w);
output
  c;
  !w -> a(w, v);
```

Every multi-action is classified as an input or an output. Completeness and
consistency of the classification are the user's responsibility, and peers
that classify differently disagree on conformance without any error.

<a id="def-state-set"></a>**Definition 1 (state set).** The MBT tool
maintains a *state set* $S$ of states of the LPS. After the handshake and
after a `reset`, $S = \{s_0\}$ for the initial state $s_0$. For a
multi-action $a$, $\mathrm{post}_a(S) = \{ s' \mid s \in S,\ s \xrightarrow{a} s' \}$.

<a id="def-tau-closure"></a>**Definition 2 (bounded $\tau$-closure).** For
$k \geq 0$, the $\tau$-closure of depth $k$ of $S$ is

```math
\[
\tau^*_0(S) = S, \qquad
\tau^*_k(S) = \tau^*_{k-1}(S) \cup \{ s' \mid s \in \tau^*_{k-1}(S),\ s \xrightarrow{\tau} s' \} \quad (k > 0).
\]
```

Throughout, $k$ is `tau_closure_depth`, and the *successor* of $S$ under $a$
is $S \cdot a = \tau^*_k(\mathrm{post}_a(\tau^*_k(S)))$.

<a id="def-enabled"></a>**Definition 3 (enabled sets).** A state $s$ is
*quiescent* if no output and no $\tau$ is enabled in $s$. For a state set $S$,

```math
\[
\begin{aligned}
\mathit{in}_k(S) &= \{ a \in \mathit{Act}_{\mathrm{in}} \mid \exists s \in \tau^*_k(S).\ s \xrightarrow{a} \}, \\
\mathit{out}_k(S) &= \{ a \in \mathit{Act}_{\mathrm{out}} \mid \exists s \in \tau^*_k(S).\ s \xrightarrow{a} \}, \\
Q_k(S) &= \{ s \in \tau^*_k(S) \mid s \text{ is quiescent} \},
\end{aligned}
\]
```

and $\delta_k(S)$ holds if and only if $Q_k(S) \neq \emptyset$.

The rules below operate on $S$ as a set and never project it to a single
state, since the LPS may be non-deterministic and the closure fans out.

### Processing

The tool processes `input`, `output`, `quiescence` and `get_enabled` in one
FIFO queue, in the order of arrival. Every reply and every update of $S$
therefore reflects all observations sent before it, and an input is processed
before the output it enables whenever the adapter reports them in that order.
The timers of the early set are the only events outside the queue.

- **Input $a$ with id $i$.** If $a \in \mathit{in}_k(S)$, then
  $S := S \cdot a$, the early set is re-evaluated, and the tool sends `ack`
  for $i$. Otherwise it sends `error` `input_not_enabled` for $i$ and leaves
  $S$ unchanged; the adapter reported an input that the model does not offer.
- **Output $a$ with id $i$.** If $a \in \mathit{out}_k(S)$, then
  $S := S \cdot a$, the tool sends `ack` for $i$, and the early set is
  re-evaluated. Otherwise the entry $(i, a)$ joins the *early set*, the tool
  sends `warning` `output_early` for $i$, and a timer of
  `early_output_timeout_ms` starts for the entry.
- **Quiescence with id $i$.** If $\delta_k(S)$, then $S := Q_k(S)$ and the
  tool sends `ack` for $i$: the observed silence refutes the states that
  would have produced an output. Otherwise it sends `error`
  `quiescence_unexpected` for $i$ and leaves $S$ unchanged. Quiescence never
  enters the early set, because a missing output is a definite failure.

*Re-evaluation* of the early set repeatedly takes the first entry
$(i, a)$, in insertion order, with $a \in \mathit{out}_k(S)$: the entry is
removed, its timer is cancelled, $S := S \cdot a$, and the tool sends `ack`
for $i$. It stops when no entry matches. Since one match can enable another,
and can also disable one by narrowing $S$, each step restarts from the first
entry rather than continuing after the matched one. When several entries
match, the earliest observed output is therefore applied first, which keeps
the reconstructed trace as close as possible to the order in which the
adapter reported the outputs. The choice is greedy: a different order could
occasionally match more entries, but searching for it is exponential and
would mask further non-conformance.

When the timer of an entry expires while the entry is in the early set, the
entry is removed, $S$ is unchanged, and the tool sends `error`
`output_unprocessed` for $i$. The tool continues processing; the adapter
decides whether to abort. With `early_output_timeout_ms` equal to 0 the timer
expires in the processing step that added the entry, so no re-match is
possible and an unexpected output receives a `warning` followed at once by an
`error`.

Each observation thus receives exactly one final answer, `ack` or `error`,
preceded for an early output by one `warning`. An output is never late from
the tool's view: it is expected when processed, or it is early.

### Verdict

The protocol has no pass or fail message. The verdict is the stream of
replies, which the adapter aggregates: a run conforms if no `error` with code
`output_unprocessed` or `quiescence_unexpected` occurs and the adapter
escalates no `warning` to a failure. An `input_not_enabled` error signals a
fault in the adapter. An adapter that requires strict IOCO regardless of the
configured window aborts on the first `warning`.

## Limitations

- *Finite enabled sets.* The sets of Definition 3 are enumerated and must be
  finite. A summand such as `sum n: Nat . in(n) . P(n)` has infinitely many
  enabled inputs and makes enumeration diverge; sum variables must range
  over a finite set, by their sort, a guard or an abstraction of the model.
- *Depth bound.* $\tau^*_k$ under-approximates the full $\tau$-closure. An
  output reachable only through more than $k$ $\tau$-steps is treated as
  early and may be rejected. Raising `tau_closure_depth` or restructuring the
  model removes such false failures.
- *Reordering.* The early set accepts a trace that strict IOCO rejects, when
  a later input enables an output observed before it. This tolerates
  reporting jitter in a concurrent adapter, and can mask a non-conformance;
  the timeout should therefore be the smallest value that covers the
  expected jitter.

Symbolic enumeration of infinite enabled sets, timed or probabilistic mCRL2,
sessions spanning several connections, coverage metrics and test-strategy
hints from the tool are outside version `0.2`.
