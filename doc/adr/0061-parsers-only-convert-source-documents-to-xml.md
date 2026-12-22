# 61. Parsers only convert source documents to XML

Date: 2026-12-08

## Status

Proposed

## Context

This ADR uses the terms defined in ADR 59, such as _document_, _Expression_, _submission_ and _document
identifier_. Where it relies on ADR 59 or ADR 60, which are still proposed, it says so.

Find Case Law presents judgments in two kinds of format:

- **machine-friendly**: LegalDocML (Akoma Ntoso), with the structure marked up and information such as the
  court, date, parties, judges and citations extracted, so people and systems can reuse it
- **human-friendly**: HTML on the public and editor sites. When a page is requested, the API client renders it
  from the stored LegalDocML with XSLT, which turns each `<ref>` into a link. The parser also writes Word's
  formatting into the LegalDocML as CSS (a `<presentation>` stylesheet, and `class` and `style` attributes),
  which the XSLT copies into the HTML. So the HTML can only show what the LegalDocML holds

How the document looked is also served directly: we publish the original DOCX and a PDF made from it.

Both formats depend on the same thing: **reliably marking up the document and extracting information from
it.** A header boundary in the wrong place, a level that isn't recognised, or a court that is misread is
wrong in the LegalDocML and in the HTML. That is the main driver for this decision. There are others:

- markup and extraction today are built on hand-written rules, mostly regular expressions and pattern lists,
  which have reached their limits
- we need to support documents in Welsh as well as English
- documents arrive in more than one format, and only Word documents can be parsed today
- fixes should be possible without risking documents that are already right, and should reach existing
  documents without depending on reparse, which is currently broken
- metadata precedence should be decided in one place

### Today

Almost all markup and extraction happens inside the parser (`tna-judgments-parser`), which was built to take
a Word document and produce a finished LegalDocML judgment. Every other format gets a stub with metadata but
no body (ADR 50). The same repository holds the legislation and Lawmaker pipelines, which share its
Word-reading code but interpret bills and statutory instruments their own way.

The parser is responsible for:

- **converting Word to XML**: paragraphs, runs, styles, numbering, tables, footnotes and images
- **deciding the document type**: judgment, press summary, and which court's rules to apply
- **deciding the structure**: header and body, levels, decisions and annexes, including treating typed text as
  paragraph numbers
- **extracting metadata**: neutral citation, court, date, parties, judges, lawyers and case numbers
- **deriving metadata**: the document's title (which the parser calls its name) and a URI path from the
  neutral citation
- **resolving external metadata**: deciding when values passed in with the request (TDR metadata or backlog
  spreadsheet values) win over what it found
- **applying overrides on reparse**: the API client sends the document type and the current resolved name,
  court, date, neutral citation and URI, which can include editors' corrections. The parser uses the court to
  choose its rules, and the values sent replace what it finds
- **marking up entities**: `party`, `judge`, `docDate`, `neutralCitation` and similar
- **linking citations**: `<ref uk:origin="parser">` for neutral citations and "on appeal from" references

Only the first depends on the input format. The rest are about judgments, but are written against a
Word-shaped model, mostly with English title strings, regular expressions and court-name patterns.

The other responsibilities are spread across:

