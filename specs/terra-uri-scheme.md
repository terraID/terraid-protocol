# The `terra` URI scheme (IANA provisional registration)

A provisional registration under RFC 7595 §7 (template §7.4). Submit by email to `iana@iana.org` (or the form at
<https://www.iana.org/form/uri-scheme>), after the TerraID team has checked the contact and change controller below.
Provisional registration needs no expert review beyond a check that the template is complete. It reserves the
name so no one else uses `terra:` differently. It does not make `terra://` links clickable; that is each
application's registration with its operating system.

---

**Scheme name:** terra

**Status:** Provisional

**Applications/protocols that use this scheme name:** The TerraID protocol: identifiers for real-world entities
(properties, businesses, agents, jurisdictions) and the places they are at. Used by TerraID services, SDKs,
AI agents (Model Context Protocol tools) and applications built on TerraID, which register as handlers on
mobile platforms.

**Syntax:**

```
terra-uri   = "terra://" namespace "/" path
namespace   = "tid" / "name" / 1*( ALPHA / DIGIT / "-" )
; terra://tid/{12 lower-case hex digits}[/{entity-type}/{identifier}]   TID-001
; terra://name/{word}.{word}.{word}.{word}  or  .../{word}.{word}.{label}   TID-013
```

**Semantics:** `terra://tid/…` identifies a 3 m cell on the Earth's surface, or a specific entity registered
at that cell. `terra://name/…` identifies the same by a speakable word name. Both resolve, through the TerraID
resolver or DNS (`n.terraid.org` for names), to a DID document (`did:terra:…`) carrying the entity's keys,
controllers and services.

**Encoding considerations:** ASCII only. Names are case-insensitive and lower-cased in canonical form.
Identifiers are restricted to `[A-Za-z0-9._:-]`; no percent-encoding is needed for conforming URIs.

**Interoperability considerations:** None known. The scheme is not used elsewhere.

**Security considerations:** A `terra` URI is an identifier, not a credential: resolving one gives public
registry data only. Word names follow TID-013 §10. They aren't given to people, vehicles or devices, so a name
never points at a home, and the registry and DNS don't allow names to be listed in bulk. Applications that
handle `terra://` links MUST treat them as untrusted input and resolve them only through TerraID resolvers.

**Contact:** TerraID Protocol Team, emeka@terraid.org

**Change controller:** TerraID Ltd

**References:** TID-001 (Identity and the TerraID URI),
<https://github.com/terraID/terraid-protocol/blob/main/specs/TID-001-identity.md>; TID-013 (Word Names),
<https://github.com/terraID/terraid-protocol/blob/main/specs/TID-013-word-names.md>.
