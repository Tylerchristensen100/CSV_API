# CSV_API Architecture

Hosted at csv.freethegnomes.org. `GET /?url=<csv>&sortBy=<col>&filterBy=<col==value>` fetches a remote CSV and returns it as JSON.

- Go standard library only (one `yaml.v3` dependency).
- Packages: `internal/csv` (parse, sort, filter), `router` (handlers and middleware), `docs` (embedded OpenAPI and Swagger UI).
- Middleware for logging and headers, `/healthz`, `expvar` metrics at `/server-status`, and a multi-stage Docker build.

**Skills shown:** minimal-dependency API design, documentation-first (OpenAPI), observability basics.
