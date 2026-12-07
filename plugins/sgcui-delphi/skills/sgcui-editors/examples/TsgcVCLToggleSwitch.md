# TsgcVCLToggleSwitch - Example

Extracted from `frmMain.pas` in the **Editors/Delphi/ToggleSwitch** demo: the interface `uses` clause, the `TsgcVCLToggleSwitch` instance declarations and the routines that use them.

API reference: [TsgcVCLToggleSwitch](../reference/api/TsgcVCLToggleSwitch.md)
Source demo: `Editors/Delphi/ToggleSwitch` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, StdCtrls,
  ExtCtrls,
  // sgc
  sgcUICore_Canvas, sgcUICore_Theme, sgcEditors_ToggleSwitch, sgcEditors_VCL,
  sgcEditors_VCL_ToggleSwitch;

    FAnimated: TsgcVCLToggleSwitch;
    FWifi: TsgcVCLToggleSwitch;
    FBluetooth: TsgcVCLToggleSwitch;
    FPowerSaving: TsgcVCLToggleSwitch;
    FHotspot: TsgcVCLToggleSwitch;
    FNotify: TsgcVCLToggleSwitch;
    FSounds: TsgcVCLToggleSwitch;
    FBadges: TsgcVCLToggleSwitch;
    FCloud: TsgcVCLToggleSwitch;
    FSync: TsgcVCLToggleSwitch;
    FLicensed: TsgcVCLToggleSwitch;
    FBeta: TsgcVCLToggleSwitch;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  FCount := 0;
  FUpdating := True;
  try
    // connectivity: the caption on the right of the track (the default)
    FWifi := DoAddSwitch(pnlCard, 'Wi-Fi', 20, 48, 300, tscpRight);
    FBluetooth := DoAddSwitch(pnlCard, 'Bluetooth', 20, 84, 300, tscpRight);
    FPowerSaving := DoAddSwitch(pnlCard, 'Power saving (ShowText)', 20, 120,
      300, tscpRight);
    FPowerSaving.ShowText := True;
    FPowerSaving.SwitchWidth := 56;
    FHotspot := DoAddSwitch(pnlCard, 'Hotspot (custom colours)', 20, 156, 300,
      tscpRight);
    FHotspot.TrackOnColor := $FF16A34A;
    FHotspot.ThumbColor := $FFF0FDF4;
    // notifications: the caption on the left of the track
    FNotify := DoAddSwitch(pnlCard, 'Notifications', 380, 48, 300, tscpLeft);
    FSounds := DoAddSwitch(pnlCard, 'Sounds', 380, 84, 300, tscpLeft);
    FBadges := DoAddSwitch(pnlCard, 'Badges on the icon', 380, 120, 300,
      tscpLeft);
    // rules: a veto in OnChanging, a read only switch and a disabled one
    FCloud := DoAddSwitch(pnlCard, 'Cloud backup', 20, 264, 300, tscpRight);
    FSync := DoAddSwitch(pnlCard, 'Auto sync every hour', 20, 300, 300,
      tscpRight);
    FLicensed := DoAddSwitch(pnlCard, 'Licensed (ReadOnly)', 380, 264, 300,
      tscpLeft);
    FLicensed.ReadOnly := True;
    FBeta := DoAddSwitch(pnlCard, 'Beta features (disabled)', 380, 300, 300,
      tscpLeft);
    FBeta.Enabled := False;
    // the Animated switch of the top bar
    FAnimated := DoAddSwitch(pnlTop, 'Animated', 210, 8, 120, tscpRight);
    FAnimated.OnChange := OnAnimatedChange;
    FAnimated.OnChanging := nil;
    DoDefaults;
    FAnimated.Checked := True;
  finally
    FUpdating := False;
  end;
  cbTheme.ItemIndex := 1;
  DoApplyTheme(utLight);
  lblStatus.Caption :=
    'Click a switch, press Space on the focused one or use Toggle Wi-Fi.';
end;

function TFormMain.DoAddSwitch(aParent: TWinControl; const aCaption: string;
  aLeft, aTop, aWidth: Integer;
  aPosition: TsgcToggleSwitchCaptionPosition): TsgcVCLToggleSwitch;
begin
  Result := TsgcVCLToggleSwitch.Create(Self);
  Result.Parent := aParent;
  Result.SetBounds(aLeft, aTop, aWidth, 28);
  Result.Caption := aCaption;
  Result.CaptionPosition := aPosition;
  Result.OnChange := OnSwitchChange;
  Result.OnChanging := OnSwitchChanging;
  FSwitches[FCount] := Result;
  Inc(FCount);
end;

procedure TFormMain.DoDefaults;
begin
  FWifi.Checked := True;
  FBluetooth.Checked := False;
  FPowerSaving.Checked := True;
  FHotspot.Checked := True;
  FNotify.Checked := True;
  FSounds.Checked := True;
  FBadges.Checked := False;
  FCloud.Checked := True;
  FSync.Checked := True;
  FLicensed.Checked := True;
  FBeta.Checked := False;
end;

procedure TFormMain.btnToggleWifiClick(Sender: TObject);
begin
  // Toggle is a change by the user: OnChanging runs first
  if not FWifi.Toggle then
    lblStatus.Caption := 'Wi-Fi did not change.';
end;

procedure TFormMain.OnSwitchChange(Sender: TObject);
var
  oSwitch: TsgcVCLToggleSwitch;
begin
  if FUpdating then
    Exit;
  oSwitch := Sender as TsgcVCLToggleSwitch;
  if oSwitch.Checked then
    lblStatus.Caption := 'Last change: ' + oSwitch.Caption + ' is on.'
  else
    lblStatus.Caption := 'Last change: ' + oSwitch.Caption + ' is off.';
end;

procedure TFormMain.OnSwitchChanging(Sender: TObject; NewValue: Boolean;
  var Allow: Boolean);
begin
  // the rule: Cloud backup stays on while Auto sync is on
  if (Sender = FCloud) and not NewValue and FSync.Checked then
  begin
    Allow := False;
    lblStatus.Caption :=
      'Cloud backup can not be turned off while Auto sync every hour is on.';
  end;
end;

procedure TFormMain.OnAnimatedChange(Sender: TObject);
var
  i: Integer;
begin
  for i := 0 to FCount - 1 do
    FSwitches[i].Animated := FAnimated.Checked;
  if not FUpdating then
    OnSwitchChange(Sender);
end;

```

