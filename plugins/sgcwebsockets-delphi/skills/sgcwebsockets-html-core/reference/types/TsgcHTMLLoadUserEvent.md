# TsgcHTMLLoadUserEvent

kind: event handler type
unit: sgcHTML_Auth

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aUserID: string; var aFound: Boolean; var aDisplayName: string; const aRoles: TStrings) of object
```

