# 60. Improve URIs for documents and catalogue entries

Date: 2026-12-12

## Status

Proposed

## Context

This ADR uses the terms defined in [ADR 59][ADR0059], such as _document_, _catalogue entry_, _persistent resource identifier_ and _public-facing URL_.

[ADR 4][ADR0004] established a URL scheme for Find Case Law which sought to meet several requirements, including:

- Uniquely identifying documents.
- Providing human-readable and hackable URLs.
- Providing URLs which closely resemble the way judgments are cited.
- Making use of information contained within documents wherever possible.
- Supporting linked data and interoperability with other legal information services.
- Maintaining consistency with the URI scheme used by legislation.gov.uk.

These remain desirable properties of the service. However, not all of these requirements are compatible with one another when applied to a single identification scheme.

In particular, identifiers derived from descriptive metadata cannot be guaranteed to remain unique and permanent. We have encountered circumstances in which:

- Courts correct or change Neutral Citation Numbers (NCNs) after publication.
- Documents are received without NCNs, or have them assigned retrospectively.
- Multiple documents have conflicting NCNs.
- Court classifications and other descriptive metadata require correction.

Find Case Law does not control the allocation or management of court-issued identifiers, and therefore cannot guarantee their uniqueness or permanence.

[ADR 47][ADR0047] addressed this problem at the storage level by introducing document identifiers (`d-` UUIDs) as MarkLogic document URIs, and the identifier framework, which allows human-readable URLs to be resolved independently of the location of the document.

[ADR 48][ADR0048] introduced Find Case Law Identifiers (FCLIDs), providing short, stable identifiers within a namespace controlled by Find Case Law.

[ADR 49][ADR0049] established that the FRBR Work identifier should use the FCLID and the FRBR Expression identifier should use the MarkLogic document URI.

However, a document and the catalogue entry which describes it are distinct things (see [ADR 59][ADR0059]), and our current identification model does not reflect this. In particular, using an FCLID as a Work identifier means that a document cannot be assigned its authoritative Work identifier until it is published, despite having an established identity within our system from ingestion.

There are also circumstances in which we may want to maintain a catalogue entry without holding or providing access to the document it describes. For example:

- We know that a judgment exists but do not hold a copy of it.
- We know that a judgment is expected to be issued in the future.
- We previously provided access to a judgment but no longer do so.
- We hold metadata about a judgment which we are not permitted to publish in full.

We want to be able to describe these circumstances without requiring the existence of a corresponding document in our collection.

We also want to establish a consistent approach to persistent resource identification which is independent of our public-facing URL scheme, our storage technology and the descriptive metadata associated with our resources.

## Decision

We will distinguish between:

- The identity of a document.
- The identity of a Find Case Law catalogue entry.
- The mechanisms by which these resources are identified and resolved.
- The representations through which these resources are made available to users.

These are separate concerns and need not share a single URL scheme.

### Persistent resource identifiers

The `/id/` namespace will be used for persistent resource identifiers, as defined in [ADR 59][ADR0059].

In addition to the properties given in that definition, identifiers within this namespace will be:

- Independent of changes to publication state.
- Dereferenceable over HTTP, subject to applicable access controls.

The `/id/` namespace is not restricted to resources within the FRBR model.

We will not require identifiers within this namespace to be human-readable, hackable or derived from information contained within the resources they identify. These are useful properties of public-facing URLs, but not of persistent resource identifiers.

### Document identifiers

The document identifier (`d-` UUID) allocated at ingestion time will identify the document independently of its publication state, descriptive metadata or storage location.

We will use this identifier to construct the authoritative FRBR Work URI, for example:

`https://caselaw.nationalarchives.gov.uk/id/d-1f8bcdda-5771-488d-9064-973f9f4b3c36`

Although these identifiers are currently used as MarkLogic document URIs, they will be treated as identifiers belonging to Find Case Law rather than to MarkLogic. Any future migration of storage technology must preserve them.

A document's identity will not change as a consequence of:

- Changes to its NCN or other descriptive metadata.
- Publication, withdrawal or republication.
- The creation of new Expressions or Manifestations.
- Changes to the technology used to store or present it.

Documents will have an identity from ingestion, regardless of whether they are subsequently published.

### Catalogue entry identifiers

The FCLID will identify an entry in the Find Case Law catalogue, rather than the document described by that entry.

The authoritative identifier for a catalogue entry will take the form `/id/fcl-{fclid}`, for example:

`https://caselaw.nationalarchives.gov.uk/id/fcl-cw7s3kws`

