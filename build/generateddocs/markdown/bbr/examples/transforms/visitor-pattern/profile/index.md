
# Visitor pattern - Profile (Schema)

`ogc.bbr.examples.transforms.visitor-pattern.profile` *v0.1*

A profile of 'Visitor pattern - Wrapper' whose payload is a 'Visitor pattern - Component' sensor reading. Its Markdown transform reuses the wrapper's transform and passes the component's transform as the payload transform.

[*Status*](http://www.opengis.net/def/status): Under development

## Description

A message envelope whose payload is a sensor reading.

This building block is the **profile** in the visitor pattern example described in
[Visitor pattern - Wrapper](bblocks://ogc.bbr.examples.transforms.visitor-pattern.wrapper):

- Its schema is the wrapper's schema with `payload` constrained to
  [Visitor pattern - Component](bblocks://ogc.bbr.examples.transforms.visitor-pattern.component).
- Its `to-markdown` transform contains no rendering logic of its own. It calls the wrapper's
  `to-markdown` transform and passes the component's `to-markdown` transform as the payload
  transform, so the output is the envelope rendered by the wrapper with the reading table
  rendered by the component inside it.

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
- $ref: https://ogcincubator.github.io/bblocks-examples/build/annotated/bbr/examples/transforms/visitor-pattern/wrapper/schema.yaml
- type: object
  properties:
    payload:
      $ref: https://ogcincubator.github.io/bblocks-examples/build/annotated/bbr/examples/transforms/visitor-pattern/component/schema.yaml
x-bblocks-metadata:
  itemIdentifier: ogc.bbr.examples.transforms.visitor-pattern.profile
  register: https://ogcincubator.github.io/bblocks-examples/build/register.json
  version: '0.1'
  dateOfLastChange: '2026-12-02'

```

Links to the schema:

* YAML version: [schema.yaml](https://ogcincubator.github.io/bblocks-examples/build/annotated/bbr/examples/transforms/visitor-pattern/profile/schema.json)
* JSON version: [schema.json](https://ogcincubator.github.io/bblocks-examples/build/annotated/bbr/examples/transforms/visitor-pattern/profile/schema.yaml)


# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/ogcincubator/bblocks-examples](https://github.com/ogcincubator/bblocks-examples)
* Path: `_sources/transforms/visitor-pattern/profile`

