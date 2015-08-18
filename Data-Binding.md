Initially, we tried to limit the scope to just the UI components, but for many components to be usable, we had to include basic data binding.

## Basic API

The basic editor API 

    // Get/Set Value
    String get value;
    void set value (String newValue);

    // Data Context variable (read)
    DRecord record;
    // Callback from controller that data context relevant to the editor has changed 
    void recordChanged();
    // Callback to the controller that the editor's value has changed
 


The **value** for text data is the text, for

- lookups (select): the value (vs. display)
- date: time in ms - to avoid date localization issues
- duration: xml duration

## Composition API

 