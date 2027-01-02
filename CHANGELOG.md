# PTPGE specification — changelog

What changed in each data release, newest first. Mirrors https://ptpge.org/changelog/.
Data releases are versioned by date; the API contract is `v1`.

## 2027-01-02

### Data: An eighth print shop in the register

The register of print shops has a new entry, `vendors/em-printing` (United States). The claim rests on `document-on-domain`: the shop published its vendor declaration on its own domain and claimed the identity at [ptpge.org/adopt](/adopt/). It was admitted by rule on 1 January and reviewed on 2 January.It is the second print shop in the United States in the register, and the first there whose identity rests on a document on its own domain. Its declaration states sheet-fed offset, digital and letterpress printing at one site, and labels and wide format through partners.No term, template, schema or fingerprint has changed in this release. The strict schema of this release is [1-strict/2027-01-02.schema.json](https://ptpge.org/v1/schemas/product-description/1-strict/2027-01-02.schema.json); it allows what the schema of 2026-12-31 allows.

- `https://ptpge.org/v1/vendors/em-printing`

### Templates: The Calendars example is a wall calendar

The example of the [Calendars](https://ptpge.org/v1/ordering/products/calendars) template was an A3 calendar that stated no binding edge, and it was drawn bound along the left like a booklet. The example is now an A4 calendar on a wire along the top. The template already allowed both; only the example has changed.The example has a new fingerprint, registered as the others are. The fingerprints of the two earlier examples stay in the register: a registration is not taken back.The drawings follow the description. Single leaves held along the top or the bottom (on a wire, a coil or staples) are drawn standing, flat and in 3D. A flat sheet with a stated shape (a circle, a rounded rectangle) is drawn as that shape. On [the product templates page](/templates/) each card shows the example as an object, and the flat drawing is in the template's window.

- `https://ptpge.org/v1/ordering/products/calendars`
- `https://ptpge.org/templates/`

## 2026-12-31

### Data: Calendars takes more choices

The [Calendars](https://ptpge.org/v1/ordering/products/calendars) template was narrower than the calendars that are printed. It now also takes a square orientation, glossy paper, the colour modes Black and Spot Color, and a binding edge on the left beside the one at the top, for a calendar bound like a booklet.The template allows more than before and nothing less. No description that was valid is invalid now, and no fingerprint changes. The strict schema of this release is [1-strict/2026-12-31.schema.json](https://ptpge.org/v1/schemas/product-description/1-strict/2026-12-31.schema.json).The [Brochures](https://ptpge.org/v1/ordering/products/brochures) template no longer carries a mockup symbol. The symbol was an illustration; nothing in the description of a brochure depended on it.

- `https://ptpge.org/v1/ordering/products/calendars`
- `https://ptpge.org/v1/ordering/products/brochures`

### Templates: One example for each product template

The [product templates](/templates/) page showed one example on each card and, behind a button, one more for every other setup model the template allows. Only the first of them was chosen; the rest were made by rule. Each template now has one example, and the button is gone. The same example is shown on the template's own page.An example is an illustration of what the template can describe: one complete configuration, chosen to be typical. It is not a default, and it is not a list of the products that exist. The examples that are no longer shown stay in the public register, where an entry is never removed, and their fingerprints resolve as before.

## 2026-12-30

### Data: Six templates take the light papers they are usually printed on

Choosing a typical example for each product template showed that six of them did not allow the paper such a product is most often printed on. [Loose Sheets](https://ptpge.org/v1/ordering/products/loose-sheets), [Notepads](https://ptpge.org/v1/ordering/products/notepads), [Notebooks](https://ptpge.org/v1/ordering/products/notebooks), [Tear-off Pads](https://ptpge.org/v1/ordering/products/tear-off-pads) and [Envelopes](https://ptpge.org/v1/ordering/products/envelopes) began at 110 g/m²; they now also take Light Paper, 80–109 g/m². [NCR Pads](https://ptpge.org/v1/ordering/products/ncr-pads) began at 80 g/m²; it now also takes Extra Light Paper, 40–79 g/m², where carbonless papers lie.Each template allows more than before and nothing less. No description that was valid is invalid now, and no fingerprint changes. The strict schema of this release is [1-strict/2026-12-30.schema.json](https://ptpge.org/v1/schemas/product-description/1-strict/2026-12-30.schema.json).Two other gaps were seen in the same work and are not closed here, because they need more than a value added: paper on rolls has no surface and no weight of its own, so a label on glossy 80 g paper cannot be described, and the two box templates have a width and a height and no depth. Both are registered as requests.

- `https://ptpge.org/v1/ordering/products/loose-sheets`
- `https://ptpge.org/v1/ordering/products/notepads`
- `https://ptpge.org/v1/ordering/products/notebooks`
- `https://ptpge.org/v1/ordering/products/tear-off-pads`
- `https://ptpge.org/v1/ordering/products/envelopes`
- `https://ptpge.org/v1/ordering/products/ncr-pads`

### Templates: The examples on the product templates page are complete configurations

The [product templates](/templates/) page shows one example for each template, with its mark and its fingerprint. Those examples were made by a rule from September: the first allowed value of five variables. The templates have since been given required variables — orientation for most, page count and binding for the bound ones — and the colour is stated per face. The examples had not followed. They were not complete configurations, and for 52 of the 56 the validator would not have issued an identity. A booklet's example named no binding.Each template now has an example chosen by hand: a format, an orientation, a colour for every face, a material, and a binding and a page count where the template asks for them. Every example is checked against the validator with each release, and its fingerprint is the one the validator issues. The drawings are made from the description, so a stitched booklet, a paperback and a wire-bound notebook are drawn as such, and bound products can be turned in 3D.The fingerprints on the 56 cards, and on the examples inside them, are therefore new. The earlier ones stay in the register and still resolve to what was hashed; a fingerprint is never retired.The page had also been built from a list of the templates' options made on 2 November. It is now made anew with each build, and shows what the templates allow today: Books, for example, with its thirteen book formats.No term, template, schema or published identity method has changed. Data release 2026-12-29.2 stands.

- `https://ptpge.org/templates/`

## 2026-12-29.2

### Data: A seventh print shop in the register: a packaging printer

The register of print shops has a new entry, `vendors/czamara` (Poland). The claim rests on `document-on-domain`: the shop published its vendor declaration on its own domain and claimed the identity at [ptpge.org/adopt](/adopt/). It was admitted by rule and reviewed on 29 December.It is the first packaging printer in the register: sheet-fed offset, flexo and screen printing at one site.No term, template, schema or fingerprint has changed in this release. The strict schema of this release is [1-strict/2026-12-29.2.schema.json](https://ptpge.org/v1/schemas/product-description/1-strict/2026-12-29.2.schema.json); it allows what the schema of 2026-12-29 allows.

- `https://ptpge.org/v1/vendors/czamara`

## 2026-12-29

### Data: The back of a gate fold, and three definitions in the A series corrected

A sheet folded as a gate fold has three panels on each side: two gates and a middle panel. The setup models listed the two gates on the outside and left out the back of the middle panel, which is always there, printed or not. [Closed Gate-Fold Setup](https://ptpge.org/v1/printing/configurations/setup-models/folded-sheet/closed-gate-fold) and [Gate-Fold Setup](https://ptpge.org/v1/printing/configurations/setup-models/folded-sheet/gate-fold) now list a third panel on the outside, «outside-middle», and their definitions say so. [Open Gate-Fold Setup](https://ptpge.org/v1/printing/configurations/setup-models/folded-sheet/open-gate-fold) already listed three panels on the outside; its definition described the one in the center, «outside-center», as the strip seen between the closed gates. That strip is part of the inside. The definition now says that the panel in the center of the outside is the back of the middle panel. No panel is removed or renamed.Three definitions in the A series said more than is true. [A4](https://ptpge.org/v1/printing/configurations/formats/a-series/a4) said that each size is half the area of the next; each size is the one before it cut in half, with the sides rounded down to whole millimeters, so the area is a little less than half. [A0](https://ptpge.org/v1/printing/configurations/formats/a-series/a0) said its area is exactly one square meter; 841 × 1189 mm is 0.999949 m². [A4H](https://ptpge.org/v1/printing/configurations/formats/a-series/a4h) (105 × 297 mm) said it has the aspect ratio 1:√2, which it does not; it is half an A4, cut lengthwise. No size is changed.The definitions are corrected in the languages where they said the same. Both errors were pointed out by a member of the Product ID subcommittee of the Ghent Workgroup. Other definitions in the A series still say «half the area of»; they are part of a review of the definitions that is being prepared.The strict schema of this release is [1-strict/2026-12-29.schema.json](https://ptpge.org/v1/schemas/product-description/1-strict/2026-12-29.schema.json). It allows what the schema of 2026-12-27 allows; the release it names is the only difference. The one template that takes a gate fold, Brochures, already took «outside-middle» as a surface, from its other folds. No description that was valid before is invalid now, and no fingerprint changes.

- `https://ptpge.org/v1/printing/configurations/setup-models/folded-sheet/closed-gate-fold`
- `https://ptpge.org/v1/printing/configurations/setup-models/folded-sheet/gate-fold`
- `https://ptpge.org/v1/printing/configurations/setup-models/folded-sheet/open-gate-fold`
- `https://ptpge.org/v1/printing/configurations/formats/a-series/a4`
- `https://ptpge.org/v1/printing/configurations/formats/a-series/a0`
- `https://ptpge.org/v1/printing/configurations/formats/a-series/a4h`

## 2026-12-27

### Data: The pictures of a format are drawn from the size it states

Every format term states its size. From this release its page draws two pictures from that size: the format at scale on a grid, with its origin, its size and its axes, and the format among the others of its series. The page of a series shows its formats together, from one origin. A format stated in inches is drawn and measured in inches. Nothing is stored for these pictures: a size that is corrected, or a format that is added, has its pictures with the next release.One term is changed. [A4](https://ptpge.org/v1/printing/configurations/formats/a-series/a4) was the only format with pictures, drawn by hand and named in the term (visual.symbols). That block is removed from the term, and the two files it named are no longer published. No size, label or definition is changed, and no template.On the term pages, the line that says who edited a term now reads «Editor», and the specification's own line carries no role.The strict schema of this release is [1-strict/2026-12-27.schema.json](https://ptpge.org/v1/schemas/product-description/1-strict/2026-12-27.schema.json). It allows what the schema of 2026-12-22 allows; the release it names is the only difference.

- `https://ptpge.org/v1/printing/configurations/formats/a-series/a4`

## 2026-12-22

### Data: A strict schema for the product object with each release, and three templates corrected

The schema [product-description/1](https://ptpge.org/v1/schemas/product-description/1) checks the form of a product object. It does not know which terms exist, so a file that describes a product that is not in the specification, in addresses under ptpge.org/v1, passes it. From this release there is a second file beside it, generated from the release: a strict schema that says which product templates the release holds, which variables each one takes and which values each variable may have. A receiver that validates against it rejects an invented product, an invented variable and an invented value, without asking anything.There is one file for each release, and it is not changed afterwards: [1-strict/2026-12-22.schema.json](https://ptpge.org/v1/schemas/product-description/1-strict/2026-12-22.schema.json). [index.json](https://ptpge.org/v1/schemas/product-description/1-strict/index.json) lists the releases that have one, with the SHA-256 of each file. There is no address for «the latest»: a receiver names the release it validates against. product-description/1 remains the definition and is unchanged; the strict schema is derived from the release and is not a tenth schema.What it does not check, and a receiver still does: that the fingerprint matches the configuration (recompute it with ptpge-cfs/1), which faces belong to the setup model chosen, and what may stand together.Three product templates required the colour mode but did not say which colour modes a face may take, so no configuration of them could be validated: [mailer boxes](https://ptpge.org/v1/ordering/products/mailer-boxes), [NCR pads](https://ptpge.org/v1/ordering/products/ncr-pads) and [paper bags](https://ptpge.org/v1/ordering/products/paper-bags). Each now states it, by the same rule as the other templates: the colour modes the template supports, and «none» for a face without print. No address, notation or definition changes, and no identity.

- `https://ptpge.org/v1/schemas/product-description/1`
- `https://ptpge.org/v1/ordering/products/mailer-boxes`
- `https://ptpge.org/v1/ordering/products/ncr-pads`
- `https://ptpge.org/v1/ordering/products/paper-bags`

## 2026-12-18

### Data: Three references to ISO standards say «close match», not «exact match»

Three terms stated an ISO standard as an exact match: the format [A4](https://ptpge.org/v1/printing/configurations/formats/a-series/a4) and the [A series](https://ptpge.org/v1/printing/configurations/formats/a-series) (ISO 216), and the [Portable Document Format](https://ptpge.org/v1/printing/standards/graphic-file-formats/hybrid-graphics/portable-document-format) (ISO 32000-2). A standard is where such a term is defined; it is not the same thing as the term. The three now say close match, as PDF/X already did. The matches to Wikidata, which are to the same concept, are unchanged.No address, notation or definition changes, and no identity. This came out of a question in the Product ID subcommittee about how the specification refers to ISO. For the record: 495 current terms refer to XJDF 2.2, and five refer to an ISO standard. Comparing the definitions with ISO's, term by term, has not been done yet.

- `https://ptpge.org/v1/printing/configurations/formats/a-series/a4`
- `https://ptpge.org/v1/printing/configurations/formats/a-series`
- `https://ptpge.org/v1/printing/standards/graphic-file-formats/hybrid-graphics/portable-document-format`

### Data: B0+: the height in inches was wrong

The definition of the format [B0+](https://ptpge.org/v1/printing/configurations/formats/b-series/b0-plus) (1118 × 1580 mm) gave the size in inches as 44.02 × 46.46. 1580 mm is 62.20 in. The figure is corrected to 44.02 × 62.20 in, in the twelve languages that carried it; the Swedish text was already right.The size in millimetres, the address and the notation are unchanged, so no identity changes. Every other format that states its size in both millimetres and inches was checked by calculation: 699 definitions, and this was the only one that did not agree. Reported by a software maker who had read the definitions against its own data.

- `https://ptpge.org/v1/printing/configurations/formats/b-series/b0-plus`

## 2026-12-17

### Policy: Two lines in the decisions register corrected: the fourth identity is not settled

The register of decisions published on 16 December said, in [F-35](https://ptpge.org/decisions/#F-35), that there are four identities, that the fourth is called «job», and that a request, an offer and a job are to be registered as a fingerprint and a time. It said in [F-38](https://ptpge.org/decisions/#F-38) that all four are looked up at ptpge.org/f. Both lines stated as decided what is not.What holds. Three identities are specified: the product (`spec`), the request and the offer, each containing the one before. A fourth, the offer with the artwork to be printed, is planned. What it is called, and whether anything but the product is registered, are questions before the Product ID subcommittee of the Ghent Workgroup. Only the product is registered today.Why it was wrong. The two lines were written from a decision of October 2026. A later note by the Editor, of November, proposes that the fourth step be called «order» and recommends against a public register for anything but the product. The summary of 16 December did not take that note into account. The two lines are corrected in place and carry the date of the correction. No term, schema or fingerprint is affected.

- `https://ptpge.org/decisions/`

## 2026-12-16

### Policy: The decisions behind the specification, in one place

There is a register of decisions at [ptpge.org/decisions](https://ptpge.org/decisions/). It says what the specification rests on, decision by decision: what was decided, and when. A decision says what holds; this changelog says what changed.Two parts. The decisions of PTPGE Association, taken since it was founded on 7 December 2026, of which there are two so far. And the foundation: 42 decisions made before the association was founded, by those who founded it, that are still in force. The association took them over with the specification. The second part is the Editor's summary; it has not yet been put before the board.Each decision has a number that is not reused and an address of its own, such as `ptpge.org/decisions/#F-35`. The decisions are written in English; the page around them is in fifteen languages. Nothing in the specification has changed with this page.

- `https://ptpge.org/decisions/`

### Schema: A substrate in a declaration has two forms, and the schema now says so

In `vendor-declaration/1` a substrate a line prints on is written in one of two forms: a plain string with the address of a vocabulary term, which is the usual one, or an object for an item in a supplier's catalogue, with `supplier` and `item`. A term is never wrapped in an object. The schema allowed exactly this before, but its descriptions did not say it plainly, and a print shop that built its declaration with its own tool tried an object around the term first.The descriptions of `substrate` and `substrates` are rewritten. No rule has changed: a document that was valid is valid, and one that was not is not.The check says why. A value that fits none of the forms a schema allows was answered with «is not valid under any of the given schemas». The check at [ptpge.org/check](https://ptpge.org/check/) and the tool `ptpge_validate_document` now say, for each allowed form, why the value is not that form (MCP server 0.53.1).

- `https://ptpge.org/v1/schemas/vendor-declaration/1`

### Data: Two formats shared a notation

The envelope DL (110 × 220 mm) and the folded-sheet format DL (99 × 210 mm) both carried the notation `P:CF§DL`. The envelope had it since May; the folded format was added on 2 November by a script, and the check that a notation belongs to one term ran only when a term was edited by hand.The envelope now has `P:CF§ENV-DL`, as the other envelopes that share a name with a paper size have (`ENV-C5`, `ENV-B4`). The folded format keeps `P:CF§DL`. Both addresses are unchanged, and no fingerprint is affected: an address is the identity, a notation is not.The build now stops if two terms carry the same notation.

- `https://ptpge.org/v1/printing/configurations/formats/international-envelopes/dl`
- `https://ptpge.org/v1/printing/configurations/formats/folded-sheet-formats/dl`

### Data: A fold setup states its XJDF fold catalogue code in one place

A folded-sheet setup gave its code in the XJDF 2.2 fold catalogue in three places: the field `foldCatalog`, a row in `semanticSource`, and the code as an alternative name. They had drifted apart, and for five setups the field was the one that was wrong. It had been chosen by the name of the catalogue row and not by its drawing.Read against the drawings in Table 4.28 of XJDF 2.2: the fold with two gates folded in to the centre, two folds and six pages, is `F6-3`, which XJDF names «Altar fold». That is the gate fold, open or closed. The row XJDF names «Gate fold», `F8-4`, is the same folded once more on the centre, three folds and eight pages: the double closed gate fold. Three panels with two folds in alternating directions is `F6-1`, «Zigzag fold»: the Z fold of this vocabulary. The field said `F8-4` for the three gate folds, nothing for the double closed gate fold, and `F6-7` for the Z fold.The field is corrected, and it is now the one place. The row and the names are written from it, and a build in which they differ stops. XJDF has one row for the two-gate fold, so the open and the closed gate fold are close matches to it and the gate fold the exact one. The roll fold is a close match to the barrel fold (`F8-5`). The cross tri-fold and the tri-fold stand have no code, since the catalogue names no such fold. No address, label or fingerprint changes.Data version `2026-12-16.2`, released 16 December 2026.

- `https://ptpge.org/v1/printing/configurations/setup-models/folded-sheet/open-gate-fold`
- `https://ptpge.org/v1/printing/configurations/setup-models/folded-sheet/closed-gate-fold`
- `https://ptpge.org/v1/printing/configurations/setup-models/folded-sheet/gate-fold`
- `https://ptpge.org/v1/printing/configurations/setup-models/folded-sheet/z-fold`
- `https://ptpge.org/v1/printing/configurations/setup-models/folded-sheet/double-closed-gate-fold`

### Policy: The scheme and the deprecation policy name the association

Two documents that a program reads still described the time before the association. The definition of the concept scheme (`/v1/scheme`, and with it the bundles `terms.jsonld` and `terms.ttl`) said «a non-profit association (being formed)», in ten languages. It now says that the specification is held by PTPGE Association, a non-profit association founded in Sweden on 7 December 2026.The deprecation policy (`/v1/deprecation-policy`) is version 0.9.1, an editorial revision: no commitment changes. It names the Editor of PTPGE Association as lead Maintainer, says that the association holds the specification and operates the API, and sends reports to the repository that exists, `ptpge/ptpge-specification`. The page of the periodic table said «twelve languages»; the specification has fifteen.Data version `2026-12-16.2`, released 16 December 2026. It is the first version with a number after the date: the second release that carries this date.

- `https://ptpge.org/v1/scheme`

## 2026-12-14

### Policy: The data version is the date of the release

Three data versions were released on 14 December 2026. The first is `2026-12-14`. The next two needed a version of their own and were given `2026-12-15` and `2026-12-16`: the version number ran ahead of the calendar, and their posts here stood under dates that had not come yet. The posts are now dated 14 December, and each says which version it belongs to. The two versions keep their names. A name that has been issued is not changed.From here the data version is the date a release went out, `YYYY-MM-DD`, and it is never set ahead. A second release on the same day is `YYYY-MM-DD.2`, a third `.3`. Every release has its own version and its own tag in the repository. The `version` of a single term stays a plain date. The next data release comes on 16 December at the earliest and is `2026-12-16.2`.

### Data: The register entry carries the last check, and the tool the document was written with

Every document in the registers is fetched and validated again once a week. The result has been public all along at `https://ptpge.org/adopt/status.json`, and the page of an entry reads it in the browser. The entry itself, the JSON-LD a program reads, did not: it kept the validation from the day of the claim. A reader pointed it out.From this release every build writes the latest check into the entry. `document.validated` and `document.valid` are those of the latest check, `document.reason` says why when a document is flagged, and `document.status` is the address of the record. On 14 December six print shops were checked and one was flagged: the document of `vendors/moderna-printing` could not be reached. The entry now says so. A flagged entry stays in the register; a document that validates again clears the flag at the next check.The entry also repeats `generatedBy` from the document: the tool, and its version when the document gives one. It is the document's own statement. The register repeats it so that nobody has to open the document to see whether a shop wrote its declaration with its own software or with someone else's.Data version `2026-12-16`, released 14 December 2026.

- `https://ptpge.org/v1/vendors/moderna-printing`
- `https://ptpge.org/v1/vendors/bittebesonders`
- `https://ptpge.org/v1/vendors/daigendo`

### Data: Every print shop in the register says what its claim rests on

Three of the six entries in the register of print shops carried no `claimBasis`: `vendors/it-grafisk`, `vendors/moderna-printing` and `vendors/hampden-press`. They were admitted by the steward in November and on 1 December, before admission by rule began on 4 December and before the field existed. A reader pointed it out.They now say so: `claimBasis: steward-admission`, with `review: approved` and the date of the admission. It is a third value beside `document-on-domain` and `mailbox-on-domain`, and it is used only for these three. Their declarations are hosted, not published on the shop's own domain, and the entries have said that all along (`hosted: true`). A shop that publishes its declaration on its own domain and claims again gets `document-on-domain` like any other.Data version `2026-12-15`, released 14 December 2026.

- `https://ptpge.org/v1/vendors/it-grafisk`
- `https://ptpge.org/v1/vendors/moderna-printing`
- `https://ptpge.org/v1/vendors/hampden-press`

### Data: Portuguese is Brazilian Portuguese

The Portuguese of the specification mixed European and Brazilian usage. From this release Portuguese means Brazilian Portuguese. The language code is still `pt`, and no address, notation or fingerprint has changed.What was done. All 890 terms with a Portuguese label were read against the US English text, which is the source for every language. 13 labels, 146 definitions and 29 scope notes were changed: where the text was European Portuguese, where it said something else than the English, or where a Brazilian print shop uses another word. Sheet-fed offset is now «Offset plana», web offset «Offset rotativa», welding «Solda», booklets «Livretos» and brochures «Folders». The old labels are kept as alternative labels.European Portuguese is found as before. Where the European word differs from the Brazilian one, it is an alternative label («póster», «plastificação», «agrafado», «ficheiros»), so a search finds the term either way. Alternative labels changed on 188 terms. «Brochura» now belongs to perfect binding alone, as the Brazilian trade uses it, and is no longer an alternative label of books and brochures.The texts are drafts, as in the other languages: they have not been read by a printer in Brazil. Corrections are welcome at [ptpge.org/contribute](/contribute/).Data version `2026-12-15`, released 14 December 2026.

### Data: A sixth print shop in the register, the first in Japan

The register of print shops has a new entry, `vendors/daigendo` (Japan). The claim rests on `document-on-domain`: the shop published its vendor declaration on its own domain and claimed the identity at [ptpge.org/adopt](/adopt/). The steward reviewed and approved it on 14 December.As with the entry of 13 December, the declaration names the shop's own generator and was not written with the form on this site. It states one production line, operated by the shop itself, and two offerings, one of them business cards in the Japanese size (91 × 55 mm). Every term address in it resolves.No term, template, schema or fingerprint has changed with this entry.

- `https://ptpge.org/v1/vendors/daigendo`

### Formats: Book formats

A new format family, `formats/book-formats`, with thirteen trim sizes for books, and the template Books now takes it. Until now a book could only be an A or a US size, or a customized one.Ten sizes with the names of the trade. A Format (110 × 178 mm), B Format (129 × 198), C Format (135 × 216), Crown Octavo (137 × 203), Octavo (152 × 229, the 6 × 9 in), Medium Octavo (165 × 235), Royal Octavo (165 × 254), Super Octavo (178 × 279), Imperial Octavo (210 × 292) and Quarto (241 × 305). Sizes and names are those listed at papersizes.io/books.Three metric sizes named by their measure: 125 × 190, 155 × 230 and 170 × 240 mm, common in continental Europe, where the trade has no settled name for them. A search for «17 x 24» finds the last one.The format is the closed book, width × height, portrait. Left out for now: the small and historical sizes (12mo to 64mo, Folio), and 135 × 215 mm, which is one millimeter from C Format and stays a customized size until the Product ID subcommittee has looked at it. Labels and definitions are in all fifteen languages, translated from the US English text, and are drafts.Additive. No existing address, notation or fingerprint has changed.

- `https://ptpge.org/v1/printing/configurations/formats/book-formats`
- `https://ptpge.org/v1/ordering/products/books`

### Templates: Heavier paper on the covers of books and magazines

The template Books stopped at Medium Paper (179 gsm), so a paperback with a 300 gsm cover was refused as a book and the validator pointed to Booklets instead. Books now takes Heavy Medium, Heavy and Extra Heavy Paper as well (up to 449 gsm). Magazines had the same limit and now takes Heavy Medium and Heavy Paper (up to 309 gsm), as Booklets already did.The weight is bound per part, `cover` or `inside`, as before. A template still has one list for the whole product, so the wider list also admits a heavy inside. Which weight belongs to which part is for the configurator and the print shop to say; separate lists per part are a later step.Trade words. 48 alternative labels on six existing terms, so that the words a buyer writes find the term: perfect binding, case binding, uncoated paper, ivory paper, matte and gloss lamination, in Danish, German, French, Swedish, Dutch, Norwegian and English («Limfræsning», «Broschur», «relié», «Offsetpapier», «Chamois», «Mat kachering» …). They are drafts, as the other translations are.Additive. No address, notation or fingerprint has changed.

- `https://ptpge.org/v1/ordering/products/books`
- `https://ptpge.org/v1/ordering/products/magazines`

## 2026-12-13

### Data: A fifth print shop in the register, by its own hand

The register of print shops has a new entry, `vendors/bittebesonders` (Germany). The claim rests on `document-on-domain`: the shop published its vendor declaration on its own domain and claimed the identity at [ptpge.org/adopt](/adopt/). The steward reviewed and approved it on 13 December.Built from the published specification. The declaration names the shop's own generator. It was not written with the form on this site, and it is the first in the register made that way: four production lines, 21 offerings, and every term address in it resolves.No term, template, schema or fingerprint has changed in this release.

- `https://ptpge.org/v1/vendors/bittebesonders`

## 2026-12-07

### Data: French, Finnish and Icelandic

The specification is now in fifteen languages. 882 terms have a label in French, Finnish and Icelandic, and a definition and scope note wherever the English has one. All three are translated from the US English text, which is the source for every language.They are drafts. The translations are machine-made and have not been read by a printer who has the language as a mother tongue. Where a trade has no settled word — Icelandic above all — the label is a plain description, and the words a shop may use instead are given as alternative labels. On a term page the three languages carry the same asterisk as the other draft languages. Corrections are welcome and are made in the next release.No English label, address, notation or fingerprint has changed. A fingerprint is computed from addresses, never from labels, so a product described in French has the same identity as in any other language.One English. The specification has one English, US English. The other spelling of an English label is an alternative label: ten more were added («Analogue», «Organisation», «Paper Fiber», «Composite Aluminum» …), in both directions, so a search finds the term whichever way it is spelled. Seven English definitions still had a British compound («gold-coloured»); they now read «gold-colored».Note: the 882 counts every translated page, not only current terms. Deprecated terms, which stay resolvable and keep their labels, and the variables are among them. The figure `terms` in `version.json` counts current terms only.

## 2026-12-06

### Data: US spelling in the English definitions and on the site

US English has been the spelling of the vocabulary's English labels and addresses from the start, because the formats the specification lives among use it (JSON-LD, MCP, UCP, schema.org). The running text had not followed everywhere. The English definitions and scope notes of 64 terms now do: «color», «catalog», «organized», «standardized», «programs». The meaning of no term has changed, and no label, address, notation or fingerprint has changed. British spellings stay as alternative labels, so a search for «colour» still finds «color».The English texts of ptpge.org follow the same rule, and the language picker shows the American flag for English.Names that are not text are unchanged. The file `catalogue.json` and the schema `supplier-catalogue/1`, the fields `colour` and `licenceNumber` in `vendor-declaration/1`, the status `cancelled` in `order-status/1`, and the addresses of two terms keep the spelling they were published with. A document that validates today validates tomorrow. Whether those names get a US spelling beside the present one is a separate decision.Two words wait for the same decision, because they are also labels of terms: «aluminium» and «fibre».

### Policy: An organization changes its own member list

An organization whose document ptpge.org keeps can now change its member list itself. It asks for a link at [ptpge.org/adopt](/adopt/#organization-members); the link goes to an address on the organization's own domain and works for one day. It opens the list of print shops in the register, and the members are ticked. There is no account and no password: the rule is the one the claim rests on.A print shop that is listed shows as a confirmed member when its own declaration states the membership too. Listing alone confirms nothing. Only print shops whose identity has been reviewed can be listed.In the short form, a global or international organization now chooses «Global or international — no country» instead of leaving the country empty.

- `https://ptpge.org/adopt/#organization-members`

## 2026-12-05

### Policy: An organization can claim its identity without publishing a file

A network or an association has the smallest document of all: who it is and who its members are. Many cannot put a file on their own website. For them there is now a short way on [ptpge.org/adopt](/adopt/#organization-short): choose the organization, confirm from an e-mail address on its domain, and ptpge.org writes the organization document and keeps it. A logo can be given as an address or uploaded.The rule is the same. The claim rests on a mailbox on the organization's domain (`mailbox-on-domain`), the document is checked like every other, and a new entry is reviewed by the steward before it is in a release. An entry the register already had is claimed as it stands. The member list starts empty.This is an exception, and it is for organizations only. The register stores the identity and the pointer to a document on the company's own domain. What a print shop or a maker declares is its own content and is never kept here. An organization that later publishes the document itself claims once more, and the copy on ptpge.org is removed.

- `https://ptpge.org/adopt/#organization-short`

### Policy: Admission to the registers: the rule admits, the steward reviews

A company's identity in the Vendors, Suppliers or Organizations register was entered by the steward by hand. From 4 December the server applies the rule itself, and from today admission has two steps.Step one: the rule. Two proofs are accepted, and the entry says which one it rests on (`claimBasis`). `document-on-domain`: the document is at `https://<domain>/.well-known/ptpge/<document>.json` and validates. `mailbox-on-domain`: the document is hosted elsewhere, validates and names the domain, and the claim is confirmed from a mailbox on that domain. An admitted identity answers at its address at once, marked `review: pending`. Everything else is refused with the reason. An address at a mail provider is never accepted, and the register's own domain, `ptpge.org`, cannot be claimed (`reserved`).Step two: the review. The steward reviews an admitted entry before it is included in a published release: the data on the API, the specification repository and the lists a search reads. Reviewed, the entry carries `review: approved` and `reviewedOn`. Rejected, it is taken out and the claimant is told why. There are three reasons, and they are the same for every claim, whoever sent it: the name is not the company that has the domain; the entry is a test, not a business; the document does not describe a business of the kind the register is for.Why the second step. For one day, 4 December, an admitted entry went into the next release without anybody having seen it. The first claim was a test, and it reached a release. It has been taken out. Nothing enters a release now without the steward having seen it; nothing waits for the steward before it answers.Two faults found on the way, both corrected. The form refused every claim in the Organizations register since 23 November (a field was cut one character short). And after a claim was sent, the page showed two key names instead of the answer.

- `https://ptpge.org/adopt/`
- `https://ptpge.org/check/`

## 2026-12-04

### Schemas: A line that does not say who operates it is read as its site's

Same day, third release. A declaration states who operates the equipment in three places: on a machine, on a production line and on a production site. A machine that says nothing was read as its line's. A line that said nothing was read as the vendor's own, also when the site it stands on is a partner's plant. A declaration could then say «produced in a partner's plant» about the site and «made in-house» about every product on it.The reading order is now: the machine, else the line, else the line's site, else the vendor itself. A line that states `operated: own` on a partner's site is believed. No property is added or removed; the descriptions of `operated` in `vendor-declaration/1` say it.What changes for a reader. Production per offering and per accepted product template (in-house, partly-outsourced, outsourced) follows the site when the line is silent. A declaration whose lines state `operated`, or that has no partner-operated site, reads as before. The coverage reference `tools/coverage.py` has sixteen vectors; three are new.

- `https://ptpge.org/v1/schemas/vendor-declaration/1`

### Schemas: A print shop can say that a finishing step is done by a partner

Same day, second release. A production line said who operates it (`operated`) and listed its finishing. A print shop that prints in its own hall and sends the die cutting or the binding to a partner had to choose: list the step as its own, or leave it out and lose every product that needs it.New, optional, on a production line in `vendor-declaration/1`: `finishingOutsourced` lists the finishing operations the shop offers on that line and a partner carries out. Same terms as `finishing`. An operation stated in both lists counts as the shop's own.What a reader gets. The coverage rule now also answers where a product is made. For each product template the shop accepts, the answer is one of three: in-house, partly-outsourced (printed by the shop, a required step done by a partner) or outsourced (a partner's line). `POST mcp.ptpge.org/validate-document` returns it under `checked.acceptsRequestsFor.production`, and a search for print shops returns it per product as `requestsProduction`. Only what is not in-house is listed.Why it matters. A buyer who asks where a product is made gets the same answer from the document as from the print shop. A shop loses nothing by saying that a partner does the cutting: the product stays on its list. The reference is `tools/coverage.py`, now with thirteen vectors. The property is additive; a declaration without it reads as before.

- `https://ptpge.org/v1/schemas/vendor-declaration/1`
- `https://ptpge.org/check/`

### Templates: What a print shop accepts must follow from what it has: requiresFinishing on 24 product templates

Since this morning a declaration can say which product templates a print shop accepts a request for (`acceptsRequestsFor`). That list should not be something a shop types. It should follow from what the shop has stated about its own lines, and anyone should be able to compute it again from the same document.The rule. A template is covered when one production line has, on that same line, a printing technology, a substrate and a colour mode the template allows, and the shop has at least one of the operations the template cannot be made without. Two terms match when they are the same or one lies under the other.New on product templates: `requiresFinishing`. Until now a template said what may be chosen (`supportsStructuralFinishing`, `supportsBinding`), never what must be there. Twenty-four templates now say it: stickers and labels need kiss cutting, die cutting or laser cutting; booklets, books, catalogues, magazines, calendars, notebooks, notepads and photo books need a binding; brochures and newspapers need folding; figures need die cutting, routing or laser cutting. A branch stands for every operation under it. The property is additive, and the thirty-two other templates carry no requirement.Checking. `POST mcp.ptpge.org/validate-document` and [ptpge.org/check](/check/) recompute the list. A template stated in `acceptsRequestsFor` that the lines do not carry is named in a warning with the reason. The document stays valid: the schema is met, but the statement does not follow from the shop's own words. The reference is `tools/coverage.py`, with ten vectors.What the rule does not do. It does not tell whether a shop has the press it states. It tells whether a declaration is consistent with itself. The list of requirements is a first proposal and goes to the Product ID subcommittee of the Ghent Workgroup; corrections are welcome at [ptpge.org/contribute](/contribute/).

- `https://ptpge.org/v1/ordering/products/stickers`
- `https://ptpge.org/v1/schemas/vendor-declaration/1`
- `https://ptpge.org/check/`

### Schemas: A vendor may say which product templates it accepts a request for

A vendor declaration listed offerings: a product template narrowed to the formats, weights and colours the printer accepts, with its minimum quantity and lead time. A printer that also takes a request for other products — and prices each one when asked — had no way to say so. A reader that asked «who can make calendars» found only the printers with a calendar offering.New, optional, in `vendor-declaration/1`: `acceptsRequestsFor` lists product templates, each a term under `ordering/products/`. It is a statement about the printer. It carries no price, no lead time and no channel. A product may be in the list and among the offerings: the offering is one configuration with its terms, the list says the whole template is open to a request.For readers. «Who can make X» is answered by an offering for X or by X in `acceptsRequestsFor`. `ptpge_find_vendors` reads both and says which one matched (`matchedOn`). The validator checks that every entry is a product template. [ptpge.org/declare](/declare/) has the list as a row of choices.Also corrected. A declaration without offerings matched every product query in `ptpge_find_vendors`. It no longer does.What did not change. No existing declaration is affected: the field is optional, and leaving it out means «not stated». The schema address is the same.In the manifest. `ucp-manifest/1` has an optional `ptpge.pricing`: how the price is reached for those templates — `mode` «quote_required», the word of UCP's catalog pricing proposal, and the capability the request goes through. It says how to ask, never which products; the list is in the declaration.

- `https://ptpge.org/v1/schemas/vendor-declaration/1`
- `https://ptpge.org/v1/schemas/ucp-manifest/1`
- `https://ptpge.org/declare/`

## 2026-12-03

### Data: Formats: Dutch and Danish texts corrected — they carried Swedish

A reader reported that the Dutch label for International Envelopes was «Internationella kuvert», which is Swedish. It was not one label. In the formats branch, Dutch and Danish labels and definitions had been filled with Swedish text, or with sentences that mixed two languages, and some definitions were still in English.Corrected. All 158 terms under Formats now have Dutch and Danish labels and definitions translated from the English text, which is the source for every language. Examples: «Internationale enveloppen» and «Internationale kuverter»; «ANSI C (17 x 22 in)» where both languages said «tum»; «Tilpasset» for Customized in Danish. Seventeen Swedish definitions that were still in English (poster and folded-sheet formats) are now Swedish. The shape Freeform had the same fault in Dutch and Danish and is corrected.What did not change. No identifier, no English text, no value and no fingerprint. Only the `nl`, `da` and `sv` texts of these terms.So it does not come back. A test in the repository now fails when a Dutch, Danish, Swedish or Norwegian text contains the function words of one of the other three, when a Dutch or Danish definition is identical to the English or the Swedish one, or when «tum» appears outside Swedish.Also translated. The same seventeen definitions were still in English in Spanish, Japanese, Chinese, Polish, Portuguese and Hindi, and one in German. They are now in those languages, and so are the labels «Poster formats» and «Folded-sheet formats». No definition in the formats branch is left in English. The translations are drafts; corrections are welcome at [ptpge.org/contribute](/contribute/).One definition corrected in English too. The folded-sheet format of 105 × 210 mm said it was half an A4 sheet's short side by its full height, which is 105 × 297 mm, and that it no longer fits a DL envelope. Both were wrong. It is half the width of an A4 sheet by its full width, a 210 × 210 mm sheet folded once, and it fits a DL envelope (110 × 220 mm) with 5 mm to spare. The dimensions and the identifier are unchanged. Whether «Lang-DL» is the right name for it is being checked with the German trade.

- `https://ptpge.org/v1/printing/configurations/formats`
- `https://ptpge.org/v1/printing/configurations/formats/international-envelopes`
- `https://ptpge.org/contribute/`

### Schemas: Proposed: order/1 and order-status/1 — the chain request → quote → order, and the printer's word back

Until today the documents stopped at the quote. What happened after a buyer said yes was left to each implementation, which is the place where a product description is most often typed again. Two documents are proposed to close that gap. They are drafts, published so that they can be read, built against and criticised, and they go to the Product ID subcommittee of the Ghent Workgroup for review. They may change before they are adopted.Proposed: `order/1`. A buyer's commitment to one printer: the configuration and its fingerprint, quantity, the agreed price, delivery terms, where it is delivered, who is invoiced, and the print files by hash. After a quote it repeats the quote's three fingerprints (spec, request, offer) unchanged, and a receiver recomputes them before it acts. It can also stand alone: a product bought at a published price has no request and no quote before it, so `inReplyTo` is optional and the order still carries the spec fingerprint. The order says what was ordered and on what terms. It is not a job ticket and carries no production instruction.Proposed: `order-status/1`. The printer's word on one order, in one of eight states: received, confirmed, declined, in production, produced, dispatched, delivered, cancelled. It repeats the order's id and spec fingerprint. A status is a statement, not a command: it changes nothing in the order. «confirmed» may state the final price; «declined» and «cancelled» give a reason. The states are a closed list in the schema, not vocabulary terms, because they describe a document exchange and not a printed product.Checking. `POST mcp.ptpge.org/validate-document` and the reference validator read both. The [PTPGE Ready](/ready/) vector pack holds six vectors for them, marked `proposed`; they are not part of a claim until the documents are adopted. The six existing schemas are unchanged.

- `https://ptpge.org/v1/schemas/order/1`
- `https://ptpge.org/v1/schemas/order-status/1`
- `https://ptpge.org/ready/`

## 2026-11-29

### Policy: How to propose a term or a change: ptpge.org/contribute

One page now says how anyone in print proposes a new term, a correction, a translation or a template that does not fit: what to include, what counts as a term, and what happens to the proposal. Proposals go to [terms@ptpge.org](mailto:terms@ptpge.org), or as an issue in the [specification repository](https://github.com/ptpge/ptpge-specification/issues). An adopted term enters the next data release with the status `proposed` and is listed here with its date and URI. Nothing in the data changes with this entry.

- `https://ptpge.org/contribute/`

## 2026-11-28

### Data: Orientation: the definitions say «finished product», the Norwegian label for landscape is «Liggende», and more words in Norwegian, Swedish and Danish

The Norwegian label of [landscape orientation](/v1/printing/configurations/orientation/landscape) was «Landskap», which is the word for scenery. It is now «Liggende», the word a Norwegian buyer and print shop use, and the pair with «Stående» for portrait. «Landskap» is kept as an alternative label, so a search for it still finds the term.More alternative labels, so a search in the buyer's own words finds the term. [Portrait](/v1/printing/configurations/orientation/portrait): Norwegian «Portrett», «Høydeformat»; Swedish «Porträtt», «Höjdformat»; Danish «Portræt». [Landscape](/v1/printing/configurations/orientation/landscape): Norwegian «Breddeformat»; Swedish «Landskap», «Breddformat»; Danish «Landskab». The Norwegian alternative label «Stående» on portrait is removed, because it repeated the label itself.The definitions of portrait, landscape and [square](/v1/printing/configurations/orientation/square) are rewritten in all twelve languages. They now say that the orientation is that of the finished product, which matters for a folded or bound product whose flat sheet has another shape. The examples are printed products (brochures, business cards, calendars) in place of office documents, and every language now says the same thing.The URIs and every fingerprint are unchanged. The labels of the terms in the other languages are as before.

- `https://ptpge.org/v1/printing/configurations/orientation/landscape`
- `https://ptpge.org/v1/printing/configurations/orientation/portrait`
- `https://ptpge.org/v1/printing/configurations/orientation/square`

## 2026-11-26

### Data: The Organizations register: Dscoop entered

[Dscoop](/v1/organizations/dscoop), the community of HP Indigo, HP PageWide and HP Large Format customers and partners, is entered in the Organizations register as a network. The register now has 29 entries.As with every entry, the name, the kind and the domain are taken from the organization's public website. The entry is unclaimed and lists no members. An organization makes the entry its own at [ptpge.org/adopt](/adopt/?register=organizations), and one that does not want to be listed writes to post@ptpge.org.

- `https://ptpge.org/v1/organizations/dscoop`

## 2026-11-23

### Data: The Organizations register: 28 entries, and a new kind — standards body

The register that opened yesterday with one entry now names the organizations the specification is already in conversation with, and the national printing federations of Europe.Entered: [Intergraf](/v1/organizations/intergraf) and the 22 national printing associations Intergraf lists as its members; [PRINTING United Alliance](/v1/organizations/printing-united-alliance); [Ghent Workgroup](/v1/organizations/ghent-workgroup); [Initiative Online Print](/v1/organizations/initiative-online-print); [VIGC](/v1/organizations/vigc); and [IPN Global](/v1/organizations/ipn-global) from yesterday.What an entry says, and does not. Name, kind, country and the organization's own domain, taken from its public website. Every entry is unclaimed and lists no members: nothing is stated on an organization's behalf, and the register does not yet say which organization belongs to which. An organization makes the entry its own by publishing `organization/1` on its domain and claiming the identity at [ptpge.org/adopt](/adopt/?register=organizations). An organization that does not want to be listed writes to post@ptpge.org and the entry is removed.New kind: `standards-body` joins network, trade-association, purchasing-group and other in `organization/1` — an organization that develops specifications or standards for the industry.

- `https://ptpge.org/v1/organizations`
- `https://ptpge.org/v1/schemas/organization/1`

### Schemas: organization/1: a network or association publishes its own member list, and claims its identity

The Organizations register opened yesterday with the member list kept in the register entry. That made the register the keeper of somebody else's list, which is the one thing a register here never is: it points, and the owner publishes. Today the organization gets the same footing as a print shop and a maker.New: `organization/1`, the sixth document. A network, association or group publishes one small file on its own domain, at `/.well-known/ptpge/organization.json`: its identity, what kind of organization it is, and its members as vendor identities. No capability, no offerings, no prices.Claiming. An organization claims its identity at [ptpge.org/adopt](/adopt/?register=organizations) the way a print shop does: the file on the domain is the proof. A claimed entry shows where the document lives and when it last validated, and holds no members itself. An unclaimed entry may still exist, and says so; members shown on it are listed by the register, not by the organization.A membership has two halves. The organization lists the vendor in its document; the vendor states `memberOf` in its own declaration. It is confirmed only when both say so, and anyone can check it from the two files. [ptpge.org/check](/check/) reads an organization's domain like any other and shows each member as confirmed, unconfirmed or unknown.`vendor-declaration/1` is unchanged. The entry for IPN Global stays, unclaimed.

- `https://ptpge.org/v1/schemas/organization/1`
- `https://ptpge.org/v1/organizations`
- `https://ptpge.org/adopt/`

## 2026-11-22

### Schemas: A vendor may name its partners and its networks; a new register for organizations

A vendor declaration could say that a site or a machine is run by a partner, but not by whom, and it had no way to say that a print shop belongs to a network or an association. Both are things a buyer and an agent ask about.New, all optional, in `vendor-declaration/1`: `partner` on a site, a press or a finishing machine names the vendor that operates it, as its identity in the Vendors register. `memberOf` lists the organizations the vendor belongs to. `producesFor` lists the vendors it produces for. A partner need not be named: «partner, not named» is as valid as before, and no existing declaration changes.New register: [Organizations](/v1/organizations). Networks, trade associations and purchasing groups get a permanent identity under `/v1/organizations/`, beside suppliers and vendors. An organization does not print and does not sell; one that also takes orders has a vendor identity as well. The entry lists the organization's members. The first entry is [IPN Global](/v1/organizations/ipn-global), entered without members; the network adds them itself.One rule for all three: the mutual pointer. Each field is a statement by the vendor that writes it, and nothing more. It counts as confirmed only when the other party points back: the partner lists the vendor in `producesFor`, or the organization lists it among its members. Nobody approves a relation by hand, and a reader can check it from the two documents alone.No fingerprint changes: who makes a product is not part of what the product is.

- `https://ptpge.org/v1/schemas/vendor-declaration/1`
- `https://ptpge.org/v1/organizations`
- `https://ptpge.org/v1/vendors`

### Schemas: One way to write a product: product-description/1, and the UCP line item carries it

The specification wrote the same identity two ways. A request and a quote carry a `configuration` (product template + bindings) and a `fingerprint` object with one member per profile; the UCP identity extension put a bare fingerprint string on the checkout line beside `profile` and `serialization`, and left the configuration to a lookup. Two ways of writing one thing is one too many.New: `product-description/1`. The product object — what a printed product is and the identity that follows from it — now has an address of its own: one `configuration` and its `fingerprint` `{algorithm, spec}`. It is not a sixth document but the block the documents share; the definitions are the ones `request/1` and `quote/1` have used since 2026-10-10, and those two schemas are unchanged.Changed: `org.ptpge.print.identity` 2026-11-22. The `ptpge` object on a checkout line item is now that block: `fingerprint` is an object, and `configuration` may travel with it. With the configuration on the line a receiver reads the product directly and verifies `fingerprint.spec` by recomputation, without asking the register. The earlier form (a string, with `profile` and `serialization`) remains valid and is deprecated: readers accept both, writers use the object.Stated, not new: for `ptpge-cfs/1` every term is a URI under `https://ptpge.org/v1/` and no other base is valid; and a receiver that is given both a configuration and a fingerprint refuses the object when they disagree. No fingerprint changes; `ptpge-cfs/1` is untouched.

- `https://ptpge.org/v1/schemas/product-description/1`
- `https://ptpge.org/v1/schemas`
- `https://ptpge.org/ucp/identity`

### Data: Swedish, Danish and German: a folded sheet is a «folder», a «broschyr» is stitched. Norwegian gains two labels

A Swedish printer pointed out that broschyr in Swedish almost always means a stitched, multi-page product, while a single folded sheet is a folder — the word goes back to the French brocher, to stitch. The Swedish label had followed the English word instead of Swedish trade usage, and Danish had the same false friend. German already had the right names (Faltblätter and Broschüren), but not the right alternative labels.Corrected: `ordering/products/brochures` (one folded sheet) is now Foldrar in Swedish and Foldere in Danish; `ordering/products/booklets` (several sheets, stitched or bound) is now Broschyrer in Swedish and Brochurer in Danish, with häfte and hæfte kept as alternative labels. The word no longer appears as an alternative label on the folded sheet, and nine folding terms that used it in their Swedish and Danish definitions now say folder.German: Imagebroschüren moves from the folded sheet to `booklets`; Falzflyer moves from `flyers` (one unfolded sheet) to the folded sheet, where Faltblatt, Faltflyer, Folder and Faltprospekt join it; and the German definition of the folded sheet no longer calls it a Druckbroschüre.Norwegian: no names change. Brosjyrer and Hefter stay, because the word is used for both in Norwegian, but the unambiguous forms falset brosjyre and stiftet brosjyre are added as alternative labels.Labels only: no URI changes, and fingerprints already issued are unaffected — the identity of a product does not depend on what a language calls it.

- `https://ptpge.org/v1/ordering/products/brochures`
- `https://ptpge.org/v1/ordering/products/booklets`
- `https://ptpge.org/v1/ordering/products/flyers`
- `https://ptpge.org/v1/printing/completions/folding`

## 2026-11-04

### MCP: Who can make this? Two new MCP tools, and the first print shop on its own domain

mcp.ptpge.org (0.42) gains `ptpge_find_vendors` and `ptpge_find_suppliers`. The first reads the vendor register and every claimed print shop's own declaration — the file on the shop's domain is the source — and filters on country, product template, printing technology, certification, substrate or free text. A certification, technology or substrate is judged on the offering's production line (TN-2: `lines[].certifications` narrows a site's licence to the processes it covers), so a Swan-licensed shop whose UV flatbed is outside the licence does not come back for «posters + Nordic Swan». Results carry the shop's identity, places, products, matching offerings and the doors an agent needs next: declaration, UCP manifest, register entry. Never ranked, never priced — price and orders go through the shop's own UCP/MCP door; the spec fingerprint is the same key everywhere. The second lists makers by what they make, with their catalogue items where the identity is claimed. Thirteen tools now; the fingerprint tool remains the one that writes (the public register). Claude reads the tool list at every session; ChatGPT users reload the tools in the app's settings. Also today: It Grafisk AS (Lørenskog, Norway) became the first print shop to publish its capabilities under the specification, on its own domain — `bestill.itgrafisk.no/.well-known/ptpge/`; and vendor-declaration/1 (2.12) adds `lines[].certifications`.

- `https://ptpge.org/v1/vendors/it-grafisk`
- `https://ptpge.org/v1/schemas/vendor-declaration/1`

## 2026-11-03

### Templates: Fibre and coating on every paper template

Twenty-four paper product templates (business cards, brochures, booklets, books, catalogues, magazines, calendars, folders, notebooks, stickers, tickets …) now declare `supportsSubstrateFibre` (recycled fibre, fresh fibre), as the sixteen sheet templates already did; business cards also gain `supportsSubstrateCoating`. Found the first time a shop's paper series (Antalis Edixion) was bound as terms — the storefront wrote the fibre into the identity while the validator, reading the template with closed semantics, called it unsupported. The envelope now says what the paper trade says: every paper product has a fibre and a coating. No URI changes; fingerprints already issued are unaffected.

- `https://ptpge.org/v1/ordering/products/brochures`
- `https://ptpge.org/v1/ordering/products/business-cards`
- `https://ptpge.org/v1/printing/substrates/sheet-materials/paper/paper-fibre`

## 2026-11-02

### Formats: DL is a brochure size too: folded-sheet formats, and the trade's poster sizes

Two new format families. `printing/configurations/formats/folded-sheet-formats` holds the closed sizes a folded sheet is sold as: `dl` 99 × 210 mm (an A4 in three — the trade's «DL flyer», now a term of its own, cross-linked to the DL envelope 110 × 220, which stays where it was), `lang-dl` 105 × 210 and `letter-tri-fold` 93 × 216. The format is the closed size; how the sheet divides into panels is the setup model's business — the letter fold's inner panel is 2 mm narrower by `imposition.panelWidths` on `tri-fold`, not by a format. `poster-formats` holds twelve trade poster sizes in centimetres (25 × 25 to 100 × 140), matched to common frames rather than to ISO 216. Brochures and Flyers accept the folded-sheet family; Posters accept the poster family. Also since 2026-10-23: every folded-sheet setup model carries its imposition facts (`imposition`: panels, folds, page map, cover panel) and, where XJDF 2.2 names the fold, its FoldCatalog code (`foldCatalog`: F6-7 Z-fold, F6-4 letter fold, F8-4 gate …). Drawings of a configuration are illustrations derived from these facts; the specification defines the facts, not the picture.

- `https://ptpge.org/v1/printing/configurations/formats/folded-sheet-formats/dl`
- `https://ptpge.org/v1/printing/configurations/formats/folded-sheet-formats`
- `https://ptpge.org/v1/printing/configurations/formats/poster-formats`
- `https://ptpge.org/v1/printing/configurations/setup-models/folded-sheet/tri-fold`

## 2026-10-28

### Schemas: The small end of the window: minFormatMm on a production line

A production line in vendor-declaration/1 may now state its smallest sheet as well as its largest: `line.minFormatMm` (width × height in mm), the mirror of `maxFormatMm`. Together with `substrateWeightGsm` (already a min–max window) it lets an agent answer both ends of «can you make this?» — a 50 × 50 mm label is refused by a sheet-fed press as surely as an oversized poster, and until now only the large end was declared. Optional, backward compatible; ptpge.org/declare writes it.

- `https://ptpge.org/v1/schemas/vendor-declaration/1`

## 2026-10-27

### Schemas: Where it is made, and by whom: production sites and own/partner in vendor-declaration/1

A vendor declaration may now say where a product is produced and whether each step is the vendor's own or a partner's. New, all optional: `sites[]` — production sites, coarse (country, city, `operated: own | partner`, and the certifications that hold at that site); `operated` on every press and finishing machine, with the line as default and `own` as the default of defaults; `line.site`. A finishing machine's `serves` may also list surface-finish features, so a laminator or foil unit can carry its own `operated`. From this an agent derives, per offering, whether the product is made in-house, partly outsourced (and which steps) or outsourced, in which countries, and which certifications actually cover it — nothing is stated on the product, it is computed from the equipment, so the two can never disagree. The rule is TN-2; `mcp.ptpge.org/validate-document` and `/check` return it (`production`). Where a product is delivered is deliberately not in the declaration: that is the commerce protocol's question, per order. A global broker and a one-plant printer declare themselves on the same terms; the difference is visible, not hidden. Existing declarations validate unchanged. SD-0114; ptpge.org/declare writes the fields; MCP server 0.41.0.

- `https://ptpge.org/v1/schemas/vendor-declaration/1`

## 2026-10-23

### Standards: PPWR — the packaging regulation as a reference term

New reference under `printing/standards/regulations`: `packaging-and-packaging-waste-regulation` — Regulation (EU) 2025/40, in force 11 February 2025, applicable from 12 August 2026, replacing Directive 94/62/EC. Like the Digital Product Passport next to it, it is an anchor, not a certification: the regulatory source for the material, recyclability and marking facts a printed-packaging configuration must be able to state. Twelve languages. Follow-up noted: the packaging-material identification codes of Decision 97/129/EC (PAP 20–22, PP 5 …) as terms, when packaging substrates are worked through (SD-0111).

- `https://ptpge.org/v1/printing/standards/regulations/packaging-and-packaging-waste-regulation`

## 2026-10-16

### Completions: Drilling, and how a banner is finished: five terms found by mapping a live MIS

Reading all wizard products of a partner's MIS test environment through the vocabulary (14 October) left ten finishing lines without a term. Frames were hardware; the rest were real gaps. New: `printing/completions/structural-finishing/drilling` (2- or 4-hole drilling for binders, one hole for hanging — count and position belong to the order), and a new category `printing/completions/banner-finishing` with `hemming`, `welding`, `eyelets` and `pole-pocket` — the edge work that lets a flexible large-format print be hung. New variable `variables/finishing/banner-finishing` (enum, multiple, product scope); templates Banners, Flags and Roll-ups carry `supportsBannerFinishing`; drilling joins `supportsStructuralFinishing` on Notepads, NCR pads, Calendars, Posters, Tear-off pads and Booklets. First vocabulary change proposed from a partner's production data (SD-0109).

- `https://ptpge.org/v1/printing/completions/structural-finishing/drilling`
- `https://ptpge.org/v1/printing/completions/banner-finishing`
- `https://ptpge.org/v1/variables/finishing/banner-finishing`

## 2026-10-12

### Spot inks: A spot colour is named: variables/features/spot-ink carries the Pantone, HKS or RAL code

New variable `variables/features/spot-ink` (datatype `code`): the ink behind each `spot-color` layer, written as the matching-system term followed by the code — Pantone 300 C → `…/color-matching-systems/pantone-matching-system/300-c`, HKS 43 K → `…/hks/43-k`, RAL 5015 → `…/ral/5015`. The systems were already in the vocabulary under `printing/standards/color-systems/`; the codes are not and will not be — a Pantone number is the system's own, like a grammage is a number. Rule (SD-0104): on a face, as many spot-ink values as spot-color layers; fewer and the specification asks, more is an error. No upper limit on spot colours in the specification — the press sets it (`inkStations` in vendor-declaration/1). The term schema gains the datatype `code` and `codePattern`. MCP server 0.37.0.

### Parts: A booklet can have one paper on the cover and another inside: multi-page declares parts

`printing/configurations/setup-models/multi-page` now declares two *parts* — `cover` (front cover, inside front cover, inside back cover, back cover) and `inside` (inside pages) — the sheets a booklet is physically made of. The substrate variables (weight, finish, type, coating, class, colour, fibre, thickness) can be bound per part: `variables/substrate/substrate-weight@cover=300`, `…@inside=130`. The ptpge-cfs/1 scope slug now means *surface or part*; the grammar is unchanged, so every existing fingerprint is unchanged, and a binding without scope still covers the whole product. The MCP server (0.36.0) validates that a part exists in the chosen setup and, when the weight is bound for one part only, asks for the other rather than assuming (SD-0102). Labels and definitions in all languages. The same notation reaches `vendor-declaration/1`: a key in `offerings[].supports` may be `substrate-weight@cover` / `@inside` — a printer says which papers it takes for the cover and which for the inside; the reference validator and `ptpge_check_domain` check that the part exists. Same day: the words a Norwegian, Swedish, Danish or German buyer uses for a stitched booklet and full colour — *ryggstiftet*, *klammerhäftad*, *ryghæftet*, *Rückstichheftung*; *fullfargetrykk*, *Vollfarbe* — added as alternative labels on `completions/binding/saddle-stitching` and `features/colors/cmyk`; found when the booklet was asked for in Norwegian.

### Schemas: The five document schemas are marked published

The five schema terms (`schemas/vendor-declaration/1`, `supplier-catalogue/1`, `request/1`, `quote/1`, `ucp-manifest/1`) carried `stage: draft` from the day they were named, while their JSON Schemas have been published since 2026-10-10 — the pages said both. Stage is now `published`. No other data changed. The identity extension for UCP (`org.ptpge.print.identity`) was brought to one version, 2026-10-11, on the same day; the register and the MCP server now draw the fingerprint mark in black on a white tile in every theme.

## 2026-10-11

### Envelope: Gloss lamination on Cards, Invitations and Certificates; surface finish has no «none» value anywhere

`ordering/products/cards`, `ordering/products/invitations` and `ordering/products/certificates` now accept `surface-finish/lamination/gloss` per surface, next to matte and soft-touch — found when an agent was asked for a 210 × 210 mm four-page card with gloss lamination outside and could not bind it. Following SD-0098, the MCP server (0.32.0) no longer appends `surface-finish/none` to any envelope: a finish you do not ask for is not applied, the axis is simply absent. The same rule now covers embellishment: `printing/features/embellishments/none` is deprecated without successor (SD-0098 extended) and leaves the Business Cards envelope — foil, embossing and spot effects are additive, a face without an embellishment binding is complete; `colors/none` stays (a face with no ink is a physical statement). Also: the Roll-Fold Setup gains the words people use for it («roll fold», rullefals, Wickelfalz, wikkelvouw …) and the Tri-Fold Setup loses the misleading alias «Roll fold (3-panel)» — «roll fold» now resolves to the roll-fold setup, not to the tri-fold. Brochures accept ivory paper as a substrate colour (white, natural, ivory) — the Playground's own demo order asked for it. Site: the menu item «Developers» is now «API» in all 15 languages (the API page says «REST API · MCP · UCP · JSON Schema — one vocabulary, every way in»); term pages show which part of the specification they belong to (Vocabulary · Structure · Identity), one line saying what the page is, and an «API ▾» menu (JSON-LD · Turtle · Copy URI) where the bare «JSON-LD» button was. Schema pages: every field of the five document schemas now carries a one-line meaning. No URIs change.

- `https://ptpge.org/v1/ordering/products/cards`
- `https://ptpge.org/v1/ordering/products/invitations`
- `https://ptpge.org/v1/ordering/products/certificates`
- `https://ptpge.org/v1/printing/features/surface-finish/lamination/gloss`
- `https://ptpge.org/v1/printing/features/embellishments/none`

## 2026-10-10

### Structure: Thin registers owned by ptpge.org; documents live on the business's own domain; quote/1; ptpge-id/1 (SD-0101)

**The registers are thin.** A Suppliers or Vendors entry now carries identity only — URI, name, country, domain, claim status, the `location` of the business's own document, the schema it `carries`, last validation and an optional `logo` read from that document — no notation, level, definition or hierarchy. The 37 unclaimed name-only entries are removed (14 suppliers and 1 vendor remain). The document is owned by the business and lives at a well-known path on its domain: `/.well-known/ptpge/declaration.json` (vendor-declaration/1) or `/.well-known/ptpge/catalogue.json` (supplier-catalogue/1); ptpge.org validates it on claim and weekly, and never stores a copy. Admission is mechanical (control of the domain + a document that validates). **New schema `quote/1`**: a printer's answer to one request — same fingerprint, quantity, price, delivery, validity — addressed to the buyer; it has a recipient, so no well-known path. **Identity mark:** `ptpge-id/1` = sha256("ptpge-id/1:" + identity URI), drawn with the PTPGE mark; the same for every implementation. The pilot vendor is renamed `vendors/trykkverk-norge` (301 from the old URI). Also in this release: the Geography definition no longer names any product or marketplace. **vendor-declaration/1 has a published JSON Schema** (`/v1/schemas/vendor-declaration/1.schema.json`, draft 2020-12): every vocabulary value is a term URI, never a label; a press is a supplier URI plus the maker's model designation; an offering is a product template plus, per variable, the values accepted; `generatedBy` is open for an implementation's own fields. **supplier-catalogue/1 has a published JSON Schema** too (`/v1/schemas/supplier-catalogue/1.schema.json`): a flat list of items with stable ids and parent links — series, grades, shades, models — each with the vocabulary class it embodies and, per variable, the terms the maker states; product names live only there, and a vendor declaration refers to an item as {supplier, item}. **request/1 and quote/1 have published JSON Schemas** as well: a request is one configuration (product template + bindings on variable URIs, surface-scoped where the variable is) with its ptpge-cfs/1 fingerprint, quantity, delivery and artwork hash-first, addressed to printers by register identity; a quote repeats the configuration and the fingerprint, names the printer, and adds price in one currency, alternatives, lead time and validity. The reference validator recomputes the fingerprint from the stated bindings and refuses a document whose identity and statement disagree, and a quote whose fingerprint is not the request's. **ucp-manifest/1 completes the five**: it validates the PTPGE parts of a storefront's `/.well-known/ucp` — the `org.ptpge.print.identity` capability entry and a `ptpge` block (register identity, declaration at the known path on the same domain, vocabulary, resolver) — and leaves UCP's own content open; capability and offerings belong in the declaration, not the manifest. One validator covers all five documents. **Definitions no longer speak of layers or name an implementation**: 40 terms (delivery methods, tools and guides, the Variables group, Brochures, rollups, foil, carbon methods, two retired maker nodes) said «Layer 1/2/3/4» or «PTPGE Configurator» where they now say «the vocabulary» and «an implementation's rules» — in every language. No URIs, labels or relationships change.

- `https://ptpge.org/v1/suppliers`
- `https://ptpge.org/v1/vendors`
- `https://ptpge.org/v1/schemas/quote/1`
- `https://ptpge.org/v1/schemas/vendor-declaration/1`
- `https://ptpge.org/v1/schemas/supplier-catalogue/1`
- `https://ptpge.org/v1/ordering/geography`

## 2026-10-07

### Rule: Absence means «none»: a finish you do not ask for is not applied (SD-0098)

**What is not specified is not applied.** A configuration without a surface-finish binding is an *unlaminated* product — complete and fingerprintable — whenever the product's envelope does not list that axis in `requiredVariables`. The required axes (setup model, format, orientation, colour mode) remain the ones a request must answer. Consequently the explicit value `printing/features/surface-finish/none` (proposed 2026-09-22) is *deprecated without successor* and removed from the Business Cards envelope, its only use; its alt-labels (unlaminated, ulaminert, unlackiert …) stay as synonyms for «no surface finish». No registered fingerprint changes. The mapper on ptpge.org/mapping no longer flags optional axes as missing, and the Playground agent does not ask about finishes the buyer did not mention.

- `https://ptpge.org/v1/printing/features/surface-finish/none`
- `https://ptpge.org/v1/ordering/products/business-cards`

## 2026-10-06

### Structure: Company names leave the vocabulary: Suppliers and Vendors registers, Schemas branch, VAR notation (SD-0097)

**The vocabulary now carries no company names.** The 53 maker nodes that lived under `printing/technologies/printing-finishing-equipment/…` and `…/paper/paper-suppliers/` (Heidelberg, HP, Komori, Lessebo, Sappi, … including the sub-brands Speedmaster and Indigo) are *deprecated*, each with `replacedBy` pointing to its entry in the new **Suppliers register** at `/v1/suppliers/<slug>` (type `ptpge:Supplier`, notation `SUP:…`, 49 entries — HP and Heidelberg merge their press and wide-format/finishing nodes into one identity each). The old URIs keep resolving. A maker's series, grades and models are not terms: they belong in the maker's own *supplier catalogue* (schema in preparation). Two more branches join `/v1/`: the **Vendors register** (`/v1/vendors/`, type `ptpge:Vendor`, `VEN:…`; first entry: the pilot printer Trykkverk) and **Schemas** (`/v1/schemas/<name>/1`, type `ptpge:Schema`, `SCH:…`; vendor declaration, supplier catalogue, request, UCP manifest — drafts). **What counts as a term** is now defined: a concept in Printing Process or Ordering Process that is not deprecated — `version.json` reports `terms` (728), `templates` (56), `variables` (35), `schemas`, `suppliers`, `vendors`, `deprecated` and `uris` separately. **Notation:** one letter means vocabulary (`P`, `O`); three letters mean everything else — Variables are renamed `V:…` → `VAR:…` (URIs unchanged). Term schema: `type` enum and notation pattern widened; context: `ptpge:Supplier/Vendor/Schema`, `makes`, `identityClaimed`, `catalogue`, `schemaVersion`, `stage`.

- `https://ptpge.org/v1/suppliers`
- `https://ptpge.org/v1/vendors`
- `https://ptpge.org/v1/schemas`
- `https://ptpge.org/v1/variables`
- `https://ptpge.org/v1/printing/technologies/printing-finishing-equipment/printing-presses`
- `https://ptpge.org/v1/printing/substrates/sheet-materials/paper/paper-suppliers`

## 2026-09-28

### Schema: Every variable carries the buyer's question (SD-0094)

**The specification asks in the buyer's words.** Each of the 35 variable terms (`variables/…`) now carries `question` in twelve languages beside `label` and `definition`: «How is it put together?» for `setup-model`, «What size?» for `format`, «Printed in which colours?» for `color-mode`, «How is it bound?» for `binding`. One question per axis, phrased to hold for every value the axis can take — a roll and a box are «put together» as much as a tri-fold — so it applies to every product template without per-product wording. `label` stays the specification's name for the axis; `question` is what a storefront or agent asks when walking a buyer through it. Context: `question` (`ptpge:question`, language container); schema: optional language map on variable terms. MCP `ptpge_get_term` returns it unchanged. An implementation can pass it through unchanged as the question on each axis it shows a buyer.

- `https://ptpge.org/v1/variables`
- `https://ptpge.org/v1/context.jsonld`

### Data: Orientation is required wherever a template supports it (SD-0093)

**One rule, no exceptions.** `variables/configuration/orientation` moves from *recommended* to *required* on all 50 product templates that carry `supportsOrientation`, right after format. A landscape A5 single fold is a different product from a portrait one — the fold runs the other way and the pages have another shape — and a file check must know whether the specification means 210 × 297 or 297 × 210. No identity is issued without it (SD-0083); square formats bind `orientation/square`. Identities computed before this change stay valid and keep resolving.

- `https://ptpge.org/v1/variables/configuration/orientation`
- `https://ptpge.org/v1/ordering/products`

## 2026-09-23

### Data: Paper Fibre as its own facet (recycled / fresh), PS6–PS8 paper classes, warm shades named — third release of the day

**Recycled is fibre origin, not a surface.** `paper-surfaces/recycled-paper` sat next to matte and silk, so nobody could say *recycled and silk* on one axis. New facet `paper-fibre` with `recycled-fibre` and `fresh-fibre`, a new axis `variables/substrate/substrate-fibre` and the envelope predicate `supportsSubstrateFibre` on the 16 product templates that offered recycled (flyers, postcards, envelopes, letterheads, newspapers …). The old value is *deprecated*, not deleted: it keeps its URI and page and points forward (`replacedBy`). Kept outside the headline configuration count. **PS6–PS8.** ISO 12647-2:2013 has eight printing-substrate classes; the specification had five. Added PS6 super-calendered, PS7 improved uncoated and PS8 standard uncoated (wood-containing), 12 languages, offered on newspapers, flyers, brochures, magazines, catalogues and loose sheets (PS6 on magazines and catalogues). The coating-vs-class consistency rule (SD-0076) treats PS6–PS8 as uncoated. **Natural and Ivory** share CIE whiteness 80–90 and differ in warmth (b*); the labels now say so (*slightly warm* / *warm*) instead of repeating the same number. Supplier seed: Lessebo's series now bind fibre, class and surface where the data sheets support it (fresh fibre, PS5, matte), and the Supplier Profile builder shows Fibre and ISO class rows. 850 terms.

- `https://ptpge.org/v1/printing/substrates/sheet-materials/paper/paper-fibre`
- `https://ptpge.org/v1/variables/substrate/substrate-fibre`
- `https://ptpge.org/v1/printing/substrates/sheet-materials/paper/paper-surfaces/recycled-paper`
- `https://ptpge.org/v1/printing/substrates/sheet-materials/paper/paper-classes`

### Data: Buyer words in Spanish, Japanese and Chinese on all 56 product templates (altLabels)

The findability matrix in the editor showed the gap: most product templates had no Spanish, Japanese or Simplified Chinese synonyms, so a buyer phrase in those languages depended on the embedding alone. **767 altLabels** added across the 56 templates — the words buyers actually type (*tarjeta de visita*, *tríptico*, *roll up*; 名刺, チラシ, のぼり旗; 名片, 易拉宝, 折页), trade and regional variants included. The SD-0071 collision sweep removed nine words that name a material or a process rather than the product (*vinilo*, *caja*, パッケージ, 折页 …). Kept as a reviewable data file (`tools/i18n/altlabels/`). Second release of the day.

- `https://ptpge.org/v1/ordering/products`

### Data: Portuguese (pt) and Hindi (hi) — eleventh and twelfth languages, full coverage on all 843 terms

Portuguese and Hindi join the specification with complete coverage from day one: **843 labels and 843 definitions** in each, every scope note where the term has one, and conservative altLabels where a second trade name is established. Portuguese is one language (`pt`, Acordo-Ortográfico spelling readable in Brazil and Portugal, Brazil-leaning where the trade word differs — *gramatura*, *papel couché*, *offset plano*, *rotogravura*, *encadernação colada*, *vinco*, *cor especial*); Hindi is written in Devanagari and follows Indian trade practice — established English trade terms transliterated where that is what the trade says (ऑफसेट, लैमिनेशन), native Hindi where it is current (काग़, छपाई, रंग). Brand names, format codes and ISO references pass through unchanged. New in the toolchain: translations are kept as reviewable data files (`tools/i18n/`) applied by one idempotent script, so a professional review is a diff on JSON, not a rerun of scripts. Both languages are registered as `llm-draft` in `ptpge:translationStatus` on `/v1/scheme` with provenance and review channels (Brazil; North Indian print associations). Search index gains `has_def_pt` / `has_def_hi`; term pages, periodic table, dashboard, editor, configurator widget (0.3.23) and the demo storefront follow. No URIs, envelopes or fingerprints touched (SD-0077). SD-0089.

- `https://ptpge.org/v1/scheme`
- `https://api.ptpge.org/v1/search-index`

## 2026-09-22

### Data: Multi-page setup model: five faces, not six — «Outside Pages» removed, the text block is one face

The multi-page setup model declared six faces — front cover, inside front cover, *outside pages*, *inside pages*, inside back cover, back cover — while SD-0084 (surfaces follow the setup model) lists five, and nothing in the specification said what distinguished the two interior faces. The outside/inside pair belongs to a folded sheet; a bound text block is simply pages. The configurator made the gap visible (Patrik: «hva menes med outside-pages og inside-pages?»). The interior is now one face, **Inside Pages** (nb *Innmat*, de *Innenteil*), with a description, and every face carries labels in ten languages. Nine templates use the model (booklets, books, calendars, catalogues, magazines, newspapers, notebooks, notepads, photo books). No offering, job or registered identity bound `outside-pages`; `ptpge_validate_config` now rejects the name, as it does any face the setup does not declare. Third release of the day (`dataVersion 2026-09-22`).

- `https://ptpge.org/v1/printing/configurations/setup-models/multi-page`

### Data: Common stock weights on the eight paper-weight bands (commonWeights)

Each paper-weight band now lists the stock weights a buyer actually meets inside it — `properties.commonWeights`: light-medium 115 · 120 · 130 · 135 · 140; medium 150 · 160 · 170; heavy-medium 180 · 190 · 200 · 210 · 220 · 230; heavy 240 – 300 in tens; extra heavy 310 – 440 in tens; extra light 50 · 60 · 70; light 80 · 90 · 100; extra thick 450 · 500 · 600 (Patrik, 22 September). The configurator shows them as tiles grouped by band, only for the bands a template allows; the substrate-weight variable stays numeric and the identity still binds the number. Second release of the day (`dataVersion 2026-09-22`, with the null values below).

- `https://ptpge.org/v1/printing/substrates/sheet-materials/paper/paper-weights`
- `https://ptpge.org/v1/variables/substrate/substrate-weight`

### Data: «None» is a statement: a null value for Surface Finish and Embellishment, always in the envelope (SD-0088)

The configurator's one-question-at-a-time view asked «Which surface finish?» and offered gloss and matt lamination — with no way to say *no finish*. Skipping the question leaves the axis unspecified (the identity says nothing, the vendor's offer completes it); that is not the same as the buyer stating «no lamination, no varnish», which belongs in the identity. Colour already had its null value (*None (no color)*, an unprinted face); surface finish and embellishment did not. Two new values, both `standalone`: **None (no surface finish)** and **None (no embellishment)**, ten languages, definitions that spell out the difference from leaving the axis open. And a rule rather than 56 edits: for the three per-face feature axes the null value is **always in the envelope** — `ptpge_get_product_envelope` appends it to every `perSurfaceSupports*` list, `ptpge_validate_config` accepts it, and a vendor profile can never narrow it away (nothing has to be done to do nothing). Templates need not list it. No existing identity changes. `dataVersion 2026-09-22`.

- `https://ptpge.org/v1/printing/features/surface-finish/none`
- `https://ptpge.org/v1/printing/features/embellishments/none`
- `https://ptpge.org/v1/printing/features/colors/none`

## 2026-09-20

### Data: What may stand together: exclusive groups, standalone and multi-instance values on Color Mode and Surface Finish (SD-0084, cfs/1 R6)

The specification said only «several allowed» for colour mode and surface finish, so «Black + CMYK + CMYKOGV + Spot» on one face was accepted and given an identity. Legal combinations depend on what the values *are*, not on how many there are — so three data fields carry the rule: `exclusiveGroups` on a variable (rule *at-most-one*), `standalone` and `multiInstance` on a value. First data: **Color Mode** group *process* = black, CMYK, CMYKOG, CMYKOGV; *none* stands alone; *spot colour* may repeat (Spot 1 + Spot 2 + Spot 3); white and spot are additive. **Surface Finish** group *lamination* = anti-scratch, gloss, matte, silk, soft-touch; varnishes are additive on top. Configuration Fingerprint v0.4 § 11 **R6**: two values of one group, a standalone value with company, or a repeated value that is not multi-instance → `exclusive_group_conflict`, no identity. No valid identity changes. Same day, second release: recommended axis *Fold / Binding Edge* and the four order variables (below). `dataVersion 2026-09-20`.

- `https://ptpge.org/v1/variables/features/color-mode`
- `https://ptpge.org/v1/variables/features/surface-finish`
- `https://ptpge.org/v1/printing/features/colors/spot-color`

### Data: Fold / Binding Edge is the recommended axis on 15 folded and bound templates (was «Folding»); the four order variables are listed

Two inconsistencies surfaced by the Layer 2 configurator, which shows the envelope exactly as the matrix states it. **(1)** Fifteen templates (brochures, booklets, books, catalogues, magazines, menus, cards, invitations, calendars, notebooks, notepads, NCR pads, tear-off pads, table cards, photo books) carry the envelope predicate `supportsFoldDirection`, whose values (left, top) belong to the variable `variables/finishing/edge` — but their `recommendedVariables` named `variables/finishing/folding`, a variable no template has an envelope for (its value domain repeats the setup models). Result: the real axis sat under «also configurable» and the recommended one never appeared. The recommendation now names **edge**; the variable's label becomes **Fold / Binding Edge** in ten languages (a bare «Edge» read as edge finishing); *Fold Direction* and *Binding Edge* stay as altLabels. **(2)** `variables/order` listed only `quantity` as narrower; `delivery-method`, `incoterm` and `lead-time` (created 26 June, broader → order) were unreachable through the hierarchy and so invisible to `ptpge_browse` and every configurator. All four are now listed — the commercial cluster of the `offer` profile (Configuration Fingerprint § 4) is complete. No URI, notation or definition changes; no fingerprint changes (recommended axes are advisory, SD-0083). `dataVersion 2026-09-20`.

- `https://ptpge.org/v1/variables/finishing/edge`
- `https://ptpge.org/v1/variables/order`
- `https://ptpge.org/v1/ordering/products/brochures`

## 2026-09-19

### Data: Buyer words in Swedish, Danish and Dutch on all 56 product templates (altLabels); Dutch «folder» moved to Brochures

The 56 product templates carried almost no buyer-facing synonyms in Swedish (10 words in total), Danish (1) and Dutch (14) against 403 in English — a buyer in those languages depended on the embedding alone. This release adds **264 Swedish, 253 Danish and 273 Dutch altLabels** (after removing 12 words that collide with non-product terms, e.g. *giclée*, *canvas*, *poster*) (3–8 per product: the words printers in those markets use on their own shops), following the one rule that keeps search deterministic: a word belongs to the product its definition names, never to a neighbour (*kupong* on Vouchers not Tickets; *mappe* on Folders not Binders; *broschyr/brochure* stays on Brochures, Booklets get *häftad broschyr / hæftet brochure*). One correction: the Dutch words *folder, folders, reclamefolders, strooifolders* sat on Flyers; a Dutch *folder* is a folded sheet, so they move to **Brochures** (Flyers keep *flyer, strooibiljet*). *drieluik* is deliberately not added to Brochures — it already names the tri-fold-stand setup model. Miss report: 30 new sv/da/nl buyer phrases in `tools/search_corpus.txt`, 101/101 resolve locally (6 misses before). Term vectors rebuilt. URIs, labels and notations unchanged; `dataVersion 2026-09-19`. Reviewed by Patrik (sv); da/nl open for correction by Danish and Flemish partners.

- `https://ptpge.org/v1/ordering/products/brochures`
- `https://ptpge.org/v1/ordering/products/flyers`
- `https://ptpge.org/v1/ordering/products/booklets`

## 2026-09-12

### Data: RISO joins Printing Presses; Harry Rochat definition corrected (British, not Swiss)

**RISO** (RISO Kagaku Corporation, Risograph digital duplicators and ComColor inkjet) is added as a maker identity under `printing/technologies/printing-finishing-equipment/printing-presses` — ten languages, status `proposed`; the Risograph model catalog (SF, MH, CV series) lives in the Layer 2 seed `oem-press-models.json`. The **Harry Rochat** definition described a Swiss manufacturer; Harry F. Rochat Ltd is British (Barnet, Hertfordshire) and builds etching, Albion, litho and bookbinding presses — definition rewritten in all ten languages from the maker’s own site. URI, label and notation unchanged. True count: **841 terms**.

- `https://ptpge.org/v1/printing/technologies/printing-finishing-equipment/printing-presses/riso`
- `https://ptpge.org/v1/printing/technologies/printing-finishing-equipment/printing-presses/harry-rochat`

## 2026-09-10

### Data: Two duplicate URIs removed: aluminium and wood had a stale leaf file next to their container

`board-materials/metal/aluminium.jsonld` and `board-materials/wood.jsonld` were leftovers from before the June 2026 board split turned both into containers (*solid* / *composite*). Two files, one URI each — the graph carried the id twice, the Vendor Profile builder showed the chip twice, and the published term count was inflated by two. The container files are canonical and unchanged; the leaves are gone. `build_api.py` now refuses to build a graph with duplicate ids. True count today: **840 terms** (838 + MGI + Scodix).

- `https://ptpge.org/v1/printing/substrates/board-materials/metal/aluminium`
- `https://ptpge.org/v1/printing/substrates/board-materials/wood`

### Data: MGI Digital Technology and Scodix — two digital-embellishment makers under Finishing Equipment

Two maker identities join `printing/technologies/printing-finishing-equipment/finishing-equipment`: **MGI Digital Technology** (JETvarnish 3D family) and **Scodix** (Ultra series). Maker identity is Layer 1; their model catalogs (formats, effects, substrates) live in the Layer 2 seed `oem-finishing-models.json` per the catalog-boundary doctrine (2026-08-23), where they can be picked as the machine behind a production line’s finishing. Ten languages, status `proposed`. No existing URIs touched.

- `https://ptpge.org/v1/printing/technologies/printing-finishing-equipment/finishing-equipment/mgi`
- `https://ptpge.org/v1/printing/technologies/printing-finishing-equipment/finishing-equipment/scodix`

## 2026-09-08

### Data: Polish (pl) — tenth language, full coverage on all 840 terms

Polish joins as the specification's tenth language with complete coverage: **840 labels and 840 definitions** across every branch, following established Polish trade usage — *offset arkuszowy*, *offset zwojowy*, *wklęsłodruk*, *fleksografia*, *sitodruk*, *typografia*, *oprawa klejona*, *oprawa zeszytowa*, *bigowanie*, *wykrawanie*, *papier powlekany/niepowlekany*, *kolor dodatkowy*, *uszlachetnienie*, *podłoże*, *gramatura*. `altLabels.pl` follow the English altLabel set plus Polish trade synonyms; a cross-term collision sweep (SD-0071) pruned 15 entries before publication. Inch-based North American format labels keep their English form. Polish is registered as `llm-draft` in `ptpge:translationStatus` on `/v1/scheme`; professional review pending. No URIs, envelopes or fingerprints touched (SD-0077).

- `https://ptpge.org/v1/scheme`

## 2026-09-05

### Data: Winding direction: FINAT 1–8 as a bindable axis on roll products

Beta report #9 — kiss-cut stickers shipped on a roll — adds `variables/configuration/winding-direction` with the eight FINAT winding positions (1–4 printed face out, 5–8 face in; top, bottom, right or left edge leading), adopted from XJDF `Component/@WindingResult`, which references the same numbering. `supportsWindingDirection` on Labels and Stickers; Stickers now also reference the Roll setup model their definition always promised. A label applicator accepts one direction — buyer-visible, hence bindable (SD-0076 addendum). Nine languages, *proposed*. Validator: MCP 0.23.0.

- `https://ptpge.org/v1/variables/configuration/winding-direction`
- `https://ptpge.org/v1/printing/configurations/winding-direction`
- `https://ptpge.org/v1/ordering/products/stickers`

### Data: Event Tents: a 56th product template, with frame footprints as formats

Beta report #8 (a pop-up tent canopy sewn from four shaped pieces, plus a wall panel) adds **Event Tents** to the product templates and a format family of frame footprints (3 × 3, 3 × 4.5, 3 × 6 m; 10 × 10, 10 × 15, 10 × 20 ft). Format binds the frame; canopy and wall panels, seams and hems are production geometry derived by the producer (SD-0076 §5). The tent is the second independent case for the composite product model (canopy + walls as parts in roles) — design note updated, decision pending. Nine languages, *proposed*.

- `https://ptpge.org/v1/ordering/products/event-tents`
- `https://ptpge.org/v1/printing/configurations/formats/event-tents`

## 2026-09-04

### Data: Speedmaster joins the specification as a sub-brand; press models stay in the Layer 2 catalog

Heidelberg’s **Speedmaster** is now an identity term under Heidelberg (`groupingType: vendor`), on the same test as HP Indigo: a sub-brand the trade names on its own (“printed on a Speedmaster”). The individual press — Speedmaster XL 106, 70 × 100 cm, up to 21,000 sheets/h — is deliberately *not* a term: models and SKUs are Layer 2 catalog content in the maker’s supplier profile and a printer’s vendor profile (SD-0039 addendum, 2026-09-04). HP Indigo gains the same `groupingType` for consistency.

- `https://ptpge.org/v1/printing/technologies/printing-finishing-equipment/printing-presses/heidelberg/speedmaster`
- `https://ptpge.org/v1/printing/technologies/printing-finishing-equipment/printing-presses/hp/indigo`

## 2026-09-03

### Data: Print condition and paper class become bindable; spine thickness and back orientation added (SD-0076)

Second beta-feedback release of the day, from production job tickets. **Print condition**: `supportsPrintStandard` is now populated on all 39 paper-based templates, and the seven **CRPC1–CRPC7** reference printing conditions (ISO/PAS 15339-2:2015 / CGATS 21-2) join the print standards. **Paper class**: new axis `variables/substrate/substrate-class` (ISO 12647-2 PS1–PS5) with `supportsSubstrateClass` on the same templates; validation rejects a coating that contradicts the class. **Spine thickness**: numeric mm axis with per-template ranges on books, photo books and notebooks. **Back orientation**: head-to-head / head-to-foot (XJDF LayoutIntent@Sides) on 14 two-sided templates. Fold terms now carry their XJDF FoldCatalog codes (F4-1, F6-1, F6-3, F6-4, F8-2, F8-4, F8-5) and nominal `panelProportions`; Format is defined as the finished (closed) format — and, for roll-up banners, as the *visible* graphic: the eight roll-up formats now publish a nominal per-edge `mountingAllowance` (cassette and leader-rail wrap) and no longer claim to be “produced to this fixed size”. Term pages show both panel proportions and mounting allowance under Cross-references as production geometry, not identity. All new terms are *proposed*, nine languages. The headline configuration count on the product-template preview rises from 279 million to **1.67 billion** (paper class counted as an optional single binding; print condition and back orientation bindable but deliberately outside the count — the figure is a floor, custom sizes make the space unbounded).

- `https://ptpge.org/v1/variables/substrate/substrate-class`
- `https://ptpge.org/v1/variables/configuration/spine-thickness`
- `https://ptpge.org/v1/variables/configuration/back-orientation`
- `https://ptpge.org/v1/printing/standards/print-standards/crpc6`

### Schema: Production geometry as data: panelProportions, mountingAllowance, and three new envelope fields

Two term fields carry *production geometry* that is deliberately not identity (SD-0076 §5): `panelProportions` on folded-sheet setup models (nominal flat-sheet panel widths) and `mountingAllowance` on hardware-mounted formats (nominal per-edge extra print the cassette consumes — a concept XJDF 2.2 does not carry). Three new product-template envelope fields: `supportsSubstrateClass`, `supportsBackOrientation` (URI lists) and `supportsSpineThickness` ({min, max, unit}); `supportsPrintStandard` is now populated. Context and JSON Schema updated; the API and MCP pass all fields through unchanged.

- `https://ptpge.org/v1/printing/configurations/formats/rollups/rollup-85x200`
- `https://ptpge.org/v1/printing/configurations/setup-models/folded-sheet/z-fold`
- `https://ptpge.org/v1/context.jsonld`

### Schema: XJDF 2.2 adopted as a source standard: the semanticSource field

New term field `semanticSource` (SD-0075). PTPGE is an aggregating specification — formats reference ISO 216, certifications reference FSC — and XJDF 2.2 now has the same status: where XJDF names a concept the specification carries, the PTPGE term *is* that concept, normatively referenced on the term. Each entry carries the source standard and pinned version, the XJDF elements, the specification references and the match degree (exact / partial / concept). Derived mechanically from the published crosswalk (52 groups against XJDF 2.2) via `crosswalk-uri-map.json`; 466 terms carry the field in this release, rendered as *Semantic source* on term pages and passed through the API and MCP unchanged. Bibliographic, one-way and version-pinned: a source standard can never delay, block or change PTPGE. Serialization (ptpge-cfs/1), URIs, labels and existing fingerprints are untouched.

- `https://ptpge.org/v1/context.jsonld`
- `https://ptpge.org/v1/printing/features/colors/cmyk`
- `https://ptpge.org/v1/printing/configurations/setup-models/folded-sheet`

### Data: Beta feedback round: Fogra52, Books finishing facets, ISO 12647-2 paper classes

First Public Beta feedback release, from a tester mapping real xJDF-based job tickets against the specification. Three additions: **Fogra52** (PSO Uncoated v3) joins Fogra39/51 under print standards; the **Books** template gains the finishing facets it lacked (surface finishes incl. five laminations, embellishments incl. foil stamping, plus the per-surface envelopes) so a varnished hardcover case is now describable; and a new **Paper Classes** sub-category carries the five printing-substrate classes of ISO 12647-2:2013 (PS1 premium coated … PS5 wood-free uncoated), each with `related` links to the ISO 12647-2 term, the characterizing Fogra datasets (PS1↔FOGRA51, PS5↔FOGRA52) and the coating terms. A **Ganging** term (gang-run / Sammeldruck) joins Workflow, giving the XJDF crosswalk row for SheetOptimizing a home. All new terms enter as *proposed* with nine languages.

- `https://ptpge.org/v1/printing/standards/print-standards/fogra52`
- `https://ptpge.org/v1/printing/substrates/sheet-materials/paper/paper-classes`
- `https://ptpge.org/v1/ordering/products/books`

## 2026-08-25

### Data: Color layers: Color Mode becomes a multiple axis (White + CMYK et al.)

The `variables/features/color-mode` axis changes cardinality from single to **multiple**: a surface is configured with one or more color layers in print order — *White + CMYK* (white underprint on dark, clear or non-paper substrates), *CMYK + Spot*, *Black + White*. A single layer remains the common case, and existing configurations are unchanged. **White** was added to the color envelopes of the eight templates that print on rigid, textile or clear substrates but lacked it (canvas prints, expo displays, figures, flags, magnets, rollups, vinyl graphics, wine boxes), and the per-surface color envelopes were synced with the product-level lists. Validation accepts ordered multi-value bindings as-is.

- `https://ptpge.org/v1/variables/features/color-mode`
- `https://ptpge.org/v1/printing/features/colors/white`

## 2026-08-23

### Data: Catalog boundary, round two: supplier paper series leave Layer 1

URI change (Public Beta window): the 16 supplier product-series terms under `paper-suppliers/` (the Lessebo Colors/Design/Scandia 2000 family incl. shade leaves, Keaykolor, Olin Colors) moved to a Layer-2 catalog seed on the commercial side, with shade/coating metadata preserved. The five supplier *identities* — Lessebo, Antalis, Hahnemühle, Sappi, Holmen — remain in the specification. The doctrine now reads generally: *maker and supplier identities belong to Layer 1 — presses, finishing equipment, wide-format printers, and consumable suppliers of any kind (paper, board, plates, ink); their product catalogs are self-declared Layer 2 content.* Finishing-equipment OEMs were already identities-only; future board, plate and ink suppliers enter as identities directly. 797 terms.

- `https://ptpge.org/v1/printing/substrates/sheet-materials/paper/paper-suppliers`
- `https://ptpge.org/v1/printing/substrates/sheet-materials/paper/paper-suppliers/lessebo`
- `https://ptpge.org/v1/printing/substrates/sheet-materials/paper/paper-suppliers/antalis`

### Data: Catalog boundary enforced: press models leave Layer 1

URI change (Public Beta window): first enforcement of the catalog-boundary doctrine — *maker identities belong to the specification; model catalogs belong to the actors*. The 18 model-level terms under `printing-presses/xerox/` (10) and `wide-format-printers/swissqprint/` (8) were removed from Layer 1; the Xerox and swissQprint *identities* remain, now as leaves like every other OEM. The models live on as a Layer-2 catalog seed on the commercial side (vendor builder unchanged for users) until self-declared OEM profiles exist — the same track planned for supplier paper series. 813 terms.

- `https://ptpge.org/v1/printing/technologies/printing-finishing-equipment/printing-presses/xerox`
- `https://ptpge.org/v1/printing/technologies/printing-finishing-equipment/wide-format-printers/swissqprint`

### Data: Cardboard as a rigid board — solid board and honeycomb board (field-test finding)

An agent field test (thanks, Torben) surfaced the gap: the trade's most sustainable display material had no home. New `board-materials/cardboard/` sub-category with two members — **Solid Board** (compressed fibre board, 1–3 mm, the standee and rigid-poster workhorse) and **Honeycomb Board** (paper honeycomb core, 10–16 mm, with Re-board, Falconboard and X-Board as trademark altLabels — the Dibond pattern). Figures and Signs support the whole cardboard family; Expo Displays gains honeycomb (and a thickness range, joining the SD-0070 templates). A rigid A0 poster on 3 mm board is now a valid, fingerprintable statement: signs + solid board + thickness 3 mm. The wider point-of-sale template round (floor displays, counter displays, shelf talkers) is queued as its own pass.

- `https://ptpge.org/v1/printing/substrates/board-materials/cardboard`
- `https://ptpge.org/v1/printing/substrates/board-materials/cardboard/solid-board`
- `https://ptpge.org/v1/printing/substrates/board-materials/cardboard/honeycomb-board`

## 2026-08-22

### Data: Substrate thickness — the missing numeric axis for rigid substrates (SD-0070)

Paper is specified by weight (gsm); boards are specified by **thickness** — and the specification could not say «3 mm foam» until now. New numeric variable `variables/substrate/substrate-thickness` (canonical **mm**, decimals allowed) with envelope predicate `supportsSubstrateThickness` ({min, max} ranges) on the six templates with rigid or foil substrates: panel prints, signs, pavement signs, figures, magnets and wine boxes. US and film trade units convert exactly and live as altLabels — inches (3/16 in = 4.76 mm), caliper points (14 pt = 0.356 mm), mil (0.0254 mm), microns and film gauge. Buyer-optional per the SD-0069 doctrine: unbound means unspecified. «Papirtykkelse» moved off substrate-weight's altLabels — thickness is its own axis now.

- `https://ptpge.org/v1/variables/substrate/substrate-thickness`
- `https://ptpge.org/v1/ordering/products/panel-prints`
- `https://ptpge.org/v1/ordering/products/magnets`

### Data: Wall Art split into Panel Prints and Canvas Prints; ChromaLuxe moved to substrate

URI change (Public Beta window): the `wall-art` template was named after the *use*, not the object — the only one of 55. It also mixed two constructions: rigid panels and stretched textile. It is replaced by **Panel Prints** (`panel-prints` — acrylic, aluminium incl. dye-sublimation on coated metal, aluminium composite, wood, foam board) and **Canvas Prints** (`canvas-prints` — textile canvas on stretcher frame, gallery wrap). “Wall art” lives on as an altLabel on both, so store-category searches still resolve. **ChromaLuxe** moved from template altLabel to its correct shelf: a trademark altLabel on the `board-materials/metal/aluminium` substrate (the Dibond/Forex/Plexi pattern); `dye-sublimation` joined the panel template's technologies. Framing remains a completion, not a template — no “Framed X” product explosion. 827 terms; ~11.4 million describable configurations.

- `https://ptpge.org/v1/ordering/products/panel-prints`
- `https://ptpge.org/v1/ordering/products/canvas-prints`
- `https://ptpge.org/v1/printing/substrates/board-materials/metal/aluminium`

### Data: Substrate coating axis, paper shades populated, panel prints, technology cleanup

The substrates branch gained its missing primary distinction: **coating** (`paper-coatings/` — Coated / Uncoated, with variable `substrate-coating` and envelope predicate `supportsSubstrateCoating`; SD-0069). By doctrine it is a *buyer-optional refinement*: surface and shade remain the buyer-facing axes; unbound means unspecified. Coating parentheticals were removed from the five paper-surface labels (old wordings preserved as altLabels; URIs untouched). **Paper color shades** were populated across all 44 paper templates (White everywhere; full six-shade palette on the stationery/design products). **Panel printing**: Wall Art now spans canvas, acrylic, aluminium composite, wood and foam board — with trade names (Kapa, Forex, Plexi, Dibond, Multiplex) as altLabels. **Technologies normalized to family level** on all 54 templates (newspapers = coldset web offset, fine art = giclée). Magnets received its missing substrate: the new `magnetic-foil` term. 826 terms; ~11.4 million describable configurations.

- `https://ptpge.org/v1/printing/substrates/sheet-materials/paper/paper-coatings`
- `https://ptpge.org/v1/variables/substrate/substrate-coating`
- `https://ptpge.org/v1/printing/substrates/sheet-materials/magnetic-foil`
- `https://ptpge.org/v1/ordering/products/wall-art`

## 2026-08-21

### Data: Custom dimensions (SD-0066) + roll-up banner formats

Custom sizes are now first-class identities. Two new numeric variables, `variables/configuration/custom-width` and `custom-height` (mm, decimals allowed), are bound together if and only if Format = Customized. The canonical pair is normalized so **width ≤ height**; rotation of use is expressed via the existing Orientation variable — one physical object, one fingerprint. `Customized` availability was reviewed across all 54 product templates: 7 gained it (booklets, brochures, calendars, magazines, notebooks, notepads, posters), 3 lost it (binders, envelopes, rollups) — 49 of 54 now support custom sizing. Roll-ups instead gained a new formats sub-category with the industry's standard cassette sizes: the European family (85/100/120/150/200 × 200 cm) and the US family (23.5/33.5/47 × 80 in). No existing URIs or fingerprints touched.

- `https://ptpge.org/v1/variables/configuration/custom-width`
- `https://ptpge.org/v1/variables/configuration/custom-height`
- `https://ptpge.org/v1/printing/configurations/formats/rollups`
- `https://ptpge.org/v1/ordering/products/rollups`

## 2026-08-16

### Data: Dutch (nl) — ninth language, full coverage on all 810 terms

Dutch joins as the specification's ninth language with complete coverage: **810 labels and 810 definitions** across every branch. 139 pre-existing Dutch labels — contributed through the ongoing field-mapping collaboration with VIGC (Flanders) — were preserved unchanged; the remaining labels and all definitions follow established Dutch/Flemish trade usage: *vellenoffset*, *rotatie-offset*, *diepdruk*, *garenloos binden*, *nieten (hechten)*, *rillen*, *stansen*, *gestreken/ongestreken papier*, *steunkleur*, *afwerking*. Conservative `altLabels.nl` on 21 terms (12 pre-existing preserved, 9 added: serigrafie, boekdruk, flexografie, rotogravure, tampografie, sublimatie, nieten/hechten …). Dutch is registered as `llm-draft` in `ptpge:translationStatus` on `/v1/scheme`; VIGC is the natural professional review channel. No URIs, envelopes or fingerprints touched.

- `https://ptpge.org/v1/scheme`

### Data: Danish (da) — eighth language, full coverage on all 810 terms

One day after Swedish, Danish joins as the specification's eighth language with complete coverage: **810 labels and 810 definitions** across every branch. Terminology follows established Danish trade usage: *arkoffset*, *rotationsoffset*, *dybtryk*, *limbinding*, *klammerhæftning*, *rilning*, *udstansning*, *bestrøget/ubestrøget papir*, *staffagefarve*, *udskydning*. Conservative `altLabels.da` added on 12 terms where a second trade synonym is well established (silketryk, højtryk, flexografi, tampotryk, løbesedler, tværformat/højformat, ryghæftning …). Danish is registered as `llm-draft` in `ptpge:translationStatus` on `/v1/scheme`, pending professional Danish print-domain review. No URIs, envelopes or fingerprints touched.

- `https://ptpge.org/v1/scheme`

## 2026-08-15

### Data: Swedish (sv) — seventh language, full coverage on all 810 terms

Swedish joins as the specification's seventh language, with complete coverage from day one: **810 labels and 810 definitions** across every branch — Ordering (products, audiences, distribution incl. Incoterms, geography, knowledge, use-cases), Configurations (ISO 216/217 formats, folds, orientation, shape), Substrates, Completions & Features, Management, Variables, Standards (certifications, color systems, file formats, print standards) and Technologies (processes and equipment brands). Terminology follows established Swedish trade usage: *arkoffset*, *rulloffset*, *djuptryck*, *limbindning*, *klammerhäftning*, *bigning*, *foliering*, *bestruket/obestruket papper*, *dekorfärg*. Conservative `altLabels.sv` added on 14 terms where a second trade synonym is well established (serigrafi, högtryck, flexografi, tampotryck, limhäftning, sublimering, radering …). Swedish is registered as `llm-draft` in `ptpge:translationStatus` on `/v1/scheme`, pending professional Swedish print-domain review. No URIs, envelopes or fingerprints touched.

- `https://ptpge.org/v1/scheme`

## 2026-08-12

### Data: German review pass + two definition fixes

A full review of the 112 German definitions added earlier today (Incoterms now use the official German transport-mode phrasing; axis and logistics wording tightened), plus grammar fixes in a handful of older German texts (fold setups, flyers, wire-o). The pass also caught two cross-language defects: **Extra Light Paper's definitions still said 50–79 gsm** in all six languages after this morning's floor move — now 40–79, matching the term's properties; and **Heidelberg (Finishing) described POLAR cutting systems** — it now describes Heidelberg's own Stahlfolder-led postpress portfolio, with POLAR as the separate brand entry introduced today. No URIs, envelopes or fingerprints touched.

- `https://ptpge.org/v1/printing/substrates/sheet-materials/paper/paper-weights/extra-light-paper`
- `https://ptpge.org/v1/printing/technologies/printing-finishing-equipment/finishing-equipment/heidelberg-fin`
- `https://ptpge.org/v1/ordering/distribution/incoterms`

### Data: Field-mapping round 1: press-sheet formats, offset split, PUR, guillotine — 810 terms

First harvest from external field mapping: a production house mapped its quotation calculator and full production database (61 + 245 elements) against the API and reported 73–74% coverage — with a precise wish list. This release closes the mechanical, standards-backed part. **Untrimmed press-sheet formats**: the ISO 217 `sra-series` (SRA0–SRA4) and `ra-series` (RA0–RA2) — the sheets printers actually buy, quote and print on. **Newspaper formats**: broadsheet, Berliner and compact (nominal trade dimensions), wired into the newspapers template's envelope. **Offset split**: `sheet-fed-offset`, `heatset-web-offset` and `coldset-web-offset` as narrower terms of offset — mirroring the existing gravure split; the offset URI itself is unchanged. **PUR Binding** under perfect binding. **Guillotine Cutting** — the most basic finishing operation, previously absent. Equipment brands **MBO, Morgana, POLAR**; Stahlfolder recorded as an altLabel of Heidelberg finishing. **Postal Trays** as a packaging term. All 23 new terms carry labels and definitions in all six languages. Configuration count: 3,663,606 → 3,663,702.

- `https://ptpge.org/v1/printing/configurations/formats/sra-series`
- `https://ptpge.org/v1/printing/configurations/formats/ra-series`
- `https://ptpge.org/v1/printing/configurations/formats/newspaper-formats`
- `https://ptpge.org/v1/printing/technologies/printing-technologies/analog/offset`
- `https://ptpge.org/v1/printing/completions/binding/pur-binding`
- `https://ptpge.org/v1/printing/completions/structural-finishing/guillotine-cutting`
- `https://ptpge.org/v1/printing/completions/packaging/postal-trays`
- `https://ptpge.org/v1/ordering/products/newspapers`

### Data: Six languages, complete — every definition real in en · nb · de · es · ja · zh-Hans

Language completion across the whole vocabulary, closing the audit that began with the product templates: all 787 terms now carry a real definition in all six languages. Three parts. (1) Two group nodes — **Features** (`V:FT`) and **Finishing** (`V:FN`) — had no definition in any language, not even English; both are now defined everywhere, with labels to match, and Structural Finishing gained its missing Norwegian. (2) **86 terms lacked de/es/ja/zh-Hans entirely** — the Incoterms, delivery methods, print standards, colour systems, shapes and the whole Variables branch; 349 definitions plus axis labels written. (3) **98 terms only looked translated**: the English text sat under the es/ja/zh-Hans keys (an early-draft fallback). All 294 placeholders replaced with real translations — fold setup models, bindings, laminations, varnishes, foils, Pantone libraries, board materials, audiences and use-cases. Translation status remains LLM-draft pending steward review. No URIs, envelopes or fingerprints touched; configuration counts unchanged.

- `https://ptpge.org/v1/variables`
- `https://ptpge.org/v1/ordering/distribution`
- `https://ptpge.org/v1/ordering/audiences`
- `https://ptpge.org/v1/ordering/use-cases`
- `https://ptpge.org/v1/printing/standards`
- `https://ptpge.org/v1/printing/configurations/setup-models`
- `https://ptpge.org/v1/printing/completions`
- `https://ptpge.org/v1/printing/features`

### Data: Per-surface colour menus completed on the four new templates

Follow-up caught by live validation: colour mode is a per-surface variable in the specification (outside/inside), and the four templates introduced this week — dust jackets, newspapers, wrapping paper, vinyl graphics — carried only the product-level colour list. They now declare `perSurfaceSupportsColorMode` (and, where the axes exist, per-surface surface-finish and embellishment), mirroring their product-level envelopes — the established pattern. Configuration counts are unchanged; no URIs touched.

- `https://ptpge.org/v1/ordering/products/dust-jackets`
- `https://ptpge.org/v1/ordering/products/newspapers`
- `https://ptpge.org/v1/ordering/products/wrapping-paper`
- `https://ptpge.org/v1/ordering/products/vinyl-graphics`

### Data: Gap analysis round 2: newspapers, wrapping paper, vinyl graphics — 54 templates, 787 terms

A second shop-catalogue sweep (Public Beta window) lands three product classes the specification lacked. **Newspapers** (`O:PR§NEWSPAPERS`) — folded multi-page on newsprint-style paper, tabloid/A3/custom, carrying the two lightest weight bands. In the same release the **Extra Light band's floor moves 50 → 40 gsm** — an unclaimed edge below the scale — so classic 42–48 gsm web newsprint is expressible too. Nothing reclassifies, and fingerprints are untouched: the canonical form carries the numeric grammage, never the band. Boundary rule set by this change: published band edges only ever move into unclaimed territory; claimed edges never move — a term keeps its meaning forever. **Wrapping Paper** (`O:PR§WRAPPING-PAPER`) — sheets and rolls, the first template to use both the flat-sheet and roll setup models. **Vinyl Graphics** (`O:PR§VINYL-GRAPHICS`) — large-format self-adhesive vinyl, printed and contour-cut: window, wall, floor and vehicle graphics. All three carry labels, definitions and altLabels in all six languages. Plus a small altLabel round from the same sweep: strut cards and table talkers (table cards), gift tags (hang tags), notecards, appointment cards, guest books, wall planners, barrier covers. Totals: **787 terms · 54 templates · 3,663,558** expressible configurations.

- `https://ptpge.org/v1/ordering/products/newspapers`
- `https://ptpge.org/v1/ordering/products/wrapping-paper`
- `https://ptpge.org/v1/ordering/products/vinyl-graphics`
- `https://ptpge.org/v1/ordering/products`
- `https://ptpge.org/v1/search-index.json`

### Data: Binding axes widened, layflat lands, ~150 buyer-word altLabels — 783 terms

A shop-menu gap analysis (Public Beta window) turns into four data changes. **(1) New term** `P:CP§LAYFLAT-BINDING` — the photo-book construction where spreads open completely flat (altLabels incl. *Lay-flat*, *合紙製本*, *蝴蝶装*) — enters the photo-books envelope. **(2) Coil binding reaches five more envelopes** — booklets, books, notebooks, calendars and catalogues now carry `coil-binding`, so “spiral-bound booklet / book / notebook” validates; the binding VALUE composes with any class — no per-variant product templates, ever. Per SD-0047 the US prefLabel stands; “Spiral binding” remains reachable as altLabel. **(3) altLabel harvest** across nine product classes (~150 labels, six languages): genre and buyer words — novels, manga, memoirs, cookbooks, theses, yearbooks, zines, programs, journals, planners, wedding albums, lookbooks, art prints, loyalty cards, wall calendars — resolve to their production class. Genres are content, not configuration: same envelope, same fingerprint space. **(4) SD-0047 outlier fixes:** Swing Tags → *Hang Tags*, Beer Mats → *Coasters*, Pavement Signs → *Sidewalk Signs* (UK names kept as altLabels; URIs untouched — identifiers never change). **(5) Six languages, fully:** Spanish, Japanese and Chinese definitions completed across all 51 product templates (135 translations) — every template now carries labels, definitions and altLabels in all six languages of the specification. **(6) SD-0047 UK-spelling pass closed:** UK variants verified as altLabels across every label in the vocabulary (two additions — *Spot Colour*, *Colour Profiles*; proper names such as Japan Color are exempt). Also recorded: letterheads gained the classic Light Paper band (80–109 gsm) on 2026-08-10. Totals: **784 terms**; the 51 templates now describe **3,663,302** expressible configurations (full envelope).

- `https://ptpge.org/v1/printing/completions/binding/layflat-binding`
- `https://ptpge.org/v1/printing/completions/binding/coil-binding`
- `https://ptpge.org/v1/ordering/products/booklets`
- `https://ptpge.org/v1/ordering/products/photo-books`
- `https://ptpge.org/v1/ordering/products/letterheads`
- `https://ptpge.org/v1/search-index.json`

## 2026-08-10

### Data: Nine harvested product terms withdrawn (Public Beta window) — products and product templates now 1:1 (782 terms)

Nine product-level terms are **withdrawn before stabilization**: `O:PR§3D-FIGURES`, `O:PR§C5`, `O:PR§CHAIRS`, `O:PR§CHROMALUXE`, `O:PR§CUSTOMIZED`, `O:PR§GICLEE`, `O:PR§MODELS`, `O:PR§PRINTS`, `O:PR§T-SHIRTS`. They were catalogue harvests from the v1/v2 build phase — names from shop navigation, not product classes — and their meaning already lives in the correct branches: C5 as *formats* (`formats/c-series/c5`, `formats/international-envelopes/env-c5`), giclée and 3D as *technologies/substrates*, “customized” as a configuration value. All nine were status `proposed`, none carried an envelope, none was listed in the products index, and no fingerprint, register event, beta integration or published artifact references them — verified before removal. This withdrawal happens inside the Public Beta window, before the permanence guarantee binds at opening; after it, identifiers are never retired. A future textile class (e.g. t-shirts) would enter as a *new* term with a proper envelope, not as a resurrection. Effect: ordering products 59 → **50, every one carrying a Configuration Envelope** — the vocabulary and the product-template count now agree 1:1. Totals: **782 terms**.

- `https://ptpge.org/v1/ordering/products`
- `https://ptpge.org/v1/printing/configurations/formats/c-series/c5`
- `https://ptpge.org/v1/printing/configurations/formats/international-envelopes/env-c5`
- `https://ptpge.org/v1/printing/technologies/printing-technologies/digital/inkjet/giclee`
- `https://ptpge.org/v1/printing/technologies/printing-technologies/digital/3d`
- `https://ptpge.org/v1/printing/substrates/object-materials/3d`
- `https://ptpge.org/v1/search-index.json`

## 2026-07-18

### Data: Sustainability proof & approval states — carbon accounting, climate-documentation axis, DPP anchor, proof-approval (791 terms)

Eleven terms land, closing the vocabulary side of the *machine-readable proof* demand in agent-driven procurement (an agent that filters on a CO₂ proof needs URIs to filter on). **(1) Carbon accounting** — new sub-branch `printing/standards/certifications/environmental/carbon/` with **ISO 14067**, the **GHG Protocol Product Standard** and **ClimateCalc** (the print industry’s own calculator framework): the recognized methods behind product-level CO₂e declarations. The declared figures themselves stay in offers and vendor profiles — like price, they are claims, not configuration, and are excluded from `ptpge-cfs/1`. **(2) A buyer-side requirement axis** `variables/compliance/climate-documentation` (enum, single, valueDomain → the carbon branch) makes “climate-documented only” expressible in a configuration. **(3) Digital Product Passport** — new `printing/standards/regulations/` branch with a DPP reference term as the regulatory anchor (EU ESPR) for machine-readable sustainability data. **(4) Proof approval** — `printing/management/quality-assurance/proofing/proof-approval` with three states (`proof-submitted`, `changes-requested`, `proof-approved`), giving commerce-protocol extensions (e.g. a ProofApproval capability) stable URIs for the approval loop. All terms `proposed`, six languages. Totals: **791 terms**, dataVersion 2026-07-18.

- `https://ptpge.org/v1/printing/standards/certifications/environmental/carbon`
- `https://ptpge.org/v1/printing/standards/certifications/environmental/carbon/iso-14067`
- `https://ptpge.org/v1/printing/standards/certifications/environmental/carbon/climatecalc`
- `https://ptpge.org/v1/variables/compliance/climate-documentation`
- `https://ptpge.org/v1/printing/standards/regulations/digital-product-passport`
- `https://ptpge.org/v1/printing/management/quality-assurance/proofing/proof-approval`
- `https://ptpge.org/v1/search-index.json`

## 2026-07-16

### Identifiers: ptpge-cfs/1 reference material reconciled to the live variable taxonomy (SD-0040)

The fingerprint *reference material* is brought back in line with the deployed reality. The commercial-cluster prefix in the reference implementation and the SD-0040 spec was still the retired pre-release namespace `variables/commercial/` (with the equally retired `structure/`, `dimensional/`, `color/` and `embellishment/` clusters in the worked example), while the live server, the configurator and the published vocabulary have long agreed on `variables/order/`. **Production behaviour was never wrong** — the staleness was confined to reference artifacts, exactly the pre-`approved` breakage §10 of the spec provides for. Reconciled: `tools/fingerprint.py` (prefix, `KNOWN_ORDERED`, worked example), the spec’s profile table and §9 example, and the SD-0040 decision text. **New reference vectors** `f2e377cbb004c4e6…` (spec) / `ad112a406169f743…` (offer) are registered in the public resolver; the superseded vectors `ab469f126af8cdd7…` / `e18441aacc2f9851…` remain resolvable as historical pages — fingerprints are never retired. A **three-way conformance test** (reference implementation = live server = configurator, plus `KNOWN_ORDERED` ≡ vocabulary `ordered` flags and full resolver-catalogue integrity) now guards this drift class in `tests/`.

- `https://ptpge.org/f/f2e377cbb004c4e628180d877f8b1e008a7055e5d699140ecb8f3bf0a73f5df1`
- `https://ptpge.org/f/ad112a406169f743a1f6d9089b34bdc27ae681e280a689a658d56108a24ab600`
- `https://ptpge.org/f/ab469f126af8cdd710c153fb8a490b44654dc226adcbf0174c5a085e730f8b54`
- `https://ptpge.org/f/e18441aacc2f98515c2377104ab4d6923d1d4062094681428bdab65b6bf936b8`
- `https://ptpge.org/v1/variables/order/quantity`

## 2026-07-13

### Identifiers: Scan a mark (beta) — ptpge.org/scan

A camera PWA that reads a fingerprint QR — and, in beta, the fingerprint mark itself — and resolves the identity on the permanent pages. Nothing leaves the device except the lookup of the fingerprint. Works on desktop and mobile; updates itself.

- `https://ptpge.org/scan/`

## 2026-07-12

### Identifiers: Permanent fingerprint pages: ptpge.org/f/{hash}

Every registered configuration fingerprint now resolves on the neutral PTPGE namespace: `ptpge.org/f/{hash}` answers as HTML for people and JSON for systems (content negotiation), renders the canonical `ptpge-mark/2` mark, and returns an honest 404 for unknown hashes. Fingerprints are permanent and never retired.

- `https://ptpge.org/f/`

## 2026-07-02

### Data: Definition pass across the vocabulary

Roughly 125 terms received refined English and Norwegian definitions and label polish. No URIs changed; no terms were added, moved or deprecated.

- `https://api.ptpge.org/v1/`

## 2026-07-01

### Policy: Public Beta opens — invite-only access to the full Layer 1 surface

As of **1 July 2026** the PTPGE specification runs as an invite-only **Public Beta**. What that means for consumers: the REST API (`api.ptpge.org`) and the MCP server (`mcp.ptpge.org`) are access-controlled — apply for credentials at [register.ptpge.org](https://register.ptpge.org/) (developer, supplier or partner role; applications are reviewed by hand). An **open, unauthenticated mirror** remains available at `internal.ptpge.org` and `open.mcp.ptpge.org` for tools that cannot carry auth. The contract during the Public Beta: the `/v1/` URI scheme is **locked**, term content (labels, definitions, properties) may still evolve, and changes are governed by the published [Deprecation Policy](/v1/deprecation-policy.html). Term data will be released under **CC BY 4.0** at public launch. Preview pages, demos and the registration flow are available in 13 languages; the term corpus itself carries 6 full language sets (en, nb, de, es, ja, zh-Hans) plus a growing Dutch core.

- `https://api.ptpge.org/v1/`
- `https://register.ptpge.org/`
- `https://api.ptpge.org/v1/deprecation-policy`

## 2026-06-26

### Data: Geography aligned to ISO 3166-1, BeNeLux added, and a new checkout/distribution facet (data 2026-06-26)

**Geography → ISO 3166-1.** Every country is now anchored to its ISO country code (alpha-2 + alpha-3) in `properties`, with the codes added to `altLabels` so they are searchable (e.g. `BE`, `NL`, `US`). A new **BeNeLux** sub-region (Belgium, Netherlands — moved in — and Luxembourg) joins Nordic and DACH; European coverage broadened to 60 countries in total, and the United States label dropped its inline “(US)”. **New `distribution` group (Ordering Process).** Two categories: Delivery Methods (standard, express, courier, freight/pallet, pickup, postal) and the full set of Incoterms® 2020 (EXW … DDP, referenced to the ICC — not redefined). **Three new order variables:** `delivery-method`, `incoterm` and `lead-time` — order-level axes that enter the offer fingerprint (like quantity). Note: the Netherlands URI moved under BeNeLux (`…/europe/benelux/netherlands`); the term was `proposed`, pre-GA.

- `https://ptpge.org/v1/ordering/geography/europe/benelux`
- `https://ptpge.org/v1/ordering/distribution`
- `https://ptpge.org/v1/ordering/distribution/incoterms`
- `https://ptpge.org/v1/variables/order/delivery-method`
- `https://ptpge.org/v1/variables/order/incoterm`
- `https://ptpge.org/v1/variables/order/lead-time`

## 2026-06-23

### Structure: Product catalogue overhaul: 50 buyer-facing products, full envelopes, new Setup Models, and a Print + Large-Format scope (data 2026-06-23)

A major build-out of the Ordering Process product catalogue. **Scope (SD-0051):** the catalogue focuses on traditional print — *offset, flexo and digital* — plus *large-format* technology. Pure *merchandise* (mugs, apparel, tote bags, phone cases, drinkware, pens, home & living) and *3-D* products are out of scope; `3d-figures`, `chairs` and `t-shirts` were removed and the trademark `ChromaLuxe` retired (metal print is a substrate/technique). **50 products**, flat under `ordering/products` (SD-0042), each now carrying a real buyer-facing definition (en/nb/de), enriched altLabels, a Setup Model and a full Configuration Envelope (`supports*` / `perSurfaceSupports*`). **Four new Setup Model families** join Flat/Folded/Multi-page: *Structural* (die-cut packaging — boxes, cartons, bags), *Roll* (labels/stickers on reel), *Multi-part* (carbonless/NCR), and *Display System* (wide-format graphic + hardware). Principle: **Setup Model is topology, not technology** — wide-format products that are topologically flat (banners, rigid signs, posters, canvas) stay on Flat Sheet and express their wide-format nature via Technology/Substrate. **Vocabulary:** *Giclée* reclassified from product to inkjet technology; new *Fine Art prints* product; *Wood* substrate split into Solid (edge-glued panel) and Composite (plywood, OSB, particleboard, MDF, fiberboard); *Aluminium* split into Solid Aluminium and Composite Aluminium (ACM/Dibond). **altLabels pass** for prompt/agent resolution: formats (dimension + cross-system aliases — DIN A4, 11x17, Letter/Tabloid/Ledger), standards (Pantone/PMS, ICC, ISO 12647/Fogra/GRACoL/SWOP, FSC/PEFC, JPEG/PNG/PDF/EPS), and management workflow concepts.

- `https://ptpge.org/v1/ordering/products`
- `https://ptpge.org/v1/printing/configurations/setup-models`
- `https://ptpge.org/v1/printing/substrates/board-materials`

## 2026-06-19

### Structure: Completions & Configurations axis cleanup: Surface Finish, Edge, Orientation/Shape, Setup Models, Page Count (data 2026-06-19)

Continuing the axis-separation work (SD-0050), several Completions and Configurations categories that conflated orthogonal axes or duplicated other axes are cleaned up. **Surface Finish** is now populated with both *Varnish* and *Lamination* (laminations moved from `completions/finishing` into `features/surface-finish`); the Surface Finish variable points there directly. Under **Completions**, *Folding* is promoted to a top-level category and the redundant *Finishing* branch is removed (its leaves duplicated Binding / Structural Finishing). A shared edge axis **Fold & Binding Edge** (`Left/Right/Top/Bottom`, picked by the Edge variable) replaces the old per-edge naming — the specific fold/bind type stays on the Folding/Binding axes. Under **Configurations**, the conflated *Orientations & Shapes* is split into two independent axes — **Orientation** (Portrait/Landscape/Square) and a new **Shape** axis (Rectangle/Circle/Ellipse/Rounded Rectangle/Freeform) with its own Shape variable. **Setup Models** is collapsed to three coarse archetypes (Flat Sheet / Folded Sheet / Multi-page) that gate which other axes apply; the 13 fold-setup and the booklet-setup duplicates are removed. **Page Count** moves from the Order to the Configurations cluster (a product-structure axis, not an order quantity; `V:OR§PAGE-COUNT` → `V:CF§PAGE-COUNT`), remaining a numeric literal. **Colour modes:** *CMYKOG* (6-colour) added and *CMYK+OGV* renamed to *CMYKOGV* (both `exactMatch` their colour spaces); the *Metallic*, *Opaque* and *Custom Color* modes are removed. **URI change (Stealth window):** the affected term URIs change (e.g. `configurations/orientations-shapes/*` → `configurations/orientation/*` + new `shape/*`; `completions/folding-binding-placements/*` → `completions/fold-binding-edge/*`); permissible per SD-0023 (all terms `proposed`, no public integrators pinned). Product envelopes and configuration fingerprints that referenced the changed URIs are updated accordingly.

- `https://ptpge.org/v1/printing/configurations`
- `https://ptpge.org/v1/printing/completions`

## 2026-06-18

### Structure: Colour area restructured: colour VALUES split from colour SYSTEMS (data 2026-06-18)

The colour domain is split along a clear boundary (SD-0049): **`features/colors`** now holds only the colour *modes* a buyer selects (Black, White, CMYK, CMYK+OGV, Metallic, Opaque, Custom Color, None, and a new generic **Spot Color**), while **`standards/color-systems`** holds the reference frameworks that define, encode, match or measure colour, in four branches: *Color Spaces* (now incl. CMYKOG, CMYKOGV), *Color Matching Systems* (Pantone + SMS, HKS, RAL, Toyo), a new *Color Profiles* branch (ICC Profiles, Device Profiles), and a new *Vendor Ink Ecosystems* branch (Hexachrome, Touch 7, Riso, Seven-Color, plus Epson UltraChrome, HP IndiChrome, EFI Fiery XF). Thirteen terms were created and nine moved from Features to Standards, with `elementType` changed from `value` to `reference`; `exactMatch` links connect the dual-nature concepts (CMYK mode ↔ CMYK space; CMYK+OGV ↔ CMYKOGV). The **Color/ICC overlap** is resolved: the ICC Profiles *reference* lives under `standards/color-profiles`, while `management/quality-assurance/color-management` keeps the *workflow* (Color Management, Adobe Color Management) and `related`-links to the reference; the duplicate was removed. **URI change (Stealth window):** nine colour terms move from `features/colors/…` to `standards/color-systems/…`; permissible per SD-0023 (all terms still `proposed`, no public integrators pinned). The *Color Mode* and *Color Profile* variable value-domains keep their paths (slimmer Features, richer Standards); configuration fingerprints whose tokens reference these recompute accordingly.

- `https://ptpge.org/v1/printing/features/colors`
- `https://ptpge.org/v1/printing/standards/color-systems`

## 2026-06-17

### Structure: Variables realigned + Products flattened; Print Standards added (data 2026-06-17)

Layer 1 **Variables** (the configurable axes) restructured so each cluster mirrors the Printing Process group its values live in (SD-0048): seven clusters — `V:ST` Compliance, `V:TC` Production, `V:CF` Configuration, `V:FT` Features, `V:SB` Substrate, `V:CP` Finishing, `V:OR` Order. The *Die Cutting* and *Perforation* axes are merged into one multi-select **Structural Finishing** variable; *Fold*→*Folding*, *Fold Direction*→*Edge*. Missing value-domains filled (Binding → `completions/binding`; Structural Finishing → `completions/structural-finishing`). New **Print Standards** category under Standards with nine conformance standards (ISO 12647-2/-7, G7, GRACoL 2013, SWOP, PSO, Japan Color 2011, Fogra39, Fogra51) wired to the *Print Standard* variable. English standardised to **US spelling** as canonical with UK spellings added as `altLabels` (SD-0047). **URI change (Stealth window):** variable URIs and notations change (e.g. `V:DM§FORMAT` → `V:CF§FORMAT`); permissible per SD-0023 because all terms are still `proposed` and no public integrators are pinned. Configuration fingerprints whose tokens reference these variables recompute accordingly. No Printing value URIs changed. **Products flattened (SD-0042):** the `ordering/products/` catalogue is flattened to 38 product classes directly under `products` — the `/configurable/` level and the category buckets (sheets, boards, expo …) are removed, grouping moves to facets. Material entries that duplicated substrate values (boards: acrylic/metal/wood …; rolls: vinyl/foil …) are deleted — a product's material is chosen via the Substrate Type variable. Ordering-mode entries (pre-designed, quote-based) are removed from Layer 1 (they are Layer 2/4 concerns). Product URIs change (`ordering/products/configurable/sheets/brochures` → `ordering/products/brochures`); the UPT crosswalk targets are updated in lockstep and configuration-fingerprint product tokens recompute.

- `https://ptpge.org/v1/variables`
- `https://ptpge.org/v1/printing/standards/print-standards`

## 2026-06-06

### Data: Data version advanced to 2026-06-06 (finalises the Configurable product work)

Maintenance release. The published data version is advanced from `2026-06-05` to `2026-06-06` to match the actual last-modified date of the *Configurable* product terms finalised under the 2026-06-05 entries. The seed product **Brochure** now carries its full **Configuration Envelope** — the `supports*` and `perSurfaceSupports*` predicates the Layer 2 Configurator reads to validate a configuration and emit its `ptpge-cfs/1` fingerprint. Additive maintenance — no term URIs changed in this increment.

- `https://ptpge.org/v1/ordering/products/configurable/sheets/brochures`

## 2026-06-05

### Structure: Product channel renamed: Buy Online → Configurable (O:PR-BUY → O:PR-CFG)

The product channel formerly labelled **Buy Online** is renamed **Configurable** — the products configured and ordered directly online via their Configuration Envelope (Variables), as opposed to *Pre-Designed* (ready-made) and *Quote-Based* (custom RFQ). The name now describes the defining property (these are the product classes that *have* an envelope and a fingerprint) rather than a sales channel. **URI change (Stealth window):** the path segment `ordering/products/buy-online/…` becomes `ordering/products/configurable/…` for ~68 product terms, and the notation prefix `O:PR-BUY` becomes `O:PR-CFG`. Per SD-0023 this is permissible only because all terms are still `proposed` and no public integrators are pinned; it would not be allowed after GA. **Fingerprint impact:** configuration fingerprints whose product token sits under this path change accordingly — the spec § 9 worked example is recomputed (spec `ab469f12…`, offer `e18441aa…`); the reference implementation, MCP server tests and UPT crosswalk targets are all updated in lockstep. No labels, definitions or structural relations of any product term changed.

- `https://ptpge.org/v1/ordering/products/configurable`
- `https://ptpge.org/v1/ordering/products/configurable/sheets/brochures`

### Data: Synonym dimension introduced — altLabels populated on 93 buyer-relevant terms (en + nb)

The `altLabels` field — defined in the schema since v1 but populated on zero terms — receives its first curated content: **93 buyer-relevant terms get alternative labels in English and Norwegian**, focused on how print buyers actually phrase things rather than how the industry names them. Examples: *Full Color / Fullfarge / 4/4* → CMYK; *Kun sort / Black Only* → Black; *Trekkspill / Leporello / Concertina Fold* → Accordion Fold; *Gultonet papir / Cream Paper* → Ivory Paper; *Litt tykt papir* → Medium Paper (150–170 gsm); *Opplag / Eksemplarer / Print Run* → the Quantity variable; *Gramvekt / GSM / Grammage* → the Substrate Weight variable. The Norwegian trade term **fals/falsing** is added across the folding family. Coverage: color layers, foil stamping and varnishes, folding values and Setup Models, A3–A6 formats, paper color shades / surfaces / weight bands, laminations, 22 products (incl. *løpesedler*, *postkort*, *ølunderlag*) and 15 Variables. altLabels flow into `search-index.json` and are searched by the MCP server, whose search was simultaneously upgraded to tokenized, language-agnostic matching (server v0.3.2) — free-text buyer queries in either language now resolve to canonical URIs. **Also in this release:** the eight Paper Weight bands gain machine-readable `properties` (`minWeight`/`maxWeight`/`unit: "gsm"`) and are redefined as **contiguous** ranges (50–79, 80–109, 110–149, 150–179, 180–239, 240–309, 310–449, 450+) so every numeric `substrate-weight` binding from 50 gsm up resolves to exactly one band; and a cross-language label audit against English as lead language corrected 47 labels in 23 terms (envelope dimensions missing in es/zh, CIE ranges missing on paper color shades, stale weight ranges, a copy-paste error on 2A0). No URIs changed.

- `https://ptpge.org/v1/printing/features/colors/cmyk`
- `https://ptpge.org/v1/printing/substrates/sheet-materials/paper/paper-color-shades/ivory-paper`
- `https://ptpge.org/v1/printing/completions/finishing/folding/accordion-fold`
- `https://ptpge.org/v1/variables/commercial/quantity`
- `https://ptpge.org/v1/search-index.json`

## 2026-06-04

### Structure: Part/Surface model + one-product-per-class consolidation (SD-0037, SD-0038)

Two structural decisions land together. **(1) The Part/Surface model (SD-0037).** The spec-unit terminology is unified on **Surface** — an *addressable print face* defined by the Setup Model (Front/Back for flat sheets, Outside/Inside Panels for folded sheets, and grouped faces like Outside Pages for multi-page products). The former "Section" wording is retired across all six languages — it collides with bindery terminology, where a section is a folded signature. Product fields are renamed `perSectionSupports*` → `perSurfaceSupports*`, the variable scope enum becomes `product / part / surface` (with **Part** — cover/body — reserved for compound products; the Setup Model defines the part/surface topology), and `surface-finish` becomes `cardinality: multiple` (an ordered stack of up to two finish layers per surface). **(2) One product per product class (SD-0038).** The 13 pre-composed brochure fold variants are consolidated into a single **Brochure** product (`O:PR§BROCHURE`, same URI as before). Fold topology is now a variable binding — the new `supportsSetupModel` field lists the 13 supported topologies — and panel/page count is carried by the new **page-count** variable (`V:ST§PAGE-COUNT`, numeric; the 22nd Variable). Validity rules (panel counts per topology, multiples of 4 for saddle-stitching) are Layer 2 (Configurator) logic, per the granularity principle. Business Card was already modelled this way; the corpus now follows one consistent pattern: *product identity in Layer 1, configuration via Variables, legality in Layer 2* — exactly the shape an agentic Product Configuration payload (UCP / dev.ucp.print) composes. **Totals:** 708 terms (13 variants archived pre-publication — no tombstones needed), 22 Variables, build clean, schema scope-enum updated.

- `https://ptpge.org/v1/ordering/products/buy-online/sheets/brochures`
- `https://ptpge.org/v1/variables/structure/page-count`
- `https://ptpge.org/v1/variables/embellishment/surface-finish`
- `https://ptpge.org/v1/printing/configurations/setup-models`
- `https://ptpge.org/v1/scheme`
- `https://ptpge.org/v1/terms.jsonld`

## 2026-05-30

### Structure: Variables top concept + axis-typed Notation v3.0 + elementType (SD-0033) — pre-First-Proof release

The pre-launch release for **First Proof** (Open Beta). Three changes land together. **(1) Variables — a third top concept.** `/v1/variables/` joins Printing Process and Ordering Process. It holds the **configurable axes** of a printed product — 8 clusters (dimensional, substrate, color, structure, embellishment, production, compliance, commercial) and **21 Variables** (Format, Color Mode, Fold, Substrate Colour, Substrate Weight, Quantity, Setup Model, …). Each Variable carries machine-readable metadata — `datatype` (enum/numeric), `cardinality`, `unit`, `scope` (product/per-surface) — and a `valueDomain` that references the existing values it draws from. **No values were moved**: Variables is a thin registry overlay, and it is the connective layer (the "bridge") both sides point into — the substrate that makes agentic configuration possible (UCP / dev.ucp.print). Valid combinations and cross-variable rules remain Layer 2 (PTPGE Configurator), not here. **(2) Notation v3.0 — axis-typed.** Every notation now leads with the top-concept axis and a colon: `P:` (Printing), `O:` (Ordering), `V:` (Variables). Delimiter grammar is one-character-one-meaning: `:` = axis boundary, `-` = structural step, `§` = structural/leaf boundary. Examples: `P:CP-FIN-FOLD`, `P:CF§A4`, `O:PR§TRI-FOLD-BROCHURE`, `V:DM§FORMAT`. **The Ordering side now carries notation** (amends SD-0020's printing-only scope); 666 term files were re-notated. Notation is not the API lookup key (URIs are unchanged), so this is non-breaking for URL-based consumers. **(3) elementType — a cross-cutting kind.** A new optional field on leaf elements, orthogonal to the hierarchy, telling consumers how to treat each element: `value` / `variable` / `product` / `reference` / `place` / `context` / `resource`. Set on 539 elements; optionally surfaced as the periodic-table colour category. **Also:** the Fold duplication between Completions (fold operation) and Setup Models (fold topology) was resolved by correcting the intra-scheme `exactMatch` links to `skos:related` — they are related, not identical; no concepts deleted, the product model is intact. **Totals:** 696 terms, build clean, schema (notation regex v3.0 + `elementType` enum + Variables metadata) and the JSON-LD context updated. Migration scripts under `tools/migrate_*` and `tools/generate_variables_*`.

- `https://ptpge.org/v1/variables`
- `https://ptpge.org/v1/variables/dimensional/format`
- `https://ptpge.org/v1/variables/substrate/substrate-colour`
- `https://ptpge.org/v1/variables/commercial/quantity`
- `https://ptpge.org/v1/scheme`
- `https://ptpge.org/v1/terms.jsonld`

## 2026-05-27

### Data: Complete language coverage on all leaf-term files — 100% label + definition coverage across the entire 667-term corpus (SD-0030)

Extends SD-0029 from `_index` files to the entire term corpus. All 542 leaf-term JSONLD files now have **complete label and definition in all 6 supported languages** (en, nb, de, ja, es, zh-Hans), bringing the total PTPGE corpus to **100% language coverage on labels and definitions across all 667 terms** (542 leaf + 125 `_index`). **Translation strategy**: (1) Pass-through (~250 terms) — brand names (HP, Heidelberg, Komori, Adobe, Pantone, Hahnemühle, Lessebo Scandia, etc.), format codes with dimensions (A4, B2+, Envelope C5), ISO standards (ISO 12647, ISO 9001, ANSI), and file format codes (.pdf, .ai, .svg, PDF/X) are identical across all languages — same string for every language as is bransje-standard. (2) Explicit translations (~270 terms) — descriptive terms across 9 groups received dedicated translations using established industry vocabularies: fold patterns (Single Fold, Tri Fold, Z-Fold, Accordion), binding (Saddle Stitching, Perfect Binding, Wire-o), colours (Black, White, Gold Foil, Holographic Foil), countries (Norway, Germany, Japan, etc.), product types (Brochures, Posters, Wine Boxes, Door Hangers), printing processes (Lithography, Flexo, Letterpress, Engraving, Mezzotint), substrates (Cardstock, Vinyl, Glass, Wood, paper weight tiers). (3) Definition supplements (~150 terms) — files with English definitions but missing other language entries received LLM-draft stubs that copy the en source; marked as draft via `langStatus` on parent groups. (4) Definition templates (~120 terms) — files with no definition received group-specific templates: Geography countries get a structural facet description; Products get a Setup-Model-reference template; Knowledge guides/tools/templates get role-specific templates that explicitly cross-link to Layer 1 via skos:related. **Verification:** orphan check clean, build pipeline runs cleanly, 0 incomplete labels and 0 incomplete definitions across the entire corpus. **Known follow-up:** LLM-draft definitions (most ja/es/zh-Hans entries on leaf terms) await human review or dedicated translation pipeline; structural completeness is in place but content quality varies between production-tier (en/nb/de established) and draft-tier (ja/es/zh-Hans LLM-assisted).

- `https://ptpge.org/v1/scheme`
- `https://ptpge.org/v1/terms.jsonld`
- `https://ptpge.org/v1/ordering/geography/europe/norway`
- `https://ptpge.org/v1/ordering/geography/asia/japan`
- `https://ptpge.org/v1/printing/configurations/setup-models/folded-sheet/tri-fold`
- `https://ptpge.org/v1/printing/technologies/printing-technologies/analog/lithography`
- `https://ptpge.org/v1/printing/substrates/sheet-materials/paper/paper-weights/heavy-paper`

### Data: Complete language coverage on all _index files — every group/category/sub-category navigable in all 6 supported languages (SD-0029)

All 125 `_index.jsonld` files across `terms/printing/` and `terms/ordering/` now have **complete label + definition coverage in all 6 supported languages** (en, nb, de, ja, es, zh-Hans). Extends SD-0026 (which covered the 6 top-level ordering Groups) to the entire `_index`-file space. **110 files updated**: ~80 printing-side files received ja/es/zh-Hans labels (definitions were already complete in 6 languages); ~25 ordering-side depth nodes received full label + definition content where they previously had only English labels (Geography subregions, Knowledge categories, Buy Online product family subcategories); and ~5 files with partial 3/6 coverage received supplement ja/es/zh-Hans entries. Per the SD-0026 `langStatus` convention, en/nb/de remain production-tier and ja/es/zh-Hans remain draft-tier. Geographic subregion definitions now reference concrete country codes (ISO 3166-1 alpha-2): Nordic = NO/SE/DK/FI/IS, DACH = DE/AT/CH, North America = US/CA/MX, etc. Buy Online product family subcategories (Boards, Binders, Envelopes, Expo, Fine Art & Photo, Labels & Stickers, etc.) received a programmatic generic definition that names the family and explains its role within the Buy Online procurement channel — to be replaced with specific definitions as each product-family model matures. **No breaking changes** — all additions purely fill in missing fields. **Known follow-up:** child terms (~137 in ordering, several hundred in printing) remain partially translated and are out of scope for SD-0029.

- `https://ptpge.org/v1/ordering/geography/europe/nordic`
- `https://ptpge.org/v1/ordering/geography/europe/dach`
- `https://ptpge.org/v1/ordering/knowledge/guides`
- `https://ptpge.org/v1/ordering/products/buy-online`
- `https://ptpge.org/v1/printing/features/embellishments`
- `https://ptpge.org/v1/printing/configurations/setup-models/folded-sheet`
- `https://ptpge.org/v1/printing/technologies/printing-technologies`

### Structure: Hierarchy review: Setup Models → Printing/Configurations, Layer 2 renamed to Configurator, additive scopeNotes + cross-links (SD-0028)

After a structured review of the v3 hierarchy across 8 dimensions, several refinements land in one batch. **Setup Models migration:** the Setup Models subtree moves from `/v1/ordering/setup-models/` to `/v1/printing/configurations/setup-models/`, joining Formats and Orientations & Shapes as siblings under Configurations. The placement reflects that Setup Models describe production topology (producer-side), not buyer-side procurement. 14 Product Templates updated to reference the new `setupModel` URIs. Old URIs removed (no formal deprecation cycle required since `MATURITY = "stealth"` and no public integrators reference the old paths). **Configurations promotion to top concept (option C) explicitly reserved** with five trigger conditions documented in SD-0028 §10. **Layer 2 renamed:** "PTPGE Configuration" → "PTPGE Configurator" (engine, not output) across dashboard pages and documentation; eliminates name collision with the Layer 1 *Configurations* Group while matching the existing `configurator.ptpge.org` subdomain. **Additive scope-notes and cross-references:** Standards _index gets a multilingual `scopeNote` documenting umbrella semantics (Measurement Systems, Paper Size Standards, Graphic File Formats, Color Systems, Certifications); Products _index documents that narrower terms are procurement channels (Buy Online / Pre-Designed / Quote-Based), not product types; reciprocal `skos:related` + scopeNotes between Color Systems (Standards) and Print Colors (Features) document the intentional split between color vocabularies and applied colors. **Knowledge ↔ Layer 1 cross-links:** 15 Knowledge Guides / Tools / Templates get `skos:related` pointers to the Layer 1 terms they explain (e.g., "Folding Types & Creasing" → `/v1/printing/completions/folding-binding-placements`). **schema.org closeMatch:** 4 Audiences (b2b, b2c, consumer, educational) and 5 Use Cases (educational, event-promotion, informational, instructional, marketing) get `skos:closeMatch` to schema.org URIs to enable interoperability with web/AI systems that recognise schema.org natively. All non-Setup-Models changes are purely additive — no breaking changes for any consumer that already integrated against the API.

- `https://ptpge.org/v1/printing/configurations/setup-models`
- `https://ptpge.org/v1/printing/standards`
- `https://ptpge.org/v1/printing/standards/color-systems`
- `https://ptpge.org/v1/printing/features/colors`
- `https://ptpge.org/v1/ordering/products`
- `https://ptpge.org/v1/ordering/knowledge/guides`
- `https://ptpge.org/v1/ordering/audiences`
- `https://ptpge.org/v1/ordering/use-cases`

### Policy: API Deprecation Policy v0.9 — Beta published as live endpoint (SD-0027)

The PTPGE API now has a published, maturity-tiered Deprecation Policy at `/v1/deprecation-policy` (HTML) and `/v1/deprecation-policy.json` (machine-readable). The policy makes the API contract explicit: which URIs are stable, how breaking changes are signalled, and how long deprecation windows last. **Commitments are calibrated to the current operational maturity** — beta-tier values (e.g., 9-month deprecation window, 12-month v1→v2 sunset, best-effort SLAs) apply now; production-tier values (18-month deprecation, 24-month sunset, 5-day acknowledgement SLA) apply automatically when `MATURITY = "production"`. The policy itself describes the graduation criteria in §10 and lists the current Maintainers in §11. Complementary infrastructure also lands: `docs/VERSIONING.md` (v1→v2 migration playbook), `tools/scaffold_v2.py` (one-way scaffold generator for a future v2 working tree — gated behind `--force`), and `docs/PRE-OPEN-BETA-CHECKLIST.md` (structured review checklist gating the `beta → production` transition). The API root landing page now carries a *⚖ Deprecation Policy* pill linking directly to the policy, and the policy page has its own topbar with *← API home* back-navigation matching the term-page style.

- `https://api.ptpge.org/v1/deprecation-policy`
- `https://api.ptpge.org/v1/deprecation-policy.json`
- `https://api.ptpge.org/v1/version.json`

### Data: Ordering groups gain full multilingual coverage + new langStatus field (SD-0026)

All six `_index.jsonld` files under `/v1/ordering/` now have `definition` populated in all six supported languages (en, nb, de, ja, es, zh-Hans). **27 new definitions added** across the six groups — full set for the three that previously had none (`geography`, `knowledge`, `products`), plus the missing ja/es/zh-Hans entries on the three that already had en/nb/de (`audiences`, `setup-models`, `use-cases`). A new top-level field `langStatus` is introduced on each `_index`: a per-language map declaring quality tier — `"production"` for en/nb/de and `"draft"` for ja/es/zh-Hans (matching the existing asterisk-marked language convention in HTML rendering, but now machine-readable for API consumers). The field is additive; consumers ignoring it see no change. Schema validation is unchanged (top-level `additionalProperties` remains permissive). **Also corrected:** `STATUS.md` previously stated *3 groups* under ordering; the actual structure has *6 groups* (audiences, geography, knowledge, products, setup-models, use-cases) and is now documented as such. **Known follow-up:** `schemas/ptpge-term.schema.json` `group` enum still only lists 3 of the 6 ordering groups — child terms in audiences/setup-models/use-cases will fail validation if added before this is patched.

- `https://ptpge.org/v1/ordering/audiences`
- `https://ptpge.org/v1/ordering/geography`
- `https://ptpge.org/v1/ordering/knowledge`
- `https://ptpge.org/v1/ordering/products`
- `https://ptpge.org/v1/ordering/setup-models`
- `https://ptpge.org/v1/ordering/use-cases`

## 2026-05-20

### Structure: Notation v2.0 — Printing-only scope, § separator, hierarchical-structural / flat-leaf (SD-0020)

The notation system is restructured per **SD-0020**. Three rules: (1) **Printing Process only** — Ordering Process terms (products, audiences, geography) no longer carry notations; they're referenced by URI or label. ~280 OP-* notations removed. (2) **Two separators:** dash (`-`) for structural levels in hierarchical form, silcrow (`§`) for leaf elements in flat form. (3) **Length-by-level for structural:** group 2 chars (`CF`, `CP`, `ST`, `MG`, `TC`, `FT`, `SB`); category 3 chars (`CF-FMT`, `CP-FIN`); sub-category 4 chars (`CF-FMT-ASER`, `CP-FIN-LAMI`); deeper levels add 4-char segments. **Leaves flat:** `CF§A4`, `CP§GLOSS`, `FT§CMYK`, `ST§ISO12647-7`, `SB§SCANDIA-SMOOTH-IVORY` (brand-prefixed). **Collision fixes:** 20 leaf slugs renamed to be globally unique — international envelopes get `env-` prefix (env-b4, env-c5, etc.) to distinguish from paper formats; vendors on multiple equipment lines get category suffix (heidelberg-press vs heidelberg-fin, hp-press vs hp-wf, esko-ae-pf vs esko-ae-wf); Lessebo Scandia colour variants get grade prefix (smooth-ivory, digital-natural); generic words renamed (custom → custom-color/custom-foil, thermal → thermography/thermal-inkjet, corrugated → corrugated-roll/corrugated-sheet). **Total impact:** 595 leaves and groups receive new format notation, ~80 categories/sub-categories receive new hierarchical notation, 20 file renames, 0 orphan references, 0 collisions. Tools added: `tools/check_orphans.py` (URI integrity), `tools/check_notation_collisions.py` (uniqueness), `tools/generate_notations.py` (notation generator with dry-run/apply modes).

- `https://ptpge.org/v1/scheme`
- `https://ptpge.org/v1/context`

### Structure: Product Model v1.0 — Sections-based Templates, full notation prefix migration, brochures consolidation

The Layer 1 Product Model reaches v1.0 with a comprehensive consolidation and naming overhaul, documented in the new standalone specification `PTPGE-Product-Model.md`. **Sections replace surfaces:** `perSurfaceSupports*` predicates are renamed to `perSectionSupports*` to align with the canonical "1 Section = 1 substrate-side = 1 Print Layer Stack" rule established in SD-0019. **Brochures consolidated:** ~138 deeply enumerated brochure leaf concepts (each format × orientation × fold-direction combination as a separate term) are replaced by **13 Brochure Templates**, one per Setup Model — single-fold, tri-fold, z-fold, gate-fold and its open/closed/double-closed variants, accordion-fold, tri-fold-stand, double-parallel-fold, cross-fold, cross-tri-fold, and roll-fold. All format, orientation, and fold-direction variation is now expressed via `supports*` predicates and resolved at Layer 2 (Configurator). **Setup Models expanded:** folded-sheet family grows from 1 pilot variant to **13 variants** covering the full topology space; `single-fold-4-panel` is renamed to `single-fold` to match the corresponding Folding term. **Controlled vocabularies introduced:** `/v1/ordering/use-cases/` (10 terms) and `/v1/ordering/audiences/` (7 terms), referenced from Product Templates via `typicalUse` and `typicalAudience` (now URI references rather than string literals). **Notation prefix migration:** all notations now carry top-concept prefix — `OP-` for Ordering Process, `PP-` for Printing Process — providing globally unique identifiers. Ordering Process top-concept gets notation `OP-O`; Printing Process gets `PP-P`. **Printing Process sub-category normalisation:** 27 sub-categories normalised to the 4-char length convention (e.g., `FD`→`PP-FOLD`, `QU`→`PP-QUAL`, `HG`→`PP-HYGR`). Two critical fixes addressed: `PS` duplicate (paper-suppliers / paper-surfaces) disambiguated to `PP-PASU` and `PP-PASF`; `PP` (printing-presses) renamed to `PP-PRPS` to avoid collision with the new PP- prefix. **Business Cards cleanup:** legacy `standards/color-systems/*` URIs migrated to `features/colors/*`; `features/surface-finishes/*` migrated to `completions/finishing/laminations/*`; technology URIs upgraded to current hierarchy; certification URIs corrected to `/environmental/` subtree; compound color concepts (`cmyk-plus-white`) replaced with atomic Layer-1-correct values (`white`); Business Card notation changes from `BCRD` to `OP-CARD-BUSI` following the 3-part product notation convention. **Total impact:** 480+ notations updated, 138 deep brochure leaves removed, 22 new vocabulary terms added (use-cases + audiences + setup models + brochure templates), zero deprecated URIs (this is pre-launch v1.0 — no breaking-change announcement required, but future releases will follow the standard deprecation path).

- `https://ptpge.org/v1/scheme`
- `https://ptpge.org/v1/context`
- `https://ptpge.org/v1/ordering/setup-models`
- `https://ptpge.org/v1/ordering/setup-models/folded-sheet/single-fold`
- `https://ptpge.org/v1/ordering/use-cases`
- `https://ptpge.org/v1/ordering/audiences`
- `https://ptpge.org/v1/ordering/products/buy-online/sheets/brochures`
- `https://ptpge.org/v1/ordering/products/buy-online/sheets/business-cards`

## 2026-05-19

### Structure: Ordering Process Products: Hybrid Composition model + Setup Composition Grammar (SD-0019)

Ordering Process Products now use a **Hybrid Composition model**: Product Templates carry per-term `supports*` cross-references into Printing Process (instead of duplicating production vocabulary), plus a small set of product-conceptual `typical*` properties. A new **Setup Composition Grammar** describes the structural topology of each printed product via `ptpge:setupModel`, which references one of three setup families: *Flat Sheet* (2 surfaces — Front, Back), *Folded Sheet* (4–12 panels grouped in *outside* / *inside* macro-faces), and *Multi-page* (variable surface count grouped in *cover-outside* / *cover-inside* / *interior*). New URI hierarchy under `/v1/ordering/setup-models/`. New `ptpge:` predicates registered in `/v1/context`: `setupModel`, `surfaceCount`, `setupConfigurable`, `perSurfaceProperties`, `surfaceRoles`, `macroFaces`, `surfaceGroups`; full `supports*` inventory (Format, Orientation, Technology, Substrate, ColorMode, Embellishment, Folding, Binding, Certification, etc.); per-surface variants (`perSurfaceSupportsColorMode`, `perSurfaceSupportsEmbellishment`, etc.). Rule of thumb for the Layer 1 / Layer 2 boundary: per-term declarative constraints (*Brochure supports A4*) live in open Layer 1; cross-term combinatorial rules (*saddle-stitch requires page count divisible by 4*) live in licensed Layer 2. **Pilot scope of this release:** 2 Product Templates migrated to the new model (Business Card under `/v1/ordering/products/buy-online/sheets/business-cards`, and Single Fold A5 Portrait Left leaflet under `/v1/ordering/products/buy-online/sheets/brochures/single-fold/a5/portrait/left`); 2 of 3 Setup Model families published (Flat Sheet, Folded Sheet — Multi-page next); 199 duplicated option-tree nodes pruned (colors/, paper/, quantity/, embellishments/, delivery/ subtrees under Products that duplicated Printing Process concepts). Total term count drops from 932 to 734 as a result. The remaining ~30 leaflet/brochure variant Templates will follow the same pattern in subsequent releases.

- `https://ptpge.org/v1/scheme`
- `https://ptpge.org/v1/context`
- `https://ptpge.org/v1/ordering/setup-models`
- `https://ptpge.org/v1/ordering/setup-models/flat-sheet`
- `https://ptpge.org/v1/ordering/setup-models/folded-sheet/single-fold-4-panel`
- `https://ptpge.org/v1/ordering/products/buy-online/sheets/business-cards`
- `https://ptpge.org/v1/ordering/products/buy-online/sheets/brochures/single-fold/a5/portrait/left`

## 2026-05-18

### Data: Spanish (`es`) and Simplified Chinese (`zh-Hans`) translations added across all 464 Printing Process terms

PTPGE Layer 1 now serves **six languages**: three at production quality (`en`, `nb`, `de` — native-speaker / professional review) plus Japanese, Spanish and Simplified Chinese as LLM-draft pending professional print-domain translator review. Coverage is complete on all 464 Printing Process terms — label, definition, and scopeNote where applicable. **Translation provenance is machine-readable.** The concept scheme at `/v1/scheme` now carries two new fields: `ptpge:translationStatus` (an object mapping each language code to either `"production"` or `"llm-draft"`) and `ptpge:translationProvenance` (detailed metadata about generation method and review status for non-production languages). API consumers that only want professional-reviewed content can filter on `translationStatus == "production"`. The three LLM-draft languages are part of PTPGE's published roadmap toward 14+ languages by end of 2027 via Founding Partner language sponsorship; professional translator review is scheduled for v1.1 (Q3 2026 — Japanese, highest priority because Japan is the global centre of digital production presses: Komori, Konica Minolta, Canon, Ricoh, Fujifilm, Mimaki, Mutoh, Roland DG, Brother, Mitsubishi, Horizon, Duplo), v1.2 (Q4 2026 — Spanish), and v1.3 (Q1 2027 — Simplified Chinese). The Ordering Process tree remains label-only for now and will receive multilingual coverage in a future release.

- `https://ptpge.org/v1/scheme`
- `https://ptpge.org/v1/printing`

### Structure: v3 release: Ordering Process top concept added · Manufacturing renamed to Printing Process

Two structural changes ship together in this release. **First:** the original `Manufacturing` top concept is renamed to `Printing Process` (SD-0013). The new label is more precise (the standard describes the printing process, not generic manufacturing) and aligns vocabulary with how the industry actually talks. **All URIs under `/v1/manufacturing/...` have moved to `/v1/printing/...`** — this is a breaking change, but PTPGE is pre-launch and there are no public clients depending on the old paths yet. **Second:** the `Ordering Process` top concept ships in full (it was previously deferred). Ordering covers the end-user view — Knowledge (20 terms), Geography (38 terms), and Products (409 terms) — and lets the same vocabulary serve both manufacturing and end-customer ordering workflows (the two-role model). Combined, the API now exposes **932 terms** across **2 top concepts**, **10 Groups**, 35 categories, 148 sub-categories, and 737 leaf elements. The scheme.jsonld now lists both top concepts; the term schema's `group` enum is extended with the three Ordering groups; the per-term URI structure is unchanged within each branch.

- `https://ptpge.org/v1/scheme`
- `https://ptpge.org/v1/printing`
- `https://ptpge.org/v1/ordering`

## 2026-05-08

### Branding: Layer 1 renamed: «PTPGE Taxonomy» retired

Layer 1 of PTPGE is no longer called PTPGE Taxonomy. With multilingual labels, structured properties (width / height / unit / aspectRatio / area) and external mappings (exactMatch / closeMatch), "taxonomy" underdescribes what it is; the technical description in API docs and RDF context is "a structured vocabulary". The name chosen on this date was itself replaced on 2 October 2026: PTPGE is a specification. **No URIs change. No JSON-LD structure changes. No notation codes change. No API contract changes.**

- `https://ptpge.org/v1/scheme`
- `https://ptpge.org/v1/manufacturing`

### Data: Japanese (`ja`) language complete across all 464 terms

Japanese `definition` (and `scopeNote` where applicable) is now populated on every term in the Manufacturing branch — scheme, top concept, all 7 group `_index` files, and every leaf element across Standards (68), Management (51), Technologies (98), Configurations (118), Features (16), Substrates (74), and Completions (38). 464 of 464 terms (100%) now carry English (`en`), Norwegian Bokmål (`nb`), German (`de`), and Japanese (`ja`) content. Translations follow established Japanese print-industry terminology (印刷, 製版, 規格, 色空間, 色域, 認証制度, 用紙寸法, 製本, 仕上げ, 折り, 校正, etc.) and use loanwords (デジタル, インクジェット, ラミネート) where these are the established industry term. Strategic intent: Japan is the centre of gravity for the global digital production-press industry (Komori, Konica Minolta, Canon, Ricoh, Fujifilm, Mimaki, Mutoh, Roland DG, Brother, Mitsubishi, Horizon, Duplo) — having JA available removes a frequent adoption barrier for Japanese vendors and buyers.

- `https://ptpge.org/v1/scheme`
- `https://ptpge.org/v1/manufacturing`

### Data: Japanese (`ja`) language added — Standards group (68 terms)

First Japanese batch — Standards group only. (Superseded by full-coverage release the same day.)

- `https://ptpge.org/v1/manufacturing/standards`

## 2026-05-07

### Data: German (`de`) language complete across all 464 terms

German `definition` (and `scopeNote` where applicable) is now populated on every term in the Manufacturing branch — scheme, top concept, all 7 group `_index` files, and every leaf element across Standards (68), Management (51), Technologies (98), Configurations (118), Features (16), Substrates (74), and Completions (38). 464 of 464 terms (100%) now carry English (`en`), Norwegian Bokmål (`nb`), and German (`de`) content. Translations follow standard German print-industry terminology (Bedruckstoff, Klebebindung, Drahtheftung, Wickelfalz, Bogenoffsetdruck, Tiefdruck, Stichtiefdruck, Briefumschlag, Visitenkarte, etc.).

- `https://ptpge.org/v1/scheme`
- `https://ptpge.org/v1/manufacturing`

## 2026-05-06

### Data: Label typos fixed on A1 and BC/JP

Two Format-element labels carried typos that broke programmatic parsing of dimensions: `A1 (594m x 841 mm)` → `A1 (594 x 841 mm)`, and `Business Card Japan 91 x 55 mm)` (missing opening parenthesis) → `Business Card Japan (91 x 55 mm)`. Term URIs unchanged. Properties (width, height, etc.) populated unchanged.

- `https://ptpge.org/v1/manufacturing/configurations/formats/a-series/a1`
- `https://ptpge.org/v1/manufacturing/configurations/formats/business-cards/business-card-japan-91-x-55-mm`

### Schema: Pixel (`px`) added as valid `unit` value

The `unit` field on Format properties now accepts `mm`, `cm`, `in`, or `px`. Pixel-based formats — digital photo sizes, web banners, social-media formats, screen resolutions — are first-class Layer 1 formats alongside paper. Pixel-based `area` is in `px²`; `aspectRatio` is dimensionless and remains comparable across all unit types.

### Schema: Field renamed: `attributes` → `properties`

The element-level descriptive-data field is now called `properties` on every term, in the JSON-LD context (predicate `ptpge:hasProperty`), and in the schema. The previous label `attributes` was overloaded with the editor's UI section header; renaming aligns with Schema.org / RDF / eCl@ss convention. **Breaking change in shape** — clients that read the `attributes` key must switch to `properties`.

## 2026-05-05

### Data: Format properties populated on 101 of 102 leaf elements

Every rectangular Format element in `configurations/formats/` now carries structured `properties`: `width`, `height`, `unit`, `aspectRatio`, `standard`, `area`. A4 receives `{width: 210, height: 297, unit: "mm", aspectRatio: 1.4142, standard: "ISO 216", area: 62370}` and equivalents for all other formats. The single exception is `customized` (X), which intentionally has no fixed dimensions.

- `https://ptpge.org/v1/manufacturing/configurations/formats`

## 2026-05-03

### Data: Initial Manufacturing release — version 2026-05-03

First publicly-tracked release of the PTPGE specification. 464 terms across the seven Manufacturing groups: Standards (68), Management (51), Technologies (98), Configurations (119), Features (16), Substrates (75), Completions (36). 1 top concept, 7 groups, 22 categories, 54 sub-categories, 380 elements. Every term has a permanent URI under `https://ptpge.org/v1/manufacturing/...`. English and Norwegian Bokmål definitions populated. Cross-walks to Wikidata and other vocabularies via `exactMatch` / `closeMatch`.

- `https://ptpge.org/v1/scheme`
- `https://ptpge.org/v1/manufacturing`
