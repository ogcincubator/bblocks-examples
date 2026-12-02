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
