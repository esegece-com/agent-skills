# TsgcFMXCurrencyEdit - Example

Extracted from `uHelloEditors.pas` in the **Editors/FMX/00.QuickStart/01.HelloEditors** demo: the interface `uses` clause, the `TsgcFMXCurrencyEdit` instance declarations and the routines that use them.

API reference: [TsgcFMXCurrencyEdit](../reference/api/TsgcFMXCurrencyEdit.md)
Source demo: `Editors/FMX/00.QuickStart/01.HelloEditors` (file `uHelloEditors.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Variants, FMX.Types,
  FMX.Graphics, FMX.Dialogs, FMX.Controls.Presentation, System.Classes,
  FMX.Controls, FMX.Forms, FMX.StdCtrls,
  // sgc
  sgcEditors_FMX, sgcEditors_FMX_Date, sgcEditors_FMX_Value,
  sgcEditors_FMX_Mask;

    curPrice: TsgcFMXCurrencyEdit;

```

