# TsgcDiagramStatusBinding - Example

Extracted from `frmMain.pas` in the **Diagram/Delphi/NetworkStatus** demo: the interface `uses` clause, the `TsgcDiagramStatusBinding` instance declarations and the routines that use them.

API reference: [TsgcDiagramStatusBinding](../reference/api/TsgcDiagramStatusBinding.md)
Source demo: `Diagram/Delphi/NetworkStatus` (file `frmMain.pas`)

```pascal
uses
  Types, Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms,
  StdCtrls, ExtCtrls, Dialogs, Variants,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcUICore_Canvas, sgcUICore_Theme_VCL, sgcDiagram_Types, sgcDiagram_Model,
  sgcDiagram_Stencil, sgcDiagram_Status, sgcDiagram_VCL;

    FBinding: TsgcDiagramStatusBinding;
    stbNetwork: TsgcDiagramStatusBinding;

{ ... truncated, see the full demo at Diagram/Delphi/NetworkStatus/frmMain.pas }
```

