# TsgcWSConnection

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool Disconnected { get; }` | `bool` |
| `string Guid { get; set; }` | `string` |
| `string HeadersResponse { get; }` | `string` |
| `string IP { get; }` | `string` |
| `string LastPing { get; }` | `string` |
| `string LastPong { get; }` | `string` |
| `string LocalIP { get; }` | `string` |
| `int LocalPort { get; }` | `int` |
| `int Port { get; }` | `int` |
| `string Protocol { get; }` | `string` |
| `long RecBytes { get; }` | `long` |
| `long SendBytes { get; }` | `long` |
| `string Subscriptions { get; }` | `string` |
| `TtcpEOFScanBuffer TCPEndOfFrameScanBuffer { get; set; }` | [TtcpEOFScanBuffer](TtcpEOFScanBuffer.md) |
| `TwsTransport Transport { get; }` | [TwsTransport](TwsTransport.md) |
| `string URL { get; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddTCPEndOfFrame(byte Value)` | `void` |
| `void ClearTCPEndOfFrame()` | `void` |
| `void Close(int aCloseCode)` | `void` |
| `void Disconnect(int aCloseCode)` | `void` |
| `void DoSubscribe(string aChannels)` | `void` |
| `void DoUnSubscribe(string aChannels)` | `void` |
| `void Ping(string aMessage)` | `void` |
| `void Subscribe(string aChannels)` | `void` |
| `void UnSubscribe(string aChannels)` | `void` |
| `string WriteAndWaitData(string Text, int aTimeOut)` | `string` |
| `void WriteData(string Text)` | `void` |

