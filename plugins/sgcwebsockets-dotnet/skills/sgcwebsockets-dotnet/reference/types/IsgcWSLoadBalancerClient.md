# IsgcWSLoadBalancerClient

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void LBBroadcastStream(Stream aStream, string aChannel, string aProtocol, string aExclude, string aInclude, int aSize, TwsStreaming aStreaming)` | `void` |
| `void LBBroadcastText(string aMessage, string aChannel, string aProtocol, string aExclude, string aInclude)` | `void` |
| `bool LBGetActive()` | `bool` |
| `void LBSetActive(bool Value)` | `void` |
| `void LBWriteDataGuidStream(string aGuid, Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |
| `void LBWriteDataGuidText(string aGuid, string aMessage)` | `void` |
| `void LBWriteDataText(string aText)` | `void` |

