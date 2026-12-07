# TsgcWhatsApp_Send_Message_Template

kind: class
unit: sgcLib_WhatsApp

## Properties

| Delphi | Type |
| --- | --- |
| `Components: TsgcWhatsApp_Send_Message_Template_Components` | [TsgcWhatsApp_Send_Message_Template_Components](./TsgcWhatsApp_Send_Message_Template_Components.md) |
| `Language: TsgcWhatsApp_Send_Message_Template_Language` | [TsgcWhatsApp_Send_Message_Template_Language](./TsgcWhatsApp_Send_Message_Template_Language.md) |
| `TemplateName: string` | `string` |
| `_To: string` | `string` |
| `_Type: TsgcWhatsAppMessageType` | [TsgcWhatsAppMessageType](./TsgcWhatsAppMessageType.md) |
| `MessageId: string` | `string` |
| `MessagingProduct: string` | `string` |

## Methods

```pascal
function GetJSON: TsgcJSON;
function Write: string;
procedure Read(aJSON: IsgcJSON = nil);
```

