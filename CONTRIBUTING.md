# Contributing to the PTPGE specification

PTPGE is built openly. Anyone in the printing industry — printers, suppliers, software vendors, buyers,
agents' authors — is welcome to propose a term, correct one, or say what does not fit.

## What you can propose

- A new term, or a better label, definition or place for an existing one.
- A translation, or the word your trade uses for the same thing. The specification is in fifteen languages, and
  most of them are drafts that no printer has read in their mother tongue. A list of corrections is as welcome
  as a single word.
- A product template that refuses a real product, or a format that is missing.
- A field you needed in one of the document schemas and did not find.
- An error.

## How to propose a term or a change

Open a GitHub issue in this repository (or write to terms@ptpge.org — see https://ptpge.org/contribute/). For
anything other than a new term, say what you met and what you expected. For a new term, please include:

- **Label** in English (other languages welcome).
- **Definition** in plain language, written so a non-expert can understand it.
- **Where it belongs**: the parent term's URI (e.g. `https://ptpge.org/v1/printing/completions/folding`) or a
  clear description if you do not know the exact parent.
- **Optional**: synonyms / alternative labels; equivalents in ISO, FOGRA, GS1, Schema.org, eCl@ss, XJDF or
  Wikidata (`exactMatch` / `closeMatch`); references.

You do not need to assign a notation. That is done on adoption.

## What is and is not a term

- A term names a **concept** of print production or print buying — a fold, a substrate class, a colour mode,
  a binding method. Brands, company names and product models are **not** terms; they belong in the registers
  (suppliers, vendors) or in catalogues outside the vocabulary.
- Alternative labels never cross category boundaries (a number is not a colour; a system is not a colour class).
- Absence means «none»: a configuration that does not ask for a finish is an unfinished product. Do not propose
  explicit «none» values.

## Process

A proposal is reviewed in the open, changes to meaning go to the Product ID subcommittee of the Ghent Workgroup
for a recommendation, and the Editor of PTPGE Association decides, with the reason stated. See `GOVERNANCE.md`.
An adopted change is published in the next data release. Every release is tagged here (`vYYYY-MM-DD`, with `.2` for a second release on the same day) and described in `CHANGELOG.md`. Term URIs never
break: a retired term stays resolvable, marked `deprecated`, with a pointer to its successor where one exists.

## Pull requests

The files under `v1/` are generated from the association's build and regenerated on every release, so pull
requests that edit them directly cannot be merged today. That is a limitation of the beta, not a principle:
the intention is to publish the source term files so that a correction is a pull request like anywhere else.
Until then, open an issue per change (or send a batch to terms@ptpge.org); the change is applied for you and
you are credited in the changelog. Pull requests against `README.md`, `CONTRIBUTING.md` and the documentation are welcome now.

## Licence of contributions

The specification is CC BY 4.0, and contributions are accepted under the same licence, inbound as outbound:
by proposing a term or a correction you agree that it may be published as part of the specification under
CC BY 4.0. You keep your own copyright. Contributors are credited in the changelog. See `GOVERNANCE.md` for the
patent commitment that follows a contribution.
