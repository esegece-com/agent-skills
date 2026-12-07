# TsgcVCLToastManager - Example

Extracted from `uNavMailDesk.pas` in the **Navigation/Delphi/00.QuickStart/05.NavMailDesk** demo: the interface `uses` clause, the `TsgcVCLToastManager` instance declarations and the routines that use them.

API reference: [TsgcVCLToastManager](../reference/api/TsgcVCLToastManager.md)
Source demo: `Navigation/Delphi/00.QuickStart/05.NavMailDesk` (file `uNavMailDesk.pas`)

```pascal
uses
  SysUtils, Classes, Graphics, Controls, Forms, StdCtrls, ExtCtrls, ComCtrls,
  // sgc
  sgcNavigation_Model, sgcNavigation_VCL, sgcNavigation_Tabs,
  sgcNavigation_Tabs_VCL, sgcNavigation_Notification, sgcNavigation_Toast_VCL;

    Toasts: TsgcVCLToastManager;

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

