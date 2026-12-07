# TsgcFMXToastManager - Example

Extracted from `uNavMailDesk.pas` in the **Navigation/FMX/00.QuickStart/05.NavMailDesk** demo: the interface `uses` clause, the `TsgcFMXToastManager` instance declarations and the routines that use them.

API reference: [TsgcFMXToastManager](../reference/api/TsgcFMXToastManager.md)
Source demo: `Navigation/FMX/00.QuickStart/05.NavMailDesk` (file `uNavMailDesk.pas`)

```pascal
uses
  System.Types, System.UITypes, System.Variants, FMX.Types, FMX.Dialogs,
  FMX.Controls.Presentation, FMX.Grid, FMX.Grid.Style, System.Rtti, FMX.Objects,
  FMX.Memo, FMX.ScrollBox, FMX.Memo.Types, System.SysUtils, System.Classes,
  FMX.Graphics, FMX.Controls, FMX.Forms, FMX.StdCtrls,
  // sgc
  sgcNavigation_Model, sgcNavigation_FMX, sgcNavigation_Tabs,
  sgcNavigation_Tabs_FMX, sgcNavigation_Notification,
  sgcNavigation_Toast_FMX;

    Toasts: TsgcFMXToastManager;

procedure TfrmNavMailDesk.tmrNewMailTimer(Sender: TObject);
begin
  tmrNewMail.Enabled := False;
  DoAddMail(CS_CUSTOMERS, 'Kenji Sato', 'Order confirmed',
    'We confirm the order of 25 licences.', True);
  DoUpdateBadges;
  if Nav.SelectedIndex = CS_CUSTOMERS then
    DoFillList;
  { a toast in the corner of the form, closed after Duration milliseconds }
  Toasts.Show('New message', 'Kenji Sato: Order confirmed', nsvInfo);
end;

```

