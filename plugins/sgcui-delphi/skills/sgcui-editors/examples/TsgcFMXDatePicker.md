# TsgcFMXDatePicker - Example

Extracted from `uHelloEditors.pas` in the **Editors/FMX/00.QuickStart/01.HelloEditors** demo: the interface `uses` clause, the `TsgcFMXDatePicker` instance declarations and the routines that use them.

API reference: [TsgcFMXDatePicker](../reference/api/TsgcFMXDatePicker.md)
Source demo: `Editors/FMX/00.QuickStart/01.HelloEditors` (file `uHelloEditors.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Variants, FMX.Types,
  FMX.Graphics, FMX.Dialogs, FMX.Controls.Presentation, System.Classes,
  FMX.Controls, FMX.Forms, FMX.StdCtrls,
  // sgc
  sgcEditors_FMX, sgcEditors_FMX_Date, sgcEditors_FMX_Value,
  sgcEditors_FMX_Mask;

    dtpDelivery: TsgcFMXDatePicker;

```

