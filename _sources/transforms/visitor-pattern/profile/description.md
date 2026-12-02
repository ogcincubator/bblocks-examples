A message envelope whose payload is a sensor reading.

This building block is the **profile** in the visitor pattern example described in
[Visitor pattern - Wrapper](bblocks://ogc.bbr.examples.transforms.visitor-pattern.wrapper):

- Its schema is the wrapper's schema with `payload` constrained to
  [Visitor pattern - Component](bblocks://ogc.bbr.examples.transforms.visitor-pattern.component).
- Its `to-markdown` transform contains no rendering logic of its own. It calls the wrapper's
  `to-markdown` transform and passes the component's `to-markdown` transform as the payload
  transform, so the output is the envelope rendered by the wrapper with the reading table
  rendered by the component inside it.
