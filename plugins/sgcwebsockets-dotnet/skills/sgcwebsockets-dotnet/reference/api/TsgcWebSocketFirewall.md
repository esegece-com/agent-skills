# TsgcWebSocketFirewall

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcFirewallBanEscalation BanEscalation { get; }` | [TsgcFirewallBanEscalation](../types/TsgcFirewallBanEscalation.md) |
| `TsgcFirewallIPList Blacklist { get; }` | [TsgcFirewallIPList](../types/TsgcFirewallIPList.md) |
| `TsgcFirewallBotDetection BotDetection { get; }` | [TsgcFirewallBotDetection](../types/TsgcFirewallBotDetection.md) |
| `TsgcFirewallBruteForce BruteForce { get; }` | [TsgcFirewallBruteForce](../types/TsgcFirewallBruteForce.md) |
| `TsgcFirewallCommandInjection CommandInjection { get; }` | [TsgcFirewallCommandInjection](../types/TsgcFirewallCommandInjection.md) |
| `TsgcFirewallRules CustomRules { get; }` | [TsgcFirewallRules](../types/TsgcFirewallRules.md) |
| `bool Enabled { get; set; }` | `bool` |
| `TsgcFirewallFloodProtection FloodProtection { get; }` | [TsgcFirewallFloodProtection](../types/TsgcFirewallFloodProtection.md) |
| `TsgcFirewallForwardedHeaders ForwardedHeaders { get; }` | [TsgcFirewallForwardedHeaders](../types/TsgcFirewallForwardedHeaders.md) |
| `TsgcFirewallGeoIP GeoIP { get; }` | [TsgcFirewallGeoIP](../types/TsgcFirewallGeoIP.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcFirewallPathTraversal PathTraversal { get; }` | [TsgcFirewallPathTraversal](../types/TsgcFirewallPathTraversal.md) |
| `TsgcFirewallPayloadLimit PayloadLimit { get; }` | [TsgcFirewallPayloadLimit](../types/TsgcFirewallPayloadLimit.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcFirewallRateLimit RateLimit { get; }` | [TsgcFirewallRateLimit](../types/TsgcFirewallRateLimit.md) |
| `TsgcFirewallSQLInjection SQLInjection { get; }` | [TsgcFirewallSQLInjection](../types/TsgcFirewallSQLInjection.md) |
| `TsgcFirewallStats Stats { get; }` | [TsgcFirewallStats](../types/TsgcFirewallStats.md) |
| `TsgcFirewallThreatScore ThreatScore { get; }` | [TsgcFirewallThreatScore](../types/TsgcFirewallThreatScore.md) |
| `TsgcFirewallWebSocketProtection WebSocketProtection { get; }` | [TsgcFirewallWebSocketProtection](../types/TsgcFirewallWebSocketProtection.md) |
| `TsgcFirewallIPList Whitelist { get; }` | [TsgcFirewallIPList](../types/TsgcFirewallIPList.md) |
| `TsgcFirewallXSS XSS { get; }` | [TsgcFirewallXSS](../types/TsgcFirewallXSS.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnBotDetected` | [TsgcFirewallOnBotDetected](../types/TsgcFirewallOnBotDetected.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFiltered` | [TsgcFirewallOnFiltered](../types/TsgcFirewallOnFiltered.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnResolveBot` | [TsgcFirewallOnResolveBot](../types/TsgcFirewallOnResolveBot.md) |
| `OnResolveCountry` | [TsgcFirewallOnResolveCountry](../types/TsgcFirewallOnResolveCountry.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |
| `OnThreatScoreChanged` | [TsgcFirewallOnThreatScoreChanged](../types/TsgcFirewallOnThreatScoreChanged.md) |
| `OnViolation` | [TsgcFirewallOnViolation](../types/TsgcFirewallOnViolation.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void BanIP(string aIP, int aDurationSec)` | `void` |
| `void ClearBans()` | `void` |
| `void ClearTracking()` | `void` |
| `void Dispose()` | `void` |
| `TsgcBotClassification GetBotClassification(string aIP)` | [TsgcBotClassification](../types/TsgcBotClassification.md) |
| `int GetThreatScore(string aIP)` | `int` |
| `List<string> GetTopThreats(int aCount)` | `List<string>` |
| `bool IsBanned(string aIP)` | `bool` |
| `bool IsConnectionAllowed(string aIP)` | `bool` |
| `bool IsForwardedIPAllowed(string aIP)` | `bool` |
| `bool IsFrameSizeAllowed(int aSize)` | `bool` |
| `bool IsMessageAllowed(string aIP, string aMessage)` | `bool` |
| `bool IsOriginAllowed(string aOrigin)` | `bool` |
| `bool IsSubprotocolAllowed(string aSubprotocol)` | `bool` |
| `void LoadBansFromFile(string aFileName)` | `void` |
| `void LoadBansFromStream(Stream aStream)` | `void` |
| `void LoadGeoIPDatabase(string aFileName)` | `void` |
| `string LookupCountry(string aIP)` | `string` |
| `void QueueClear()` | `void` |
| `void RegisterConnection(string aIP)` | `void` |
| `void RegisterFailedAttempt(string aIP)` | `void` |
| `void ResetThreatScore(string aIP)` | `void` |
| `string ResolveClientIP(string aPeerIP, IEnumerable<string> aHeaders)` | `string` |
| `string ResolveClientIP(string aPeerIP, string aXForwardedFor, string aXRealIP)` | `string` |
| `void SaveBansToFile(string aFileName)` | `void` |
| `void SaveBansToStream(Stream aStream)` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void UnbanIP(string aIP)` | `void` |
| `void UnregisterConnection(string aIP)` | `void` |

