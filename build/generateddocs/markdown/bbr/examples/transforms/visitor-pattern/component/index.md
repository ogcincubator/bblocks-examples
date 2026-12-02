
# Visitor pattern - Component (Schema)

`ogc.bbr.examples.transforms.visitor-pattern.component` *v0.1*

A sensor reading with its own Markdown transform. The transform works on standalone readings and also as the payload transform of the 'Visitor pattern - Wrapper' envelope.

[*Status*](http://www.opengis.net/def/status): Under development

## Description

A sensor reading with a `to-markdown` transform that renders it as a Markdown table.

This building block is the **component** in the visitor pattern example described in
[Visitor pattern - Wrapper](bblocks://ogc.bbr.examples.transforms.visitor-pattern.wrapper).

Its `to-markdown` transform follows the wrapper's payload transform contract: it takes a reading
as JSON and honors the optional `heading_level` metadata entry. That lets the same transform
work on standalone readings (this building block's examples) and as the wrapper's payload
transform, as [Visitor pattern - Profile](bblocks://ogc.bbr.examples.transforms.visitor-pattern.profile)
uses it.

The transform is written in Node, while the wrapper's is Python: since the wrapper calls the
payload transform by reference, the two don't need to share a language.

This building block doesn't depend on the wrapper and knows nothing about it, other than
following its contract.

## Examples

### Standalone sensor reading
A reading on its own. The `to-markdown` transform renders it with a top-level heading,
since no `heading_level` is passed.

#### json
```json
{
  "station": "ST-042",
  "temperature": 18.5,
  "humidity": 62
}

```

## Schema

```yaml
$schema: https://json-schema.org/draft/2020-12/schema
description: A single sensor reading.
type: object
required:
- station
- temperature
properties:
  station:
    type: string
  temperature:
    description: Air temperature, in degrees Celsius.
    type: number
  humidity:
    description: Relative humidity, in percent.
    type: number
    minimum: 0
    maximum: 100
x-bblocks-metadata:
  itemIdentifier: ogc.bbr.examples.transforms.visitor-pattern.component
  register: https://ogcincubator.github.io/bblocks-examples/build/register.json
  version: '0.1'
  dateOfLastChange: '2026-12-02'

```

Links to the schema:

* YAML version: [schema.yaml](https://ogcincubator.github.io/bblocks-examples/build/annotated/bbr/examples/transforms/visitor-pattern/component/schema.json)
* JSON version: [schema.json](https://ogcincubator.github.io/bblocks-examples/build/annotated/bbr/examples/transforms/visitor-pattern/component/schema.yaml)


# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/ogcincubator/bblocks-examples](https://github.com/ogcincubator/bblocks-examples)
* Path: `_sources/transforms/visitor-pattern/component`

