# TsgcWebSocketFirewall

unit: sgcWebSocket
Edition: Professional

Add `sgcWebSocket` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcWebSocketFirewall implements a comprehensive firewall component that protects WebSocket servers against a wide range of security threats.

TsgcWebSocketFirewall implements a comprehensive firewall component that protects WebSocket servers against a wide range of security threats. It provides sixteen protection modules including IP blacklist/whitelist filtering, brute force protection with automatic IP banning, SQL injection detection, XSS (Cross-Site Scripting) detection, connection rate limiting, message flood protection, GeoIP country-based filtering, IP-based bot detection, dynamic threat scoring, path traversal detection, command injection detection, payload size limiting, WebSocket-specific protections (origin validation, frame size limits, subprotocol filtering), progressive ban escalation, a custom rules engine, and real-time statistics.

The firewall integrates automatically with server components through the **Firewall** property available on TsgcWebSocketServer, TsgcWebSocketHTTPServer, and TsgcWebSocketServer_HTTPAPI. Once assigned and configured, it intercepts connections and messages without requiring any manual event wiring.

**Quick Start**

**1.** Drop a **TsgcWebSocketFirewall** component on the form.

**2.** Configure the desired protection modules:

**Blacklist:** Set Enabled to True and add IPs or CIDR ranges to the IPs list (e.g., "10.0.0.0/8", "192.168.1.100").

**Whitelist:** Set Enabled to True and add trusted IPs. Whitelisted IPs bypass all other checks.

**BruteForce:** Set Enabled to True. Configure MaxAttempts (default 5), TimeWindowSec (default 60), and BanDurationSec (default 300).

**SQLInjection:** Set Enabled to True. Detects common SQL injection patterns in messages.

**XSS:** Set Enabled to True. Detects cross-site scripting patterns in messages.

**RateLimit:** Set Enabled to True. Limits concurrent connections per IP (default 10 per 60 seconds).

**FloodProtection:** Set Enabled to True. Limits messages per second per IP (default 100).

**PayloadLimit:** Set Enabled to True. Blocks messages exceeding MaxSizeBytes (default 1MB).

**PathTraversal:** Set Enabled to True. Detects directory traversal patterns.

**CommandInjection:** Set Enabled to True. Detects shell command injection patterns.

**ThreatScore:** Set Enabled to True. Assigns dynamic scores to IPs based on violations.

**BanEscalation:** Set Enabled to True. Escalates ban durations for repeat offenders.

**GeoIP:** Set Enabled to True. Blocks or allows connections by country code.

**BotDetection:** Set Enabled to True. Classifies connecting IPs as verified crawlers, datacenter hosts, suspected bots, blocklisted or human.

**WebSocketProtection:** Set Enabled to True. Validates origins, frame sizes, and subprotocols.

**CustomRules:** Set Enabled to True. Configurable rule engine for complex filtering.

**3.** Assign the firewall to a server component:

sgcWebSocketHTTPServer1.Firewall := sgcWebSocketFirewall1;

**4.** Start the server. The firewall automatically protects all connections and messages.

**Properties**

| **Property** | **Description** |
| --- | --- |
| Enabled | Enables or disables the firewall. Default: True. |
| Blacklist | IP blacklist configuration. Contains Enabled (Boolean) and IPs (TStringList) properties. Supports exact IPs and CIDR notation (e.g., "192.168.0.0/16"). |
| Whitelist | IP whitelist configuration. Whitelisted IPs bypass all security checks. Same structure as Blacklist. |
| BruteForce | Brute force protection. Properties: Enabled, MaxAttempts (default 5), TimeWindowSec (default 60), BanDurationSec (default 300). Automatically bans IPs that exceed the attempt limit. |
| SQLInjection | SQL injection detection. Properties: Enabled, Action (faDeny/faAllow/faLog), CustomPatterns (TStringList for additional patterns). |
| XSS | Cross-site scripting detection. Properties: Enabled, Action (faDeny/faAllow/faLog). |
| RateLimit | Connection rate limiting. Properties: Enabled, MaxConnectionsPerIP (default 10), TimeWindowSec (default 60). |
| FloodProtection | Message flood protection. Properties: Enabled, MaxMessagesPerSec (default 100), Action (faDeny/faAllow/faLog). |
| PayloadLimit | Message size limiting. Properties: Enabled, MaxSizeBytes (default 1048576), Action (faDeny/faAllow/faLog). |
| PathTraversal | Path traversal detection. Properties: Enabled, Action (faDeny/faAllow/faLog). |
| CommandInjection | Command injection detection. Properties: Enabled, Action (faDeny/faAllow/faLog), CustomPatterns (TStringList for additional patterns). |
| ThreatScore | Dynamic threat scoring. Properties: Enabled, AutoBanThreshold (default 80), DecayPerHour (default 5), plus per-violation-type weights for fine-tuning score calculations. |
| BanEscalation | Progressive ban escalation. Properties: Enabled, Levels (TStringList of durations in seconds), ResetAfterSec (default 86400). Each subsequent ban uses the next level duration. A level value of 0 means permanent ban. |
| GeoIP | Geographic IP filtering. Properties: Enabled, Mode (gmBlockList/gmAllowList), Countries (TStringList of ISO 3166-1 alpha-2 country codes), DatabaseFile (path to a GeoIP CSV database). |
| BotDetection | IP-based bot detection. Properties: Enabled, KnownBotsFile, CacheDurationSec (default 3600), DNSTimeoutMS (default 2000), plus ReverseDNS, Datacenter and DNSBL sub-objects. Classify-only: classifies IPs as verified crawlers, datacenter hosts, suspected bots, blocklisted or human without blocking. |
| WebSocketProtection | WebSocket-specific protections. Properties: Enabled, AllowedOrigins (TStringList), MaxFrameSize (Integer), AllowedSubprotocols (TStringList). |
| CustomRules | Custom rules engine. Properties: Enabled, Rules (TCollection of TsgcFirewallRuleItem). Each rule defines conditions and actions for complex filtering logic. |

**Events**

**OnFiltered:** Fired when a connection or message is blocked. The *Allow* parameter (var Boolean) lets you override the firewall decision.

**OnViolation:** Fired when a security violation is detected. Provides the IP address, violation type, and details for logging purposes.

**OnResolveCountry:** Fired when GeoIP needs to resolve an IP to a country code. Assign a handler to provide custom country resolution, or load a GeoIP database file for automatic lookups.

**OnBotDetected:** Fired when bot detection classifies an IP. Provides the IP address, the TsgcBotClassification verdict, and the matched bot name for logging or analytics.

**OnResolveBot:** Fired when bot detection needs to classify an IP. Assign a handler to supply a custom verdict instead of the built-in resolver.

**OnThreatScoreChanged:** Fired when an IP's threat score changes. Provides the IP address together with the old and new score values.

**Public Methods**

