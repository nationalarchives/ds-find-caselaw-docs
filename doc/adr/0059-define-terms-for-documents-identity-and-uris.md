# 59. Define terms for documents, identity and URIs

Date: 2026-12-18

## Status

Proposed

## Context

Several words we use about documents and their identity carry more than one meaning. "Document", "judgment", "URI", "identifier", "version" and "representation" in particular are each used for several different things, both in conversation and across our existing ADRs. For example:

- "Document" can mean a judgment as issued by a court, a record in MarkLogic, or a file such as a `.docx`.
- "Document URI" in our [public API documentation](../openapi/public_api.yml) means a MarkLogic database key such as `d-1f8bcdda-5771-488d-9064-973f9f4b3c36`, which is neither absolute nor, in the web sense, a URI.
- "Representation" was used in a draft data structure ADR to mean a document in a particular file format, and is also used in its web architecture sense of whatever is returned in response to an HTTP request.
- "Version" can mean a MarkLogic DLS version, a new copy of a judgment sent by a court, or an FRBR Expression.

This makes questions about URI design hard to discuss and to decide, because two people can agree on a sentence while meaning different things by it.

This ADR defines these terms so that other ADRs, tickets and conversations can refer to it rather than define terms as they go. It records **no decisions about changing behaviour**. Where a definition describes how something works today, that description is for context only; the ADRs it links to remain the authority.

## Decision

