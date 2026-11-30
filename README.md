# The Armorial Record Format

A data standard for coats of arms: an abstract model of an armorial
achievement, a record envelope with provenance and amendment history, and a
canonical JSON serialization, so that registries, rolls, and heraldic
software can publish, exchange, and **correct** armorial records
mechanically.

**Status:** Draft 0.1, published for discussion. The working title and
repository name are the editor's; the format is the thing.

## Why

Heraldry has a notation, blazon, but no data standard. Every registry keeps
armorial bearings in its own wording or its own private data model, and no
two can exchange a record. When a recorded blazon is wrong, there is no
format in which a correction can be sent, validated, and filed; corrections
travel as letters, and letters go unanswered.

This format fixes that with two ideas:

1. **The achievement as data.** Field, charges (nested, so "on a fess, a
   closet" is structure, not prose), crest, helm, mantling, motto — with
   controlled vocabularies in which every tincture carries its class
   (metal, colour, stain, fur, proper), so software can reason about a
   record and a validator can flag, for example, a field tinctured with a
   stain.
2. **The record envelope.** Armiger, status, dates, registrations,
   provenance, and a `supersedes` block: records are immutable, and a
   correction is a new record that names the old one, hashes its canonical
   form, and states what changed.

Two principles bound the whole design: the format carries what blazon
carries and introduces no heraldic concept of its own (where the model
cannot yet express a blazon, the blazon text governs), and **artwork is
the artist's liberty** — the record governs the arms, never their
depiction.

## Contents

- [`SPEC.md`](SPEC.md) — the draft specification.
- [`examples/`](examples/) — worked records:
  - `mcatee-as-recorded-2018.arm.json` — arms as registered in 2018
    (Sanguine field, original rattlesnake crest).
  - `mcatee-as-borne.arm.json` — the same arms as borne, superseding the
    2018 record; its `supersedes.hash` is the real SHA-256 of the first
    record's canonical form.
- [`schema/`](schema/) — the JSON Schema for version 0.1 records.

## Quick taste

```json
"shield": {
  "field": { "division": "plain", "tincture": "gules" },
  "charges": [
    { "kind": "ordinary", "name": "fess", "tincture": "or",
      "charges": [
        { "kind": "ordinary", "name": "closet", "pattern": "compony",
          "tinctures": ["argent", "sable"] } ] },
    { "kind": "charge", "name": "fusil", "number": 4, "tincture": "or",
      "position": "in chief", "arrangement": "in fess" } ]
}
```

## Adoption

Adoption requires nothing. Any registry may publish records in this
format; a record is self-describing and depends on no central authority.
Corrections, comments, and proposed vocabulary registrations are welcome
as issues and pull requests.

## License

The specification text is licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Example records
are factual data and may be reused freely.