| **Method** | **Description** |
| --- | --- |
| IsConnectionAllowed(IP) | Checks if a connection from the given IP is allowed. Called automatically when integrated with a server. |
| IsMessageAllowed(IP, Message) | Checks if a message from the given IP passes all message filters. Called automatically when integrated with a server. |
| RegisterConnection(IP) | Registers a new connection for rate limiting tracking. Called automatically. |
| UnregisterConnection(IP) | Removes a connection from tracking. Called automatically on disconnect. |
| RegisterFailedAttempt(IP) | Records a failed authentication attempt for brute force detection. Call this from your OnAuthentication event handler when authentication fails. |
| BanIP(IP, DurationSec) | Manually bans an IP address. DurationSec = 0 means permanent ban. |
| UnbanIP(IP) | Removes a ban from the specified IP address. |
| IsBanned(IP) | Returns True if the specified IP is currently banned. |
| ClearBans | Removes all active bans. |
| ClearTracking | Resets all internal tracking data (connection counts, attempt logs, message counts). |
| SaveBansToFile(FileName) | Saves all active bans to a file for persistence across restarts. |
| LoadBansFromFile(FileName) | Restores bans from a previously saved file. |
| LoadGeoIPDatabase(FileName) | Loads a GeoIP CSV database. Expected format: start_ip,end_ip,country_code. |
| LookupCountry(IP) | Returns the 2-letter ISO country code for an IP address. |
| GetBotClassification(IP) | Returns the TsgcBotClassification for an IP address (cache-first; a cache miss may return bcUnknown and trigger an async lookup). |
| GetThreatScore(IP) | Returns the current threat score (0-100) for an IP address. |
| ResetThreatScore(IP) | Resets an IP's threat score to 0. |
| GetTopThreats(Count) | Returns a list of IPs with the highest threat scores. |
| IsOriginAllowed(Origin) | Checks if a WebSocket Origin header is allowed by the WebSocketProtection configuration. |
| IsFrameSizeAllowed(Size) | Checks if a message size is within the limits defined by WebSocketProtection.MaxFrameSize. |
| IsSubprotocolAllowed(Subprotocol) | Checks if a WebSocket subprotocol is allowed by the WebSocketProtection configuration. |
| Stats | Public read-only TsgcFirewallStats object with real-time counters for connections blocked, messages filtered, bans issued, threat scores, and per-module hit counts. |

**Automatic Integration**

When assigned to a server's Firewall property, the component automatically:

- **On new connection:** Checks blacklist, whitelist, bans, rate limits, GeoIP country, and evaluates custom rules. Rejects the connection before the OnTCPConnect event if blocked.
- **On message received:** Checks SQL injection, XSS patterns, payload size, path traversal, command injection, flood limits, and evaluates custom rules. Updates threat scores. Disconnects the client if a violation is detected.
- **On disconnect:** Unregisters the connection from internal tracking.

**CIDR Support**

The blacklist and whitelist support CIDR notation for IP ranges:

- **192.168.1.0/24** — matches 192.168.1.0 to 192.168.1.255
- **10.0.0.0/8** — matches all 10.x.x.x addresses
- **172.16.0.0/16** — matches 172.16.x.x addresses

**Example**

```pascal
    // Configure firewall
    sgcWebSocketFirewall1.Blacklist.Enabled := True;
    sgcWebSocketFirewall1.Blacklist.IPs.Add('10.0.0.0/8');
    sgcWebSocketFirewall1.Whitelist.Enabled := True;
    sgcWebSocketFirewall1.Whitelist.IPs.Add('192.168.1.1');
    sgcWebSocketFirewall1.BruteForce.Enabled := True;
    sgcWebSocketFirewall1.BruteForce.MaxAttempts := 3;
    sgcWebSocketFirewall1.BruteForce.BanDurationSec := 600;
    sgcWebSocketFirewall1.SQLInjection.Enabled := True;
    sgcWebSocketFirewall1.XSS.Enabled := True;
    sgcWebSocketFirewall1.RateLimit.Enabled := True;
    sgcWebSocketFirewall1.RateLimit.MaxConnectionsPerIP := 5;
    sgcWebSocketFirewall1.FloodProtection.Enabled := True;

    // GeoIP: block connections from specific countries
    sgcWebSocketFirewall1.GeoIP.Enabled := True;
    sgcWebSocketFirewall1.GeoIP.Mode := gmBlockList;
    sgcWebSocketFirewall1.GeoIP.Countries.Add('CN');
    sgcWebSocketFirewall1.GeoIP.Countries.Add('RU');
    sgcWebSocketFirewall1.LoadGeoIPDatabase('geoip.csv');

    // Threat scoring with auto-ban
    sgcWebSocketFirewall1.ThreatScore.Enabled := True;
    sgcWebSocketFirewall1.ThreatScore.AutoBanThreshold := 80;

    // Progressive ban escalation (5min, 30min, 2hr, 24hr, permanent)
    sgcWebSocketFirewall1.BanEscalation.Enabled := True;
    sgcWebSocketFirewall1.BanEscalation.Levels.Add('300');
    sgcWebSocketFirewall1.BanEscalation.Levels.Add('1800');
    sgcWebSocketFirewall1.BanEscalation.Levels.Add('7200');
    sgcWebSocketFirewall1.BanEscalation.Levels.Add('86400');
    sgcWebSocketFirewall1.BanEscalation.Levels.Add('0');

    // Additional content protection
    sgcWebSocketFirewall1.PayloadLimit.Enabled := True;
    sgcWebSocketFirewall1.PayloadLimit.MaxSizeBytes := 65536;
    sgcWebSocketFirewall1.PathTraversal.Enabled := True;
    sgcWebSocketFirewall1.CommandInjection.Enabled := True;

    // Persistent bans
    sgcWebSocketFirewall1.SaveBansToFile('bans.dat');
    sgcWebSocketFirewall1.LoadBansFromFile('bans.dat');

    // Assign to server
    sgcWebSocketHTTPServer1.Firewall := sgcWebSocketFirewall1;

    // Optional: Track failed login attempts
    procedure TForm1.ServerAuthentication(Connection: TsgcWSConnection;
      aUser, aPassword: String; var Authenticated: Boolean);
    begin
      Authenticated := (aUser = 'admin') and (aPassword = 'secret');
      if not Authenticated then
        sgcWebSocketFirewall1.RegisterFailedAttempt(Connection.IP);
    end;

    // Optional: Handle firewall events for logging
    procedure TForm1.FirewallViolation(Sender: TObject; const aIP: string;
      const aViolationType: TsgcFirewallViolationType; const aDetails: string);
    begin
      Log('Firewall violation from ' + aIP + ': ' + aDetails);
    end;
```

