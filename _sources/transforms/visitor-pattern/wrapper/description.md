This building block is the **wrapper** in a three-block example of a *visitor-like pattern* for
transforms. A generic building block (here, a message envelope) defines a transform that handles
the parts it knows about, and hands the part it doesn't know about (the payload) to another
transform that whoever calls it gets to choose.

The three building blocks are:

- **Visitor pattern - Wrapper** (this one): the envelope, with a generic `payload` entry, and a
  `to-markdown` transform that renders the envelope and delegates the payload.
- [Visitor pattern - Component](bblocks://ogc.bbr.examples.transforms.visitor-pattern.component):
  a sensor reading, with its own `to-markdown` transform.
- [Visitor pattern - Profile](bblocks://ogc.bbr.examples.transforms.visitor-pattern.profile):
  a profile of the wrapper whose payload is a sensor reading. Its `to-markdown` transform simply
  calls the wrapper's transform, passing the component's transform as the payload transform.

All three transforms produce the same target format (Markdown), so the profile's output is the
wrapper's output with the component's output inside it.

## How it works

Transforms can call other transforms with `get_transformer(bblockId, transformId)` (Python) or
`getTransformer(bblockId, transformId)` (Node). The returned function accepts the input content
plus optional extra metadata, which is merged into the called transform's `metadata`:

```python
fn = get_transformer('some.bblock.id', 'some-transform')
result = fn(content, source_mime_type='application/json', extra_metadata={'key': 'value'})
```

```javascript
const fn = getTransformer('some.bblock.id', 'some-transform');
const result = fn(content, {sourceMimeType: 'application/json', extraMetadata: {key: 'value'}});
```

The pattern builds on this. The caller passes the payload transform to the wrapper **by
reference**, as a `[bblockId, transformId]` pair in the extra metadata, and the wrapper calls
`get_transformer` on that reference when it reaches the payload:

```
profile:to-markdown
  └─ wrapper:to-markdown       (extra_metadata: payload_transform = [component, to-markdown])
       └─ component:to-markdown   (extra_metadata: heading_level = 2)
```

Passing a reference instead of a function means the three transforms don't need to be written
in the same language. In this example the wrapper and profile transforms are Python and the
component transform is Node. The wrapper also doesn't need to know about (or depend on) any
of the building blocks that will fill in its payload: `get_transformer` can reach the
transforms of any building block in the register or its imports.

## The payload transform contract

The wrapper's `to-markdown` transform defines this contract, which a payload transform must
follow:

| | |
| --- | --- |
| **How it is selected** | `payload_transform` metadata entry on the wrapper's transform: a `[bblockId, transformId]` pair. |
| **Input** | The value of `payload`, serialized as JSON (`source_mime_type` is `application/json`). |
| **Extra metadata it receives** | `heading_level`: the Markdown heading level the payload section should start at. |
| **Output** | A Markdown fragment, which the wrapper inserts after the envelope fields. |
| **When none is given** | The wrapper renders the payload as a JSON code block. This is what happens on this building block's own examples. |

The wrapper's transform honors `heading_level` too, so a wrapper can in turn be used as
another wrapper's payload transform.

Nothing enforces this contract: it's an agreement between the wrapper's transform and the
transforms passed to it. When applying this pattern, document the contract in the wrapper,
as is done here.

## Applying the pattern

**In the wrapper building block:**

1. Leave the generic part open in the schema (here, `payload` accepts any value).
2. In the wrapper's transform, handle the fixed part, and read a reference from a metadata
   entry (here, `payload_transform`) to process the generic part with `get_transformer`.
3. Provide a fallback for when no reference is given, so the transform still works on the
   wrapper's own examples.
4. Document the contract: input, extra metadata, expected output.

**In the component building block:**

1. Write a transform to the same target format that follows the wrapper's contract. If the
   component's standalone documents have the same shape as the wrapper's generic part, the
   same transform can serve both purposes, as it does here.

**In the profile building block:**

1. Declare it as `isProfileOf` the wrapper, and constrain the generic part to the component in
   the schema (here, with `allOf` and a `$ref` to each).
2. Add a transform that calls the wrapper's transform with the component's transform as the
   reference:

   ```python
   render_envelope = get_transformer('ogc.bbr.examples.transforms.visitor-pattern.wrapper', 'to-markdown')
   output_data = render_envelope(
       input_data,
       source_mime_type='application/json',
       extra_metadata={
           'payload_transform': ['ogc.bbr.examples.transforms.visitor-pattern.component', 'to-markdown'],
       },
   )
   ```

## Things to keep in mind

- **The payload transform also runs on its own.** A transform is applied to every example
  whose media type matches its inputs, and there is no way to mark a transform as "only for
  use by other transforms". Here this is what we want, since the component's transform is
  meaningful on standalone readings. If the generic part had a different shape from the
  component's own documents, a separate transform for it would also run (and probably fail)
  on the component's examples.
- **Everything passed through extra metadata must be serializable as JSON.** Depending on the
  transform types involved, the call may cross process boundaries, so pass references (IDs),
  not functions or objects.
- **More than one generic part** works the same way: use one metadata entry per part, or a
  map of references.
