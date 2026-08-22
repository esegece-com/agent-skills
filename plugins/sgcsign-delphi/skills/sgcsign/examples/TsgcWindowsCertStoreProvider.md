# TsgcWindowsCertStoreProvider - Example

Extracted from `frmMain.pas` in the **Authenticode** demo: the interface `uses` clause, the `TsgcWindowsCertStoreProvider` instance declarations and the routines that use them.

API reference: [TsgcWindowsCertStoreProvider](../reference/api/TsgcWindowsCertStoreProvider.md)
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

  oWin: TsgcWindowsCertStoreProvider;

{ ... truncated, see the full demo at Authenticode/frmMain.pas }
```

