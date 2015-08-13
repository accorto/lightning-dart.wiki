## Design Principles

### idPrefix

In general, UI components have a **idPrefix**. It's optional, but eases automated testing.

You usually set the idPrefix on container level and it will 'hand down' the prefix, sometimes with some appendix (e.g. row number, etc)

If the component has a name, the actual id is `"${idPrefix}-${name}"`


