# TsgcHTMLSessionStore

kind: class
unit: sgcHTML_Session

## Methods

```pascal
function Get(const aID: string): TsgcHTMLSession;
procedure Put(const aSession: TsgcHTMLSession);
function Delete(const aID: string): Boolean;
function Touch(const aID: string): Boolean;
function Sweep(aIdleTimeout, aAbsoluteTimeout: Integer): Integer;
function DeleteUser(const aUserID: string): Integer;
procedure PutRememberToken(const aSelector, aVerifierHash, aUserID: string; aExpiresAt: TDateTime);
function GetRememberToken(const aSelector: string; out aVerifierHash, aUserID: string; out aExpiresAt: TDateTime): Boolean;
function DeleteRememberToken(const aSelector: string): Boolean;
```

