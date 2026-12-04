A sensor reading with a `to-markdown` transform that renders it as a Markdown table.

This building block is the **component** in the pluggable transforms example. For the full
explanation of the pattern, start at
[Pluggable transforms - Sensor reading message (profile)](bblocks://ogc.bbr.examples.transforms.pluggable-transforms.profile).

Its `to-markdown` transform follows the
[wrapper's payload transform contract](bblocks://ogc.bbr.examples.transforms.pluggable-transforms.wrapper):
it takes a reading as JSON and honors the optional `heading_level` metadata entry. That lets the
same transform work on standalone readings (this building block's examples) and as the payload
transform plugged into the wrapper by the profile.

The transform is written in Node, while the wrapper's is Python: since the wrapper calls the
payload transform by reference, the two don't need to share a language.

This building block doesn't depend on the wrapper and knows nothing about it, other than
following its contract.
