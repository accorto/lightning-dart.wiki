Initially, we tried to limit the scope to just the UI components, but for many components to be usable, we had to include basic data binding.

## API

### EditorI - Base Class

Defines general editor API, e.g.

    String get value;
    void set value (String newValue);

and manages value changes via

    String get valueOriginal{}
    void set valueOriginal (String newValue){}
    String get defaultValue;
    void set defaultValue (String newValue);
    bool get changed{}

and validation via

    bool doValidate();
    ValidityState validationState;

as well the difference between value and display (e.g. Id, Lookup)

    bool get valueRendered; // is it a lookup?
    String get valueDisplay; // get the current display value
    String render(String newValue, bool setValidity);

The **value** for text data is the text, for

- lookups (select): the value (vs. display)
- date: time in ms - to avoid date localization issues
- duration: xml duration

The Editor maintains the meta data via the class **DColumn**, which is also the source for info like label, help, etc. 

The base **data binding** is via get/set value methods.

Use DRecord/DEntry for Forms



 