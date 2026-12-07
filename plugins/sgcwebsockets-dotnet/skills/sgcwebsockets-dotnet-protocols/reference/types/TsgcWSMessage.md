# TsgcWSMessage

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string Channel { get; set; }` | `string` |
| `string ConnectionId { get; set; }` | `string` |
| `bool EncodeBase64 { get; set; }` | `bool` |
| `string Guid { get; set; }` | `string` |
| `bool HasOffset { get; set; }` | `bool` |
| `string Id { get; set; }` | `string` |
| `IsgcJSON JSONResult { get; set; }` | [IsgcJSON](IsgcJSON.md) |
| `long Offset { get; set; }` | `long` |
| `string QoS { get; set; }` | `string` |
| `string Queue { get; set; }` | `string` |
| `string Text { get; set; }` | `string` |
| `int ThreadId { get; set; }` | `int` |
| `int errorcode { get; set; }` | `int` |
| `string errordata { get; set; }` | `string` |
| `string errormessage { get; set; }` | `string` |
| `string method { get; set; }` | `string` |
| `string params { get; set; }` | `string` |
| `string result { get; set; }` | `string` |
| `string version { get; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Clear(bool aForceClear)` | `void` |
| `void DoEnterRead(string aText)` | `void` |
| `void DoEnterWrite(bool aForceClear)` | `void` |
| `void DoLeaveRead()` | `void` |
| `void DoLeaveWrite()` | `void` |
| `void Read(string aMessage)` | `void` |
| `string Write()` | `string` |

