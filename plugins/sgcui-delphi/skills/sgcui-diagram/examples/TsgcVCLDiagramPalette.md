# TsgcVCLDiagramPalette - Example

Extracted from `frmMain.pas` in the **Diagram/Delphi/BPMNEditor** demo: the interface `uses` clause, the `TsgcVCLDiagramPalette` instance declarations and the routines that use them.

API reference: [TsgcVCLDiagramPalette](../reference/api/TsgcVCLDiagramPalette.md)
Source demo: `Diagram/Delphi/BPMNEditor` (file `frmMain.pas`)

```pascal
uses
  Types, Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms,
  StdCtrls, ExtCtrls, Dialogs,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcDiagram_Types, sgcDiagram_Model, sgcDiagram_Palette,
  sgcDiagram_Controller, sgcDiagram_Access, sgcDiagram_Render,
  sgcDiagram_Stencil, sgcDiagram_Import, sgcDiagram_VCL;

    palDiagram: TsgcVCLDiagramPalette;

{ ... truncated, see the full demo at Diagram/Delphi/BPMNEditor/frmMain.pas }
```

