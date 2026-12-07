# TsgcVCLLayoutControl - Example

Extracted from `frmMain.pas` in the **Editors/Delphi/DataForm** demo: the interface `uses` clause, the `TsgcVCLLayoutControl` instance declarations and the routines that use them.

API reference: [TsgcVCLLayoutControl](../reference/api/TsgcVCLLayoutControl.md)
Source demo: `Editors/Delphi/DataForm` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  StdCtrls, ExtCtrls, ComCtrls, Mask, TypInfo, DB, DBClient,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
{$IF CompilerVersion >= 23}
  Registry, Vcl.Themes, Vcl.Styles,
{$IFEND}
{$IF CompilerVersion >= 31}
  System.Generics.Collections, System.Net.HttpClient, System.Net.URLClient,
  System.JSON,
{$IFEND}
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_VCL, sgcUICore_AI, sgcEditors_Types,
  sgcEditors_VCL, sgcEditors_VCL_Value, sgcEditors_VCL_Mask,
  sgcEditors_VCL_Date, sgcEditors_VCL_Memo, sgcEditors_Layout,
  sgcEditors_VCL_Layout, sgcEditors_DataForm, sgcEditors_VCL_DataForm;

    layMain: TsgcVCLLayoutControl;

{ ... truncated, see the full demo at Editors/Delphi/DataForm/frmMain.pas }
```

