# How the PTPGE specification is governed

PTPGE is an open specification: a vocabulary of print concepts with permanent URIs, a deterministic identity for a
configured product (`ptpge-cfs/1`), and the JSON Schemas that use both. This document says who decides what goes
into it, and how.

## Who holds it

The specification is held by **PTPGE Association**, a non-profit association founded in Sweden on 7 December 2026.
The association holds the specification, the name, the mark and the `ptpge.*` domains, and it operates the services
(the API, the MCP server, the registers). Its statutes lock the licence: the specification is published under
CC BY 4.0, and anyone may use it, copy it and build on it at no charge, with attribution.

The association treats all implementations alike. A member that develops or sells products built on the
specification, the founders' own companies included, has no rights beyond those of other members.

## Who does what

The statutes, which were adopted when the association was founded, say that the content of the specification is
decided by an Editor appointed by the board, in a written, public process, and that the board does not decide on
individual terms. The working rules below fill that in. They are proposed bylaws: the association has not adopted
them yet, and this is how the work is done in practice.

| | Discussed in | Recommends to | Decided by |
|---|---|---|---|
| The content of the specification | The Product ID subcommittee of the Ghent Workgroup | The Editor | The Editor |
| The services: how they work | The technical committee | The Editor | The Editor |
| The services: priorities and money | The Partner Council | The board | The board |
| Complaints about a decision of the Editor | | | The board |

**The Editor** is appointed by the board and takes the decisions on the content on behalf of the association. The
first Editor is Patrik Knutsson. Where the Editor does not follow a recommendation, the reasons are given in writing
to those who made it. The board does not decide on individual terms.

**The Product ID subcommittee of the Ghent Workgroup** is where the content is developed together with the industry.
What the subcommittee arrives at is a recommendation to the association.

**Contributors** are anyone who proposes, corrects or challenges a term: printers, suppliers, software vendors,
buyers, authors of agents.

## What is decided here, and what is not

The specification decides *meaning* and *identity*: which concepts exist, what they are called and how they are
defined in each language, where they sit in the hierarchy, how they map to other vocabularies and formats (XJDF,
ISO, GS1 …), and how a configuration is written canonically and hashed. It does not decide prices, availability,
business terms, or how any implementation looks or behaves.

## How a proposal becomes part of the specification

This is the process in the proposed bylaws, and the one that is followed:

proposal → open review → recommendation → numbered decision → dated release

1. **Proposal.** Anyone can propose a term or a change: at https://ptpge.org/contribute/, as an issue in this
   repository, or to terms@ptpge.org. See `CONTRIBUTING.md` for what to include.
2. **Open review.** The proposal is checked against the vocabulary: does the concept already exist under another
   name, and where does it belong? Questions and answers are in the issue.
3. **Recommendation.** Changes to meaning go to the Product ID subcommittee, which recommends.
4. **Numbered decision.** The Editor decides: adopt, adopt with changes, defer or decline, with the reason stated.
5. **Dated release.** An adopted change is published in the next data release (`vYYYY-MM-DD`), described in
   `CHANGELOG.md` and tagged in this repository.

Corrections that do not change the meaning of a term, such as spelling and translation, the Editor makes directly
and records in the changelog.

## Two things that never change

An identifier that has been issued never changes its meaning. A published address keeps answering: a term that is
replaced is marked `deprecated` and points to its successor; it is not removed.

## Status of terms

Each term, template and schema carries a `status`. `proposed` means it is published and usable but has not been
through the subcommittee's review. During the Public Beta everything is `proposed`. What moves a term to an approved
status is for the subcommittee to recommend.

## Where the record is

Every adopted change is in the changelog, dated, with what changed and why: `CHANGELOG.md` here and
https://ptpge.org/changelog/. That is the public record today.

Decisions about the vocabulary have also been numbered since 2024, in a working log that mixes them with notes
that do not belong in a public register. A public register of decisions, `decisions/` in this repository, is being
prepared. Until it is there, a decision is public through its changelog entry.

## Other organisations, and copies

The association asks other organisations to refer to the specification by release and version instead of
publishing a copy of it. The licence allows a copy or an extract. One that is published should state which release
it is taken from; it is not a source, and it carries the name PTPGE only if it is unchanged. This repository and its tagged releases are such copies of what is served
at `https://ptpge.org/v1/`, which is the source.

## Contributions, licence and patents

This part is in the statutes. Contributions are made under the same licence as the specification, CC BY 4.0,
inbound as outbound. The contributor
keeps its own copyright and gives the association the right to take the contribution into the specification.
Whoever contributes does not assert, against anyone, a patent claim that is necessarily infringed by use of that
party's own contribution as published. The board adopts an IPR policy that sets out the details; whether it takes
the form of a Developer Certificate of Origin or a Contributor License Agreement is not yet decided.

## Conduct

Everyone taking part follows `CODE_OF_CONDUCT.md` (Contributor Covenant 3.0).

## Changing this document

This document describes how the specification is governed today. The statutes are adopted, and where this
document and the statutes differ, the statutes govern. The bylaws, which set out the working rules in detail, are
a proposal; this document is brought in line with them when they are adopted. Corrections are welcome as issues or
pull requests.
