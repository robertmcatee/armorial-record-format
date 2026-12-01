# The Armorial Record Format

**Draft Specification 0.1** — working title; name to be settled by the editor.
Status: draft for discussion. Not yet published.

## 1. Purpose

Heraldry has a notation, blazon, but no data standard. Every registry, roll,
and heraldic application keeps armorial bearings in its own wording or its
own private data model, and no two can exchange a record. The practical
consequence: when a recorded blazon is wrong, there is no format in which a
correction can be sent, validated, and filed. Corrections travel as letters,
and letters go unanswered.

This format defines (a) an abstract model of an armorial achievement,
(b) a record envelope carrying provenance and amendment history, and (c) a
canonical serialization, so that any registry can publish, exchange, and
correct armorial records mechanically.

Design rules:

1. **The model is the standard.** Serializations are bindings of the model;
   exactly one binding (JSON) is canonical.
2. **Records are immutable.** A correction is a new record that supersedes
   the old one and says what changed. Nothing is silently edited.
3. **Blazon text is a view, not the record.** A record may carry the
   conventional blazon, generated from the data. Where data and blazon
   disagree, the data governs.
4. **Vocabularies are registries.** Tinctures, charges, attitudes, and
   positions are controlled lists, extensible by registration, never by
   private invention inside a record.
5. **Fidelity to heraldry.** The model exists to carry what blazon
   carries, and nothing else. It introduces no heraldic concept of its
   own. Anything a blazon can say about the arms themselves, the model
   must be able to say; until a version of this format can say it, the
   record's blazon text is authoritative for that part.
6. **Artwork is the artist's liberty.** The record governs the arms,
   never their depiction. Emblazonment, in any style or medium, belongs
   to the artist, provided the work answers to the record. No field of
   this format prescribes how arms are drawn, and two unlike paintings
   of one record are both correct.

## 2. The record envelope

| Field | Required | Meaning |
|---|---|---|
| `spec` | yes | Version of this specification, e.g. `"0.1"`. |
| `id` | yes | Globally unique record identifier (URI or URN). |
| `type` | yes | `"armorial-record"`. |
| `armiger` | yes | Object: `name`, optional `location`, optional external identifiers. |
| `status` | yes | `assumed`, `granted`, `matriculated`, `registered`, `attributed`, `inherited`, `by statute`, or `borne by prescription`. |
| `dates` | no | `assumed`, `granted`, `recorded`, as ISO 8601 dates. |
| `achievement` | yes | The arms themselves; see section 3. |
| `blazon` | no | The conventional blazon text, as a rendered view of the achievement. Informative only. |
| `registrations` | no | Array of `{ body, number, date, kind }` for every registry that records these arms. |
| `supersedes` | no | `{ id, hash, change }`: the record this one replaces, the SHA-256 of its canonical form, and a plain statement of what changed. |
| `provenance` | no | Who recorded this record, when, and from what source. |
| `notes` | no | Free-text notes, including recorded conflicts and their resolution. |

## 3. The achievement

An achievement has one required member, `shield`, and optional `crest`,
`helm`, `mantling`, `motto`, `supporters`, `badge`, and `compartment`.

### 3.1 Tinctures

Every tincture value names its class, so software can reason about it:

| Class | Values |
|---|---|
| metal | `argent`, `or` |
| colour | `gules`, `azure`, `sable`, `vert`, `purpure` |
| stain | `sanguine`, `murrey`, `tenne` |
| fur | `ermine`, `ermines`, `vair`, and their counter- forms |
| proper | `proper` (the charge in its natural colours) |

A two-tincture pattern (e.g. compony, chequy, barry) is expressed as
`pattern` plus a `tinctures` array of exactly two values.

### 3.2 Shield

`shield.field` is `{ division, tincture }` or, for divided fields,
`{ division, tinctures }` with one tincture per part, in blazon order.
Divisions in v0.1: `plain`, `per pale`, `per fess`, `per bend`,
`per bend sinister`, `per chevron`, `per saltire`, `quarterly`,
`per pall`, `gyronny`, `tierced` forms by extension.

`shield.charges` is an ordered array of charge objects. Ordinaries are
charges with `kind: "ordinary"`. A charge object:

| Field | Meaning |
|---|---|
| `kind` | `ordinary` or `charge`. |
| `name` | From the charge registry: `fess`, `closet`, `fusil`, `arrow`, `serpent`, ... |
| `number` | Count; default 1. |
| `tincture` / `tinctures` / `pattern` | As in 3.1. |
| `position` | `in chief`, `in base`, `in fess`, etc., where blazon fixes placement. |
| `arrangement` | `in fess`, `in pale`, `in saltire`, `fretted`, where blazon fixes disposition of a group. |
| `attitude` | `rampant`, `sejant`, `naiant`, etc., for animate charges. |
| `charges` | Sub-charges borne **on** this charge, recursively the same object. This is how "on a fess, a closet" is modelled. |

Order in the array is blazon order.

### 3.3 Crest

`crest` is `{ torse, elements }`. `torse` is an array of two tinctures.
`elements` is an ordered array of charge objects (same model as 3.2), with
one addition: `relation`, a short phrase fixing how an element stands to
the others (`entwined with the arrows`, `in front of the arrows`).

### 3.4 Motto

`motto` is `{ text, language }`, with optional `translation`. Language is
an ISO 639 code.

### 3.5 Mantling, supporters, badge

`mantling` is `{ outside, lining }` (tinctures). `supporters` is an array
of charge objects with `side` (`dexter` / `sinister`). `badge` is a single
charge object or element array, modelled as the crest without a torse.

### 3.6 Helm

The helm is not decoration: in several traditions its form, metal, and
orientation signify the armiger's rank or estate, and in the German
tradition the helm is an integral, inherited part of the achievement
itself. `helm` is therefore a recordable member:

| Field | Meaning |
|---|---|
| `form` | From the helm registry: `great helm`, `armet`, `sallet`, `barred helm`, `tilting helm` (Stechhelm), `frog-mouth`, `close helm`, `morion`, etc. |
| `material` | `steel`, `silver`, `gold`, or a tincture. |
| `orientation` | `affronty`, `in profile facing dexter`, `in profile facing sinister`. |
| `basis` | `borne` (part of the achievement as assumed or granted), `by rank` (assigned under a tradition's rank conventions), or `house style` (a registry's uniform depiction). |

Where a registry depicts every achievement with a uniform helm, that helm
is a rendering convention of the registry, recorded with
`basis: "house style"`, and does not displace a helm the armiger bears.

## 4. Serialization

- **Canonical form:** JSON, UTF-8, canonicalized per RFC 8785 (JCS).
  Media type: `application/armorial+json`. Extension: `.arm.json`.
- **Authoring form:** YAML 1.2 documents using only the JSON-compatible
  subset are permitted for authoring. A YAML document is not a record
  until converted to canonical JSON; the conversion must be lossless.
- **Hashing:** the `supersedes.hash` is the SHA-256 of the superseded
  record's canonical JSON.
- Unknown fields must be preserved on relay and ignored on reading.

## 5. Validation

A conforming validator checks, in order:

1. Schema validity against the JSON Schema for the declared `spec` version.
2. Vocabulary validity: every tincture, charge, attitude, and position
   value appears in its registry.
3. **Advisory warnings** (never silent failures):
   - a field or principal charge tinctured with a *stain*;
   - an apparent rule-of-tincture conflict (metal on metal, colour on
     colour) not explained by a `notes` entry;
   - a `blazon` view that no registered generator can reproduce from the
     data.

## 6. Amendment

To correct a record: issue a new record with a new `id`, identical lineage
(the same armiger and achievement), a `supersedes` block naming the old
record and its hash, and a `change` statement in plain words. Registries
keep both records; the superseded record is marked, never deleted. A
registry that cannot process amendments can still *file* the correcting
record, which is the operation the present letter-based practice cannot
perform at all.

## 7. Examples

### 7.1 The arms as borne (the governing record)

