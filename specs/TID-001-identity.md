# TID-001: TerraID Identity Model

**Status:** Draft
**Version:** 0.1.0
**Authors:** TerraID Protocol Team
**Created:** 2026-06-19

---

## Abstract

This specification defines the TerraID identity model: a globally unique, hierarchical identifier scheme for real-world entities. TerraID provides a canonical addressing system for properties, vehicles, businesses, persons, devices, and other physical or logical entities, enabling machine-readable identity, trust, delegation, and discovery in the agentic economy.

## 1. Motivation

The internet has DNS for websites, IP addresses for machines, and email addresses for people. No equivalent exists for real-world entities. A property has a postal address (ambiguous, locale-dependent, changes with renaming), a government identifier (UPRN, APN, parcel ID — jurisdiction-specific, not globally unique), and various ad-hoc references across siloed databases.

TerraID establishes a universal addressing scheme that:

1. Provides globally unique, collision-free identifiers for any real-world entity.
2. Maps to authoritative registries (Land Registry, Companies House, DVLA, NIMC).
3. Supports cryptographic binding to ownership, delegation, and agent authority.
4. Enables machine-to-machine discovery and resolution.
5. Is extensible to new entity types and jurisdictions without protocol changes.

## 2. URI Scheme

### 2.1 Canonical Format (TID)

TerraID uses a **tid-first** URI scheme. The tid is a deterministic 12-character hex spatial identifier (a 3m cell on Earth). Entities are scoped within their tid:

```
terra://tid/{hex}                              — spatial cell (all entities here)
terra://tid/{hex}/{entity-type}/{identifier}   — specific entity at that cell
```

```mermaid
graph LR
    A["terra://tid/"] --> B["hex<br/><i>501e9f65d821</i>"]
    B --> C["entity-type<br/><i>property, vehicle, business</i>"]
    C --> D["identifier<br/><i>100021859432</i>"]
    style A fill:#2d6a4f,color:#fff
    style B fill:#40916c,color:#fff
    style C fill:#52b788,color:#fff
    style D fill:#74c69d,color:#000
```

The URI is **truncatable**: agents strip to `terra://tid/{hex}` for spatial queries, or use the full path for entity-level operations (claims, delegation, credentials).

**ABNF Grammar:**

```abnf
terra-uri      = "terra://tid/" tid-hex [ "/" entity-type "/" identifier ]
tid-hex        = 12HEXDIG
entity-type    = "property" / "vehicle" / "business" / "person"
               / "device" / "meter" / "parcel" / "mailbox"
               / "jurisdiction" / extension-type
extension-type = "x-" 1*32(ALPHA / DIGIT / "-")
identifier     = [ scheme ":" ] 1*256(ALPHA / DIGIT / "-" / "_" / ".")
scheme         = LOWER 1*31(LOWER / DIGIT)
```

**Bare vs. namespaced identifiers.** A bare identifier (`property/100021859432`)
is a claim that the entity carries that *authoritative* national identifier
(UK UPRN, US APN, etc.) as governed by the jurisdiction profile (§6). A
namespaced identifier (`property/jupix:123-holly-road-co3-0rp`) is
**provisional**: it names the entity by a source system's own reference because
the authoritative identifier could not yet be determined. Provisional
identifiers are spatially anchored (the tid is still authoritative) but MUST NOT
be interpreted as a claim about the national identifier, and SHOULD be upgraded
to the bare form once resolution succeeds. Exactly one `scheme:` prefix is
permitted; the scheme is a lowercase registered source-system name.

### 2.2 Examples

