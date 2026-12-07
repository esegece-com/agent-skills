# TsgcVCLDataForm - Example

Extracted from `uEditorContactsApp.pas` in the **Editors/Delphi/00.QuickStart/05.EditorContactsApp** demo: the interface `uses` clause, the `TsgcVCLDataForm` instance declarations and the routines that use them.

API reference: [TsgcVCLDataForm](../reference/api/TsgcVCLDataForm.md)
Source demo: `Editors/Delphi/00.QuickStart/05.EditorContactsApp` (file `uEditorContactsApp.pas`)

```pascal
uses
  SysUtils, Classes, Controls, Forms, DBGrids, DB, DBClient,
  // sgc
  sgcEditors_Layout, sgcEditors_VCL_Layout, sgcEditors_DataForm,
  sgcEditors_VCL_DataForm;

    dfContact: TsgcVCLDataForm;

```