We will use the terms below with the meanings given. Where a term is ambiguous on its own, we will qualify it, as described in [Words which need qualifying](#words-which-need-qualifying).

Where a definition uses another defined term, it is written in _italics_ the first time it appears.

### Documents and the things which describe them

#### Document

The abstract thing issued by a court or tribunal: a judgment, a decision, a press summary, and so on. A document exists independently of Find Case Law, and independently of any file, database record or web page which holds or describes it. A document stays the same document when its text is corrected, when it is re-parsed, or when its _neutral citation number_ changes.

A document corresponds to a _Work_ in the FRBR model.

When we mean something narrower, we will say so: a "MarkLogic document" is a record in the database, and a "file" or _asset_ is a particular set of bytes.

#### Judgment

A type of _document_: the reasoned decision of a court. "Decision" is the equivalent type for tribunals, and a "press summary" is another type of document.

We will not use "judgment" to mean any document. Much of our existing code and data does so for historical reasons (for example `update_locked_judgment.xqy`), and this should not be taken as meaning the code only applies to judgments.

#### Catalogue entry

A record, created and maintained by Find Case Law, which describes a _document_. A catalogue entry is distinct from the document it describes: we control the catalogue entry entirely, but not the document.

A catalogue entry may exist without Find Case Law holding, or being able to provide access to, the document it describes. For example, we might know that a judgment exists but not hold a copy of it.

Today catalogue entries are not stored separately from documents; the closest existing thing is a document's metadata as shown on its page. Catalogue entries will be described more fully in future ADRs.

#### Revision

A distinct copy of a _document_ received by The National Archives, however it arrived. If a court sends a corrected copy of a judgment, that is a new revision of the same document. Revisions usually arrive as _submissions_, but some have come from other routes such as bulk uploads.

#### Submission

A _revision_ which arrived through Transfer Digital Records (TDR), usually sent by a court or tribunal. Every submission is a revision, but not every revision is a submission.

#### Version (MarkLogic)

A stored state of the XML of a _document_ in MarkLogic, created through the MarkLogic Library Services API (DLS) (see [ADR 5][ADR0005] and [ADR 14][ADR0014]). A new MarkLogic version is created by a new _revision_, but also by re-parsing, enrichment or metadata edits which do not involve the court at all.

We will always say "MarkLogic version" or "DLS version" for this, and not use "version" on its own.

MarkLogic versions are a technical implementation detail which we intend to hide from users. If a new MarkLogic version is ever visible to users, it should be only as a different _Manifestation_ identifier. How Manifestation identifiers are allocated is not yet settled.

#### Asset

A file associated with a _document_ which is not its XML in MarkLogic, such as the original `.docx`, a PDF, or an image, usually stored in S3. The S3 key of an asset is based on the _MarkLogic document URI_ (see [ADR 49][ADR0049]).

Some assets, such as a `.docx` or PDF of the whole document, may also be _Manifestations_. Others, such as images, are parts of a Manifestation rather than Manifestations in their own right.

#### Published

A _document_ is published when it is publicly accessible on Find Case Law. Documents which are held but not publicly accessible are unpublished. Publication is a state of our record of the document, not of the document itself.

### The FRBR model

We use the FRBR model as adopted by [Akoma Ntoso](https://docs.oasis-open.org/legaldocml/akn-core/v1.0/akn-core-v1.0-part1-vocabulary.html) (AKN), which describes the same intellectual creation at different levels. In AKN XML these appear as `FRBRWork`, `FRBRExpression` and `FRBRManifestation` in `<meta>/<identification>` (see [ADR 58][ADR0058]).

#### Work

The abstract intellectual creation. In Find Case Law, a Work is a _document_.

#### Expression

A particular realisation of a _Work_, such as its text at a point in time or in a particular language. A Welsh translation of a judgment is a different Expression of the same Work.

How Expressions relate to our _revisions_ and _MarkLogic versions_ is not settled. We will not assume that any one of these maps directly onto Expressions.

#### Manifestation

An _Expression_ embodied in a particular format, for example as AKN XML, PDF or `.docx`. Each Manifestation is itself a resource with its own identifier.

AKN also defines an Item level, being a specific copy of a Manifestation in a specific place. We do not currently use it.

### Resources, representations and resolution

#### Resource

Anything which can be identified by a _URI_. Documents, catalogue entries, Works, Expressions, Manifestations and assets are all resources. A resource is not the same as any web page or file which tells you about it.

#### Representation

What is returned when a _resource_ is requested, in the sense used by HTTP and the [Architecture of the World Wide Web](https://www.w3.org/TR/webarch/#representation): for example the HTML of a page, an XML response, or a PDF download. One resource can have many representations, and one page can be a representation of several resources at once (for example, a page showing both a catalogue entry and the full text of the document it describes).

This is different from a _Manifestation_. A Manifestation is a resource in its own right, with its own identity, whereas a representation is just what was sent in response to one request. We will not use "representation" to mean a format of a document.

#### Resolution

The process of turning an identifier or URL into the _resource_ it identifies, or into a _representation_ of it. Resolution may happen through a database lookup (as with the _identifier framework_), through HTTP redirects, or both.

#### Dereferenceable

A _URI_ is dereferenceable if making an HTTP request to it returns a _representation_ of the resource, or a redirect towards one (such as `303 See Other`). A URI can identify a resource perfectly well without being dereferenceable.

### Identifiers

#### Identifier

A value which, within a given _identifier scheme_, refers to one or more resources, for example `[2024] UKSC 123` within the neutral citation number scheme. An identifier on its own is meaningless without knowing its scheme.

Identifiers are not guaranteed to be unique or permanent, so one identifier may refer to more than one resource (for example, where two documents carry the same NCN). Whether an identifier is unique and permanent depends on whoever issues it.

In the _identifier framework_, "identifier" also means the stored record which holds the value, its schema and its _slug_. Where the difference matters, we will say "identifier record".

#### Identifier scheme

The rules which define what a valid identifier looks like and who issues it, such as neutral citation numbers or FCLIDs. In the _identifier framework_ these are called "schemas" ([ADR 47][ADR0047]), and they also say how to compile an identifier to a _slug_ and whether it can be a _preferred identifier_.

#### External identifier

An _identifier_ issued by someone other than Find Case Law, such as a _neutral citation number_, an ECLI, or a court's case number. We do not control the uniqueness or permanence of external identifiers.

#### Neutral citation number (NCN)

The citation issued by a court for a judgment, such as `[2024] UKSC 123`. An NCN is an _external identifier_. Courts can and do correct or change NCNs after publication, and some documents never have one.

#### Find Case Law Identifier (FCLID)

A short identifier issued by Find Case Law, such as `cw7s3kws` ([ADR 48][ADR0048]). FCLIDs are generated from a sequential number, carry no meaning, and are currently allocated at publication.

Conceptually, an FCLID identifies a _catalogue entry_ rather than the _document_ it describes, since it is allocated and controlled entirely by Find Case Law. This will be set out more fully in a future ADR.

#### Document identifier (`d-` UUID)

A UUIDv4 prefixed with `d-`, such as `d-1f8bcdda-5771-488d-9064-973f9f4b3c36`, allocated to a _document_ at ingestion ([ADR 47][ADR0047]). It is not derived from anything in the document and does not change.

Documents ingested before April 2025 do not have one.

#### Identifier record UUID (`id-` UUID)

A UUIDv4 prefixed with `id-`, such as `id-6d029496-c3d4-4168-a557-d85a2939a06b`, which identifies an _identifier record_ within the _identifier framework_ ([ADR 47][ADR0047]). It identifies the record, not the document.

This is unrelated to the `/id/` path used in some _URIs_.

#### Preferred identifier

The one _identifier_ for each _document_ which Find Case Law chooses to show to users and to use when building _public-facing URLs_. Which scheme it belongs to may vary between documents and may change over time.

#### Identifier framework

The system introduced in [ADR 47][ADR0047] which stores _identifier records_ against each _document_ and maintains an index from _slugs_ to _MarkLogic document URIs_, so that public-facing URLs can be resolved to documents.

### URIs and URLs

#### URI

A Uniform Resource Identifier as defined by [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986): a string which identifies a _resource_. When we write "URI" without qualification, we mean an absolute HTTP(S) URI, such as `https://caselaw.nationalarchives.gov.uk/id/d-1f8bcdda-5771-488d-9064-973f9f4b3c36`.

We will not use "URI" on its own to mean a _MarkLogic document URI_.

#### URL

A _URI_ used to locate and retrieve a _representation_. All of our URIs are HTTP(S) URIs, so in practice every one of them is also a URL; the difference is in what we are using it for. We say "URI" when talking about identity, and "URL" when talking about where people or systems go to get something.

#### MarkLogic document URI

The key under which a _document_'s XML is stored in MarkLogic. For newer documents this is the _document identifier_ (`d-1f8bcdda-…`); for documents ingested before April 2025 it is a path based on the NCN at the time of ingestion (`uksc/2024/123`).

The public API documentation calls this the "Document URI". It is a relative database key rather than an absolute URI, and a legacy value which looks like an NCN must not be treated as one.

#### Persistent resource identifier

A _URI_ which Find Case Law commits will:

- identify exactly one resource,
- never be reassigned to another resource,
- not change when descriptive metadata (such as an NCN or court) changes, and
- not depend on the technology used to store or present the resource.

Being persistent says nothing about whether the URI is readable, hackable or dereferenceable. "Authoritative identifier" is used to mean the same thing.

#### Public-facing URL

A _URL_ intended for people to visit, share and cite, such as `https://caselaw.nationalarchives.gov.uk/uksc/2024/123` or `https://caselaw.nationalarchives.gov.uk/tna.cw7s3kws`. Public-facing URLs are usually built from a _slug_, and are designed to be readable and, where possible, hackable.

A public-facing URL is not necessarily a _persistent resource identifier_, and several public-facing URLs may resolve to the same resource.

#### Canonical URL

The one URL, among several which return the same _representation_, that we tell search engines and other consumers to treat as the preferred one (for example with `<link rel="canonical">`). It is a statement about representations, not about identity.

#### Slug

The path compiled from an _identifier_ by its _identifier scheme_, which forms the path of a _public-facing URL_ when appended to `https://caselaw.nationalarchives.gov.uk/`. For example, the NCN `[2024] UKSC 123` compiles to `uksc/2024/123`, and the FCLID `cw7s3kws` compiles to `tna.cw7s3kws`.

#### Hackable URL

A URL which a person can predict or edit to find related resources, for example removing the number from `/uksc/2024/123` to get `/uksc/2024`, a list of all UKSC judgments in 2024.

#### AKN naming convention

The URI pattern defined by Akoma Ntoso for identifying Works, Expressions and Manifestations, such as `/akn/gb/judgment/…`. It is separate from AKN as an XML markup standard: a document can be marked up in AKN without using the AKN naming convention, and vice versa.

### Words which need qualifying

These words are each used to mean several different things. When the difference matters, we will use the term for the thing we actually mean.

| Word           | Things it is used to mean                                                                          |
| -------------- | -------------------------------------------------------------------------------------------------- |
| document       | the abstract _document_; its _catalogue entry_; a MarkLogic document (database record); an _asset_ |
| judgment       | a _judgment_ (one type of document); any _document_                                                |
| URI            | an absolute web _URI_; a _MarkLogic document URI_ (a database key); a _public-facing URL_          |
| identifier     | an _identifier_ (a value within a scheme); an identifier record in the _identifier framework_      |
| ID / id        | a _document identifier_ (`d-`); an _identifier record UUID_ (`id-`); the `/id/` path in a URI      |
| version        | a _revision_; a _MarkLogic version_; an _Expression_                                               |
| representation | a _representation_ (what HTTP returns); a _Manifestation_ (a format of an Expression)              |

"Canonical" also needs care. A _canonical URL_ is the preferred URL for search engines, and says nothing about identity. When we mean the URI which permanently identifies a resource, we will say _persistent resource identifier_.

## Consequences

- Other ADRs, starting with those on URIs for documents and catalogue entries, can link to these definitions instead of defining terms themselves.
- Discussions about identity and URIs have a shared vocabulary, which should make disagreements about substance easier to see.
- Some existing ADRs, documentation and code use these words in other senses. They have not been changed, and should be read in the sense their authors intended. In particular, the "Document URI" in our public API documentation is what this ADR calls a _MarkLogic document URI_.
- When a later ADR changes what one of these terms refers to (for example, what an FCLID identifies), it should update this ADR rather than redefine the term locally.
- Any internal team glossary should link to this ADR for these terms rather than giving them separate definitions.

[ADR0005]: 0005-use-the-marklogic-library-services-api-for-document-versioning.md "Use the MarkLogic Library Services API for document versioning"
[ADR0014]: 0014-versioning-of-documents.md "Versioning of documents"
[ADR0047]: 0047-uncouple-document-uris-and-ncns.md "Uncouple document URIs and NCNs"
[ADR0048]: 0048-assign-fcl-specific-ids-to-documents-at-publication-time.md "Assign FCL-specific IDs to documents at publication time"
[ADR0049]: 0049-confirm-document-uris-identifiers-atom-s3.md "Confirm Document URIs, Identifiers, Atom Feed IDs, FRBR Model and S3 Asset Key Structure"
[ADR0058]: 0058-synthesise-frbr-identification-block-in-the-api-client.md "Synthesise FRBR identification block in the API client"
