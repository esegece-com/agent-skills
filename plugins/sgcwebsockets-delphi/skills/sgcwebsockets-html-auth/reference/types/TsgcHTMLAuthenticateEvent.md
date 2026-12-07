# TsgcHTMLAuthenticateEvent

kind: event handler type
unit: sgcHTML_Auth

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aUser, aPassword: string; var aAccept: Boolean; var aUserID, aDisplayName: string; const aRoles: TStrings) of object
```