| Entity | TerraID URI |
|--------|------------|
| 3m cell (spatial only) | `terra://tid/501e9f65d821` |
| UK property | `terra://tid/501e9f65d821/property/100021859432` |
| Nigeria mining licence | `terra://tid/7a3f2b1c9e04/licence/ML-2847` |
| UK business at location | `terra://tid/501e9f62a1f3/business/12345678` |
| IoT sensor | `terra://tid/501e9fa01b2c/device/550e8400` |
| Parked vehicle | `terra://tid/501e9f65d821/vehicle/AB12CDE` |
| Country (United Kingdom) | `terra://tid/501e0c65d8a0/jurisdiction/gb` |
| Region (California) | `terra://tid/48cce9212077/jurisdiction/us-ca` |
| Provisional (unresolved UPRN) | `terra://tid/50554b6663bf/property/jupix:123-holly-road-co3-0rp` |

Multiple entities at the same location share a tid but have different entity suffixes. A ground floor shop and a flat above it share `terra://tid/501e9f65d821` but are distinguished by their entity paths.

### 2.3 Canonicalization

All TerraID URIs MUST be canonicalized before use in cryptographic operations, storage, or comparison:

1. Scheme MUST be lowercase: `terra://tid/`
2. TID hex MUST be lowercase: `501e9f65d821`, not `501E9F65D821`
3. Entity-type MUST be lowercase: `property`, not `Property`
4. Identifier is case-preserving but comparison is case-insensitive
5. No trailing slash
6. No query parameters or fragments in the base URI

### 2.4 Canonical Hash

Every TerraID has a canonical hash used for compact representation and DHT lookups:

```
terra-hash = SHA-256(canonical-terra-uri)
```

Encoded as multihash: `0x1220<32-byte-hash>` (SHA-256, 32 bytes).

### 2.5 Jurisdictions

A country or region is itself a TerraID entity, of type `jurisdiction`:

```
terra://tid/{cell}/jurisdiction/{iso-code}
```

1. **Identifier.** The ISO 3166 code in lowercase: 3166-1 alpha-2 for a country (`gb`, `us`), 3166-2 for a region
   (`gb-sct`, `us-ca`). It is a bare identifier: ISO is the authority. `uk` is accepted on input and read as `gb`;
   it MUST NOT appear in a canonical URI.
2. **Anchor.** The cell is the 3m cell of the jurisdiction's *seat*: the building where its legislature sits
   (Palace of Westminster for `gb`, the California State Capitol for `us-ca`). A jurisdiction with no legislature
   of its own uses its parent's seat (`gb-eng` shares the cell of `gb`; the identifiers keep the URIs distinct).
3. **The cell is an address, not the territory.** Truncating a jurisdiction TID to `terra://tid/{cell}` names one
   building. Whether an entity is inside a jurisdiction is decided from the entity's location against the
   jurisdiction's boundary, never by comparing cells.
4. **The anchor is fixed at registration.** If the legislature moves, the TID does not change.
5. **Hierarchy.** A region's parent is the country its code starts with. `us-ca` is within `us`; a grant scoped to
   `us` covers `us-ca`, and not the reverse.
6. **Lookup.** Resolvers MUST resolve a jurisdiction by its code alone (`jurisdiction/gb-sct` → the full URI).

