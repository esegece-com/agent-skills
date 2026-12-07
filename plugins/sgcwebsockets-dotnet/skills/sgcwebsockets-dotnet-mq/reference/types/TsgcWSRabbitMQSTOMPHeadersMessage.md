# TsgcWSRabbitMQSTOMPHeadersMessage

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string ACK { get; set; }` | `string` |
| `int ContentLength { get; set; }` | `int` |
| `string ContentType { get; set; }` | `string` |
| `string Destination { get; set; }` | `string` |
| `string MessageId { get; set; }` | `string` |
| `bool Redelivered { get; set; }` | `bool` |
| `string ReplyTo { get; set; }` | `string` |
| `string Subscription { get; set; }` | `string` |
| `string Text { get; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `string Header(string aName)` | `string` |
| `bool HeaderExists(string aName)` | `bool` |