The existing short URL will provide a human-facing means of accessing that catalogue entry:

`https://caselaw.nationalarchives.gov.uk/fcl.cw7s3kws`

We will continue to allocate FCLIDs at the point at which a public catalogue entry is created. Currently this coincides with publication of a document, but these need not remain the same operation.

A catalogue entry may exist without Find Case Law holding or providing access to the document it describes.

Where a catalogue entry describes a document which we subsequently acquire, we will associate that document with the existing catalogue entry rather than allocate a new FCLID.

Similarly, withdrawing access to a document will not inherently require the removal of its catalogue entry.

Whether a catalogue entry should remain publicly accessible following withdrawal will be subject to the relevant editorial and legal requirements.

### Representations of catalogue entries

The distinction between a document and its catalogue entry is a distinction in our information model, not necessarily in how those resources are presented to users.

A representation of a catalogue entry may include a representation of the document it describes, including its full text, alongside metadata and links to other available representations.

Where we hold a document and are able to provide access to it, we expect this to remain the normal behaviour of the service. Where we do not hold the document, or cannot provide access to it, the catalogue entry may instead be presented using the information available to us.

This decision does not require the introduction of separate catalogue and document pages, nor does it require users to navigate through a catalogue entry before accessing a document.

However, a catalogue entry may have multiple representations, including representations which incorporate the content of the document it describes and representations which contain only catalogue metadata.

These representations may be made available through distinct public-facing URLs to support different user needs, including automated discovery and indexing.

For example, we may provide catalogue-only representations through URLs such as:

- `/catalogue/fcl.cw7s3kws`
- `/catalogue/uksc/2026/123`

These are illustrative examples. The precise URL scheme for catalogue-only representations is outside the scope of this decision.

The availability of multiple representations of a catalogue entry does not require the allocation of additional catalogue entry identifiers.

Where the document itself is unavailable, there may be no meaningful distinction between the catalogue-only representation and the representation ordinarily used to provide access to the document.

Decisions about search engine indexing, canonical URLs and the discoverability of these representations will be made separately from decisions about resource identity.

### FRBR identifiers

We will use the `/id/` namespace to identify Works, Expressions and Manifestations.

The Work identifier will be based on the document's `d-` UUID. Expressions and Manifestations will have their own persistent identifiers, associated with the relevant Work.

The precise structure and allocation rules for Expression and Manifestation identifiers will be determined separately, taking into account our existing document versioning model.

FCLIDs will not be used as FRBR identifiers, including as alternative identifiers for a Work, Expression or Manifestation, since they identify a different entity.

It will be possible to construct the FRBR identification metadata for a document before publication and without allocating an FCLID.

### Catalogue metadata

