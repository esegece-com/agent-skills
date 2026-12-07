# TsgcHTMLFormValidateEvent

kind: event handler type
unit: sgcHTML_Component_Form

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aField: TsgcHTMLFormField; aRule: TsgcHTMLFormFieldRule; const aValue: string; const aParams: TStrings; var aValid: Boolean; var aMessage: string) of object
```

