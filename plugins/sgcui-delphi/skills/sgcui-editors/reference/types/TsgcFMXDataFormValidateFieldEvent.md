# TsgcFMXDataFormValidateFieldEvent

kind: event handler type
unit: sgcEditors_FMX_DataForm

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aField: TsgcDataFormField; const aValue: string; var aValid: Boolean; var aMessage: string) of object
```

