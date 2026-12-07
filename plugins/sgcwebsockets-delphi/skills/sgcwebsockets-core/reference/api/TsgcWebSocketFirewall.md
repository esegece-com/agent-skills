# TsgcWebSocketFirewall

unit: sgcWebSocket
Edition: Professional

Add `sgcWebSocket` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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
function ResolveClientIP(const aPeerIP: string; aHeaders: TStrings) : string;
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

