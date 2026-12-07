# TsgcWSFirewall

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcFirewallBanEscalation BanEscalation { get; }` | [TsgcFirewallBanEscalation](TsgcFirewallBanEscalation.md) |
| `TsgcFirewallIPList Blacklist { get; }` | [TsgcFirewallIPList](TsgcFirewallIPList.md) |
| `TsgcFirewallBotDetection BotDetection { get; }` | [TsgcFirewallBotDetection](TsgcFirewallBotDetection.md) |
| `TsgcFirewallBruteForce BruteForce { get; }` | [TsgcFirewallBruteForce](TsgcFirewallBruteForce.md) |
| `TsgcFirewallCommandInjection CommandInjection { get; }` | [TsgcFirewallCommandInjection](TsgcFirewallCommandInjection.md) |
| `TsgcFirewallRules CustomRules { get; }` | [TsgcFirewallRules](TsgcFirewallRules.md) |
| `bool Enabled { get; set; }` | `bool` |
| `TsgcFirewallFloodProtection FloodProtection { get; }` | [TsgcFirewallFloodProtection](TsgcFirewallFloodProtection.md) |
| `TsgcFirewallForwardedHeaders ForwardedHeaders { get; }` | [TsgcFirewallForwardedHeaders](TsgcFirewallForwardedHeaders.md) |
| `TsgcFirewallGeoIP GeoIP { get; }` | [TsgcFirewallGeoIP](TsgcFirewallGeoIP.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](TwsNotifyEvent.md) |
| `TsgcFirewallPathTraversal PathTraversal { get; }` | [TsgcFirewallPathTraversal](TsgcFirewallPathTraversal.md) |
| `TsgcFirewallPayloadLimit PayloadLimit { get; }` | [TsgcFirewallPayloadLimit](TsgcFirewallPayloadLimit.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcFirewallRateLimit RateLimit { get; }` | [TsgcFirewallRateLimit](TsgcFirewallRateLimit.md) |
| `TsgcFirewallSQLInjection SQLInjection { get; }` | [TsgcFirewallSQLInjection](TsgcFirewallSQLInjection.md) |
| `TsgcFirewallStats Stats { get; }` | [TsgcFirewallStats](TsgcFirewallStats.md) |
| `TsgcFirewallThreatScore ThreatScore { get; }` | [TsgcFirewallThreatScore](TsgcFirewallThreatScore.md) |
| `TsgcFirewallWebSocketProtection WebSocketProtection { get; }` | [TsgcFirewallWebSocketProtection](TsgcFirewallWebSocketProtection.md) |
| `TsgcFirewallIPList Whitelist { get; }` | [TsgcFirewallIPList](TsgcFirewallIPList.md) |
| `TsgcFirewallXSS XSS { get; }` | [TsgcFirewallXSS](TsgcFirewallXSS.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](TsgcWSBinaryEvent.md) |
| `OnBotDetected` | [TsgcFirewallOnBotDetected](TsgcFirewallOnBotDetected.md) |
| `OnConnect` | [TsgcWSConnectEvent](TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](TsgcExceptionEvent.md) |
| `OnFiltered` | [TsgcFirewallOnFiltered](TsgcFirewallOnFiltered.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](TsgcWSQueueDrainedEvent.md) |
| `OnResolveBot` | [TsgcFirewallOnResolveBot](TsgcFirewallOnResolveBot.md) |
| `OnResolveCountry` | [TsgcFirewallOnResolveCountry](TsgcFirewallOnResolveCountry.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](TsgcWSSendBufferFullEvent.md) |
| `OnThreatScoreChanged` | [TsgcFirewallOnThreatScoreChanged](TsgcFirewallOnThreatScoreChanged.md) |
| `OnViolation` | [TsgcFirewallOnViolation](TsgcFirewallOnViolation.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void BanIP(string aIP, int aDurationSec)` | `void` |
| `void ClearBans()` | `void` |
| `void ClearTracking()` | `void` |
| `void Dispose()` | `void` |
| `TsgcBotClassification GetBotClassification(string aIP)` | [TsgcBotClassification](TsgcBotClassification.md) |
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

