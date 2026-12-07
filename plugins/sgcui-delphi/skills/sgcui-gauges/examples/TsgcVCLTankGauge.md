# TsgcVCLTankGauge - Example

Extracted from `HMI_Main.pas` in the **Suite/Delphi/HMI** demo: the interface `uses` clause, the `TsgcVCLTankGauge` instance declarations and the routines that use them.

API reference: [TsgcVCLTankGauge](../reference/api/TsgcVCLTankGauge.md)
Source demo: `Suite/Delphi/HMI` (file `HMI_Main.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, StdCtrls,
  ExtCtrls, Menus,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcUICore_Canvas, sgcUICore_Theme, sgcUICore_Theme_VCL, sgcUICore_ISA101,
  sgcGauges_Tank, sgcGauges_Symbol, sgcGauges_VCL, sgcDiagram_Types,
  sgcDiagram_Model, sgcDiagram_Status, sgcDiagram_VCL, sgcGrid_Alarm,
  sgcGrid_AlarmLink, sgcGrid_AlarmMenu_VCL, sgcGrid_VCL, sgcEditors_NumPad,
  sgcEditors_VCL_NumPad, HMI_Sim;

    gTank1: TsgcVCLTankGauge;
    gTank2: TsgcVCLTankGauge;

{ ... truncated, see the full demo at Suite/Delphi/HMI/HMI_Main.pas }
```

