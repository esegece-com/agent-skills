# TsgcWebSocketFirewall - Example

Extracted from `uFirewallDemo.pas` in the **04.WebSocket_Other_Samples/13.Firewall** demo: the interface `uses` clause, the `TsgcWebSocketFirewall` instance declarations and the routines that use them.

API reference: [TsgcWebSocketFirewall](../reference/api/TsgcWebSocketFirewall.md)
Source demo: `04.WebSocket_Other_Samples/13.Firewall` (file `uFirewallDemo.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, ComCtrls,
  // sgc
  sgcWebSocket_Classes, sgcWebSocket_Types, sgcWebSocket,
  sgcBase_Classes, sgcTCP_Classes, sgcSocket_Classes,
  sgcWebSocket_Server_Firewall, sgcWebSocket_Server;

    Firewall: TsgcWebSocketFirewall;

procedure TfrmFirewallDemo.FormCreate(Sender: TObject);
begin
  FBlockedCount := 0;
  FConnectionCount := 0;
  WSServer.Firewall := Firewall;
  Firewall.OnThreatScoreChanged := FirewallThreatScoreChanged;
  Firewall.OnBotDetected := FirewallBotDetected;
  PageControl1.ActivePageIndex := 0;
  cmbRuleAction.ItemIndex := 0;
  DoLog('Firewall demo ready. Configure settings and click Start.');
  DoLog('The firewall is automatically integrated with the server.');
end;

procedure TfrmFirewallDemo.FirewallFiltered(Sender: TObject; const aIP: string;
  const aReason: string; var Allow: Boolean);
begin
  if not Allow then
  begin
    Inc(FBlockedCount);
    DoLog('[BLOCKED] ' + aIP + ' - ' + aReason);
  end;
end;

procedure TfrmFirewallDemo.FirewallViolation(Sender: TObject; const aIP: string;
  const aViolationType: TsgcFirewallViolationType; const aDetails: string);
begin
  DoLog('[VIOLATION] ' + ViolationTypeToStr(aViolationType) + ' from ' + aIP +
    ': ' + aDetails);
end;

procedure TfrmFirewallDemo.FirewallThreatScoreChanged(Sender: TObject;
  const aIP: string; aOldScore, aNewScore: Integer);
begin
  DoLog('[THREAT] ' + aIP + ': score ' + IntToStr(aOldScore) + ' -> ' +
    IntToStr(aNewScore));
end;

procedure TfrmFirewallDemo.chkBlacklistClick(Sender: TObject);
begin
  Firewall.Blacklist.Enabled := chkBlacklist.Checked;
  DoLog('Blacklist ' + IfThen(chkBlacklist.Checked, 'enabled', 'disabled'));
end;

procedure TfrmFirewallDemo.btnApplyBlacklistClick(Sender: TObject);
begin
  Firewall.Blacklist.IPs.Assign(memoBlacklist.Lines);
  Firewall.Blacklist.Enabled := chkBlacklist.Checked;
  DoLog('Blacklist updated: ' + IntToStr(memoBlacklist.Lines.Count) +
    ' entries');
end;

procedure TfrmFirewallDemo.chkWhitelistClick(Sender: TObject);
begin
  Firewall.Whitelist.Enabled := chkWhitelist.Checked;
  DoLog('Whitelist ' + IfThen(chkWhitelist.Checked, 'enabled', 'disabled'));
end;

procedure TfrmFirewallDemo.btnApplyWhitelistClick(Sender: TObject);
begin
  Firewall.Whitelist.IPs.Assign(memoWhitelist.Lines);
  Firewall.Whitelist.Enabled := chkWhitelist.Checked;
  DoLog('Whitelist updated: ' + IntToStr(memoWhitelist.Lines.Count) +
    ' entries');
end;

procedure TfrmFirewallDemo.chkBruteForceClick(Sender: TObject);
begin
  Firewall.BruteForce.Enabled := chkBruteForce.Checked;
  DoLog('Brute Force protection ' + IfThen(chkBruteForce.Checked, 'enabled',
    'disabled'));
end;

procedure TfrmFirewallDemo.btnApplyBruteForceClick(Sender: TObject);
begin
  Firewall.BruteForce.MaxAttempts := StrToIntDef(txtMaxAttempts.Text, 5);
  Firewall.BruteForce.BanDurationSec := StrToIntDef(txtBanDuration.Text, 300);
  Firewall.BruteForce.Enabled := chkBruteForce.Checked;
  DoLog('Brute Force settings: MaxAttempts=' +
    IntToStr(Firewall.BruteForce.MaxAttempts) + ', BanDuration=' +
    IntToStr(Firewall.BruteForce.BanDurationSec) + 's');
end;

procedure TfrmFirewallDemo.chkSQLInjectionClick(Sender: TObject);
begin
  Firewall.SQLInjection.Enabled := chkSQLInjection.Checked;
  DoLog('SQL Injection detection ' + IfThen(chkSQLInjection.Checked, 'enabled',
    'disabled'));
end;

procedure TfrmFirewallDemo.chkXSSClick(Sender: TObject);
begin
  Firewall.XSS.Enabled := chkXSS.Checked;
  DoLog('XSS detection ' + IfThen(chkXSS.Checked, 'enabled', 'disabled'));
end;

procedure TfrmFirewallDemo.chkFloodProtectionClick(Sender: TObject);
begin
  Firewall.FloodProtection.Enabled := chkFloodProtection.Checked;
  Firewall.FloodProtection.MaxMessagesPerSec :=
    StrToIntDef(txtMaxMsgSec.Text, 100);
  DoLog('Flood Protection ' + IfThen(chkFloodProtection.Checked, 'enabled',
    'disabled'));
end;

procedure TfrmFirewallDemo.chkRateLimitClick(Sender: TObject);
begin
  Firewall.RateLimit.Enabled := chkRateLimit.Checked;
  Firewall.RateLimit.MaxConnectionsPerIP := StrToIntDef(txtMaxConnIP.Text, 10);
  DoLog('Rate Limiting ' + IfThen(chkRateLimit.Checked, 'enabled', 'disabled') +
    ' (Max ' + IntToStr(Firewall.RateLimit.MaxConnectionsPerIP) + ' conn/IP)');
end;

procedure TfrmFirewallDemo.btnBanIPClick(Sender: TObject);
var
  vDuration: Integer;
begin
  if txtBanIP.Text <> '' then
  begin
    vDuration := StrToIntDef(txtBanDurationManual.Text, 0);
    Firewall.BanIP(txtBanIP.Text, vDuration);
    if vDuration = 0 then
      DoLog('Banned IP: ' + txtBanIP.Text + ' (permanent)')
    else
      DoLog('Banned IP: ' + txtBanIP.Text + ' (' + IntToStr(vDuration) + 's)');
  end;
end;

procedure TfrmFirewallDemo.btnUnbanIPClick(Sender: TObject);
begin
  if txtBanIP.Text <> '' then
  begin
    Firewall.UnbanIP(txtBanIP.Text);
    DoLog('Unbanned IP: ' + txtBanIP.Text);
  end;
end;

procedure TfrmFirewallDemo.btnClearBansClick(Sender: TObject);
begin
  Firewall.ClearBans;
  DoLog('All bans cleared');
end;

procedure TfrmFirewallDemo.chkPayloadLimitClick(Sender: TObject);
begin
  Firewall.PayloadLimit.Enabled := chkPayloadLimit.Checked;
  Firewall.PayloadLimit.MaxSizeBytes :=
    StrToIntDef(txtMaxPayloadSize.Text, 1048576);
  DoLog('Payload Limit ' + IfThen(chkPayloadLimit.Checked, 'enabled',
    'disabled') + ' (Max ' + txtMaxPayloadSize.Text + ' bytes)');
end;

procedure TfrmFirewallDemo.chkPathTraversalClick(Sender: TObject);
begin
  Firewall.PathTraversal.Enabled := chkPathTraversal.Checked;
  DoLog('Path Traversal detection ' + IfThen(chkPathTraversal.Checked,
    'enabled', 'disabled'));
end;

procedure TfrmFirewallDemo.chkCommandInjectionClick(Sender: TObject);
begin
  Firewall.CommandInjection.Enabled := chkCommandInjection.Checked;
  DoLog('Command Injection detection ' + IfThen(chkCommandInjection.Checked,
    'enabled', 'disabled'));
end;

procedure TfrmFirewallDemo.chkGeoIPClick(Sender: TObject);
begin
  Firewall.GeoIP.Enabled := chkGeoIP.Checked;
  if rbAllowList.Checked then
    Firewall.GeoIP.Mode := gmAllowList
  else
    Firewall.GeoIP.Mode := gmBlockList;
  Firewall.GeoIP.Countries.Assign(memoCountries.Lines);
  DoLog('GeoIP ' + IfThen(chkGeoIP.Checked, 'enabled', 'disabled'));
end;

procedure TfrmFirewallDemo.rbBlockListClick(Sender: TObject);
begin
  if chkGeoIP.Checked then
  begin
    Firewall.GeoIP.Mode := gmBlockList;
    DoLog('GeoIP mode: Block List');
  end;
end;

procedure TfrmFirewallDemo.rbAllowListClick(Sender: TObject);
begin
  if chkGeoIP.Checked then
  begin
    Firewall.GeoIP.Mode := gmAllowList;
    DoLog('GeoIP mode: Allow List');
  end;
end;

procedure TfrmFirewallDemo.btnLoadGeoIPDBClick(Sender: TObject);
var
  vDir, vLocationsFile: string;
begin
  OpenDialog1.Filter := 'CSV files (*.csv)|*.csv|All files (*.*)|*.*';
  if OpenDialog1.Execute then
  begin
    vDir := ExtractFilePath(OpenDialog1.FileName);
    vLocationsFile := vDir + 'GeoLite2-Country-Locations-en.csv';

    if FileExists(vLocationsFile) and (Pos('Blocks', OpenDialog1.FileName) > 0)
    then
    begin
      Firewall.GeoIP.BlocksFile := OpenDialog1.FileName;
      Firewall.GeoIP.LocationsFile := vLocationsFile;
      Firewall.LoadGeoIPDatabase(OpenDialog1.FileName);
      lblGeoIPStatus.Caption := 'GeoLite2 loaded';
      DoLog('GeoIP BlocksFile: ' + ExtractFileName(OpenDialog1.FileName));
      DoLog('GeoIP LocationsFile: ' + ExtractFileName(vLocationsFile));
    end
    else
    begin
      Firewall.LoadGeoIPDatabase(OpenDialog1.FileName);
      lblGeoIPStatus.Caption := 'Database loaded';
      DoLog('GeoIP database: ' + ExtractFileName(OpenDialog1.FileName));
    end;
  end;
end;

{ ... truncated, see the full demo at 04.WebSocket_Other_Samples/13.Firewall/uFirewallDemo.pas }
```

