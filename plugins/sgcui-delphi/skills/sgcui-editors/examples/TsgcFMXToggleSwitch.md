# TsgcFMXToggleSwitch - Example

Extracted from `frmMain.pas` in the **Editors/FMX/ToggleSwitch** demo: the interface `uses` clause, the `TsgcFMXToggleSwitch` instance declarations and the routines that use them.

API reference: [TsgcFMXToggleSwitch](../reference/api/TsgcFMXToggleSwitch.md)
Source demo: `Editors/FMX/ToggleSwitch` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.StdCtrls, FMX.Objects,
  FMX.Layouts, FMX.ListBox, FMX.Graphics, FMX.Controls.Presentation,
  // sgc
  sgcUICore_Theme, sgcEditors_ToggleSwitch, sgcEditors_FMX,
  sgcEditors_FMX_ToggleSwitch;

    FAnimated: TsgcFMXToggleSwitch;
    FWifi: TsgcFMXToggleSwitch;
    FBluetooth: TsgcFMXToggleSwitch;
    FPowerSaving: TsgcFMXToggleSwitch;
    FHotspot: TsgcFMXToggleSwitch;
    FNotify: TsgcFMXToggleSwitch;
    FSounds: TsgcFMXToggleSwitch;
    FBadges: TsgcFMXToggleSwitch;
    FCloud: TsgcFMXToggleSwitch;
    FSync: TsgcFMXToggleSwitch;
    FLicensed: TsgcFMXToggleSwitch;
    FBeta: TsgcFMXToggleSwitch;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  FCount := 0;
  FUpdating := True;
  try
    // connectivity: the caption on the right of the track (the default)
    FWifi := DoAddSwitch(rctCard, 'Wi-Fi', 20, 48, 300, tscpRight);
    FBluetooth := DoAddSwitch(rctCard, 'Bluetooth', 20, 84, 300, tscpRight);
    FPowerSaving := DoAddSwitch(rctCard, 'Power saving (ShowText)', 20, 120,
      300, tscpRight);
    FPowerSaving.ShowText := True;
    FPowerSaving.SwitchWidth := 56;
    FHotspot := DoAddSwitch(rctCard, 'Hotspot (custom colours)', 20, 156, 300,
      tscpRight);
    FHotspot.TrackOnColor := $FF16A34A;
    FHotspot.ThumbColor := $FFF0FDF4;
    // notifications: the caption on the left of the track
    FNotify := DoAddSwitch(rctCard, 'Notifications', 380, 48, 300, tscpLeft);
    FSounds := DoAddSwitch(rctCard, 'Sounds', 380, 84, 300, tscpLeft);
    FBadges := DoAddSwitch(rctCard, 'Badges on the icon', 380, 120, 300,
      tscpLeft);
    // rules: a veto in OnChanging, a read only switch and a disabled one
    FCloud := DoAddSwitch(rctCard, 'Cloud backup', 20, 264, 300, tscpRight);
    FSync := DoAddSwitch(rctCard, 'Auto sync every hour', 20, 300, 300,
      tscpRight);
    FLicensed := DoAddSwitch(rctCard, 'Licensed (ReadOnly)', 380, 264, 300,
      tscpLeft);
    FLicensed.ReadOnly := True;
    FBeta := DoAddSwitch(rctCard, 'Beta features (disabled)', 380, 300, 300,
      tscpLeft);
    FBeta.Enabled := False;
    // the Animated switch of the top bar
    FAnimated := DoAddSwitch(rctTop, 'Animated', 210, 8, 120, tscpRight);
    FAnimated.OnChange := OnAnimatedChange;
    FAnimated.OnChanging := nil;
    DoDefaults;
    FAnimated.Checked := True;
  finally
    FUpdating := False;
  end;
  cbTheme.ItemIndex := 1;
  DoApplyTheme(utLight);
  lblStatus.Text :=
    'Click a switch, press Space on the focused one or use Toggle Wi-Fi.';
end;

function TFormMain.DoAddSwitch(aParent: TFmxObject; const aCaption: string;
  aLeft, aTop, aWidth: Single;
  aPosition: TsgcToggleSwitchCaptionPosition): TsgcFMXToggleSwitch;
begin
  Result := TsgcFMXToggleSwitch.Create(Self);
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
    lblStatus.Text := 'Wi-Fi did not change.';
end;

procedure TFormMain.OnSwitchChange(Sender: TObject);
var
  oSwitch: TsgcFMXToggleSwitch;
begin
  if FUpdating then
    Exit;
  oSwitch := Sender as TsgcFMXToggleSwitch;
  if oSwitch.Checked then
    lblStatus.Text := 'Last change: ' + oSwitch.Caption + ' is on.'
  else
    lblStatus.Text := 'Last change: ' + oSwitch.Caption + ' is off.';
end;

procedure TFormMain.OnSwitchChanging(Sender: TObject; NewValue: Boolean;
  var Allow: Boolean);
begin
  // the rule: Cloud backup stays on while Auto sync is on
  if (Sender = FCloud) and not NewValue and FSync.Checked then
  begin
    Allow := False;
    lblStatus.Text :=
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

