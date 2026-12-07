# TsgcFMXValidationSummary - Example

Extracted from `uEditorValidation.pas` in the **Editors/FMX/00.QuickStart/04.EditorValidation** demo: the interface `uses` clause, the `TsgcFMXValidationSummary` instance declarations and the routines that use them.

API reference: [TsgcFMXValidationSummary](../reference/api/TsgcFMXValidationSummary.md)
Source demo: `Editors/FMX/00.QuickStart/04.EditorValidation` (file `uEditorValidation.pas`)

```pascal
uses
  System.Types, System.UITypes, System.Variants, FMX.Types, FMX.Graphics,
  FMX.Controls.Presentation, FMX.Edit, System.SysUtils, System.Classes,
  FMX.Controls, FMX.Forms, FMX.StdCtrls, FMX.Dialogs,
  // sgc
  sgcUICore_Validation, sgcUICore_Validation_FMX, sgcEditors_FMX,
  sgcEditors_FMX_Value, sgcEditors_FMX_Mask, sgcEditors_FMX_Lookup;

    vsmErrors: TsgcFMXValidationSummary;

```

