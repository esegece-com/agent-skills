# TsgcWSActiveMQSTOMPHeadersMessage

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string ACK { get; set; }` | `string` |
| `int ContentLength { get; set; }` | `int` |
| `string ContentType { get; set; }` | `string` |
| `string Destination { get; set; }` | `string` |
| `int Expires { get; set; }` | `int` |
| `string MessageId { get; set; }` | `string` |
| `int Priority { get; set; }` | `int` |
| `bool Redelivered { get; set; }` | `bool` |
| `string ReplyTo { get; set; }` | `string` |
| `string Subscription { get; set; }` | `string` |
| `string Text { get; }` | `string` |
| `string Timestamp { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `string Header(string aName)` | `string` |
| `bool HeaderExists(string aName)` | `bool` |

