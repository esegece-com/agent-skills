# TsgcFMXRating - Example

Extracted from `uHelloEditors.pas` in the **Editors/FMX/00.QuickStart/01.HelloEditors** demo: the interface `uses` clause, the `TsgcFMXRating` instance declarations and the routines that use them.

API reference: [TsgcFMXRating](../reference/api/TsgcFMXRating.md)
Source demo: `Editors/FMX/00.QuickStart/01.HelloEditors` (file `uHelloEditors.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Variants, FMX.Types,
  FMX.Graphics, FMX.Dialogs, FMX.Controls.Presentation, System.Classes,
  FMX.Controls, FMX.Forms, FMX.StdCtrls,
  // sgc
  sgcEditors_FMX, sgcEditors_FMX_Date, sgcEditors_FMX_Value,
  sgcEditors_FMX_Mask;

    rtgService: TsgcFMXRating;

```

