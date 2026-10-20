# TsgcUIValidationRuleEvent

kind: event handler type
unit: sgcUICore_Validation

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aRule: TsgcUIValidationRule; aControl: TComponent; const aValue: string; var aValid: Boolean; var aMessage: string) of object
```

