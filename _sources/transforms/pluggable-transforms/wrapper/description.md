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
