# TsgcUserOnFindUser

kind: event handler type
unit: sgcHTTP_REST_Server_Users

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aUsername: string; var aUser: TsgcUserInfo; var Found: Boolean) of object
```