```cpp
    // Configure firewall
    sgcWebSocketFirewall1->Blacklist->Enabled = true;
    sgcWebSocketFirewall1->Blacklist->IPs->Add("10.0.0.0/8");
    sgcWebSocketFirewall1->Whitelist->Enabled = true;
    sgcWebSocketFirewall1->Whitelist->IPs->Add("192.168.1.1");
    sgcWebSocketFirewall1->BruteForce->Enabled = true;
    sgcWebSocketFirewall1->BruteForce->MaxAttempts = 3;
    sgcWebSocketFirewall1->BruteForce->BanDurationSec = 600;
    sgcWebSocketFirewall1->SQLInjection->Enabled = true;
    sgcWebSocketFirewall1->XSS->Enabled = true;
    sgcWebSocketFirewall1->RateLimit->Enabled = true;
    sgcWebSocketFirewall1->RateLimit->MaxConnectionsPerIP = 5;
    sgcWebSocketFirewall1->FloodProtection->Enabled = true;

    // GeoIP: block connections from specific countries
    sgcWebSocketFirewall1->GeoIP->Enabled = true;
    sgcWebSocketFirewall1->GeoIP->Mode = gmBlockList;
    sgcWebSocketFirewall1->GeoIP->Countries->Add("CN");
    sgcWebSocketFirewall1->GeoIP->Countries->Add("RU");
    sgcWebSocketFirewall1->LoadGeoIPDatabase("geoip.csv");

    // Threat scoring with auto-ban
    sgcWebSocketFirewall1->ThreatScore->Enabled = true;
    sgcWebSocketFirewall1->ThreatScore->AutoBanThreshold = 80;

    // Progressive ban escalation (5min, 30min, 2hr, 24hr, permanent)
    sgcWebSocketFirewall1->BanEscalation->Enabled = true;
    sgcWebSocketFirewall1->BanEscalation->Levels->Add("300");
    sgcWebSocketFirewall1->BanEscalation->Levels->Add("1800");
    sgcWebSocketFirewall1->BanEscalation->Levels->Add("7200");
    sgcWebSocketFirewall1->BanEscalation->Levels->Add("86400");
    sgcWebSocketFirewall1->BanEscalation->Levels->Add("0");

    // Additional content protection
    sgcWebSocketFirewall1->PayloadLimit->Enabled = true;
    sgcWebSocketFirewall1->PayloadLimit->MaxSizeBytes = 65536;
    sgcWebSocketFirewall1->PathTraversal->Enabled = true;
    sgcWebSocketFirewall1->CommandInjection->Enabled = true;

    // Persistent bans
    sgcWebSocketFirewall1->SaveBansToFile("bans.dat");
    sgcWebSocketFirewall1->LoadBansFromFile("bans.dat");

    // Assign to server
    sgcWebSocketHTTPServer1->Firewall = sgcWebSocketFirewall1;

    // Optional: Track failed login attempts
    void __fastcall TForm1::ServerAuthentication(TsgcWSConnection *Connection,
      String aUser, String aPassword, bool &Authenticated)
    {
      Authenticated = (aUser == "admin") && (aPassword == "secret");
      if (!Authenticated)
        sgcWebSocketFirewall1->RegisterFailedAttempt(Connection->IP);
    }

    // Optional: Handle firewall events for logging
    void __fastcall TForm1::FirewallViolation(TObject *Sender, const String aIP,
      const TsgcFirewallViolationType aViolationType, const String aDetails)
    {
      Log("Firewall violation from " + aIP + ": " + aDetails);
    }
```

**SQL Injection Patterns Detected**

The built-in SQL injection detector checks for these patterns (case-insensitive):

