
# Pluggable transforms - Sensor reading message (profile) (Schema)

`ogc.bbr.examples.transforms.pluggable-transforms.profile` *v0.1*

Start here for the 'Pluggable transforms' example: how a generic building block's transform can hand part of its work to a transform from another building block, so that profiles reuse transforms instead of copying them. This profile combines a generic message envelope with a sensor reading payload.

[*Status*](http://www.opengis.net/def/status): Under development

## Description

This building block is the entry point to a three-block example of **pluggable transforms**: a way
for a generic building block's transform to hand part of its work to a transform that another
building block provides. This is relevant when you write building blocks and their transforms;
the data itself is not affected.

## The problem

Many building blocks are generic containers: they define a fixed structure and leave one part
open, to be filled in by something more specific. We call such a building block a **wrapper**.
A message envelope is a typical case: it always has a message ID, a timestamp and a sender, but
what it carries (its *payload*) can be anything: a sensor reading, an alert, an invoice. The
specific content that goes in the open part, such as a sensor reading, is defined in its own
building block, which we call a **component**. Specific kinds of messages, such as "a message
carrying a sensor reading", are then defined as **profiles** of the wrapper: more specific
versions of it that say what the payload must be.

Now suppose we want a transform that turns messages into a human-readable Markdown document:

- The wrapper's transform can render the envelope fields, but it can't know how to render the
  payload, because the envelope doesn't know what its payload will be.
- The component may already have its own transform that renders a sensor reading nicely, but it
  knows nothing about envelopes.
- The profile could have a transform that renders both, but writing it from scratch means
  copying the envelope's rendering logic into every profile, and keeping all the copies in step
  whenever it changes.

What we want is for the profile to say: *render the envelope the usual way, and use the sensor
reading's transform for the payload*.

## The idea

The wrapper's transform takes, as a parameter, **which transform to use for the payload**. It
renders what it knows about (the envelope fields) and, when it reaches the payload, calls the
transform it was given. The profile's transform then has almost nothing to do: it calls the
wrapper's transform and tells it to use the component's transform for the payload.

A familiar comparison is a form letter: the template has the fixed text and the layout, and
leaves a blank where the specific content goes. Whoever uses the template decides what goes in the
blank. Here the wrapper's transform is the template, and the blank is filled in by calling
another transform. (Programmers will recognize this as passing a function as a parameter, or
dependency injection.)

This way, each building block keeps the knowledge that belongs to it:

| Building block | Knows how to render | Knows about the others? |
| --- | --- | --- |
| [Wrapper](bblocks://ogc.bbr.examples.transforms.pluggable-transforms.wrapper) (the message envelope) | Envelope fields | No: it only knows *that* a payload transform may be given |
| [Component](bblocks://ogc.bbr.examples.transforms.pluggable-transforms.component) (the sensor reading) | A sensor reading | No |
| Profile (this one: a message carrying a sensor reading) | Nothing by itself | Yes: it connects the other two |

## Walkthrough

This building block's example is a message carrying a sensor reading:

```json
{
  "messageId": "msg-0002",
  "sentAt": "2026-12-02T10:20:00Z",
  "sender": "gateway-01",
  "payload": {
    "station": "ST-042",
    "temperature": 18.5,
    "humidity": 62
  }
}
```

When the profile's `to-markdown` transform runs on it, three transforms work together:

1. The profile's transform calls the wrapper's transform, telling it to use the component's
   transform for the payload.
2. The wrapper's transform renders the message ID, date and sender, then calls the component's
   transform on the payload. It also tells it which heading level to use, so the reading's
   heading sits one level below the message's.
3. The component's transform renders the reading as a table, and the wrapper inserts it below
   the envelope fields.

The result is a single Markdown document:

```markdown
# Message msg-0002

- **Sent at:** 2026-12-02T10:20:00Z
- **Sender:** gateway-01

## Sensor reading

| Property | Value |
| --- | --- |
| Station | ST-042 |
| Temperature | 18.5 °C |
| Relative humidity | 62 % |
```

The first part (down to the sender) comes from the wrapper's transform, and the table from the
component's. You can also see each of those transforms on its own, in the examples of the
[wrapper](bblocks://ogc.bbr.examples.transforms.pluggable-transforms.wrapper) and the
[component](bblocks://ogc.bbr.examples.transforms.pluggable-transforms.component).

## For transform authors

The rest of this page explains how to build this yourself. If you only wanted the general idea,
you can stop here.

### How it works

Every building block has an ID (this one's is
`ogc.bbr.examples.transforms.pluggable-transforms.profile`), and each of its transforms has an ID
of its own within it (here, `to-markdown`). A transform can call any transform of any building
block in the same register (the published collection of building blocks), or in the registers it
imports, with `get_transformer(bblockId, transformId)` in Python, or
`getTransformer(bblockId, transformId)` in Node. The returned function takes the input content,
plus optional *extra metadata*: named values that the called transform can read.

The payload transform is passed to the wrapper in that extra metadata **by reference**: as a
`[bblockId, transformId]` pair (its name, so to speak), not as the function itself. The wrapper
looks it up with `get_transformer` when it reaches the payload. This means the transforms don't
need to be written in the same programming language: here, the wrapper and profile transforms
are Python and the component transform is Node.

In terms of IDs, the walkthrough above is this chain of calls (`a:b` is transform `b` of building
block `a`):

```
profile:to-markdown         (calls the wrapper, passing payload_transform = [component, to-markdown])
  └─ wrapper:to-markdown       (renders the envelope; calls the component for the payload, passing heading_level = 2)
       └─ component:to-markdown   (renders the reading as a table)
```

The profile's transform is just this call:

```python
render_envelope = get_transformer('ogc.bbr.examples.transforms.pluggable-transforms.wrapper', 'to-markdown')
output_data = render_envelope(
    input_data,
    source_mime_type='application/json',
    extra_metadata={
        'payload_transform': ['ogc.bbr.examples.transforms.pluggable-transforms.component', 'to-markdown'],
    },
)
```

Here, `input_data` is the document being transformed (the message), `source_mime_type` says what
format it is in (JSON), and `extra_metadata` tells the wrapper which transform to use for the
payload.

### Applying the pattern

**In the wrapper building block:**

1. Leave the generic part open in the schema (here, `payload` accepts any value).
2. In its transform, handle the fixed part, and read a reference from a metadata entry (here,
   `payload_transform`) to process the generic part with `get_transformer`.
3. Provide a fallback for when no reference is given, so the transform still works on the
   wrapper's own examples.
4. Document the *contract* that a payload transform must follow: what input it gets, what extra
   metadata it receives, and what it must return. Nothing checks this automatically; it is an
   agreement between transforms, so it must be written down. See the
   [wrapper's contract](bblocks://ogc.bbr.examples.transforms.pluggable-transforms.wrapper) for
   an example.

**In the component building block:**

1. Write a transform to the same output format that follows the wrapper's contract. If the
   component's own documents have the same shape as the wrapper's generic part, the same
   transform serves both purposes, as it does here.

**In the profile building block:**

1. In its `bblock.json`, list the wrapper under `isProfileOf`, which declares this building
   block a profile of the wrapper.
2. In its schema, say what the generic part must be. This building block's schema uses JSON
   Schema's `allOf` ("must match all of these") to combine two things: the wrapper's schema, and
   a rule saying that `payload` must match the component's schema. Both are referenced with
   `$ref`, so nothing is copied; see this building block's schema for the exact form.
3. Add a transform that calls the wrapper's transform with the component's transform as the
   reference, as shown above.

### Things to keep in mind

- **The payload transform also runs on its own.** A transform runs automatically on every
  example of its building block whose format (media type, such as `application/json`) is one it
  accepts as input, and there is no way to mark a transform as "only for use by
  other transforms". Here this is what we want, since the component's transform is useful on
  standalone readings. If the generic part had a different shape from the component's own
  documents, a separate transform for it would also run (and probably fail) on the component's
  examples.
- **Only pass plain data through extra metadata**: text, numbers, lists, and the like. The
  called transform may run as a separate program (for example, a Node transform called from a
  Python one), so the values are converted to JSON on the way. That is also why the payload
  transform is passed by its IDs and not as a function.
- **More than one generic part** works the same way: use one metadata entry per part, or a map of
  references.
- **Nesting works too.** The wrapper's transform follows its own contract (it honors
  `heading_level`), so it can itself be plugged into another wrapper's payload: for example, to
  render a message forwarded inside another message.

## Examples

### Envelope carrying a sensor reading
The `to-markdown` transform output combines both building blocks: the envelope section
comes from the wrapper's transform, and the sensor reading table (one heading level
down) from the component's transform.

#### json
```json
{
  "messageId": "msg-0002",
  "sentAt": "2026-12-02T10:20:00Z",
  "sender": "gateway-01",
  "payload": {
    "station": "ST-042",
    "temperature": 18.5,
    "humidity": 62
  }
}

```

## Schema

```yaml
$schema: https://json-schema.org/draft/2020-12/schema
description: A message envelope whose payload is a sensor reading.
allOf:
- $ref: https://ogcincubator.github.io/bblocks-examples/build/annotated/bbr/examples/transforms/pluggable-transforms/wrapper/schema.yaml
- type: object
  properties:
    payload:
      $ref: https://ogcincubator.github.io/bblocks-examples/build/annotated/bbr/examples/transforms/pluggable-transforms/component/schema.yaml
x-bblocks-metadata:
  itemIdentifier: ogc.bbr.examples.transforms.pluggable-transforms.profile
  register: https://ogcincubator.github.io/bblocks-examples/build/register.json
  version: '0.1'
  dateOfLastChange: '2026-12-04'

```

Links to the schema:

* YAML version: [schema.yaml](https://ogcincubator.github.io/bblocks-examples/build/annotated/bbr/examples/transforms/pluggable-transforms/profile/schema.json)
* JSON version: [schema.json](https://ogcincubator.github.io/bblocks-examples/build/annotated/bbr/examples/transforms/pluggable-transforms/profile/schema.yaml)


# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/ogcincubator/bblocks-examples](https://github.com/ogcincubator/bblocks-examples)
* Path: `_sources/transforms/pluggable-transforms/profile`

