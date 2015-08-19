Initially, we tried to limit the scope to just the UI components, but for many components to be usable, we had to include basic data binding.

## API

The main presentation classes are

    EditorI - API definition
    - LEditor - Defines Layout
      - Checkbox - label part of field 
      - LEditorStd - Layout with label and field
        - LInput - input based editor
        - LSelect - list selection
        - LLookup - selection

The main meta classes are

    DTable - table definition
    - DColumn - column info

The data classes are

    DRecord - record data
    - DEntry - data entry = column value

    DataRecord - functionality wrapper for DRecord

The "D" Classes are generated from Protocol Buffers - https://developers.google.com/protocol-buffers - and basically just have set/get methods. Protocol buffers are a language-neutral, platform-neutral extensible mechanism for serializing structured data and very efficient + performant.
 

### EditorI - Base Class

Defines general editor API regardless of kind (input, select, lookup, ...)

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



 