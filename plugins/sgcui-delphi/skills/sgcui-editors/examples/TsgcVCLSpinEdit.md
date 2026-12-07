# TsgcVCLSpinEdit - Example

Extracted from `uHelloEditors.pas` in the **Editors/Delphi/00.QuickStart/01.HelloEditors** demo: the interface `uses` clause, the `TsgcVCLSpinEdit` instance declarations and the routines that use them.

API reference: [TsgcVCLSpinEdit](../reference/api/TsgcVCLSpinEdit.md)
Source demo: `Editors/Delphi/00.QuickStart/01.HelloEditors` (file `uHelloEditors.pas`)

```pascal
uses
  Classes, Controls, Forms, StdCtrls,
  // sgc
  sgcEditors_VCL, sgcEditors_VCL_Date, sgcEditors_VCL_Value,
  sgcEditors_VCL_Mask;

    spnQuantity: TsgcVCLSpinEdit;

```

