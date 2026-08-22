# TsgcAuthenticodeVerifier - Example

Extracted from `frmMain.pas` in the **Authenticode** demo: the interface `uses` clause, the `TsgcAuthenticodeVerifier` instance declarations and the routines that use them.

API reference: [TsgcAuthenticodeVerifier](../reference/api/TsgcAuthenticodeVerifier.md)
Source demo: `Authenticode` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes,
  Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, ComCtrls,
  // sgcSign
  sgcSign_Types, sgcSign_Interfaces,
  sgcSign_Authenticode,
  sgcSign_KeyProvider_WinCertStore, sgcSign_KeyProvider_PFX,
  sgcSign_TSA;

  oVerifier: TsgcAuthenticodeVerifier;

{ ... truncated, see the full demo at Authenticode/frmMain.pas }
```

