# ADR 0013: Configurable Cedar action entity type

| Field | Value |
|---|---|
| Status | Accepted |
| Date | 2026-12-11 |
| Deciders | Justus Perillieux |
| Supersedes | — |
| Related | PRD-0001 (FR-AUTH-25, FR-AUTH-29), amends ADR-0012 |

## Context

ADR-0012 fixed the Cedar entity type of every `authorization.Action` to
`Action` and did not support namespaced action types. Cedar itself allows
actions in a namespace (`App::Action::"read"`), and applications that keep
their schema in a namespace write their policies that way. Such an
application cannot use `cedar.Engine`: every request carries
`Action::"read"`, no `App::Action` policy matches, and every request is
silently denied.

## Decision drivers

- D1 Applications with namespaced Cedar schemas can use the engine.
- D2 Keep ADR-0012's typed request API and its protection against swapped
  entities; `Action{ID}` stays as it is.
- D3 Existing callers see no change.
- D4 Fail at construction, not at evaluation, when the type is invalid.

## Considered options

1. **`cedar.Options.ActionType`, one type per engine**
   - Pro: D1–D4; one engine evaluates one schema, so one action type is
     enough; no change to `authorization.Request`.
   - Con: an application with several action namespaces needs several
     engines.
2. **`authorization.Action{Type, ID}`**
   - Pro: per-request flexibility.
   - Con: reopens the mistakes ADR-0012 removed (every call site must repeat
     the type); breaks every caller.
3. **Keep the fixed type**
   - Pro: no change.
   - Con: D1 fails; namespaced applications must rewrite their schema.

## Decision

We will add `ActionType` to `cedar.Options`. Empty selects `Action`. `New`
accepts only a valid entity type that is `Action` or ends in `::Action`, as
Cedar requires for action entities, and returns
`authorization.ErrInvalidConfiguration` otherwise. The engine uses that type
for every request action. Structured `cedar.Policies` keep rendering the
default `Action` type; policies over a namespaced action type are Cedar text.

## Consequences

### Positive
- Namespaced Cedar schemas work without changing the request API.

### Negative
- Structured policies and a namespaced engine do not combine: a structured
  policy's action never matches. The option's documentation says so.

### Follow-ups
- If structured policies are needed with namespaced actions, give
  `Policies` a way to carry the action type in a new ADR.
