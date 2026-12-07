# TsgcWhatsApp_Send_Message_Template

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string AsString { get; }` | `string` |
| `TsgcWhatsApp_Send_Message_Template_Components Components { get; }` | [TsgcWhatsApp_Send_Message_Template_Components](TsgcWhatsApp_Send_Message_Template_Components.md) |
| `TsgcWhatsApp_Send_Message_Template_Language Language { get; }` | [TsgcWhatsApp_Send_Message_Template_Language](TsgcWhatsApp_Send_Message_Template_Language.md) |
| `string MessageId { get; set; }` | `string` |
| `TsgcWhatsAppMessageType MessageType { get; set; }` | [TsgcWhatsAppMessageType](TsgcWhatsAppMessageType.md) |
| `string MessagingProduct { get; set; }` | `string` |
| `string Raw { get; }` | `string` |
| `string TemplateName { get; set; }` | `string` |
| `string To { get; set; }` | `string` |
| `string _To { get; set; }` | `string` |
| `TsgcWhatsAppMessageType _Type { get; set; }` | [TsgcWhatsAppMessageType](TsgcWhatsAppMessageType.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcJSON GetJSON()` | [TsgcJSON](TsgcJSON.md) |
| `void Read(string aJSON)` | `void` |
| `string Write()` | `string` |

