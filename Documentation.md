## Design Principles

### element

Every UI component has a top level **element** (extending HtmlElement, e.g.
'''
  /// Popover element
  final DivElement element = new DivElement()
    ..classes.add(C_DIALOG)
    ..attributes[Html0.ROLE] = Html0.ROLE_DIALOG;
'''

Depending on the component, nested components might be private - or public for extensibility.

### idPrefix

In general, UI components have a **idPrefix**. It's optional, but eases automated testing.

You usually set the idPrefix on container level and it will 'hand down' the prefix, sometimes with some appendix (e.g. row number, etc)

If the component has a name, the actual id is `"${idPrefix}-${name}"`


