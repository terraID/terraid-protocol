# TID-013: Word Names

**Status:** Draft. The word list `en-1` is **frozen** (7 December 2026, sha256 `636169d2…845edd`): [word-lists/en-1.json](word-lists/en-1.json).
**Version:** 0.1.0
**Authors:** TerraID Protocol Team
**Created:** 2026-12-07
**Relates to:** TID-001 (the TerraID URI and the TID), TID-005 (discovery), TID-008 (the ledger),
the TerraID decision record on word names

---

## Abstract

A TID (`505687666daf`) and a TerraID URI (`terra://tid/505687666daf/property/100021859432`) can't be said out
loud. This specification gives every 3 m cell a computed four-word **spot name**, and every registered
place-bound entity an assigned four-word **entity name**, both resolving to TerraID URIs. It defines the word
lists, the encoding, the textual forms (`terra://name/…` and DNS), resolution, sealed tile packs for offline
lookup, aliases, ledger events, and the privacy rules that keep names from pointing at homes or being listed
in bulk.

## 1. Overview

```
pinion.lunar.thirsty.heathen      a spot:   any 3 m cell, computed, no lookup
pinion.lunar.lexis.dressage       an entity: a registered thing, assigned at registration
pinion.lunar.holly-house          an alias: an extra name its controller chose
└─ area ───┘
```

Every name starts with two **area words**, computed from the TID: a tile about 12.3 km north–south. The rest is
the **local** part: computed for a spot, assigned for an entity, chosen for an alias.

## 2. Terminology

The key words MUST, MUST NOT, SHOULD and MAY are to be read as in RFC 2119.

- **TID:** 48 bits, `lat_idx << 24 | lng_idx` (TID-001 `compute_tid`), cells of 3/111,320 degrees.
  `lat_idx` ∈ [0, 6,679,200], `lng_idx` ∈ [0, 13,358,400].
- **First list** (`verbs`), **second list** (`nouns`): 4,096 words each, disjoint (§3).
- **Area:** `(lat_idx >> 12, lng_idx >> 12)`, at most (1630, 3261): 5,320,322 tiles.

## 3. Word lists

### 3.1 Shape

A list version (e.g. `en-1`) is a JSON document with `verbs` and `nouns` (4,096 distinct lower-case ASCII words
each, 3–8 letters, the two lists disjoint), `aliases` (sound-alikes and alternative spellings, each mapping to a
list word) and `sha256` over `{"aliases", "nouns", "verbs"}` (JSON, sorted keys).

**Index `i` of a list is the word for value `i`.** A published list MUST NOT be edited, re-sorted or regenerated
in place; a change is a new version. Lists in other languages are new versions over the same indices, so a name
translates exactly.

### 3.2 How `en-1` was built

By a build script that gives the same output every time, published with the list:

