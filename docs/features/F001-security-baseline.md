# F001 — Security gate baseline

## Why
The fleet security gate (cardmem F427, components' security-gate engine) runs in this repo on every push, every PR and nightly. Its newest run on main is RED. Owner, 20 Nov 2026: «Intet skal ud af huset der ikke er hermetisk lukket». Security is enforced centrally (D-db0927); the fixes are this repo's own.

Measured 6 Dec 2026 by cardmem (F427.3 baseline, cardmem_security_status): run https://github.com/cbroberg/miles-davis/actions/runs/47630696251 — failed checks: workflows, deps.

## Findings (from the run log, read with cardmem_ci_log)
```
### security / workflows
workflows       RED   blocking 6 · acknowledged 0
##[error][workflows] excessive-permissions .github/workflows/deploy.yml:10 — overly broad permissions
##[error][workflows] excessive-permissions .github/workflows/deploy.yml:11 — overly broad permissions
##[error][workflows] unpinned-uses .github/workflows/deploy.yml:21 — unpinned action reference
##[error][workflows] unpinned-uses .github/workflows/deploy.yml:23 — unpinned action reference
##[error][workflows] unpinned-uses .github/workflows/deploy.yml:33 — unpinned action reference
##[error][workflows] unpinned-uses .github/workflows/deploy.yml:45 — unpinned action reference
##[warning][workflows] 1 lower-severity zizmor finding(s) — reported, not blocking
##[error]Process completed with exit code 1.
### security / deps
deps-vuln       RED   blocking 32 · acknowledged 0
##[error][deps-vuln] GHSA-gpj5-g38j-94v9 drizzle-orm@0.38.4 (high) — Drizzle ORM has SQL injection via improperly escaped SQL identifiers
##[error][deps-vuln] GHSA-88fw-hqm2-52qc hono@4.12.14 (high) — hono: CORS Middleware reflects any Origin with credentials when `origin` defaults to the wildcard
##[error][deps-vuln] GHSA-28wg-ghj8-5hjv nanoid@5.1.9 (high) — nanoid: non-secure generators can loop indefinitely with negative size
##[error][deps-vuln] GHSA-xwg4-73v4-xw9w nanoid@5.1.9 (high) — nanoid: Integer Overflow or Wraparound
##[error][deps-vuln] GHSA-mrhx-c7xc-m3w5 zod@3.25.76 (high) — Zod can exhaust memory while validating oversized constrained collections
##[error][deps-vuln] GHSA-22jm-h49p-29qw @modelcontextprotocol/sdk@1.29.0 (high) — MCP TypeScript SDK: Experimental tasks were not tied to the session that created them
##[error][deps-vuln] GHSA-46jr-4wx8-v453 @modelcontextprotocol/sdk@1.29.0 (high) — MCP TypeScript SDK: One HTTP request within the default size limit could exhaust server memory during validation
##[error][deps-vuln] GHSA-6qxp-vccf-f47h @modelcontextprotocol/sdk@1.29.0 (high) — MCP TypeScript SDK: OAuth client could send credentials to an authorization server chosen by the MCP server
##[error][deps-vuln] GHSA-f897-62hf-6gxq @modelcontextprotocol/sdk@1.29.0 (high) — MCP TypeScript SDK: HTTP server transports and handlers did not limit request body size or JSON-RPC batch length
##[error][deps-vuln] GHSA-4c8g-83qw-93j6 fast-uri@3.1.2 (high) — fast-uri vulnerable to host confusion via failed IDN canonicalization
##[error][deps-vuln] GHSA-7p8r-x3mc-p8w7 fast-uri@3.1.2 (high) — fast-uri vulnerable to host confusion via backslash authority introducer
##[error][deps-vuln] GHSA-f65p-4m7j-42xc fast-uri@3.1.2 (high) — fast-uri vulnerable to server-side request forgery via malformed IPv6 normalization
##[error][deps-vuln] GHSA-fph4-wmhf-6fwf fast-uri@3.1.2 (high) — fast-uri vulnerable to server-side request forgery via repeated hostname percent-decoding
##[error][deps-vuln] GHSA-jqff-g426-hqxp fast-uri@3.1.2 (high) — fast-uri vulnerable to host confusion via percent-encoded scheme normalization
##[error][deps-vuln] GHSA-qw65-cvwx-89v3 fast-uri@3.1.2 (high) — fast-uri vulnerable to authority injection via an unvalidated port in serialize
##[error][deps-vuln] GHSA-v2hh-gcrm-f6hx fast-uri@3.1.2 (high) — fast-uri vulnerable to host confusion via literal backslash authority delimiter
##[error][deps-vuln] GHSA-ghv9-86vm-4v8m cross-spawn@7.0.6 (critical) — cross-spawn: Command injection on Windows when spawning batch files
##[error][deps-vuln] GHSA-m6qr-m48x-3xhh cross-spawn@7.0.6 (high) — 
```

## How to fix
- deps: lift the vulnerable package to a fixed version (the OSV id names it). A breaking major is its own decision — say so on this card.
- sast: fix the code Semgrep points at; a provable false positive is waived only in the gate's own config with the reason written there.
- workflows: zizmor — pin actions by SHA, narrow permissions, never interpolate untrusted input in run:.
- install / sbom: a frozen, committed lockfile that installs with scripts disabled.
Never a disabled check, never an exclusion of .github/ or a lockfile. An acknowledgement is .github/security-ack.json with id, reason (≥10 chars) and an expiry date.

## Re-measure
cardmem_security_status({ project: "miles-davis" }) — green on main is the only proof.
