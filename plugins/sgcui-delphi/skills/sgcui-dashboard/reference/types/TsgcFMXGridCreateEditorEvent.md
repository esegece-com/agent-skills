# TsgcFMXGridCreateEditorEvent

kind: event handler type
unit: sgcGrid_FMX

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aRow, aCol: Integer; aKind: TsgcGridEditorKind; var aEditor: TControl) of object
```

