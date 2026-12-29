# PTPGE — the open specification of print

**PTPGE** (Periodic Table of Print & Graphic Elements) is the open specification of print: a vocabulary of terms
with permanent URIs, product templates that say which choices apply to a product and which are required, and
an identity — a complete configuration resolves to one fingerprint (`ptpge-cfs/1`) and one mark.

This repository is the **published data**, exactly as served by the API at `https://ptpge.org/v1/`. It is
regenerated from the association's build on every release and tagged with the data version. Clone it, diff
releases, open issues against terms. Licence: **CC BY 4.0**.

**Status: Public Beta.** Every current term, template and schema is published and usable, and carries the status
`proposed`: none has yet been through the review of the Product ID subcommittee at the Ghent Workgroup. URIs are
permanent already. See [GOVERNANCE.md](GOVERNANCE.md) for what moves a term to an approved status.

## Getting started

Download one release, complete, as a single file. Every data release is tagged with its version, the date it was released (a second release on the same day
has `.2` after the date):

```
curl -L https://github.com/ptpge/ptpge-specification/archive/refs/tags/v2026-12-29.2.zip -o ptpge-v2026-12-29.2.zip
```

Earlier releases are listed at https://github.com/ptpge/ptpge-specification/tags, each under its own tag.

The tag is the version. The file holds every term, template and schema of that release under `v1/`, and
`v1/version.json` says which release it is. A downloaded release is a dated copy for reproducible builds; the
source is `https://ptpge.org/v1/`, where every term answers at its own address. To follow the specification
instead of pinning a release, clone the repository and read `CHANGELOG.md`.

- Specification site: https://ptpge.org
- Developers: https://ptpge.org/developers/ · API: https://ptpge.org/v1/ · OpenAPI: `v1/openapi.json`
- MCP server for AI agents: https://mcp.ptpge.org/mcp — source: https://github.com/ptpge/ptpge-mcp-server
- Changelog: `CHANGELOG.md` (also https://ptpge.org/changelog/)
- Current data version: see `v1/version.json`

## Layout

```
v1/
  index.jsonld            discovery document (what the API offers)
  scheme.jsonld           the SKOS concept scheme
  context.jsonld          JSON-LD context
  terms.jsonld, terms.ttl full bundle of every published term
  printing/  ordering/    the two sides of the vocabulary — one file per term (.jsonld + .ttl)
  variables/              the configurable axes (format, colour mode, fold, …) that bridge the two
  schemas/                document schemas: product-description/1 (the product object), request/1, quote/1, order/1,
                          order-status/1, vendor-declaration/1, supplier-catalogue/1, organization/1, ucp-manifest/1
    product-description/1-strict/   the strict schema for the product object, one file for each release since
                          2026-12-22: which templates, variables and values that release holds (index.json lists them)
  suppliers/  vendors/  organizations/   the thin registers (see the schemas of the same names)
  mappings/               crosswalks to other vocabularies
  openapi.json            the read-only API, OpenAPI 3
  deprecation-policy.json how terms are retired (URIs never break)
  version.json            data version, counts, languages
ucp/
  schemas/identity.json   org.ptpge.print.identity — the UCP extension that carries the product object and its
                          fingerprint on a checkout line item (specification: https://ptpge.org/ucp/identity)
```

Every term file is JSON-LD 1.1 with SKOS relationships (`broader`, `narrower`, `exactMatch` …), a definition,
labels in the specification's languages, and a `status`. Deprecated terms stay resolvable and point to their
successor where one exists — see `v1/deprecation-policy.json`.

## Using it

Resolve any term by its URI — `https://ptpge.org/v1/printing/completions/folding/roll-fold` — with
`Accept: application/ld+json` or `text/turtle`, or read the same file from this repository under `v1/`.
The identity of a configuration (`ptpge-cfs/1`) is computed from term URIs, so systems that agree on the
vocabulary agree on the fingerprint. See https://ptpge.org/developers/ for the integration guide.

## Contributing

A new term, a product template that refuses a real product, a missing format, a better translation or an error:
all are welcome as GitHub issues — see `CONTRIBUTING.md`. A change is adopted through the process in
`GOVERNANCE.md` and published in the next data release; the files under `v1/` are not
edited directly (pull requests against them will be closed, since the files are regenerated). Everyone taking
part follows `CODE_OF_CONDUCT.md`.

## Licence and attribution

Creative Commons Attribution 4.0 International (CC BY 4.0) — see `LICENSE` for the licence and `NOTICE` for the
copyright notice. Attribute as
«PTPGE — the open specification of print, https://ptpge.org, CC BY 4.0». The specification is held by
PTPGE Association, a non-profit association founded in Sweden on 7 December 2026 — see `GOVERNANCE.md`.
