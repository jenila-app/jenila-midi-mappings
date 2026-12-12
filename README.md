# Jenila controller mappings

One JSON file per DJ controller, under `<maker>/<model>.json`. Each file
describes the controller completely: what its hardware sends (controls,
channels, measurements, with the source of each value) and what Jenila does
with it (the mapping, the pad modes, the lights, and what the controller has
beyond MIDI, such as jog screens). Jenila has no code for any controller: it
reads these files.

## States

Every mapping carries one state, kept in `index.json` rather than in the
file, so that approving a mapping does not change its hash.

| State | Meaning |
|---|---|
| `from-documentation` | Written from the manufacturer's MIDI document, never played |
| `community-submitted` | Sent by an owner of the controller |
| `community-approved` | Confirmed by two other owners |
| `jenila-certified` | Played and checked by the Jenila team |

Jenila never calls a controller supported without naming its state.

## Files

- `<maker>/<model>.json`: a controller. The format is described by
  `schema/controller.schema.json`.
- `index.json`: every mapping with its file, id, maker, model, revision,
  state, author, date and SHA-256.
- `actions.json`: the functions a mapping may drive; `{n}` stands for a
  number from 1.

## Checks

Every change runs two checks:

1. The JSON schema, `schema/controller.schema.json`, with any JSON Schema
   2020-12 validator.
2. Jenila's own check: every file reads, every control it maps exists in its
   hardware section, every function is in `actions.json`, its lights can be
   encoded, and `index.json` lists it once with the right SHA-256 and one of
   the four states.

A file that fails either check cannot reach the app.

## Contributing

Write a mapping from your controller's MIDI document, or export the one you
made with MIDI Learn in Jenila, and open a pull request. Cite the source of
every value in the file's `sources`. Files from other DJ applications'
mapping collections must not be copied or converted: their numbers may be
used only to cross-check facts.

## Licence

The mappings are dedicated to the public domain under CC0 1.0.
