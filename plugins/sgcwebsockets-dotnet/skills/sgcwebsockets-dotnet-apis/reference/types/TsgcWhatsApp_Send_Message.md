# TsgcWhatsApp_Send_Message

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string AsString { get; }` | `string` |
| `string MessageId { get; set; }` | `string` |
| `TsgcWhatsAppMessageType MessageType { get; set; }` | [TsgcWhatsAppMessageType](TsgcWhatsAppMessageType.md) |
| `string MessagingProduct { get; set; }` | `string` |
| `string Raw { get; }` | `string` |
| `string To { get; set; }` | `string` |
| `string _To { get; set; }` | `string` |
| `TsgcWhatsAppMessageType _Type { get; set; }` | [TsgcWhatsAppMessageType](TsgcWhatsAppMessageType.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcJSON GetJSON()` | [TsgcJSON](TsgcJSON.md) |
| `void Read(string aJSON)` | `void` |
| `string Write()` | `string` |

