
# Pluggable transforms - Message envelope (wrapper) (Schema)

`ogc.bbr.examples.transforms.pluggable-transforms.wrapper` *v0.1*

A generic message envelope whose payload is left open. Its Markdown transform renders the envelope and hands the payload to another transform, chosen by a profile (or any other caller). Part of the 'Pluggable transforms' example, explained in 'Pluggable transforms - Sensor reading message (profile)'.

[*Status*](http://www.opengis.net/def/status): Under development

## Description

A generic message envelope: a message ID, a timestamp, an optional sender, and a `payload` that
can be anything.

This building block is the **wrapper** in the pluggable transforms example. For the full
explanation of the pattern, start at
[Pluggable transforms - Sensor reading message (profile)](bblocks://ogc.bbr.examples.transforms.pluggable-transforms.profile).

Its `to-markdown` transform renders the envelope fields itself, and hands the payload to another
transform, chosen by a profile (or any other caller). That way, the wrapper doesn't need to know what
its payloads will be, and profiles of it don't need to copy its rendering logic.

## The payload transform contract

A transform used to render the payload must follow this contract:

| | |
| --- | --- |
| **How it is selected** | `payload_transform` metadata entry on the wrapper's transform: a `[bblockId, transformId]` pair. |
| **Input** | The value of `payload`, serialized as JSON (`source_mime_type` is `application/json`). |
| **Extra metadata it receives** | `heading_level`: the Markdown heading level the payload section should start at. |
| **Output** | A Markdown fragment, which the wrapper inserts after the envelope fields. |
| **When none is given** | The wrapper renders the payload as a JSON code block. This is what happens on this building block's own examples. |

The wrapper's transform honors `heading_level` too, so a wrapper can in turn be used as another
wrapper's payload transform.

Nothing enforces this contract: it's an agreement between the wrapper's transform and the
transforms passed to it, which is why it is documented here.

## Examples

### Envelope with an arbitrary payload
The wrapper on its own does not know what its payload is. When its `to-markdown` transform
runs without a payload transform (as it does here), it falls back to rendering the payload
as a JSON code block.

#### json
```json
{
  "messageId": "msg-0001",
  "sentAt": "2026-12-02T10:15:00Z",
  "sender": "gateway-01",
  "payload": {
    "note": "anything goes here"
  }
}

```

## Schema

```yaml
$schema: https://json-schema.org/draft/2020-12/schema
description: 'A generic message envelope. The envelope fields are fixed; "payload"
  is a generic entry that profiles of this building block fill in with a concrete
  schema.

  '
type: object
required:
- messageId
- sentAt
- payload
properties:
  messageId:
    type: string
  sentAt:
    type: string
    format: date-time
  sender:
    type: string
  payload:
    description: Generic entry. Any JSON value is accepted here; profiles constrain
      it.
x-bblocks-metadata:
  itemIdentifier: ogc.bbr.examples.transforms.pluggable-transforms.wrapper
  register: https://ogcincubator.github.io/bblocks-examples/build/register.json
  version: '0.1'
  dateOfLastChange: '2026-12-04'

```

Links to the schema:

* YAML version: [schema.yaml](https://ogcincubator.github.io/bblocks-examples/build/annotated/bbr/examples/transforms/pluggable-transforms/wrapper/schema.json)
* JSON version: [schema.json](https://ogcincubator.github.io/bblocks-examples/build/annotated/bbr/examples/transforms/pluggable-transforms/wrapper/schema.yaml)


# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/ogcincubator/bblocks-examples](https://github.com/ogcincubator/bblocks-examples)
* Path: `_sources/transforms/pluggable-transforms/wrapper`