- ' OR ', ' AND ' — Boolean injection
- UNION SELECT — Union-based injection
- '; DROP, '; DELETE, '; INSERT, '; UPDATE — Statement injection
- -- (SQL comments)
- EXEC(, EXECUTE( — Command execution
- xp_cmdshell — Extended stored procedures
- CAST(, CONVERT( — Type conversion abuse
- 1=1, 1'='1 — Tautology injection

Additional custom patterns can be added via the SQLInjection.CustomPatterns property.

**XSS Patterns Detected**

- <script — Script injection
- javascript: — Protocol-based XSS
- onerror=, onload=, onclick=, onmouseover= — Event handler injection
- eval( — JavaScript evaluation
- document.cookie — Cookie theft
- <iframe, <object, <embed — Element injection
- <svg onload — SVG-based XSS
- expression( — CSS expression injection

**Path Traversal Patterns Detected**

The built-in path traversal detector checks for these patterns:

- ../ and ..\ — Relative directory traversal
- %2e%2e%2f, %2e%2e/, ..%2f — URL-encoded variants
- %00 — Null byte injection
- /etc/passwd — Unix sensitive file access
- c:\windows — Windows system directory access

**Command Injection Patterns Detected**

The built-in command injection detector checks for these patterns:

- ; | && || — Shell operators (command chaining)
- `command` — Backtick execution
- $(command) — Subshell execution
- rm -rf — Destructive file operations
- wget, curl — Remote file download
- /bin/sh, /bin/bash — Unix shell invocation
- cmd.exe — Windows command interpreter
- powershell — PowerShell invocation

Additional custom patterns can be added via the CommandInjection.CustomPatterns property.

**Thread Safety**

The firewall component is fully thread-safe. All public methods use internal critical sections to protect concurrent access to tracking data. It has been stress-tested with 20 concurrent threads performing 100,000 operations with zero errors and zero memory leaks.

The component can safely be shared across multiple server instances and accessed from any thread (server event handlers, timer threads, etc.) without external synchronization.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` | Master on/off switch for the whole firewall; when False every check is bypassed and all connections/messages are allowed. |
| `Blacklist: TsgcFirewallIPList` | [TsgcFirewallIPList](../types/TsgcFirewallIPList.md) | `__property TsgcFirewallIPList * Blacklist;` | Deny list of IP addresses and CIDR ranges whose connections are rejected before any other check. |
| `Whitelist: TsgcFirewallIPList` | [TsgcFirewallIPList](../types/TsgcFirewallIPList.md) | `__property TsgcFirewallIPList * Whitelist;` | Allow list of trusted IP addresses and CIDR ranges; whitelisted IPs bypass all other firewall checks. |
| `BruteForce: TsgcFirewallBruteForce` | [TsgcFirewallBruteForce](../types/TsgcFirewallBruteForce.md) | `__property TsgcFirewallBruteForce * BruteForce;` | Tracks failed authentication attempts per IP and bans addresses that exceed a configurable threshold within a time window. |
| `SQLInjection: TsgcFirewallSQLInjection` | [TsgcFirewallSQLInjection](../types/TsgcFirewallSQLInjection.md) | `__property TsgcFirewallSQLInjection * SQLInjection;` | Scans inbound messages for SQL injection patterns and denies, allows or logs them according to Action. |
| `XSS: TsgcFirewallXSS` | [TsgcFirewallXSS](../types/TsgcFirewallXSS.md) | `__property TsgcFirewallXSS * XSS;` | Scans inbound messages for cross-site scripting patterns and denies, allows or logs them according to Action. |
| `RateLimit: TsgcFirewallRateLimit` | [TsgcFirewallRateLimit](../types/TsgcFirewallRateLimit.md) | `__property TsgcFirewallRateLimit * RateLimit;` | Caps the number of concurrent connections a single IP may open within a sliding time window. |
| `FloodProtection: TsgcFirewallFloodProtection` | [TsgcFirewallFloodProtection](../types/TsgcFirewallFloodProtection.md) | `__property TsgcFirewallFloodProtection * FloodProtection;` | Caps the number of messages per second a single IP may send to protect against message-flood attacks. |
| `PayloadLimit: TsgcFirewallPayloadLimit` | [TsgcFirewallPayloadLimit](../types/TsgcFirewallPayloadLimit.md) | `__property TsgcFirewallPayloadLimit * PayloadLimit;` | Rejects inbound messages whose size exceeds MaxSizeBytes to protect against oversized payload attacks. |
| `PathTraversal: TsgcFirewallPathTraversal` | [TsgcFirewallPathTraversal](../types/TsgcFirewallPathTraversal.md) | `__property TsgcFirewallPathTraversal * PathTraversal;` | Scans inbound messages for directory traversal patterns and denies, allows or logs them according to Action. |
| `CommandInjection: TsgcFirewallCommandInjection` | [TsgcFirewallCommandInjection](../types/TsgcFirewallCommandInjection.md) | `__property TsgcFirewallCommandInjection * CommandInjection;` | Scans inbound messages for shell command injection patterns and denies, allows or logs them according to Action. |
| `ThreatScore: TsgcFirewallThreatScore` | [TsgcFirewallThreatScore](../types/TsgcFirewallThreatScore.md) | `__property TsgcFirewallThreatScore * ThreatScore;` | Per-IP cumulative risk score that auto-bans addresses once they cross AutoBanThreshold. |
| `BanEscalation: TsgcFirewallBanEscalation` | [TsgcFirewallBanEscalation](../types/TsgcFirewallBanEscalation.md) | `__property TsgcFirewallBanEscalation * BanEscalation;` | Progressive ban duration that grows per repeated offence by stepping through the Levels list. |
| `GeoIP: TsgcFirewallGeoIP` | [TsgcFirewallGeoIP](../types/TsgcFirewallGeoIP.md) | `__property TsgcFirewallGeoIP * GeoIP;` | Country-based filter that accepts or rejects connections using ISO country codes resolved from a GeoIP database. |
| `WebSocketProtection: TsgcFirewallWebSocketProtection` | [TsgcFirewallWebSocketProtection](../types/TsgcFirewallWebSocketProtection.md) | `__property TsgcFirewallWebSocketProtection * WebSocketProtection;` | WebSocket-specific validation for allowed origins, maximum frame size and allowed subprotocols. |
| `CustomRules: TsgcFirewallRules` | [TsgcFirewallRules](../types/TsgcFirewallRules.md) | `__property TsgcFirewallRules * CustomRules;` | User-defined rule engine that combines IP, country, message and violation-count conditions with a configurable action. |
| `BotDetection: TsgcFirewallBotDetection` | [TsgcFirewallBotDetection](../types/TsgcFirewallBotDetection.md) | `__property TsgcFirewallBotDetection * BotDetection;` | IP-based bot detection that classifies connections as verified crawlers, datacenter hosts, suspected bots, blocklisted or human. |
| `ForwardedHeaders: TsgcFirewallForwardedHeaders` | [TsgcFirewallForwardedHeaders](../types/TsgcFirewallForwardedHeaders.md) | `__property TsgcFirewallForwardedHeaders * ForwardedHeaders;` | Resolves the real client address from the X-Forwarded-For and X-Real-IP request headers when the server runs behind a trusted reverse proxy. |
| `Stats: TsgcFirewallStats (read-only)` | [TsgcFirewallStats](../types/TsgcFirewallStats.md) | `__property TsgcFirewallStats * Stats /* read-only */;` |  |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnFiltered: TsgcFirewallOnFiltered` | [TsgcFirewallOnFiltered](../types/TsgcFirewallOnFiltered.md) | `__property TsgcFirewallOnFiltered OnFiltered;` | Fires when the firewall makes a filtering decision on a connection or message. |
| `OnViolation: TsgcFirewallOnViolation` | [TsgcFirewallOnViolation](../types/TsgcFirewallOnViolation.md) | `__property TsgcFirewallOnViolation OnViolation;` | Fires when the firewall detects a specific security violation. |
| `OnResolveCountry: TsgcFirewallOnResolveCountry` | [TsgcFirewallOnResolveCountry](../types/TsgcFirewallOnResolveCountry.md) | `__property TsgcFirewallOnResolveCountry OnResolveCountry;` | Fires during GeoIP evaluation so the application can supply a custom country code for an IP. |
| `OnThreatScoreChanged: TsgcFirewallOnThreatScoreChanged` | [TsgcFirewallOnThreatScoreChanged](../types/TsgcFirewallOnThreatScoreChanged.md) | `__property TsgcFirewallOnThreatScoreChanged OnThreatScoreChanged;` | Fires when the cumulative threat score of an IP is updated. |
| `OnBotDetected: TsgcFirewallOnBotDetected` | [TsgcFirewallOnBotDetected](../types/TsgcFirewallOnBotDetected.md) | `__property TsgcFirewallOnBotDetected OnBotDetected;` | Fires when bot detection classifies an IP, reporting the verdict and the matched bot name. |
| `OnResolveBot: TsgcFirewallOnResolveBot` | [TsgcFirewallOnResolveBot](../types/TsgcFirewallOnResolveBot.md) | `__property TsgcFirewallOnResolveBot OnResolveBot;` | Fires during bot detection so the application can supply a custom classification for an IP, overriding the built-in resolver. |

## Methods

Delphi

```pascal
function IsConnectionAllowed(const aIP: string): Boolean;
function IsForwardedIPAllowed(const aIP: string): Boolean;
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
function ResolveClientIP(const aPeerIP: string; aHeaders: TStrings): string;
function ResolveClientIP(const aPeerIP, aXForwardedFor, aXRealIP: string): string;
```

C++Builder

```cpp
bool __fastcall IsConnectionAllowed(const UnicodeString aIP);
bool __fastcall IsForwardedIPAllowed(const UnicodeString aIP);
bool __fastcall IsMessageAllowed(const UnicodeString aIP, const UnicodeString aMessage);
void __fastcall RegisterConnection(const UnicodeString aIP);
void __fastcall UnregisterConnection(const UnicodeString aIP);
void __fastcall RegisterFailedAttempt(const UnicodeString aIP);
void __fastcall BanIP(const UnicodeString aIP, int aDurationSec = 0);
void __fastcall UnbanIP(const UnicodeString aIP);
bool __fastcall IsBanned(const UnicodeString aIP);
void __fastcall ClearBans();
void __fastcall ClearTracking();
void __fastcall SaveBansToFile(const UnicodeString aFileName);
void __fastcall LoadBansFromFile(const UnicodeString aFileName);
void __fastcall SaveBansToStream(TStream * aStream);
void __fastcall LoadBansFromStream(TStream * aStream);
void __fastcall LoadGeoIPDatabase(const UnicodeString aFileName);
UnicodeString __fastcall LookupCountry(const UnicodeString aIP);
bool __fastcall IsOriginAllowed(const UnicodeString aOrigin);
bool __fastcall IsFrameSizeAllowed(int aSize);
bool __fastcall IsSubprotocolAllowed(const UnicodeString aSubprotocol);
int __fastcall GetThreatScore(const UnicodeString aIP);
void __fastcall ResetThreatScore(const UnicodeString aIP);
TStringList * __fastcall GetTopThreats(int aCount);
TsgcBotClassification __fastcall GetBotClassification(const UnicodeString aIP);
UnicodeString __fastcall ResolveClientIP(const UnicodeString aPeerIP, TStrings * aHeaders);
UnicodeString __fastcall ResolveClientIP(const UnicodeString aPeerIP, const UnicodeString aXForwardedFor, const UnicodeString aXRealIP);
```

| Methods | Description |
| --- | --- |
| `IsConnectionAllowed` | Core handshake filter. Evaluates every enabled connection-time protection module (bans, whitelist, blacklist, rate limit, GeoIP, custom rules) and returns whether the connection should be accepted. |
| `IsForwardedIPAllowed` | Per-request verdict for an address resolved from the forwarded headers. Applies the address-identity checks and deliberately leaves out the connection-scoped ones. |
| `IsMessageAllowed` | Core per-message filter. Runs the enabled content-inspection modules (SQL injection, XSS, path traversal, command injection, payload limit, flood protection, custom rules) and returns whether the message should be delivered. |
| `RegisterConnection` | Records a new accepted connection for the given IP, incrementing the per-IP counters used by RateLimit and feeding the ThreatScore decay window. |
| `UnregisterConnection` | Decrements the per-IP connection counter when a previously registered connection closes, freeing capacity for RateLimit. |
| `RegisterFailedAttempt` | Application-level hook that records a failed authentication attempt from the given IP, feeding the BruteForce tracker and potentially triggering an automatic ban. |
| `BanIP` | Manually bans an IP address for the specified duration, adding it to the active ban list so all subsequent connections from that IP are rejected. |
| `UnbanIP` | Removes the active ban record for a single IP address so the client can reconnect on its next attempt. |
| `IsBanned` | Returns True when the given IP address is currently banned, taking into account both manual and automatic bans and their remaining duration. |
| `ClearBans` | Removes every active ban from the firewall, immediately allowing previously blocked IPs to reconnect (subject to the other firewall checks). |
| `ClearTracking` | Resets all internal tracking state: per-IP connection counts, brute-force attempt logs, flood-protection message counters and threat scores. |
| `SaveBansToFile` | Writes the current ban list, including expiry timestamps and escalation levels, to the specified file so it can be restored with LoadBansFromFile. |
| `LoadBansFromFile` | Restores the active ban list from a file previously written by SaveBansToFile, so bans survive process restarts. |
| `SaveBansToStream` | Serializes the active ban list into any writable TStream, useful for persistence backends that are not file-based (databases, network sync, encrypted archives). |
| `LoadBansFromStream` | Reads ban records from any TStream (memory, network, resource) in the same format produced by SaveBansToStream. |
| `LoadGeoIPDatabase` | Loads a MaxMind GeoIP CSV database into memory so subsequent LookupCountry calls and GeoIP country-based filtering can resolve client IPs offline. |
| `LookupCountry` | Returns the ISO 3166-1 alpha-2 country code for an IP address, using the loaded GeoIP database or the OnResolveCountry event handler. |
| `IsOriginAllowed` | Checks a WebSocket Origin header against WebSocketProtection.AllowedOrigins (with wildcard support) and returns whether it is accepted. |
| `IsFrameSizeAllowed` | Checks a single WebSocket frame size against WebSocketProtection.MaxFrameSize and returns whether it is within the configured limit. |
| `IsSubprotocolAllowed` | Checks the requested WebSocket subprotocol name against WebSocketProtection.AllowedSubprotocols and returns whether it is accepted. |
| `ResetThreatScore` | Clears the accumulated threat score for a single IP, giving it a clean slate against AutoBanThreshold without affecting other IPs. |
| `GetBotClassification` | Returns the bot classification for an IP address, using the result cache or triggering an asynchronous lookup on a cache miss. |
| `ResolveClientIP` | Returns the real client address for a request received through a trusted reverse proxy, or the peer address unchanged when the forwarded headers cannot be trusted. |

## Method details

### IsConnectionAllowed

Core handshake filter. Evaluates every enabled connection-time protection module (bans, whitelist, blacklist, rate limit, GeoIP, custom rules) and returns whether the connection should be accepted.

```pascal
function IsConnectionAllowed(const aIP: string): Boolean;
```

```cpp
bool __fastcall IsConnectionAllowed(const UnicodeString aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `const string` | Remote client address as reported by the underlying socket. Both IPv4 and IPv6 are supported. |

**Returns:** True when the connection passes every enabled check; False if any module rejects it. On rejection OnFiltered and OnViolation fire with the matching violation type. (`Boolean`)

**Remarks**

IsConnectionAllowed is the primary entry point invoked by TsgcWebSocketServer, TsgcWebSocketHTTPServer and TsgcWebSocketServer_HTTPAPI at handshake time as soon as the Firewall property is assigned, so manual calls are rarely required. It applies the modules in the documented order: if the IP is whitelisted, all further checks are skipped and True is returned; otherwise bans, blacklist, rate limit, GeoIP and CustomRules are evaluated sequentially. The method is thread-safe and updates Stats and threat-score counters as it runs.

**Example**

```pascal
// manual pre-filter (usually not needed — wiring the Firewall property is enough)
if not sgcWebSocketFirewall1.IsConnectionAllowed(Connection.IP) then
  Connection.Disconnect;
```

### IsForwardedIPAllowed

Per-request verdict for an address resolved from the forwarded headers. Applies the address-identity checks and deliberately leaves out the connection-scoped ones.

```pascal
function IsForwardedIPAllowed(const aIP: string): Boolean;
```

```cpp
bool __fastcall IsForwardedIPAllowed(const UnicodeString aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `const string` | Client address returned by ResolveClientIP. Both IPv4 and IPv6 are supported. |

**Returns:** True when the address passes every applicable check; False when whitelist, blacklist, bans, GeoIP or a custom rule rejects it. On rejection OnFiltered and OnViolation fire with the matching violation type. (`Boolean`)

**Remarks**

IsForwardedIPAllowed runs the same address-identity checks as IsConnectionAllowed, that is Whitelist, Blacklist, active bans, GeoIP and CustomRules, but it skips the connection-scoped ones. RateLimit.`MaxConnectionsPerIP` and the internal connection counter are excluded on purpose, because they track sockets and a reverse proxy carries requests from many end clients over a small number of upstream connections. Calling it once per request is therefore safe and does not inflate any counter. The servers invoke it automatically after ResolveClientIP produces an address different from the peer, answering a rejected request with 403 Forbidden on the HTTP servers and dropping the connection for WebSocket and the other protocol handlers, so a manual call is only needed in custom request pipelines. The method is thread-safe. See Firewall: Real Client IP Behind a Reverse Proxy.

**Example**

```pascal
vClientIP := sgcWebSocketFirewall1.ResolveClientIP(Connection.PeerIP,
  Connection.HeadersRequest);
if not sgcWebSocketFirewall1.IsForwardedIPAllowed(vClientIP) then
  Connection.Disconnect;
```

### IsMessageAllowed

Core per-message filter. Runs the enabled content-inspection modules (SQL injection, XSS, path traversal, command injection, payload limit, flood protection, custom rules) and returns whether the message should be delivered.

```pascal
function IsMessageAllowed(const aIP: string; const aMessage: string): Boolean;
```

```cpp
bool __fastcall IsMessageAllowed(const UnicodeString aIP, const UnicodeString aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `const string` | Remote client address that sent the message. Used for per-IP flood counters, threat-score attribution and ban escalation. |
| `aMessage` | `const string` | Full message payload (text or decoded binary) that will be scanned for malicious patterns and compared against PayloadLimit.MaxSizeBytes. |

**Returns:** True when the message passes every enabled filter; False when any module reports a violation. OnFiltered and OnViolation fire on rejection and the threat score is updated accordingly. (`Boolean`)

**Remarks**

IsMessageAllowed is invoked automatically for every text/binary frame once the Firewall property is wired to a server; it rarely needs to be called manually. Detection results accumulate into the ThreatScore subsystem, so recurrent offenders can be banned automatically once AutoBanThreshold is reached. For pipelines that already decoded a message off-thread, call IsMessageAllowed to re-apply the same filters before persisting or forwarding the payload.

**Example**

```pascal
if not sgcWebSocketFirewall1.IsMessageAllowed(Connection.IP, aText) then
  Connection.Disconnect;
```

### RegisterConnection

Records a new accepted connection for the given IP, incrementing the per-IP counters used by RateLimit and feeding the ThreatScore decay window.

```pascal
procedure RegisterConnection(const aIP: string);
```

```cpp
void __fastcall RegisterConnection(const UnicodeString aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `const string` | IPv4 or IPv6 address of the client whose connection has just been accepted. |

**Remarks**

RegisterConnection is invoked automatically by the server integration right after IsConnectionAllowed returns True. Call it yourself only when wiring the firewall into a custom transport that bypasses the built-in servers. Every call must be balanced by a matching UnregisterConnection on disconnect, otherwise the rate-limit counters grow unbounded.

**Example**

```pascal
// manual wiring for a custom transport
procedure TMyTransport.OnAccept(const aIP: string);
begin
  sgcWebSocketFirewall1.RegisterConnection(aIP);
end;
```

### UnregisterConnection

Decrements the per-IP connection counter when a previously registered connection closes, freeing capacity for RateLimit.

```pascal
procedure UnregisterConnection(const aIP: string);
```

```cpp
void __fastcall UnregisterConnection(const UnicodeString aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `const string` | IPv4 or IPv6 address of the client whose connection has been closed. |

**Remarks**

UnregisterConnection is the counterpart to RegisterConnection and is invoked automatically by the server integration on disconnect. Each call decrements the active-connection count for the IP; the firewall never drops below zero, so extra calls are harmless. For custom transports, call it from your disconnect path exactly once per RegisterConnection to keep RateLimit counters accurate.

**Example**

```pascal
procedure TMyTransport.OnClose(const aIP: string);
begin
  sgcWebSocketFirewall1.UnregisterConnection(aIP);
end;
```

### RegisterFailedAttempt

Application-level hook that records a failed authentication attempt from the given IP, feeding the BruteForce tracker and potentially triggering an automatic ban.

```pascal
procedure RegisterFailedAttempt(const aIP: string);
```

```cpp
void __fastcall RegisterFailedAttempt(const UnicodeString aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `const string` | IPv4 or IPv6 address of the client whose authentication or protocol-level handshake just failed. |

**Remarks**

BruteForce can only track what the application reports. Call RegisterFailedAttempt from any OnAuthentication, OnConnectAuth, JWT-validation or API-key handler when the credentials are rejected. Once MaxAttempts accumulate within BruteForce.TimeWindowSec the IP is automatically banned for BanDurationSec (extended by BanEscalation when enabled). The call also contributes to the threat score via the configured weight.

**Example**

```pascal
procedure TForm1.ServerAuthentication(Connection: TsgcWSConnection;
  aUser, aPassword: string; var Authenticated: Boolean);
begin
  Authenticated := (aUser = 'admin') and (aPassword = 'secret');
  if not Authenticated then
    sgcWebSocketFirewall1.RegisterFailedAttempt(Connection.IP);
end;
```

### BanIP

Manually bans an IP address for the specified duration, adding it to the active ban list so all subsequent connections from that IP are rejected.

```pascal
procedure BanIP(const aIP: string; aDurationSec: Integer = 0);
```

```cpp
void __fastcall BanIP(const UnicodeString aIP, int aDurationSec = 0);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `const string` | IPv4 or IPv6 address to ban. The ban applies to the exact address; CIDR ranges must be added via the Blacklist property instead. |
| `aDurationSec` | `Integer` | Ban duration in seconds. Pass 0 (the default) for a permanent ban that is only cleared by UnbanIP, ClearBans, or BanEscalation rotation. |

**Remarks**

Use BanIP to block an IP programmatically from application code (for example, from a custom authentication failure handler or an external intrusion-detection feed). The ban is stored together with the bans produced by BruteForce and ThreatScore, so IsBanned, SaveBansToFile and ClearBans all see it. If BanEscalation.Enabled is True the escalation counter is advanced, so repeated manual bans on the same IP grow in duration according to the configured levels. Calls are thread-safe.

**Example**

```pascal
// ban an IP for 10 minutes
sgcWebSocketFirewall1.BanIP('203.0.113.45', 600);

// permanent ban
sgcWebSocketFirewall1.BanIP('198.51.100.7', 0);
```

### UnbanIP

Removes the active ban record for a single IP address so the client can reconnect on its next attempt.

```pascal
procedure UnbanIP(const aIP: string);
```

```cpp
void __fastcall UnbanIP(const UnicodeString aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `const string` | IPv4 or IPv6 address whose ban should be lifted. If the IP is not currently banned the call is a no-op. |

**Remarks**

UnbanIP removes both manual (BanIP) and automatic (BruteForce / ThreatScore auto-ban) entries. It does not reset the threat score or the BruteForce attempt counter; follow with ResetThreatScore or ClearTracking to forgive the history too. The call is thread-safe and safe to invoke from UI threads for admin dashboards.

**Example**

```pascal
// admin action from the management console
sgcWebSocketFirewall1.UnbanIP('203.0.113.45');
```

### IsBanned

Returns True when the given IP address is currently banned, taking into account both manual and automatic bans and their remaining duration.

```pascal
function IsBanned(const aIP: string): Boolean;
```

```cpp
bool __fastcall IsBanned(const UnicodeString aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `const string` | IPv4 or IPv6 address to check against the ban list. |

**Returns:** True if the IP is currently banned; False otherwise. Expired timed bans are treated as not banned and evicted lazily on the next check. (`Boolean`)

**Remarks**

IsBanned is cheap and thread-safe, so it can be called from custom event handlers to short-circuit application logic before further processing. It does not consult the Blacklist or GeoIP lists; those are evaluated by IsConnectionAllowed. Use IsBanned specifically to answer "is this IP currently under an active ban?".

**Example**

```pascal
if sgcWebSocketFirewall1.IsBanned(Connection.IP) then
  Log('rejected banned IP: ' + Connection.IP);
```

### ClearBans

Removes every active ban from the firewall, immediately allowing previously blocked IPs to reconnect (subject to the other firewall checks).

```pascal
procedure ClearBans;
```

```cpp
void __fastcall ClearBans();
```

**Remarks**

Clears bans produced by manual BanIP calls as well as those created automatically by BruteForce and ThreatScore auto-ban. Tracking data (attempt counts, threat scores, rate-limit windows) is not affected; call ClearTracking to reset that state as well. The operation is thread-safe.

**Example**

```pascal
// wipe every active ban at start-up
sgcWebSocketFirewall1.ClearBans;
```

### ClearTracking

Resets all internal tracking state: per-IP connection counts, brute-force attempt logs, flood-protection message counters and threat scores.

```pascal
procedure ClearTracking;
```

```cpp
void __fastcall ClearTracking();
```

**Remarks**

ClearTracking does not remove active bans (use ClearBans for that) and does not reset runtime statistics (Stats). It is useful after configuration changes, when you want the firewall to start fresh without restarting the process, or when tests need a known state between runs. The operation is thread-safe.

**Example**

```pascal
// reset counters and threat scores after a configuration change
sgcWebSocketFirewall1.ClearTracking;
```

### SaveBansToFile

Writes the current ban list, including expiry timestamps and escalation levels, to the specified file so it can be restored with LoadBansFromFile.

```pascal
procedure SaveBansToFile(const aFileName: string);
```

```cpp
void __fastcall SaveBansToFile(const UnicodeString aFileName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `const string` | Destination file path. Existing files are overwritten atomically. |

**Remarks**

Call SaveBansToFile on a timer or during graceful shutdown so the ban state survives restarts and upgrades. Only active bans are written; expired records are skipped. The file format is a compact binary stream — match it to the corresponding LoadBansFromFile/LoadBansFromStream calls, do not edit it by hand.

**Example**

```pascal
// persist bans during graceful shutdown
sgcWebSocketFirewall1.SaveBansToFile('bans.dat');
```

### LoadBansFromFile

Restores the active ban list from a file previously written by SaveBansToFile, so bans survive process restarts.

```pascal
procedure LoadBansFromFile(const aFileName: string);
```

```cpp
void __fastcall LoadBansFromFile(const UnicodeString aFileName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `const string` | Path to the ban file to load. Missing or empty files are ignored without raising an exception. |

**Remarks**

Each record stores the IP, expiry timestamp and escalation level. Bans whose expiry has already passed are dropped during loading, so only still-valid bans are re-applied. The operation merges with the in-memory list; call ClearBans first if you need a clean replacement.

**Example**

```pascal
// restore bans at start-up
sgcWebSocketFirewall1.LoadBansFromFile('bans.dat');
```

### SaveBansToStream

Serializes the active ban list into any writable TStream, useful for persistence backends that are not file-based (databases, network sync, encrypted archives).

```pascal
procedure SaveBansToStream(aStream: TStream);
```

```cpp
void __fastcall SaveBansToStream(TStream * aStream);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aStream` | `TStream` | Writable destination stream; data is appended at the current Position and Position is advanced past the written block. |

**Remarks**

The produced layout is identical to SaveBansToFile and can therefore be round-tripped through LoadBansFromStream. Only active bans are written; expired entries are filtered out at serialization time. Call Seek(0, soBeginning) on the stream before reading it back.

**Example**

```pascal
var
  oStream: TMemoryStream;
begin
  oStream := TMemoryStream.Create;
  try
    sgcWebSocketFirewall1.SaveBansToStream(oStream);
    oStream.SaveToFile('bans.dat');
  finally
    oStream.Free;
  end;
end;
```

### LoadBansFromStream

Reads ban records from any TStream (memory, network, resource) in the same format produced by SaveBansToStream.

```pascal
procedure LoadBansFromStream(aStream: TStream);
```

```cpp
void __fastcall LoadBansFromStream(TStream * aStream);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aStream` | `TStream` | Readable stream positioned at the start of a ban set previously produced by SaveBansToStream. |

**Remarks**

Use the stream overload when ban persistence lives outside the filesystem — for example, a database BLOB, an encrypted archive, a cluster coordination service, or a configuration message received over the network. Expired records are discarded and the new entries are merged with any existing bans. Pair with ClearBans if you want a clean replacement instead of a merge.

**Example**

```pascal
var
  oStream: TMemoryStream;
begin
  oStream := TMemoryStream.Create;
  try
    oStream.LoadFromFile('bans.dat');
    oStream.Position := 0;
    sgcWebSocketFirewall1.LoadBansFromStream(oStream);
  finally
    oStream.Free;
  end;
end;
```

### LoadGeoIPDatabase

Loads a MaxMind GeoIP CSV database into memory so subsequent LookupCountry calls and GeoIP country-based filtering can resolve client IPs offline.

```pascal
procedure LoadGeoIPDatabase(const aFileName: string);
```

```cpp
void __fastcall LoadGeoIPDatabase(const UnicodeString aFileName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `const string` | Path to a GeoIP CSV file. Expected format per line: `start_ip,end_ip,country_code`. Both IPv4 and IPv6 ranges are supported. |

**Remarks**

Call LoadGeoIPDatabase once at start-up — typically before the server goes live — so the lookup index is built up front and subsequent connection checks do not block on disk I/O. Loading is additive: calling it again merges another file into the current index. If you prefer on-the-fly resolution (for example via a third-party library or a web service), leave the database unloaded and handle OnResolveCountry instead. GeoIP filtering is only active when GeoIP.Enabled is True and the country list is populated.

**Example**

```pascal
sgcWebSocketFirewall1.GeoIP.Enabled := True;
sgcWebSocketFirewall1.GeoIP.Mode := gmBlockList;
sgcWebSocketFirewall1.GeoIP.Countries.Add('CN');
sgcWebSocketFirewall1.LoadGeoIPDatabase('geoip.csv');
```

### LookupCountry

Returns the ISO 3166-1 alpha-2 country code for an IP address, using the loaded GeoIP database or the OnResolveCountry event handler.

```pascal
function LookupCountry(const aIP: string): string;
```

```cpp
UnicodeString __fastcall LookupCountry(const UnicodeString aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `const string` | IPv4 or IPv6 address to resolve to a country. |

**Returns:** Two-letter country code in upper case (e.g. "US", "DE", "ES") or an empty string when the IP cannot be resolved. (`string`)

**Remarks**

Resolution order: if OnResolveCountry is assigned it is invoked first and its value wins; otherwise the in-memory database populated by LoadGeoIPDatabase is consulted with a binary search over the IP ranges. Results are cached per IP for the lifetime of the firewall instance so repeated lookups are constant-time.

**Example**

```pascal
var
  vCountry: string;
begin
  vCountry := sgcWebSocketFirewall1.LookupCountry(Connection.IP);
  Log('client country: ' + vCountry);
end;
```

### IsOriginAllowed

Checks a WebSocket Origin header against WebSocketProtection.AllowedOrigins (with wildcard support) and returns whether it is accepted.

```pascal
function IsOriginAllowed(const aOrigin: string): Boolean;
```

```cpp
bool __fastcall IsOriginAllowed(const UnicodeString aOrigin);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aOrigin` | `const string` | Value of the HTTP Origin header sent by the client during the WebSocket handshake (e.g. "https://app.example.com"). |

**Returns:** True if the origin is allowed, WebSocketProtection is disabled, or AllowedOrigins is empty; False when the list is populated and the origin does not match any entry. (`Boolean`)

**Remarks**

AllowedOrigins entries may include the "*" wildcard, so "https://*.example.com" matches any subdomain. IsOriginAllowed is one of the three granular WebSocketProtection helpers and is invoked automatically by the server integration at handshake time; call it directly only when implementing a custom handshake pipeline.

**Example**

```pascal
sgcWebSocketFirewall1.WebSocketProtection.Enabled := True;
sgcWebSocketFirewall1.WebSocketProtection.AllowedOrigins.Add('https://*.example.com');

if sgcWebSocketFirewall1.IsOriginAllowed(Connection.Origin) then
  Accept := True;
```

### IsFrameSizeAllowed

Checks a single WebSocket frame size against WebSocketProtection.MaxFrameSize and returns whether it is within the configured limit.

```pascal
function IsFrameSizeAllowed(aSize: Integer): Boolean;
```

```cpp
bool __fastcall IsFrameSizeAllowed(int aSize);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSize` | `Integer` | Size in bytes of the frame or message payload to validate. |

**Returns:** True if the frame size is within limits (or WebSocketProtection is disabled, or MaxFrameSize is 0 meaning "unlimited"); False when the frame exceeds the maximum. (`Boolean`)

**Remarks**

This is one of three granular WebSocket handshake/frame helpers (IsOriginAllowed, IsFrameSizeAllowed, IsSubprotocolAllowed) that are normally invoked automatically by IsMessageAllowed and the server integration. Use IsFrameSizeAllowed directly when writing custom frame inspectors or validating buffered data before forwarding it to another subsystem.

**Example**

```pascal
if not sgcWebSocketFirewall1.IsFrameSizeAllowed(Length(aBytes)) then
  raise Exception.Create('frame exceeds configured MaxFrameSize');
```

### IsSubprotocolAllowed

Checks the requested WebSocket subprotocol name against WebSocketProtection.AllowedSubprotocols and returns whether it is accepted.

```pascal
function IsSubprotocolAllowed(const aSubprotocol: string): Boolean;
```

```cpp
bool __fastcall IsSubprotocolAllowed(const UnicodeString aSubprotocol);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSubprotocol` | `const string` | Subprotocol token sent by the client in the Sec-WebSocket-Protocol handshake header (e.g. "mqtt" or "wamp.2.json"). |

**Returns:** True when the subprotocol is whitelisted, WebSocketProtection is disabled, or AllowedSubprotocols is empty; False when the list is populated and no entry matches. (`Boolean`)

**Remarks**

Matching is case-insensitive. The helper is normally invoked by the server integration during the handshake; call it directly when implementing custom handshake logic that needs to restrict subprotocol negotiation.

**Example**

```pascal
sgcWebSocketFirewall1.WebSocketProtection.AllowedSubprotocols.Add('mqtt');
if not sgcWebSocketFirewall1.IsSubprotocolAllowed('binary') then
  Reject := True;
```

### ResetThreatScore

Clears the accumulated threat score for a single IP, giving it a clean slate against AutoBanThreshold without affecting other IPs.

```pascal
procedure ResetThreatScore(const aIP: string);
```

```cpp
void __fastcall ResetThreatScore(const UnicodeString aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `const string` | IPv4 or IPv6 address whose accumulated threat score should be reset to 0. |

**Remarks**

Use ResetThreatScore to forgive an IP after a false positive, after a verified legitimate user signed in, or when an operator manually whitelists the address. Active bans are not removed by this method — call UnbanIP for that. Fires OnThreatScoreChanged with the old value and 0 so dashboards and logs can update.

**Example**

```pascal
// forgive a trusted corporate proxy that tripped scoring
sgcWebSocketFirewall1.ResetThreatScore('203.0.113.10');
```

### GetBotClassification

Returns the bot classification for an IP address, using the result cache or triggering an asynchronous lookup on a cache miss.

```pascal
function GetBotClassification(const aIP: string): TsgcBotClassification;
```

```cpp
TsgcBotClassification __fastcall GetBotClassification(const UnicodeString aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `const string` | IPv4 or IPv6 address to classify. |

**Returns:** The classification of the IP: `bcUnknown`, `bcVerifiedCrawler`, `bcDatacenter`, `bcSuspectedBot`, `bcBlocklisted` or `bcHuman`. (`TsgcBotClassification`)

**Remarks**

The lookup is cache-first: if a classification for *aIP* already exists in the result cache (and has not expired after `BotDetection.CacheDurationSec` seconds), it is returned immediately. On a cache miss the method may return `bcUnknown` and schedule an asynchronous lookup (reverse DNS and/or DNSBL) on a background thread, so the call never blocks. When the background lookup completes, the result is cached, the `fvBot` counter in Stats is updated and the OnBotDetected event fires; a subsequent call to GetBotClassification then returns the resolved value. If OnResolveBot is assigned, the verdict it supplies is used instead of the built-in resolver. This method works whether or not bot detection is enabled, but a meaningful result requires `BotDetection.Enabled` and at least one configured data source.

**Example**

```pascal
var
  vBot: TsgcBotClassification;
begin
  vBot := sgcWebSocketFirewall1.GetBotClassification(Connection.IP);
  if vBot = bcBlocklisted then
    Log('blocklisted client: ' + Connection.IP);
end;
```

### ResolveClientIP

Returns the real client address for a request received through a trusted reverse proxy, or the peer address unchanged when the forwarded headers cannot be trusted.

```pascal
function ResolveClientIP(const aPeerIP: string; aHeaders: TStrings): string;
function ResolveClientIP(const aPeerIP, aXForwardedFor, aXRealIP: string): string;
```

```cpp
UnicodeString __fastcall ResolveClientIP(const UnicodeString aPeerIP, TStrings * aHeaders);
UnicodeString __fastcall ResolveClientIP(const UnicodeString aPeerIP, const UnicodeString aXForwardedFor, const UnicodeString aXRealIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPeerIP` | `const string` | Address of the socket that opened the connection, which behind a proxy is the proxy itself. |
| `aHeaders` | `TStrings` | Raw request headers. X-Forwarded-For and X-Real-IP are read from this list according to ForwardedHeaders.Mode. May be nil. |
| `aXForwardedFor` | `const string` | Full X-Forwarded-For header value, a comma separated chain. Pass an empty string when the header is absent. |
| `aXRealIP` | `const string` | X-Real-IP header value. Pass an empty string when the header is absent. |

**Returns:** The resolved client address, or `aPeerIP` unchanged when the feature is disabled, the peer is not a trusted proxy, no usable header is present, the X-Forwarded-For chain holds fewer entries than `TrustedHops`, or the candidate value does not parse as an IP address. (`string`)

**Remarks**

This overload extracts the two header values from the supplied list and forwards them to the second overload, so both share the same rules. It is the form the servers call internally, once per request.

The method first applies the trust gate: ForwardedHeaders.`Enabled` must be True and `aPeerIP` must match an entry in `TrustedProxies`, matched with the same IP and CIDR rules used by the blacklist. An empty `TrustedProxies` list means no header is ever honoured, so a client cannot forge its own address. A candidate is then taken according to `Mode`: X-Real-IP first when the mode allows it, otherwise the X-Forwarded-For chain, where every proxy appends the address of the peer it received the request from, so the last `TrustedHops` entries come from the trusted proxies and the first of those is the client address, while anything further left was written by the client itself and is never taken. A chain that holds fewer entries than `TrustedHops` does not match the declared topology, so nothing in it is trusted and `aPeerIP` is returned unchanged. Brackets, an IPv6 zone identifier and a trailing port are stripped and the value is normalized. A candidate that does not parse as IPv4 or IPv6 is discarded and the peer address is returned instead, so a malformed header can never produce a value that matches no rule. The method only computes an address; it applies no policy of its own, use IsForwardedIPAllowed for the verdict.

**Example**

```pascal
vClientIP := sgcWebSocketFirewall1.ResolveClientIP(Connection.PeerIP,
  Connection.HeadersRequest);
```

```pascal
// with TrustedHops of 1 the last entry, appended by the proxy, is the client
vClientIP := sgcWebSocketFirewall1.ResolveClientIP('10.0.0.5',
  '198.51.100.4, 203.0.113.7', '');
if not sgcWebSocketFirewall1.IsForwardedIPAllowed(vClientIP) then
  Connection.Disconnect;
```

