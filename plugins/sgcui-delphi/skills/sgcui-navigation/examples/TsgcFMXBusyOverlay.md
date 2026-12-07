# TsgcFMXBusyOverlay - Example

Extracted from `frmMain.pas` in the **Navigation/FMX/Dialogs** demo: the interface `uses` clause, the `TsgcFMXBusyOverlay` instance declarations and the routines that use them.

API reference: [TsgcFMXBusyOverlay](../reference/api/TsgcFMXBusyOverlay.md)
Source demo: `Navigation/FMX/Dialogs` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.StdCtrls,
  FMX.Layouts, FMX.ListBox, FMX.Edit, FMX.Memo,
{$IFDEF DXE7}
  FMX.Controls.Presentation,
{$ENDIF}
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_FMX, sgcUICore_ISA101, sgcUICore_Lang,
  sgcNavigation_Dialog, sgcNavigation_Dialog_FMX, sgcNavigation_Busy,
  sgcNavigation_Busy_FMX;

    bsyPanel: TsgcFMXBusyOverlay;
    bsyForm: TsgcFMXBusyOverlay;

procedure TFormMain.btnBusyPanelClick(Sender: TObject);
begin
  if bsyPanel.IsBusy then
    Exit;
  bsyPanel.Progress := 0;
  bsyPanel.RunAsync(DoWork, DoPanelDone, 'Working');
end;

procedure TFormMain.btnBusyFormClick(Sender: TObject);
begin
  if bsyForm.IsBusy then
    Exit;
  bsyForm.Progress := 0;
{$IF DEFINED(ANDROID) OR DEFINED(IOS)}
  bsyForm.RunAsync(DoWork, DoFormDone, 'Working');
{$ELSE}
  // blocking on desktop: Run returns once the worker ended
  DoFormDone(bsyForm.Run(DoWork, 'Working'));
{$IFEND}
end;

```