```json
{
  "spec": "0.1",
  "id": "urn:armorial:mcatee-robert-timothy:2",
  "type": "armorial-record",
  "armiger": { "name": "Robert Timothy McAtee", "location": "San Antonio, Texas, USA" },
  "status": "assumed",
  "dates": { "assumed": "2017-08-07" },
  "achievement": {
    "shield": {
      "field": { "division": "plain", "tincture": "gules" },
      "charges": [
        { "kind": "ordinary", "name": "fess", "tincture": "or",
          "charges": [
            { "kind": "ordinary", "name": "closet", "pattern": "compony",
              "tinctures": ["argent", "sable"] }
          ] },
        { "kind": "charge", "name": "fusil", "number": 4, "tincture": "or",
          "position": "in chief", "arrangement": "in fess" }
      ]
    },
    "crest": {
      "torse": ["or", "gules"],
      "elements": [
        { "charge": "arrow", "number": 6, "tincture": "or", "arrangement": "fretted" },
        { "charge": "serpent", "tincture": "gules", "relation": "entwined with the arrows" }
      ]
    },
    "helm": { "form": "armet", "material": "steel",
              "orientation": "in profile facing dexter", "basis": "borne" },
    "mantling": { "outside": "gules", "lining": "or" },
    "motto": { "text": "Incepto Ne Desistam", "language": "la" }
  },
  "blazon": "Gules, on a fess Or a closet compony Argent and Sable, in chief four fusils Or. Crest: six arrows Or fretted, entwined by a serpent Gules.",
  "registrations": [
    { "body": "International Association of Amateur Heralds", "kind": "design certificate", "date": "2017-10-01" },
    { "body": "Society of American Armigers", "number": "AA0033", "date": "2018-02-25" }
  ]
}
```

### 7.2 The same arms as recorded in 2018, and the correction

As registered (AA0033), the field and crest read differently. In this
format that record is a first-class record of its own, and a validator
flags its field automatically, because `sanguine` belongs to the class
*stain*:

```json
{
  "spec": "0.1",
  "id": "urn:armorial:mcatee-robert-timothy:1",
  "type": "armorial-record",
  "armiger": { "name": "Robert Timothy McAtee" },
  "status": "registered",
  "provenance": { "recorded_by": "Society of American Armigers", "date": "2018-02-25" },
  "registrations": [
    { "body": "Society of American Armigers", "number": "AA0033", "date": "2018-02-25" }
  ],
  "achievement": {
    "shield": {
      "field": { "division": "plain", "tincture": "sanguine" },
      "charges": [
        { "kind": "ordinary", "name": "fess", "tincture": "or",
          "charges": [
            { "kind": "ordinary", "name": "closet", "pattern": "compony",
              "tinctures": ["argent", "sable"] }
          ] },
        { "kind": "charge", "name": "fusil", "number": 4, "tincture": "or",
          "position": "in chief", "arrangement": "in fess" }
      ]
    },
    "crest": {
      "torse": ["or", "sanguine"],
      "elements": [
        { "charge": "mound", "tincture": "vert", "detail": "grassy" },
        { "charge": "arrow", "number": 6, "arrangement": "interlaced in saltire, points upwards" },
        { "charge": "rattlesnake", "tincture": "proper",
          "attitude": "coiled, about to strike", "relation": "in front of the arrows" }
      ]
    },
    "motto": { "text": "Incepto Ne Desistam", "language": "la" }
  }
}
```

The record in 7.1 then carries one additional block, and the correction
exists as data instead of as an unanswered letter:

```json
  "supersedes": {
    "id": "urn:armorial:mcatee-robert-timothy:1",
    "hash": "sha256:bcb4bd541bd9d6d148254c753e52cdbf54001688dfe7ce6059cb24cc1b3183b3",
    "change": "Field corrected from Sanguine, a stain, to Gules, a colour. Crest simplified by the armiger from the original rattlesnake design to six arrows fretted, entwined by a serpent."
  }
```

## 8. Out of scope for 0.1

Emblazonment geometry and artwork (out of scope by principle, per rule 6,
not merely deferred); cadency and differencing rules; marshalling. Quartering is anticipated: a future version will let
`shield.field` be replaced by a `quarterings` array whose members are
shields by reference or inline, reusing this model unchanged.

## 9. Governance

The specification and its vocabularies are maintained by the editor.
Changes are versioned; a published version is never edited in place.
Adoption requires nothing: any registry may publish records in this
format, and a record is self-describing without reference to any central
authority.
