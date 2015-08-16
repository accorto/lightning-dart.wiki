## Design Principles

### element

Every UI component has a top level **element** (extending HtmlElement), e.g.

    /// Popover element
    final DivElement element = new DivElement()
      ..classes.add(C_DIALOG)
      ..attributes[Html0.ROLE] = Html0.ROLE_DIALOG;

i.e. the element is the actual HtmlElement, the component class is the functionality wrapper.
 
Depending on the component, nested components might be private - or public for extensibility.

### C_ css class constants

The css class names are defined in the component via static constants, e.g.

    static const String C_DIALOG = "slds-dialog";


### idPrefix

In general, UI components have a **idPrefix**. It's optional, but eases automated testing.

You usually set the idPrefix on container level and it will 'hand down' the prefix, sometimes with some appendix (e.g. row number, etc)

If the component has a name, the actual id is `"${idPrefix}-${name}"`