The register is seeded for the United Kingdom (and England, Scotland, Wales, Northern Ireland), the United
States (50 states and the District of Columbia) and the European Union (`eu`, a union rather than a country,
anchored at the European Parliament's seat in Strasbourg; by decision of the protocol team).

## 3. DID Binding

Each TerraID maps to a W3C Decentralized Identifier (DID):

```
did:terra:tid:<hex>:<entity-type>:<identifier>
```

Examples:
```
did:terra:tid:501e9f65d821:property:100021859432     (entity at a tid)
did:terra:tid:501e9f65d821                            (spatial cell only)
```

### 3.1 DID Document

The DID Document for a TerraID contains:

```json
{
  "@context": [
    "https://www.w3.org/ns/did/v1",
    "https://w3id.org/security/suites/ed25519-2020/v1",
    "https://terraid.org/ns/v1"
  ],
  "id": "did:terra:tid:501e9f65d821:property:100021859432",
  "controller": ["did:key:z6MkhaXgBZDvotDkL5257faiztiGiC2QtKLGpbnnEGta2doK"],
  "verificationMethod": [
    {
      "id": "did:terra:tid:501e9f65d821:property:100021859432#owner-key-1",
      "type": "Ed25519VerificationKey2020",
      "controller": "did:terra:tid:501e9f65d821:property:100021859432",
      "publicKeyMultibase": "z6MkhaXgBZDvotDkL5257faiztiGiC2QtKLGpbnnEGta2doK"
    }
  ],
  "authentication": [
    "did:terra:tid:501e9f65d821:property:100021859432#owner-key-1"
  ],
  "service": [
    {
      "id": "did:terra:tid:501e9f65d821:property:100021859432#agent",
      "type": "TerraIDAgent",
      "serviceEndpoint": "https://agents.example.com/a2a/501e9f65d821"
    }
  ],
  "terra:tid": "501e9f65d821",
  "terra:entityType": "property",
  "terra:identifier": "100021859432",
  "terra:registrar": "did:terra:uk:authority:hmlr",
  "terra:registered": "2026-06-19T00:00:00Z",
  "terra:status": "active"
}
```

### 3.2 DID Method Operations

| Operation | Description |
|-----------|------------|
| **Create** | Registrar creates DID Document upon entity registration |
| **Read** | Resolver returns DID Document for any valid TerraID |
| **Update** | Controller (owner) or authorized delegate updates document |
| **Deactivate** | Entity is deactivated (demolished property, scrapped vehicle) |

## 4. Authority Model

### 4.1 Jurisdiction Authorities

Each `<jurisdiction>/<entity-type>` pair has one or more designated authorities who serve as trust anchors:

| Jurisdiction | Entity Type | Authority | Identifier |
|-------------|-------------|-----------|------------|
| `uk` | `property` | HM Land Registry | `did:terra:uk:authority:hmlr` |
| `uk` | `business` | Companies House | `did:terra:uk:authority:ch` |
| `uk` | `vehicle` | DVLA | `did:terra:uk:authority:dvla` |
| `uk` | `person` | HMPO / Home Office | `did:terra:uk:authority:hmpo` |
| `ng` | `person` | NIMC | `did:terra:ng:authority:nimc` |
| `ng` | `property` | LCDA / State Land Bureau | `did:terra:ng:authority:slb` |
| `us` | `property` | County Assessor (per county) | `did:terra:us.ca.la:authority:assessor` |
| `global` | `device` | Manufacturer / IANA | `did:terra:global:authority:iana` |

### 4.2 Registrar Model

Registrars are entities authorized to create TerraIDs within a jurisdiction:

```mermaid
graph TD
    A["🏛️ Authority<br/><i>Trust Anchor</i>"] -->|authorizes| B["📋 Registrar<br/><i>Authorized Issuer</i>"]
    B -->|issues TerraID to| C["🏠 Entity<br/><i>Property / Vehicle / Business</i>"]
    A -.->|verifies| C
    style A fill:#1b4332,color:#fff
    style B fill:#2d6a4f,color:#fff
    style C fill:#52b788,color:#000
```

**Registrar Credential:**
```json
{
  "type": "TerraIDRegistrarCredential",
  "issuer": "did:terra:uk:authority:hmlr",
  "subject": "did:key:z6Mk...",
  "jurisdiction": "uk",
  "entityTypes": ["property"],
  "validFrom": "2026-01-01T00:00:00Z",
  "validUntil": "2027-01-01T00:00:00Z"
}
```

### 4.3 Conflict Resolution

When multiple authorities claim jurisdiction over the same entity:

1. **Primary Authority Rule:** The government registry of record is always primary.
2. **Challenge Period:** Conflicting claims enter a 30-day challenge period.
3. **Arbitration:** Unresolved conflicts are escalated to the TerraID Governance Council for the jurisdiction.
4. **Immutable Audit:** All registration events are logged to the audit chain.

## 5. Identifier Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Reserved
    Reserved --> Active : Verified by authority
    Active --> Suspended : Dispute / investigation
    Suspended --> Active : Reinstated
    Active --> Transferred : Ownership change
    Transferred --> Active : New owner confirmed
    Active --> Decommissioned : Entity destroyed
    Suspended --> Decommissioned : Permanently removed
    Decommissioned --> [*]
```

| State | Description |
|-------|-------------|
| `reserved` | Identifier allocated but not yet verified |
| `active` | Verified, discoverable, can delegate and publish agents |
| `suspended` | Temporarily inactive (dispute, investigation) |
| `transferred` | Ownership transferred; new controller assigned |
| `decommissioned` | Entity no longer exists (demolished, scrapped, dissolved) |

### 5.1 Transfer Protocol

Ownership transfer is a two-phase commit:

1. **Initiation:** Current controller signs a transfer intent.
2. **Acceptance:** New controller signs acceptance and provides new key material.
3. **Authority Confirmation:** Registrar or authority confirms the transfer (e.g., Land Registry confirms sale completion).
4. **Commit:** DID Document updated with new controller. Old controller keys revoked.

```mermaid
sequenceDiagram
    participant CO as Current Owner
    participant NO as New Owner
    participant Auth as Authority
    CO->>NO: TransferIntent (signed)
    NO->>Auth: AcceptTransfer (signed + new key material)
    Auth->>Auth: VerifyTransfer
    Auth-->>CO: TransferComplete (new DID Document)
    Auth-->>NO: TransferComplete (new DID Document)
    Note over CO,Auth: Old controller keys revoked
```

## 6. Namespace Governance

### 6.1 Entity Type Registry

New entity types are added through a governance process:

```mermaid
graph LR
    A[Proposal] -->|Submit to TC| B[Review]
    B -->|Approved| C["Trial (90 days)<br/><i>x- prefix</i>"]
    C -->|Successful| D[Ratification]
    B -->|Rejected| E[Declined]
    C -->|Failed| E
    style A fill:#e9ecef,color:#000
    style B fill:#dee2e6,color:#000
    style C fill:#ced4da,color:#000
    style D fill:#2d6a4f,color:#fff
    style E fill:#d32f2f,color:#fff
```

1. **Proposal:** Submit entity type proposal with justification, identifier scheme, and authority model.
2. **Review:** TerraID Technical Committee reviews for conflicts, security, and scalability.
3. **Trial:** 90-day trial period with `x-` prefix (e.g., `x-drone`).
4. **Ratification:** Promoted to standard entity type after successful trial.

### 6.2 Jurisdiction Onboarding

A jurisdiction is first given its TID (§2.5): its ISO 3166 code and the seat that anchors it. Then new
jurisdictions are onboarded by:

1. Identifying authoritative registries for each entity type.
2. Mapping local identifier schemes to TerraID format.
3. Establishing registrar agreements.
4. Publishing jurisdiction profile (identifier validation rules, normalization).
5. Integration testing with the resolver network.

## 7. Identifier Validation

Each identifier type has validation rules specific to its jurisdiction:

### 7.1 UK Property (UPRN)

- Format: 12-digit numeric, zero-padded
- Validation: Luhn check on digits 1-11, digit 12 is check digit
- Source: Ordnance Survey AddressBase
- Normalization: Strip whitespace, zero-pad to 12 digits

### 7.2 UK Business (CRN)

- Format: 8 characters (2 letters + 6 digits, or 8 digits)
- Validation: Companies House API lookup
- Normalization: Uppercase, zero-pad numeric-only CRNs to 8 digits

### 7.3 Nigeria Person (NIN)

- Format: 11-digit numeric
- Validation: 11-digit format check
- Source: NIMC
- Normalization: Strip whitespace and hyphens

### 7.4 Extension

Validation rules are packaged as jurisdiction profiles (see TID-002 Trust Model). New jurisdictions register their validators with the reference implementation's validator registry.

## 8. Privacy Considerations

1. **Person identifiers** are never published in discovery records. Only property, business, vehicle, and device identifiers appear in public resolution.
2. **Person TerraIDs** are resolvable only with authenticated requests from parties with a verifiable relationship.
3. **Selective disclosure** (SD-JWT-VC) ensures that only the minimum required attributes are revealed in any interaction.
4. **Right to erasure** is supported via DID deactivation, but audit hashes (non-reversible) are retained for integrity.

## 9. Security Considerations

1. **Identifier squatting:** Mitigated by requiring authority confirmation for registration.
2. **Enumeration attacks:** Identifier values are not sequential in the public resolver; resolution requires the full TerraID URI.
3. **Homograph attacks:** Canonicalization rules prevent visually similar but distinct URIs.
4. **Authority compromise:** Multi-signature requirements for authority-level operations. Key rotation protocol defined in TID-007.

## 10. TID Computation

The tid is the root of every TerraID URI. It is a deterministic 12-character hex value derived from latitude/longitude:

```
CELL_DEG = 3 / 111,320  (~2.694e-5 degrees ≈ 3m at equator)

lat_idx = floor(lat / CELL_DEG) + 3,339,600
lng_idx = floor(lng / CELL_DEG) + 6,679,200
packed  = (lat_idx << 24) | lng_idx
tid     = hex(packed, 12 chars)
```

The computation is deterministic, reversible, requires no API or lookup table, and produces identical results across any language runtime. TIDs preserve locality — nearby locations produce numerically adjacent values.

### 10.1 Resolution Flow

```
Human:  "10 Downing Street"
Agent:  resolves → lat 51.5034, lng -0.1276
        computes → terra://tid/501e9f65d821
        queries  → discovers terra://tid/501e9f65d821/property/100021859432
        returns  → full entity details, credentials, delegation chain
```

The tid is the entry point. Agents compute it from any location input (coordinates, address, natural language), then query it to discover entities. The full compound URI identifies the specific entity for claims, delegation, and transactions.

### 10.2 Multi-Entity Resolution

Multiple entities at the same tid are distinguished by their entity paths:

```
terra://tid/501e9f65d821                           → the 3m cell
terra://tid/501e9f65d821/property/100021859432     → ground floor flat
terra://tid/501e9f65d821/property/100021859433     → first floor flat
terra://tid/501e9f65d821/business/12345678         → ground floor shop
```

Querying the tid returns all entities at that location. Agents select the relevant entity based on context.

### 10.3 Contrast with What3Words

| | What3Words | TerraID TIDs |
|---|---|---|
| Target user | Humans (memorize 3 words) | Agents (compute hex) |
| Human interface | Word combinations | Natural language |
| API dependency | Proprietary, rate-limited | Zero — pure math |
| Open/deterministic | No (closed algorithm) | Yes (open, reproducible) |
| Identity binding | None | Full (claims, delegation, credentials) |
| Multi-entity | One address per cell | Multiple entities per tid |

W3W assumed humans need a new addressing scheme. They don't — natural language is the human interface. What agents need is a deterministic, computable spatial primitive with identity binding. That's the tid.

## 11. Comparison to Existing Standards

| System | Scope | Limitation |
|--------|-------|------------|
| DNS | Internet hostnames | No real-world entity binding |
| W3C DID | Decentralized identity | Generic; no entity-type semantics |
| URN | Persistent naming | No resolution protocol |
| GS1 / EPC | Supply chain items | Commercial, not open protocol |
| What3Words | Location addressing | Proprietary, human-only, no identity/trust |
| UPRN / APN | Property identifiers | Jurisdiction-specific, no interop |
| Google S2 / H3 | Spatial indexing | No identity, trust, or delegation binding |

TerraID combines the hierarchical structure of DNS, the decentralized identity of DIDs, the persistence of URNs, the real-world grounding of national identifier schemes, and a deterministic spatial grid that makes every location agent-addressable.

## 12. References

- [RFC 3986] URI Generic Syntax
- [W3C DID Core] Decentralized Identifiers v1.0
- [ISO 3166] Country Codes
