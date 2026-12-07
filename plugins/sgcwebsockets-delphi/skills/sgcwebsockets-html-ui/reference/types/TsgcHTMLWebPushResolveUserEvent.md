# TsgcHTMLWebPushResolveUserEvent

kind: event handler type
unit: sgcHTML_WebPush

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aCookieHeader: string; const aHeaders: TStrings; const aBody: string; var aUserID: string; var aAllowed: Boolean) of object
```

