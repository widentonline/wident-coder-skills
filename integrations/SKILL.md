---
name: service-integrations
description: Shape every outbound API integration the same way in a Laravel for Rust app — a config section, a service module of plain async functions, typed wire structs with a clean public DTO, and faked HTTP tests.
---

# Service integrations

One shape for every outbound API. A new integration should be recognisable at a
glance from any file in `src/services/`, whether the app is a marketplace, a
connector to an ERP, or a thin client over a partner platform.

The shape is the Saloon connector pattern (a connector holding base URL,
headers, and defaults; one request class per endpoint; DTOs for responses),
adapted to Laravel for Rust, where a function replaces the request class and
the framework's HTTP client replaces the connector's transport.

## The four pieces

1. **Config section** in `src/config/services.rs` — the service's `url` (with a
   working default), `timeout`, and any token. Everything an operator can change
   lives here, never in code.
2. **A module in `src/services/<name>.rs`** exposing plain async functions —
   one per endpoint. No "request classes": a function with typed arguments and a
   typed return is the Rust shape of a Saloon request.
3. **Typed response structs** with `Deserialize`, kept in the same module. They
   mirror the wire format exactly; the public struct returned to handlers is a
   clean, project-shaped type, not the wire shape.
4. **A feature test** in `tests/<name>.rs` that fakes the HTTP layer — the test
   suite never touches the real service.

## The connector function

Every service module starts with a small private function that builds the
reusable request template — the Rust equivalent of Saloon's Connector:

```rust
fn anaf_client(anaf: &Anaf) -> PendingRequest {
    client::post(&anaf.url)
        .accept_json()
        .ensure_successful()
        .timeout(anaf.timeout)
}
```

Callers pass the `Section<T>` through; the service never reads environment
variables itself. Base URL comes from config, so switching the endpoint (or
pointing at a sandbox) is a `.env` change, not a code change.

**Slash trap:** `client::base_url(url).post("")` joins the path and appends a
trailing slash — `.../tva/` — which some APIs (ANAF included) answer with 404.
Start the template with the full URL verb instead: `client::post(&config.url)`
and chain `accept_json().ensure_successful().timeout(..)`. The connector stays
one function; only the join changes.

## Wire-format rules

Third-party APIs are not shaped like our domain. Keep the two apart:

- Wire structs derive `Default` when fields are optional, and map foreign naming
  with `#[serde(rename = "codPostal")]` — Rust fields stay `snake_case`.
- APIs that send `""` for missing values (ANAF does) get a `non_empty` filter
  so empty strings become `None`.
- Parse defensively: `#[serde(default)]` on every container field. A field the
  API adds or drops tomorrow must not break the build at runtime.
- Validate the caller's input before the call (digits-only CUI, positive id) and
  return a meaningful miss (`None`, or a 404 in the handler) — never forward
  garbage to a third party.

## Failure handling

- Propagate transport errors with `?`; the handler decides the HTTP face
  (404 for "not found", a friendly error for "service down").
- Never swallow a DB or parse error into a default that produces a duplicate or
  a silent wrong value. A counter that falls back to zero on error mints an id
  the database then rejects, or worse, accepts twice.
- Log what the service call was about (id, outcome), not credentials. The HTTP
  client already strips sensitive headers and query strings from its own logs.

## Tests

- `client::fake().with("<host>/*", body)` with a real-shape fixture — captured
  from a live call once, then kept in the repo as the fixture.
- Bind the fake to a named binding; dropping it restores real requests.
- Cover: happy path, "not found" from the API, invalid input, and the
  authorization boundary of the endpoint that uses the service.

## Checklist for a new integration

- [ ] Config section with `url` default + `timeout` (+ token if needed)
- [ ] `.env` and `.env.example` updated
- [ ] `src/services/<name>.rs`: connector fn, endpoint fns, wire structs, clean
      public struct
- [ ] `src/services/mod.rs` declares the module (undeclared = invisible)
- [ ] Handler validates input, calls the service, maps the miss
- [ ] `tests/<name>.rs` with faked HTTP: happy, not-found, invalid input
- [ ] `npm audit` / `cargo audit` clean if a dependency was added