- base forms only, common words (wordfreq), no proper names;
- no two words in either list sound alike (CMU Pronouncing Dictionary); a dropped homophone becomes an alias;
- a word of up to 5 letters is at least two edits from any other kept word;
- violence, crime, disease, death, slurs, vulgar slang, the occult, religion, sexual innuendo and punishment are
  filtered (WordNet categories on a word's main sense, plus explicit lists);
- each list is shuffled with a fixed seed.

The first list is verbs, filled out with adjectives: English has too few common verbs that are also distinct
when spoken to fill 4,096.

### 3.3 Reviewers' decisions

A review file holds the reviewers' `remove`, `keep` and `signed_off` decisions. A rebuild
applies them.

### 3.4 Freezing

A list is `draft` until a reviewer has signed off; it is then marked `frozen`, and its hash is pinned in the
reference implementation's tests. `en-1` is frozen: sha256
`636169d2a7cf1fcc40c53d6c5c13bc877c1a1fcdc2ccec77b533eafaa5845edd`. Implementations MUST NOT issue names from a draft list outside development (§9.4).

## 4. Encoding

### 4.1 Area words

```
area_lat = lat_idx >> 12          word 1 = verbs[area_lat]
area_lng = lng_idx >> 12          word 2 = verbs[area_lng]
```

### 4.2 Spot names

The low 12 bits of each index, `L = lat_idx & 0xFFF` and `R = lng_idx & 0xFFF`, go through a 4-round Feistel
network keyed by the area:

```
F(area, r, x) = first 2 bytes of BLAKE2s(key = "terraid-names-v1", digest_size = 2,
                                         message = ASCII "{r}:{area_lat}:{area_lng}:{x}")  & 0xFFF
for r in 0..3:   L, R = R, L XOR F(area, r, R)
word 3 = verbs[L]       word 4 = verbs[R]
```

Decoding runs the rounds backwards: `L, R = R XOR F(area, r, L), L` for r = 3..0. The key is public; the
scramble hides adjacency and is not a secret.

**Check word** (optional fifth word): `verbs[ first 2 bytes of SHA-256("terraid-names-check:" ‖ TID as 6 bytes,
big-endian) & 0xFFF ]`.

A spot name decodes only if its area is on the globe (`area_lat ≤ 1630`, `area_lng ≤ 3261`) and the resulting
indices are in range.

### 4.3 Entity names

Words 3 and 4 are two nouns, indices drawn uniformly at random (CSPRNG), different from each other. The registry
MUST ensure the pair is unique within the area and MUST NOT reissue a name, even after it is retired.

### 4.4 Aliases

`area.area.label`, where the area words are the entity's own and `label` matches
`^[a-z][a-z0-9]*(-[a-z0-9]+){0,3}$`, 3–32 characters. A label MUST NOT be reserved
([word-lists/reserved_labels.txt](word-lists/reserved_labels.txt)) or contain a blocked fragment. It also MUST NOT be exactly two list words,
which would read as a canonical name when spoken.

## 5. Textual forms

| Form | Example |
|---|---|
| Canonical | `pinion.lunar.lexis.dressage` (lower case, dot-separated, list spellings) |
| URI | `terra://name/pinion.lunar.lexis.dressage` |
| DNS | `dressage.lexis.lunar.pinion.n.terraid.org` (words reversed; an alias's label is one DNS label) |
| Spoken / typed | any case; dots, spaces, slashes or commas between words |

A parser SHOULD fold sound-alike aliases and simple inflections (`carves`, `lanterns`) to list words, and MAY
suggest the nearest list words (edit distance ≤ 2) for a word in neither list. Four first-list words are a spot;
two first-list words then two nouns are an entity; anything else is not a canonical name and MAY be an alias.

## 6. Which entities are named

Only entity types bound to a public place: `property`, `business`, `parcel`, `mailbox`, `meter`,
`jurisdiction`, `agent`. `person`, `vehicle`, `device` and extension types (`x-…`) MUST NOT be named. Their
anchor is usually a home, and the area words would disclose it.

## 7. Resolution

### 7.1 Resolver (HTTP)

A resolver's name endpoint answers:
- a spot from the words alone, with its cell centre and area bounds;
- an entity or alias through the registry, then as its TerraID URI.

An unparseable name answers 400 with word suggestions. An unassigned entity name answers 404, with
did-you-mean names **only to a signed-in caller**: suggestions are real names, and giving them to anyone would
let the tile be listed.

### 7.2 DNS

The zone `n.terraid.org` publishes, at a name's DNS form:
- `TXT` `"terra://tid/…" "kind=spot|entity|alias" ["alias-of=<canonical>"]`;
- `URI` `10 1 "terra://tid/…"`.

Rules for the zone:
- **Spot names** are computed by the server; **entity names and active aliases** come from the registry.
- **Only canonical spellings exist.**
- **Area names** (two labels) exist as empty non-terminals.
- **The zone is signed online** (ECDSA P-256, algorithm 13).
- **Denial must not reveal other names.** A name that doesn't exist is answered NOERROR with an NSEC owned by the
  query name whose next name is `\000.<query name>`, so the answer names no neighbour and the zone can't be
  walked. Servers MUST NOT serve plain NSEC chains. Without the DO bit the answer MAY be NXDOMAIN.

### 7.3 Tile packs (offline)

A tile's pack is every sealed entry (§8) in the area: names and aliases, any status. The registry serves it
to authorised services only, with:
- the Merkle root, built with TID-008's tree over the entries' leaves in sorted order;
- an Ed25519 signature by `did:terra:system:registry` over ASCII `terra-names-pack:{version}:{area_lat}:{area_lng}:{root}`.

The root is anchored on the ledger as `NAME_PACK_PUBLISHED`. The registry's proof endpoint returns one
entry and its Merkle path.

## 8. Sealed entries

```
salt  = SHA-256(ASCII "terraid-names-pack:{version}:{area_lat}:{area_lng}")
seed  = scrypt(password = canonical name, salt, N = 2^14, r = 8, p = 1, dkLen = 64)
id    = hex(seed[0:32])              key = seed[32:64]
box   = base64url( nonce(12 random bytes) ‖ ChaCha20-Poly1305(key, nonce, plaintext, aad = ASCII id) )
plaintext = JSON (sorted keys) of {name, terra_uri, tid, status[, alias_of]}
leaf  = hex(SHA-256(ASCII "{id}:{box}"))
```

Someone who knows a name derives its `id`, finds its entry and opens it. A pack reveals no names or URIs. Listing
a tile means trying the 16.7 million noun pairs at scrypt's cost: on the order of a hundred CPU-hours per tile.
That is a deterrent, which is why packs are also access-controlled.

## 9. Lifecycle and governance

### 9.1 Ledger events

Each payload carries `sha256(canonical name)` (`name_sha256`, `alias_sha256`), never a name:
- `NAME_ASSIGNED`, `NAME_RETIRED`;
- `NAME_ALIASED`, `NAME_ALIAS_SUSPENDED`, `NAME_ALIAS_REMOVED`;
- `NAME_DISPUTE_RAISED`, `NAME_DISPUTE_DECIDED`;
- `NAME_PACK_PUBLISHED`.

Anyone who knows a name can check its history; no one can list names from the ledger. Dispute reasons stay off
the ledger.

### 9.2 Aliases

**Who may set one:** only the entity's proven controller, the claimant of a minted claim on it (TID-010). They
prove it by being signed in as that DID, or, for a `did:key`, by an Ed25519 signature over ASCII
`terra-name-alias:{alias}:{controller_did}`.

**Limits:** one alias per entity. An alias is an extra name, never a replacement, and a removed alias is never
reissued.

**After a transfer:** when the claim's holder changes, the alias goes to `review` and stops resolving until the
new controller confirms it.

### 9.3 Disputes

Anyone signed in may raise a dispute on an alias. A platform admin suspends the alias, then decides
`remove` or `restore`. The canonical name never changes, so a dispute never breaks a reference.

### 9.4 Issuing

Names (entity names, and spot names offered by a service) are issued only from a `frozen` list, or where an
environment explicitly opts in for development.

## 10. Security and privacy considerations

- **Location disclosure:** the area words reveal a ~12 km tile. Hence §6.
- **Enumeration:** random entity names; suggestions only for signed-in callers; sealed packs; minimal DNS denial;
  hashes on the ledger.
- **Spot-name slips:** every spot combination is a valid cell, so a misheard spot word decodes to a wrong cell
  in the same tile. The check word catches a wrong word 4,095 times in 4,096.
- **Not secret:** the scramble key and the list are public; nothing here is confidential except what the packs
  seal.
- **Homograph and impersonation:** aliases are ASCII-only, with reserved labels and disputes.

## 11. Test vectors (`en-1`, frozen)

The table is checked against the reference implementation by its test suite.

| Place | lat, lng | TID | lat_idx / lng_idx | Area | Spot name | Check word |
|---|---|---|---|---|---|---|
| Palace of Westminster | 51.4995, -0.1248 | `501e0e65d889` | 5250574 / 6674569 | (1281, 1629) | `useful.depict.adhere.earthy` | `jettison` |
| Colchester | 51.8891, 0.9042 | `505687666daf` | 5265031 / 6712751 | (1285, 1638) | `equalize.paranoid.juicy.averse` | `rice` |
| Null Island | 0.0, 0.0 | `32f55065eaa0` | 3339600 / 6679200 | (815, 1630) | `galactic.titanic.rebuff.abnormal` | `trek` |
| Sydney Opera House | -33.8568, 151.2153 | `1fc9d7bb88f7` | 2083287 / 12290295 | (508, 3000) | `infamous.futile.minimal.idyllic` | `honey` |

Colchester, worked through:
- **Scramble:** input `L = 1671`, `R = 3503`; `F(area, 0, 3503) = 2172`; output `(4064, 332)`.
- **Entity name** for noun indices (11, 22): `equalize.paranoid.turban.forehead`, DNS form
  `forehead.turban.paranoid.equalize.n.terraid.org`.
- **Ledger hash:** `972d53e47a607fc8cb2593d5de898d033ebd95e3a5c0f11e2db957fe0afac59f`.
- **Tile salt:** `c82676fb79bd1d481903247c88a2ad0ad85dd51eab3518009d6ed3ddee6267c1`.
- **Entry id:** `d0731c640caea2877cdbba68b56fbfb595289017f248fb2f3d24e14f2d14b534`.

## 12. IANA considerations

The `terra` URI scheme is to be registered as provisional (RFC 7595): [terra-uri-scheme.md](terra-uri-scheme.md).

The word list [`en-1`](word-lists/en-1.json) and the [reserved labels](word-lists/reserved_labels.txt) are
published alongside this specification.