- **The [enrichment engine](https://github.com/nationalarchives/ds-caselaw-data-enrichment-service)**
  (ADR 10, ADR 12), which links case law citations (putting malformed ones into canonical form), links
  legislation by title, expands abbreviations, resolves indirect references such as "the 1998 Act", and links
  provisions such as "section 6". Each run strips every existing `<ref>`, whoever added it, and stamps the
  document with the engine version. It checks the document out while it works, so editors can't save. It is
  rule-based, old, hard to change, and only runs after publication or on request. Its vCite integration has
  been off for years.
- **Editors**, who check and correct metadata, and decide when a document is published, enriched or
  reparsed. The Editor UI saves corrections through the API client, and many also rewrite the XML: a neutral
  citation goes into an identifier and `uk:cite`, a court into the court and jurisdiction, and a date into an
  `editor` claim and the FRBR dates. A title is only an `editor` claim.
- **The API client's claims model**, which resolves metadata. Each value for a field is a claim in the
  document's MarkLogic properties, with a source of `document`, `external` or `editor`. The highest-precedence
  claim that hasn't been rejected wins: editor beats external, which beats document. Since ADR 58, every save
  also rebuilds the LegalDocML identification block from the resolved claims, and reads the date claim back
  from the parser's `<docDate>` elements.
- **The ingester**, which stores each document with its original file, TRE package, parser log and images.
- **The backlog importer** (in the parser repository), which brings in historic tribunal documents in batches.
  It validates and cleans each batch's metadata spreadsheet, matches rows to files, builds the title and URI
  path, records every value as an `external` claim, and tracks each document so failures can be re-run and
  nothing is sent twice. Categories, headnote summaries and web archive links only come from the spreadsheet.

```mermaid
---
config:
  layout: elk
---
flowchart LR
    subgraph PARSER["Parser (in TRE), Word only"]
        direction TB
        P1["📄 Convert Word to XML"]
        P2["🧠 Decide document type"]
        P3["🧠 Decide structure<br/>header, body, levels, annexes"]
        P4["🧠 Extract metadata<br/>cite, court, date, parties, judges"]
        P5["🧠 Derive name and URI path"]
        P6["🧠 Resolve external metadata<br/>passed in with the request"]
        P9["🧠 Apply reparse overrides"]
        P7["🔗 Mark up entities<br/>party, judge, date"]
        P8["🔗 Link neutral citations"]
        P1 ~~~ P2 ~~~ P3 ~~~ P4 ~~~ P5 ~~~ P6 ~~~ P9 ~~~ P7 ~~~ P8
    end
    STUB["Any other format:<br/>stub document, no body"]
    ING["Ingester<br/>stores document and assets"]
    subgraph EDIT["Editors (Editor UI)"]
        direction TB
        D1["Check and correct metadata"]
        D2["Decide when to publish,<br/>enrich or reparse"]
        D1 ~~~ D2
    end
    C1["🧠 API client claims model<br/>editor > external > document"]
    subgraph ENRICH["Enrichment engine (rule-based)"]
        direction TB
        E6["🔗 Strip existing links"]
        E1["🔗 Link case law citations<br/>and correct malformed ones"]
        E2["🔗 Link legislation by title"]
        E3["🔗 Expand abbreviations"]
        E4["🔗 Resolve indirect references<br/>'the 1998 Act'"]
        E5["🔗 Link provisions 'section 6'"]
        E7["🔗 Stamp enrichment date<br/>and engine version"]
        E6 ~~~ E1 ~~~ E2 ~~~ E3 ~~~ E4 ~~~ E5 ~~~ E7
    end
    PRES["👁️ LegalDocML we publish,<br/>and HTML rendered<br/>from it with XSLT"]

    PARSER -- "LegalDocML" --> ING
    STUB --> ING
    ING --> EDIT
    EDIT -- "editor claims" --> C1
    EDIT -- "after publication" --> ENRICH
    ENRICH -- "links" --> PRES
    EDIT -- "publishes" --> PRES

    classDef convert fill:#bbf7d0,stroke:#15803d,color:#000;
    classDef interpret fill:#fecaca,stroke:#b91c1c,color:#000;
    classDef enrich fill:#e9d5ff,stroke:#7e22ce,color:#000;
    classDef other fill:#f3f4f6,stroke:#6b7280,color:#000;
    classDef output fill:#bfdbfe,stroke:#1d4ed8,color:#000;
    class P1 convert;
    class P2,P3,P4,P5,P6,P9,C1 interpret;
    class P7,P8,E1,E2,E3,E4,E5,E6,E7 enrich;
    class D1,D2,ING,STUB other;
    class PRES output;
```

_📄 Green is conversion. 🧠 Red is interpretation. 🔗 Purple is enrichment. 👁️ Blue is what we present. Nearly
everything that decides the quality of the output is hand-written rules, inside one format's parser or an old
enrichment engine._

```mermaid
---
config:
  layout: elk
---
flowchart LR
    P6["🧠 Parser:<br/>resolve external metadata"]
    P9["🧠 Parser:<br/>apply reparse overrides"]
    P8["🔗 Parser:<br/>link neutral citations"]
    P3["🧠 Parser:<br/>decide structure"]
    C1["🧠 Claims model:<br/>resolve metadata"]
    D1["Editors:<br/>correct metadata"]
    E1["🔗 Enrichment engine:<br/>link case law citations"]
    ENR["🔗 Enrichment engine"]
    XML[("👁️ LegalDocML<br/>in MarkLogic")]

    P6 <-. "same job,<br/>different rules" .-> C1
    P8 <-. "same job,<br/>different rules" .-> E1
    C1 -- "reparse sends<br/>resolved values" --> P9
    P9 -- "written into the XML" --> XML
    XML -- "read back as claims" --> C1
    D1 -- "editor claims" --> C1
    D1 -- "also rewrites<br/>citation, court, date" --> XML
    ENR -. "only enriches after<br/>the header boundary" .-> P3
    ENR -. "checks the document out,<br/>so editors can't save" .-> D1

    classDef interpret fill:#fecaca,stroke:#b91c1c,color:#000;
    classDef enrich fill:#e9d5ff,stroke:#7e22ce,color:#000;
    classDef other fill:#f3f4f6,stroke:#6b7280,color:#000;
    classDef output fill:#bfdbfe,stroke:#1d4ed8,color:#000;
    class P6,P9,P3,C1 interpret;
    class P8,E1,ENR enrich;
    class D1 other;
    class XML output;
```

_🧠 Red is interpretation, 🔗 purple is enrichment and 👁️ blue is what we present. Two pairs of components do
the same job with different rules. Metadata goes round a loop on reparse, and editors write to both the claims
and the XML. The enrichment engine depends on the parser's header boundary, and locks editors out while it
runs._

### Problems

1. **Markup and extraction are unreliable, and hard to make reliable.** When a press summary is identified as
   a judgment, or a party name swallows the header, the fix is another heuristic among conversion code. Each
   fix risks documents that were already right, and structure and extraction can't be tested apart from
   reading Word.
2. **Hand-written rules have reached their limits.** Every new court, citation style or layout needs new
   patterns, which interact in ways that are hard to predict, and neither system can use current language
   technology.
3. **We can only handle English.** Welsh documents would need a second set of rules for everything.
4. **We can only mark up one format.** PDFs get a stub with no body, so they have no LegalDocML body or HTML.
5. **Conversion and interpretation are released together.** A change to court detection needs a parser release
   through TRE, and reaches existing documents only by reparse, which is broken and removes all enrichment
   (ADR 17).
6. **Metadata precedence is decided in two places.** The parser decides when external values win (ADR 56), and
   the claims model decides again. On reparse, resolved values go back to the parser, into the XML, and back
   out as claims.
7. **The XML and the claims can disagree.** Editors' corrections are separate writes to the claims and the
   XML, so the two drift apart. The Editor UI already has a tool to repair this, and reparse can break it
   again.
8. **Enrichment is split, and depends on the parser's guesses.** The parser and the enrichment engine both
   link citations, with different rules. The engine only enriches after the parser's `</header>`, so a header
   mistake becomes an enrichment mistake. And it runs after publication, so editors never review links.
9. **Presentation is mixed into the legal document.** Word's styling is published as CSS in the LegalDocML,
   which nobody reusing the XML needs, and the page can only show what survives that round trip.

## Decision

We will separate **reading** a document from **understanding** it, and **understanding** it from
**connecting** it to other data, and build each as a **small, independently deployable service** (ADR 2),
with one responsibility, one contract, its own tests and its own release.

**Ingestion and processing are independent.** Ingestion is reading: each source sends its document to the
parser for its format, and the ingester stores the source XML. Processing is understanding and connecting: it
works from what is stored and writes its results back, through the API client (ADR 3). A document is in Find
Case Law as soon as it is ingested, and processing can run, fail or re-run without going through ingestion
again.

**Processing finishes before editors review a document.** Every service, linking included, runs as soon as a
document is ingested. So everything an editor can override, every claim, derived value, link and other
annotation, is already there when they first look at it. Editors review the finished LegalDocML and HTML,
not an unenriched draft.

We will **replace**, not move, the parts of today's system that understand and connect documents. The
interpretation code for judgments in the parser, and the whole enrichment engine, will be retired.

Today's Word-reading code is **kept, not rewritten**. It works, and holds years of fixes for Word's edge
cases, such as numbering, list restarts, style inheritance, fields and footnotes. It becomes a **shared Word
reader library**, used by the FCL Word parser and by the legislation and Lawmaker pipelines, which keep their
own interpretation and adopt the library at their own pace.

### The services

| Group          | Service                              | Responsible for                                                                                                                                                                                                                                                   | Produces                            |
| -------------- | ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| **Bring in**   | Bulk importer                        | Validating and cleaning a batch's metadata spreadsheet, matching rows to files, sending each file to its parser with its claims, and tracking each document through the batch                                                                                     | `external` claims + source files    |
| **Read**       | Word parser                          | Converting DOCX to source XML, using the shared Word reader library                                                                                                                                                                                               | Source XML                          |
|                | PDF parser                           | Converting PDF to source XML                                                                                                                                                                                                                                      | Source XML                          |
|                | Parsers for other formats, if needed | Converting their format to source XML                                                                                                                                                                                                                             | Source XML                          |
| **Understand** | Segmenter                            | Deciding the document type, its language, and its structure: header, body, levels, paragraph numbers, decisions, annexes                                                                                                                                          | Segmented document + language claim |
|                | Document information extractor       | Finding everything the document states about itself: neutral citation and case numbers; court and jurisdiction; dates, telling them apart (see ADR 58); parties, judges and lawyers; the title, where it states one; and the terms it defines                     | Annotations + `document` claims     |
| **Connect**    | Reference linker                     | Connecting what the extractor found to things outside the document: case law citations to judgments, in canonical form; references to legislation and provisions, including indirect ones, to legislation.gov.uk; and Welsh and English Expressions to each other | Annotations                         |
| **Assemble**   | Assembler                            | Building the LegalDocML, identification block included, and the HTML from one tree. It is the only writer of either                                                                                                                                               | LegalDocML + HTML                   |
|                | Orchestrator                         | Starting processing when a document is ingested, running the services in order, and re-running from any point, including reassembly when claims or annotations change                                                                                             | Events                              |

Existing parts of the system change too:

- **The API client** stays a shared library. It stores claims and annotations, holds the only precedence
  rules, derives values from resolved metadata, and keeps identifier records, such as the neutral citation
  identifier, in step through the identifier framework (ADR 47). **Only processing resolves, derives and
  updates identifier records**, once, just before the assembler runs. Everything else only stores
  assertions: the ingester stores `external` claims, and the Editor UI stores `editor` claims and annotations.
  The Editor UI can resolve with its own copy of the library to preview a correction, but never stores the
  result, so services with different library versions can't produce different stored results. The API
  client no longer writes LegalDocML.
- **The ingester** receives every parser's output, and allocates the document identifier (ADR 47), which is
  the document's identity from then on (ADR 60, proposed).
- **Editors** review a document once processing has finished. They can correct **at least everything they can
  correct today**: adding or rejecting claims for the neutral citation, title, court, jurisdiction, date, case
  numbers, parties, judges, categories, headnote summary and web archive link, and removing a judge found in
  the body, which becomes rejecting an annotation. They can also correct links, as `editor` annotations:
  rejecting a wrong link, changing where it points, or adding a missing one. A correction never edits the
  XML. It triggers processing, which rebuilds the LegalDocML and HTML.
- **The bulk importer** keeps everything the backlog importer does except parsing. Its values become
  `external` claims, never parser overrides, and its PDFs go to the PDF parser instead of becoming stubs.
  Categories, headnote summaries and web archive links stay `external` claims only.

### Extracted, derived and allocated values

**The extractor only extracts.** It records what the document says, with evidence, and may put it in a
standard form, such as a canonical citation. It never constructs a value the document doesn't contain.

**Derived values** follow from resolved metadata by fixed rules, and are recalculated by processing whenever
claims change:

- a title built from the parties, such as "A v B", for a document that doesn't state one
- identifier records, such as the neutral citation identifier, and with them public-facing URLs
- a press summary's link to its judgment, from the judgment's neutral citation

A derived value never beats a claim: a title from the document, a spreadsheet or an editor always wins. A
corrected party name or neutral citation flows through to derived values whatever its source. A corrected
neutral citation changes the identifier record and URL, but never the document identifier (ADR 60,
proposed).

**Allocated values** are never made by processing. The document identifier is allocated at ingestion, FCLIDs
when a catalogue entry is created (ADR 48, ADR 60), and neutral citations by courts.

### Language

Any court or tribunal can send a judgment in Welsh. Its Welsh and English texts arrive separately, in either
order, and nothing says which language a submission is in. So ingestion doesn't depend on language. The
segmenter decides the document's language, as a `document` claim editors can correct, and every later
service handles both Welsh and English documents.

Under ADR 59 (proposed), the two texts are two Expressions of one document, but each is ingested as its own
document. When the second arrives, the linker matches it to the first, and the orchestrator re-runs the linker
on the first so each points to the other. How a match becomes one Work with two Expressions depends on rules
ADR 60 leaves open.

### Claims, annotations and contracts

Processing and editors make two kinds of assertion about a document:

- A **claim** is about the document as a whole, such as its court, date or title. Each field resolves to one
  value, or, for fields such as parties, judges and case numbers, a list of values, each with a stable
  identity.
- An **annotation** is about a span of text, such as "this span is a judge" or "this span cites
  `[2021] EWCA Civ 1308`, which is that judgment". There can be many, each anchored to a block identifier
  and a position.

Both carry a **source**, evidence, and the name and version of whatever made them, and follow the same
precedence: `editor` beats `external`, which beats `document`. The source says where an assertion came from,
not what it is about: a `document` claim was found in the document. Neither is deleted to correct it: an
editor's version wins, or the original is rejected.

**The document can be wrong, but we never change it.** A judgment may misspell a party's name, write a date
oddly, or give a malformed citation. We can't correct the text, but we should correct the metadata. So an
annotation records where the text is, the text **exactly as written**, and **what it refers to**, but not
the value itself:

> span "Jonh Smith", as written → is a party → refers to party 1
>
> party 1's name: `document` claim "Jonh Smith", then `editor` claim "John Smith", which wins

An editor who corrects the name adds an `editor` claim to party 1. The annotation still points at party 1, so
the markup survives and the text is untouched. Correcting and rejecting are different: **correcting** says
the value is wrong but this span really is that party, so the annotation stays. **Rejecting** says it isn't a
party at all, so the annotation goes.

Services never edit each other's output. They share three contracts:

- **Source XML**, produced by every parser (see below).
- **The segmented document**: the source XML arranged into LegalDocML structure, with paragraph numbers
  decided and a stable identifier on every block, which later services use to refer to text.
- **Annotations and claims**, from the extractor and linker.

The assembler builds the LegalDocML and HTML from stored inputs only: the segmented document, the source's
presentation, and the resolved claims, annotations and derived values. It decides how overlapping spans
nest. It always writes the source's text as written, and points each annotated span at its resolved value
using LegalDocML's `refersTo`, so a misspelt name in the text can refer to a correctly spelt one in the
references:

```xml
<party refersTo="#party-1">Jonh Smith</party>
...
<TLCPerson eId="party-1" href="..." showAs="John Smith"/>
```

**Nothing edits LegalDocML or HTML in place**, so neither can drift from the claims. This keeps ADR 58's
principle, that the identification block is built from resolved claims, but moves it to the assembler.

### Source XML

Source XML is one format-neutral schema that every parser produces. It records what is in the source
document and makes no claims about what it means:

- blocks of text in reading order
- presentation: inline formatting, named styles, and direct formatting such as colour, font and size, as
  format-neutral CSS properties
- list numbering as the source presents it, as data, not typed text guessed to be a number
- alignment and indentation, where available
- tables, footnotes, hyperlinks, running headers and footers, and images
- the language the source declares, if any, as a hint only
- provenance: source filename, format, SHA-256, parser name and version (ADR 51)

A Word document has named styles and real numbering, and a PDF has only positioned text and fonts. Other
format-specific detail can be kept as hints, but nothing downstream may depend on a hint only one format
provides.

### Presentation and HTML

Presentation is **set by the court**, so we keep it exactly as the source has it. Editors can't change it, and
no rule normalises it. The original DOCX and its PDF remain the record of how the judgment looked.

**The LegalDocML doesn't carry presentation**: no `<presentation>` stylesheet, and no `class` or `style` taken
from the source. It records structure, meaning, metadata and links.

Presentation is a layer of spans, anchored like annotations and nested with them by the assembler. But it
isn't an assertion: it has no source, evidence or precedence, and isn't resolved by the API client. Parsers
capture it, it passes through processing and editing untouched (the segmenter may read it as a hint), and the
assembler writes it into the HTML only.

The assembler resolves everything into one tree and writes it out twice: as LegalDocML, and as HTML with the
presentation applied. A link or paragraph number can't appear in one and not the other. Where a link crosses
a styled run, the assembler splits the run. The HTML is stored and rebuilt with the LegalDocML, not rendered
on request. Documents that haven't been reprocessed keep today's XSLT rendering until they are.

### How the services must work

The segmenter, extractor and linker must:

- **not depend on hand-written regular expressions or pattern lists** as their main way of working, but on
  current language technology. Each service's technology is a separate decision
- **work in English and Welsh**
- **show their evidence**: every claim and annotation points to the passage it was based on
- **be measured** against a labelled set of real documents, by language and format, before each release, and
  be at least as good as today's output before they replace it
- **be versioned and repeatable**: the same input and version give the same output, and the version is
  recorded on every claim and annotation
- **meet the service's data protection requirements**, because unpublished documents can include restricted
  information

### The services together

```mermaid
---
config:
  layout: elk
---
flowchart LR
    subgraph IN["Sources"]
        direction TB
        TDR["TDR, via TRE"]
        BULK["Bulk importer<br/>batch spreadsheet"]
        UP["Editor UI upload"]
        TDR ~~~ BULK ~~~ UP
    end
    subgraph READ["Read: one parser per format"]
        direction TB
        PW["📄 Word parser"]
        PP["📄 PDF parser"]
        PN["📄 Other formats,<br/>if needed"]
        PW ~~~ PP ~~~ PN
    end
    ING["Ingester"]
    ML[("MarkLogic and<br/>asset storage")]

    IN -- "source document and<br/>external claims" --> READ
    READ -- "source XML and<br/>external claims" --> ING
    ING -- "stores, through<br/>the API client" --> ML

    classDef convert fill:#bbf7d0,stroke:#15803d,color:#000;
    classDef other fill:#f3f4f6,stroke:#6b7280,color:#000;
    class PW,PP,PN convert;
    class ING,ML,TDR,BULK,UP other;
```

_Ingestion. 📄 Green is conversion. Each source sends its document to the parser for its format, and the
ingester stores the result. Only the parsers know about formats._

```mermaid
---
config:
  layout: elk
---
flowchart LR
    SRC[("Stored<br/>source XML")]
    ORC{{"🧩 Orchestrator"}}
    SEG["🧠 Segmenter<br/>type, language, structure,<br/>paragraph numbers"]
    UNDERSTAND["🧠 Document information<br/>extractor<br/>citations, court, dates,<br/>people, title, defined terms"]
    CONNECT["🔗 Reference linker<br/>case law, legislation,<br/>Welsh and English"]
    subgraph API["API client (shared library)"]
        direction TB
        CL["Resolve claims and annotations<br/>editor > external > document"]
        DER["Derive values<br/>title from parties,<br/>identifier records"]
        CL ~~~ DER
    end
    EUI["Editor UI"]
    ASM["🧩 Assembler"]
    OUT[("LegalDocML and HTML<br/>in MarkLogic")]
    PRES["👁️ Published LegalDocML<br/>and HTML"]

    SRC -- "new source XML" --> ORC
    ORC -- "runs each step in order" --> SEG
    SEG -- "segmented<br/>document" --> UNDERSTAND
    UNDERSTAND -- "annotations" --> CONNECT
    CONNECT -- "annotations" --> API
    UNDERSTAND -- "claims and<br/>annotations" --> API
    EUI -- "editor claims<br/>and annotations" --> API
    API -- "resolved claims,<br/>annotations and<br/>derived values" --> ASM
    SEG -- "source's presentation,<br/>untouched" --> ASM
    ASM -- "LegalDocML and HTML,<br/>saved through the API client" --> OUT
    OUT --> PRES

    classDef interpret fill:#fecaca,stroke:#b91c1c,color:#000;
    classDef enrich fill:#e9d5ff,stroke:#7e22ce,color:#000;
    classDef other fill:#f3f4f6,stroke:#6b7280,color:#000;
    classDef output fill:#bfdbfe,stroke:#1d4ed8,color:#000;
    classDef assemble fill:#fde68a,stroke:#b45309,color:#000;
    class SEG,UNDERSTAND interpret;
    class CONNECT enrich;
    class ASM,ORC assemble;
    class CL,DER,EUI,SRC,OUT other;
    class PRES output;
```

_Processing. It starts from what is stored, so ingestion and processing only meet in MarkLogic. 🧠 Red
understands, 🔗 purple connects, 🧩 yellow assembles, and 👁️ blue is what we present. The extractor runs first,
then the linker, which uses the extractor's citation and defined-term annotations instead of finding them
again. Their claims and annotations go to the API client with editors' own; processing resolves them and
derives values, and the assembler builds the output. Only one service finds each kind of thing._

### Responsibilities: today and proposed

| Responsibility                                                                                   | Today                                                                                          | Proposed                                                                                 |
| ------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Convert a source format to XML                                                                   | Parser (Word only)                                                                             | **One parser per format**                                                                |
| Read Word documents                                                                              | Parser, sharing code with the legislation and Lawmaker pipelines                               | Shared Word reader library                                                               |
| Decide document type, structure and paragraph numbers                                            | Parser (rules)                                                                                 | Segmenter                                                                                |
| Decide the document's language                                                                   | No one: everything is treated as English                                                       | Segmenter                                                                                |
| Find the citation, court, dates, parties, judges, lawyers and title                              | Parser (rules)                                                                                 | Document information extractor                                                           |
| Find defined terms and abbreviations                                                             | Enrichment engine (rules)                                                                      | Document information extractor                                                           |
| Link case law, legislation and provisions, including indirect references and canonical citations | Parser **and** enrichment engine (rules)                                                       | Reference linker                                                                         |
| Match the Welsh and English Expressions                                                          | No one                                                                                         | Reference linker                                                                         |
| Build a title from the parties when none is given                                                | Parser and backlog importer, separately                                                        | Processing, as a derived value                                                           |
| Keep identifier records in step with the metadata                                                | Parser and backlog importer build a URI path; the Editor UI records a changed neutral citation | Processing, as derived values, through the identifier framework                          |
| Resolve external metadata against the document                                                   | Parser **and** claims model                                                                    | Claims model, run by processing                                                          |
| Record TDR and spreadsheet metadata                                                              | Parser overrides, and also claims                                                              | `external` claims only                                                                   |
| Produce and change LegalDocML, including the identification block                                | Parser, enrichment engine, API client and Editor UI, editing in place                          | Assembler only, rebuilding from stored inputs                                            |
| Render HTML, with the court's presentation                                                       | API client, with XSLT from the LegalDocML, which holds the presentation                        | Assembler, from the same tree; presentation kept out of the LegalDocML and never changed |
| Remove earlier links before relinking, and lock the document                                     | Enrichment engine                                                                              | No one: a re-run replaces only that service's annotations, and holds no lock             |
| Correct metadata                                                                                 | Editors, as claims and by editing the XML                                                      | Editors, as `editor` claims only                                                         |
| Reject, correct or add a link                                                                    | No one: a fix in the XML is lost on re-enrichment                                              | Editors, as `editor` annotations                                                         |
| Decide what runs when                                                                            | TRE, ingester, Editor UI and enrichment triggers                                               | Each source starts ingestion; the orchestrator runs processing                           |
| Link citations and legislation, relative to editor review                                        | After publication, or when an editor asks, so editors review unlinked documents                | Before review, as part of processing, so editors review every link                       |
| Send each file to the right parser, and track batches                                            | TRE (Word only), backlog importer, Editor UI (PDFs to stubs)                                   | Each source; the bulk importer tracks batches                                            |
| Store document and assets                                                                        | Ingester                                                                                       | Ingester, plus the source XML                                                            |

### A document's lifecycle

```mermaid
flowchart LR
    START(( )) -- "parser and ingester<br/>store source XML" --> ING(["Ingested"])
    ING -- "orchestrator<br/>starts processing" --> PROC(["Processing"])
    PROC -- "every claim, link and<br/>annotation in place" --> READY(["Ready for review"])
    READY -- "editor publishes" --> PUB(["Published"])
    PROC -- "a service fails" --> FAIL(["Failed"])
    FAIL -. "re-run from<br/>the failed service" .-> PROC
    READY -. "editor corrects a<br/>claim or annotation" .-> PROC
    PUB -. "a service changes,<br/>or an editor corrects" .-> PROC
```

A document exists as soon as it is ingested, whichever source it came from: TDR, an editor's upload or the
bulk importer. **TRE's role shrinks to "source document in, source XML out".** Editors only see a document
once processing has finished. A correction, or a change to a service, sends it back through processing,
which rebuilds the LegalDocML and HTML; nothing edits them in place. A failure is a state editors can see,
and processing can be re-run from the service that failed. Dashed arrows go back into processing.

### Reprocessing becomes cheap

Every intermediate result is kept, with the version of the service that made it. When one service changes,
the orchestrator re-runs from that service onwards, and nothing before it.

```mermaid
---
config:
  layout: elk
---
flowchart TB
    CHANGE{"What<br/>changed?"}

    CHANGE -- "A parser (rare)" --> P["Re-ingest,<br/>then process again"]
    CHANGE -- "Segmenter" --> S["Re-run segmenter,<br/>extractor, linker"]
    CHANGE -- "The extractor" --> X["Re-run the extractor,<br/>then the linker"]
    CHANGE -- "The linker, or<br/>its external data" --> L["Re-run the linker"]
    CHANGE -- "An editor's claim<br/>or annotation" --> D["Re-resolve and<br/>re-derive values"]

    P & S & X & L & D --> A["Re-assemble<br/>LegalDocML and HTML"]
    X --> C[("Replace the extractor's<br/>document claims; editor and<br/>external claims untouched")]
```

Only a parser change needs the original file. Editors' corrections are stored claims and annotations, so
reprocessing never loses them.

## Consequences

### Positive

#### Better for our users

- **More accurate judgments.** People reading judgments, and people reusing the data, get fewer misread
  courts, dates and parties, fewer misplaced headers, and more complete links.
- **Links are checked before publication.** Today links are added after editors have reviewed a document.
  Here editors see every link first, and a wrong link they fix stays fixed.
- **More of the collection is usable.** Welsh judgments, and PDFs, including backlog documents, get full
  markup, HTML and links, instead of English-only rules or a stub.
- **Cleaner data to reuse, and a faithful page to read.** The LegalDocML holds structure, metadata and links
  without Word's stylesheet, and the HTML shows the judgment as the court presented it.
- **Improvements reach every document.** A fix is applied across the whole collection from stored results,
  not only to documents published after it.

#### Easier to improve

- **Markup and extraction can be made reliable.** Each stage has its own service, and each kind of
  information its own tests and evaluation. A misidentified press summary is a segmenter problem, a wrong
  court an extractor problem, a missing legislation link a linker problem. Each can be improved and released
  on its own, with the best technology for its job, and re-runs only what follows it.
- **New formats become cheap**, needing only a parser.

#### Consistent data

- **The court's text stays as written, and the metadata is still right.** A mistake in the judgment stays in
  the text, the corrected value is in the metadata, and the markup that connects them survives the
  correction.
- **The XML and the claims can't disagree.** LegalDocML is rebuilt, never edited, and an editor's correction
  reaches it the same way as a new extractor result.
- **Precedence and derived values each have one home.** ADR 56's rules live only in the claims model, and
  everything built from other metadata is a derived value.
- **Every claim and annotation has evidence and a version**, which fits the provenance in ADR 51.

#### Better for editors

- **Editors review the finished document.** Every claim, derived value and link is there before they decide
  whether to override it, so nothing is added after they have checked the document.
- **Editors can fix links, and the fixes last.** A new linker version can't bring a rejected link back, and
  every fix is labelled data for improving the linker.

#### Simpler to run and change

- **We retire two hard-to-maintain systems**, the judgment interpretation in the parser and the enrichment
  engine, while Word reading stays in one library shared with legislation and Lawmaker.
- **TRE is simpler**: FCL can change how documents are understood without a TRE release, and
  `parserInstructions` / `parser-inputs` can be dropped.
- **Ingestion doesn't wait for processing, and we stop relying on reparse.** A document is stored as soon as
  it is parsed, and most changes apply from stored results, without the original file or TRE.

### Negative

#### Getting there

- **This is a tricky migration.** Apart from Word reading, every service is new, and has to match years of
  fixes in today's rules before it can replace them. Along the way:
  - we need a labelled evaluation set covering each court, document type, format and language, which is
    significant ongoing work
  - unreprocessed documents keep today's XSLT rendering, so there are two ways of rendering HTML until every
    document has been reprocessed, and the public UI, Editor UI and search highlighting move to stored HTML
  - the enrichment engine's rules database, version tracking, re-enrichment queue and vCite integration all
    need replacing or retiring
  - the bulk importer must keep its safeguards: validation, tracking, skipping documents already sent, and
    never overwriting an existing document
  - every metadata field must become a claim, including ones the claims model doesn't cover yet, such as the
    neutral citation, and the Editor UI's setters that write into the XML are retired
  - ADR 58 needs a follow-on change: its principle stays, but the assembler builds the identification block,
    and the API client stops reading claims back from the XML, such as the date from `<docDate>`
- **Parts of this ADR depend on proposed ADRs.** Welsh and English Expressions, and identity, follow ADR 59
  and ADR 60. If they change, this ADR must change with them.

#### Running it

- **More moving parts.** Eight or so services replace one parser and one enrichment engine. Each needs
  deploying, monitoring, versioning and support, and ADR 2 warns against splitting where it isn't needed.
- **The contracts are critical.** Source XML, the segmented document, and the claim and annotation formats are
  shared by every service, and must stay compatible across the API client versions in use.
- **More to store.** Every intermediate result is kept, and the HTML depends on them for as long as a document
  is published. A judgment can have hundreds of annotations, which may not suit MarkLogic properties.
- **The Word reader library has three users.** A change for judgments can break legislation or Lawmaker. It
  needs tests across all three pipelines, and pinned versions.

#### New technical problems

- **Assembly is a new problem.** The assembler has to nest overlapping annotations and presentation into valid
  LegalDocML and well-formed HTML, consistently.
- **Annotations must find their span again** when the segmenter changes. An editor's annotation that can't be
  re-anchored must be shown to editors, never dropped.
- **A change to one part of the extractor re-runs all of it**, so it must be repeatable, with an evaluation
  for each kind of information.
- **New kinds of risk.** Language technology can be less predictable and cost more than rules, and needs
  hosting that meets our data protection requirements.
- **PDFs give less information**, with no styles or real numbering, so results will be weaker at first.

#### Editors

- **Editors wait for processing.** A document isn't ready for review until processing has finished, linking
  included, and a correction reaches the XML only after reassembly. Processing must be fast enough not to
  hold up the editorial queue. The Editor UI must show documents that are still processing or failed, and
  show derived values, such as a title built from the parties, as derived.

### Open questions

1. **Technology for each service.** The segmenter, extractor and linker each need a technology choice, in its
   own ADR, covering accuracy across languages, evidence, repeatability, cost, and where it runs.
2. **Orchestration.** A state machine per document (such as AWS Step Functions) or services reacting to
   events, and where intermediate results are stored.
3. **Format of the contracts.** For source XML, a minimal, flat LegalDocML document (which we can validate
   with the schema we have) or our own small schema. We lean towards flat LegalDocML. The annotation format
   also needs choosing.
4. **Welsh documents.** We still need to decide:
   - how two matched Expressions, each with its own document identifier, are recorded as one Work, which
     depends on the Expression identifier rules ADR 60 leaves open
   - how their shared neutral citation URL resolves, since ADR 60 says an ambiguous identifier must not
     silently resolve to one of them
   - how they are presented, including moving between them
   - how to match them when their metadata differs
   - how Welsh legislation references should be linked
5. **Which formatting counts as presentation.** Bold, italic, underline, superscript and subscript can carry
   meaning in judgments, such as emphasis in quoted legislation or footnote markers, and AKN has elements for
   them. Should they also go in the LegalDocML?
6. **Anchoring and storing annotations, and keeping identities stable.** An annotation must survive a
   segmenter change (for example, by keeping the quoted text and its context, as W3C Web Annotation does).
   And when the extractor runs again and finds "Jonh Smith" again, it must attach it to the same party 1, or
   an editor's correction stops applying. That could mean matching on the span and text, or on the
   original value.
7. **The source of the linker's annotations.** They come from matching against outside data, not from the
   document, so they may need their own source between `document` and `external`.
8. **What editors can annotate beyond today's corrections and links.** The minimum is everything editors can
   correct today, plus links. Other markup, such as parties and defined terms in the body, could follow. When
   a later linker version suggests a different link from one an editor rejected, the Editor UI should show it
   without applying it.

## Related

- [ADR 2: Use a microservice architecture](0002-use-a-microservice-architecture.md)
- [ADR 3: Coordinate around a shared database](0003-coordinate-around-a-shared-database.md)
- [ADR 10: Interface with Enrichment](0010-interface-with-enrichment.md)
- [ADR 12: Enriching existing judgments](0012-enriching-existing-judgments.md)
- [ADR 17: Reparsing](0017-reparsing.md)
- [ADR 47: Uncouple document URIs and NCNs](0047-uncouple-document-uris-and-ncns.md)
- [ADR 48: Assign FCL-specific IDs to documents at publication time](0048-assign-fcl-specific-ids-to-documents-at-publication-time.md)
- [ADR 50: Process for uploading standalone PDF documents outside of TDR flow](0050-process-for-uploading-standalone-pdf-documents-outside-of-tdr-flow.md)
- [ADR 51: Capture additional provenance data via parser metadata file](0051-capture-additional-provenance-data-via-parser-metadata-file.md)
- [ADR 56: The role of "External Metadata" in the Backlog Parser](0056-role-of-external-metadata-in-backlog-parser.md)
- [ADR 58: Synthesise FRBR identification block in the API client](0058-synthesise-frbr-identification-block-in-the-api-client.md)
- [ADR 59: Define terms for documents, identity and URIs](0059-define-terms-for-documents-identity-and-uris.md) (proposed)
- [ADR 60: Improve URIs for documents and catalogue entries](0060-improve-uris-for-documents-and-catalogue-entries.md) (proposed)
