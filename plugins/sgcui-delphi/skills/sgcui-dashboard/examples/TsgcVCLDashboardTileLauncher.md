# TsgcVCLDashboardTileLauncher - Example

Extracted from `frmMain.pas` in the **Dashboard/Delphi/TileLauncher** demo: the interface `uses` clause, the `TsgcVCLDashboardTileLauncher` instance declarations and the routines that use them.

API reference: [TsgcVCLDashboardTileLauncher](../reference/api/TsgcVCLDashboardTileLauncher.md)
Source demo: `Dashboard/Delphi/TileLauncher` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
  // sgc
  sgcUICore_Canvas, sgcUICore_Theme, sgcUICore_Theme_VCL,
  sgcDashboard_TileLauncher, sgcDashboard_TileLauncher_VCL;

    FLauncher: TsgcVCLDashboardTileLauncher;

procedure TFormMain.DoCreateLauncher;
begin
  FLauncher := TsgcVCLDashboardTileLauncher.Create(Self);
  FLauncher.Parent := Self;
  FLauncher.Align := alClient;
  FLauncher.ShowHint := True;
  FLauncher.OnTileClick := OnTileClickEvent;
  FLauncher.BeginUpdate;
  try
    FLauncher.Groups.Add.Caption := 'Apps';
    FLauncher.Groups.Add.Caption := 'Reports';
    FLauncher.Groups.Add.Caption := 'Admin';
    // Apps: one tile of every size, badges with the unread counters
    DoAddTile('Browser', 'Intranet home', 0, dtsLarge, '', $FF0F766E, True);
    DoAddTile('Mail', '12 unread messages', 0, dtsWide, '12', $FF0078D4,
      True);
    DoAddTile('Calendar', 'Standup at 09:30', 0, dtsMedium, '3', 0, True);
    DoAddTile('Chat', '', 0, dtsSmall, '5', 0, True);
    DoAddTile('Files', '', 0, dtsSmall, '', 0, True);
    DoAddTile('Notes', '', 0, dtsSmall, '', 0, True);
    DoAddTile('Photos', '', 0, dtsSmall, '', 0, True);
    // Reports: Archive is disabled, it can not be clicked or focused
    DoAddTile('Sales', 'Q3 2026, +8.4 %', 1, dtsWide, '', $FF7C3AED, True);
    DoAddTile('Inventory', '4 items low', 1, dtsMedium, '4', 0, True);
    DoAddTile('Finance', 'Month closed', 1, dtsMedium, '', 0, True);
    DoAddTile('Forecast', '', 1, dtsSmall, 'New', 0, True);
    DoAddTile('Archive', 'Read only', 1, dtsSmall, '', 0, False);
    // Admin
    DoAddTile('Users', '2 pending approvals', 2, dtsMedium, '2', 0, True);
    DoAddTile('Security', 'All checks passed', 2, dtsWide, '', $FFB91C1C,
      True);
    DoAddTile('Settings', '', 2, dtsSmall, '', 0, True);
    DoAddTile('Backup', '', 2, dtsSmall, '', 0, True);
    DoAddTile('Logs', '', 2, dtsSmall, '99+', 0, True);
    DoAddTile('Licenses', '', 2, dtsSmall, '', 0, True);
  finally
    FLauncher.EndUpdate;
  end;
end;

procedure TFormMain.DoAddTile(const aCaption, aSubtitle: string;
  aGroup: Integer; aSize: TsgcDashboardTileSize; const aBadge: string;
  aColor: TsgcUIColor; aEnabled: Boolean);
var
  oTile: TsgcDashboardTileLauncherTile;
begin
  oTile := FLauncher.Tiles.Add;
  oTile.Caption := aCaption;
  oTile.Subtitle := aSubtitle;
  oTile.GroupIndex := aGroup;
  oTile.Size := aSize;
  oTile.Badge := aBadge;
  // 0 takes the theme palette
  oTile.Color := aColor;
  oTile.Enabled := aEnabled;
  oTile.Hint := aCaption + ' (' + CS_SIZE_NAMES[aSize] + ' tile)';
end;

procedure TFormMain.DoApplyTheme(aTheme: TsgcUITheme);
begin
  // the form, the toolbar and the status line follow the theme too
  sgcUIApplyThemeToForm(Self, aTheme);
  FLauncher.Theme := aTheme;
end;

procedure TFormMain.cbOrientationChange(Sender: TObject);
begin
  if cbOrientation.ItemIndex = 1 then
    FLauncher.Orientation := dtoVertical
  else
    FLauncher.Orientation := dtoHorizontal;
  lblStatus.Caption := 'Orientation: ' + cbOrientation.Text + '.';
end;

procedure TFormMain.OnTileClickEvent(Sender: TObject;
  Tile: TsgcDashboardTileLauncherTile);
var
  vGroup: string;
begin
  if (Tile.GroupIndex >= 0) and (Tile.GroupIndex < FLauncher.Groups.Count) then
    vGroup := FLauncher.Groups.Items[Tile.GroupIndex].Caption
  else
    vGroup := '';
  lblStatus.Caption := 'Clicked: ' + Tile.Caption + ' (' + vGroup + ', ' +
    CS_SIZE_NAMES[Tile.Size] + ' tile).';
end;

```

