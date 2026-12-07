# TsgcVCLValidationSummary - Example

Extracted from `uEditorValidation.pas` in the **Editors/Delphi/00.QuickStart/04.EditorValidation** demo: the interface `uses` clause, the `TsgcVCLValidationSummary` instance declarations and the routines that use them.

API reference: [TsgcVCLValidationSummary](../reference/api/TsgcVCLValidationSummary.md)
Source demo: `Editors/Delphi/00.QuickStart/04.EditorValidation` (file `uEditorValidation.pas`)

```pascal
uses
  SysUtils, Classes, Controls, Forms, StdCtrls, Dialogs,
  // sgc
  sgcUICore_Validation, sgcUICore_Validation_VCL, sgcEditors_VCL,
  sgcEditors_VCL_Value, sgcEditors_VCL_Mask, sgcEditors_VCL_Lookup;

    vsmErrors: TsgcVCLValidationSummary;

```