The [W3C Data Catalog Vocabulary (DCAT)](https://www.w3.org/TR/vocab-dcat-3/) provides a mechanism for distinguishing between a catalogue entry and the resource it describes.

We will use the `dcat:CatalogRecord` class to represent catalogue entries, with `foaf:primaryTopic` identifying the resource described by the entry where that resource has been established.

For example, expressed in Turtle:

```turtle
@prefix dcat: <http://www.w3.org/ns/dcat#> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .

<https://caselaw.nationalarchives.gov.uk/id/fcl-cw7s3kws>
    a dcat:CatalogRecord ;
    foaf:primaryTopic
        <https://caselaw.nationalarchives.gov.uk/id/d-1f8bcdda-5771-488d-9064-973f9f4b3c36> .
```

This relationship is distinct from an assertion of equivalence. We will not use `owl:sameAs` to relate a catalogue entry to the document it describes.

Where appropriate, we may include a reference to the catalogue entry within our AKN XML using additional metadata outside the FRBR identification structure.

The precise representation of this metadata within our AKN XML will be determined during implementation.

A document must not require the existence of a catalogue entry in order for its XML to be valid.

### Public-facing URLs

We will retain the existing public-facing URL scheme established in ADR 4 and supported by the identifier framework introduced in ADR 47.

We are not rejecting the use of human-readable, hackable or citation-derived URLs. We are rejecting their use as authoritative persistent resource identifiers.

Users will continue to be able to access, share and cite judgments using familiar URLs, such as:

`https://caselaw.nationalarchives.gov.uk/uksc/2026/123`

Users will also continue to be able to access and cite judgments using short FCLID-based URLs:

`https://caselaw.nationalarchives.gov.uk/fcl.cw7s3kws`

Although an FCLID identifies a catalogue entry rather than the document itself, this does not diminish its usefulness as a means of accessing or citing the document described by that entry.

There is no requirement for a URL used to cite or access a resource to also be its authoritative identifier within our data model.

The benefits of the original URL scheme can therefore be retained without compromising the permanence or uniqueness of resource identifiers.

The different URL schemes will have distinct purposes:

| URL               | Purpose                                                                                            |
| ----------------- | -------------------------------------------------------------------------------------------------- |
| `/id/d-{uuid}`    | Authoritative identifier for a document at the Work level                                          |
| `/id/fcl-{fclid}` | Authoritative identifier for a catalogue entry                                                     |
| `/fcl.{fclid}`    | Short, human-facing URL for a catalogue entry and, where available, the document it describes      |
| `/uksc/2026/123`  | Access to a catalogue entry via a court-issued NCN                                                 |
| `/akn/...`        | Resolution of a Work, Expression or Manifestation using the AKN naming convention, where supported |

The existing identifier framework will continue to support resolution of URLs derived from external identifiers.

We will retain historical URL mappings where possible. Where an external identifier is ambiguous, we must not silently resolve it to an arbitrary document or catalogue entry.

### Resolution of external identifiers

URLs derived from court-issued identifiers will resolve against the Find Case Law catalogue, rather than directly against our document holdings.

This will allow such URLs to remain useful even where we do not hold or cannot provide access to the document they describe.

For example, if we know that a judgment with a particular NCN exists but do not hold a copy of it, the NCN-derived URL may still resolve to the corresponding catalogue entry.

URLs constructed in accordance with the AKN naming convention will resolve against the resources identified within our FRBR model, at the appropriate Work, Expression or Manifestation level.

These resolution mechanisms have distinct semantic purposes:

- NCN-derived URLs provide a means of discovering catalogue entries using external identifiers.
- AKN-derived URLs provide a means of resolving resources within the FRBR model using a standardised naming convention.
- Authoritative `/id/` URIs identify specific resources independently of the metadata used to describe them.

Resolution through external identification schemes is dependent upon the availability, accuracy and uniqueness of the descriptive metadata used to construct their identifiers.

Neither mechanism replaces the authoritative persistent identifiers allocated within the `/id/` namespace.

These distinctions describe logical resolution and do not require requests to pass through intermediate HTTP redirects.

### HTTP resolution

Our persistent identifiers will be dereferenceable over HTTP, subject to applicable access controls.

Where a URI identifies a resource rather than its representation, we will use appropriate HTTP semantics, such as `303 See Other`, to direct consumers to a representation or description of that resource.

For example, a request to:

`https://caselaw.nationalarchives.gov.uk/id/fcl-cw7s3kws`

may return a `303 See Other` response directing the consumer to:

`https://caselaw.nationalarchives.gov.uk/fcl.cw7s3kws`

The resulting page may include both the catalogue entry and a representation of the document it describes.

Resolution of a Work identifier, whether through its authoritative `/id/` URI or an alternative identifier such as an AKN URI, may direct a consumer to a representation of a catalogue entry which incorporates a representation of that Work.

Resolution of Expression and Manifestation identifiers must respect the specific resource identified, including any applicable version, language or format.

For example, resolution of an identifier for a particular Expression must not silently return a different Expression simply because it is the one currently presented by the catalogue entry.

The authoritative Work URI and the authoritative catalogue entry URI may therefore resolve to the same human-facing page without implying that the Work and the catalogue entry are the same resource.

Similarly, a catalogue entry may have multiple representations, and the selection of a particular representation may depend upon the URL requested, content negotiation or the availability of the document.

The existence of a document identifier does not imply that the document is publicly accessible. Resolution of identifiers must not disclose the existence of unpublished or otherwise restricted documents to unauthorised consumers where that information is not itself authorised for publication.

A catalogue entry may resolve to a page describing a document without providing access to its content.

The URLs used to present resources to users may evolve independently of their authoritative identifiers.

### AKN naming convention

We will continue to use the FRBR identification model provided by Akoma Ntoso, but will not use the AKN naming convention as our authoritative identification scheme.

Where sufficient metadata exists, we may construct identifiers in accordance with the AKN naming convention and support resolution of these within the `/akn/` namespace.

These identifiers will be associated with the corresponding FRBR resources rather than with the catalogue entries describing them.

This will allow us to support interoperability with systems using the AKN naming convention without making the identity of our documents dependent upon descriptive metadata.

Similarly, we may support other external identification schemes, such as ECLI, without requiring changes to our authoritative identifiers.

We will separately assess whether our identification scheme satisfies the requirements of a Functionally Equivalent Naming Convention (FENC).

### Migration

This decision represents a breaking change to the FRBR identifiers exposed in our XML.

We will replace the existing identification scheme rather than maintain multiple competing authoritative identification models.

Existing `d-` UUIDs and FCLIDs will be retained. Documents which predate the introduction of UUID-based document identifiers will need to be allocated permanent document identifiers where they do not already have them.

We will retain existing public-facing URLs. Where historical identifiers are ambiguous, we will need to determine appropriate resolution behaviour.

We will communicate the changes to external consumers and, where possible, provide mappings between legacy FRBR identifiers and their replacements.

This decision does not require a change to the existing Atom feed IDs or S3 asset key structure.

## Consequences

- Documents will have a consistent identity throughout their lifecycle, independently of publication.
- Catalogue entries and documents will be independently identifiable resources.
- FCLIDs will identify entities whose creation and maintenance are entirely within our control.
- We will be able to maintain catalogue entries for documents which we do not hold or cannot provide access to.
- Publication of a catalogue entry and publication of the document it describes can become separate operations.
- Dates and other metadata relating to the catalogue entry can be distinguished from those relating to the document itself.
- Changes to NCNs and other descriptive metadata will not affect authoritative document or catalogue entry identifiers.
- Users will continue to be able to access, share and cite judgments using existing public-facing URLs.
- We will retain the readability, predictability and hackability of our existing public-facing URL scheme.
- Authoritative resource identifiers will not themselves be human-readable or hackable. This is not considered a problem, since users will continue to have access to URLs which have these properties.
- NCN-derived URLs will remain useful for discovering documents even where we do not hold them.
- AKN-derived URLs will resolve at the appropriate level of the FRBR model rather than identifying catalogue entries.
- The separation of document and catalogue entry identities does not require changes to the existing user journey or the presentation of judgments on the website.
- A single page may continue to present both a catalogue entry and the full text of the document it describes.
- We will be able to provide catalogue-only representations to support resource discovery and indexing without introducing additional resource identities.
- Multiple resolution mechanisms may share the same presentation endpoints.
- Our resource identifiers can be preserved across changes to storage and presentation technologies.
- We can support additional naming conventions without changing our authoritative identifiers.
- We will need to establish the lifecycle and allocation rules for FRBR Expression and Manifestation identifiers.
- We will need to ensure that document UUIDs remain associated with the same Work throughout its lifecycle.
- We will need to consider the storage and management of catalogue entries independently of documents.
- Existing consumers of our XML will need to accommodate the new FRBR identifiers.
- We will need to document the different URL schemes, the resources they identify and the persistence guarantees associated with them.

This decision does not require us to immediately implement catalogue entries for documents which we do not hold, catalogue-only representations or AKN naming convention resolution, but establishes an identification model which will allow us to do so in the future.

## Supersedes

This supersedes the FRBR identification decisions in [ADR 49][ADR0049], since FCLIDs will now identify catalogue entries rather than Works, and document UUIDs will form the basis of Work identifiers rather than Expression identifiers.

The decisions in ADR 49 relating to Atom feed IDs and S3 asset keys remain unaffected.

This extends [ADR 48][ADR0048] by explicitly defining the entity identified by an FCLID and establishing its authoritative URI within the `/id/` namespace.

This builds on [ADR 47][ADR0047], retaining the separation of document URIs from NCNs and the use of the identifier framework to support public-facing URLs.

Although [ADR 4][ADR0004] has already been superseded by ADR 47, the public-facing URL conventions it established will continue to be supported. Its objectives relating to human readability, hackability and citation remain relevant to our public-facing URLs, but will not be requirements of our authoritative resource identifiers.

[ADR0004]: 0004-adopt-a-standardised-url-scheme.md "Adopt a standardised URL scheme"
[ADR0047]: 0047-uncouple-document-uris-and-ncns.md "Uncouple document URIs and NCNs"
[ADR0048]: 0048-assign-fcl-specific-ids-to-documents-at-publication-time.md "Assign FCL-specific IDs to documents at publication time"
[ADR0049]: 0049-confirm-document-uris-identifiers-atom-s3.md "Confirm Document URIs, Identifiers, Atom Feed IDs, FRBR Model and S3 Asset Key Structure"
[ADR0059]: 0059-define-terms-for-documents-identity-and-uris.md "Define terms for documents, identity and URIs"
