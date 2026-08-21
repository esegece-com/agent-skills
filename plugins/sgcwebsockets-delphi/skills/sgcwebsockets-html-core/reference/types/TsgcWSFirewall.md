# TsgcWSFirewall

kind: class
unit: sgcWebSocket_Server_Firewall

## Properties

| Delphi | Type |
| --- | --- |
| `Enabled: Boolean` | `Boolean` |
| `Blacklist: TsgcFirewallIPList` | `TsgcFirewallIPList` |
| `Whitelist: TsgcFirewallIPList` | `TsgcFirewallIPList` |
| `BruteForce: TsgcFirewallBruteForce` | `TsgcFirewallBruteForce` |
| `SQLInjection: TsgcFirewallSQLInjection` | `TsgcFirewallSQLInjection` |
| `XSS: TsgcFirewallXSS` | `TsgcFirewallXSS` |
| `RateLimit: TsgcFirewallRateLimit` | `TsgcFirewallRateLimit` |
| `FloodProtection: TsgcFirewallFloodProtection` | `TsgcFirewallFloodProtection` |
| `PayloadLimit: TsgcFirewallPayloadLimit` | `TsgcFirewallPayloadLimit` |
| `PathTraversal: TsgcFirewallPathTraversal` | `TsgcFirewallPathTraversal` |
| `CommandInjection: TsgcFirewallCommandInjection` | `TsgcFirewallCommandInjection` |
| `ThreatScore: TsgcFirewallThreatScore` | `TsgcFirewallThreatScore` |
| `BanEscalation: TsgcFirewallBanEscalation` | `TsgcFirewallBanEscalation` |
| `GeoIP: TsgcFirewallGeoIP` | `TsgcFirewallGeoIP` |
| `WebSocketProtection: TsgcFirewallWebSocketProtection` | `TsgcFirewallWebSocketProtection` |
| `CustomRules: TsgcFirewallRules` | `TsgcFirewallRules` |
| `BotDetection: TsgcFirewallBotDetection` | `TsgcFirewallBotDetection` |
| `Stats: TsgcFirewallStats (read-only)` | `TsgcFirewallStats` |
| `Version: String (read-only)` | `String` |

## Events

| Delphi | Type |
| --- | --- |
| `OnFiltered: TsgcFirewallOnFiltered` | `TsgcFirewallOnFiltered` |
| `OnViolation: TsgcFirewallOnViolation` | `TsgcFirewallOnViolation` |
| `OnResolveCountry: TsgcFirewallOnResolveCountry` | `TsgcFirewallOnResolveCountry` |
| `OnThreatScoreChanged: TsgcFirewallOnThreatScoreChanged` | `TsgcFirewallOnThreatScoreChanged` |
| `OnBotDetected: TsgcFirewallOnBotDetected` | `TsgcFirewallOnBotDetected` |
| `OnResolveBot: TsgcFirewallOnResolveBot` | `TsgcFirewallOnResolveBot` |

## Methods

```pascal
function IsConnectionAllowed(const aIP: string): Boolean;
function IsMessageAllowed(const aIP: string; const aMessage: string): Boolean;
procedure RegisterConnection(const aIP: string);
procedure UnregisterConnection(const aIP: string);
procedure RegisterFailedAttempt(const aIP: string);
procedure BanIP(const aIP: string; aDurationSec: Integer = 0);
procedure UnbanIP(const aIP: string);
function IsBanned(const aIP: string): Boolean;
procedure ClearBans;
procedure ClearTracking;
procedure SaveBansToFile(const aFileName: string);
procedure LoadBansFromFile(const aFileName: string);
procedure SaveBansToStream(aStream: TStream);
procedure LoadBansFromStream(aStream: TStream);
procedure LoadGeoIPDatabase(const aFileName: string);
function LookupCountry(const aIP: string): string;
function IsOriginAllowed(const aOrigin: string): Boolean;
function IsFrameSizeAllowed(aSize: Integer): Boolean;
function IsSubprotocolAllowed(const aSubprotocol: string): Boolean;
function GetThreatScore(const aIP: string): Integer;
procedure ResetThreatScore(const aIP: string);
function GetTopThreats(aCount: Integer): TStringList;
function GetBotClassification(const aIP: string): TsgcBotClassification;
```

