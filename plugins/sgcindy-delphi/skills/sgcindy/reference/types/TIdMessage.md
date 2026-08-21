# TIdMessage

kind: class
unit: IdMessage

## Properties

| Delphi | Type |
| --- | --- |
| `Flags: TIdMessageFlagsSet` | `TIdMessageFlagsSet` |
| `IsEncoded: Boolean` | `Boolean` |
| `MsgId: string` | `string` |
| `Headers: TIdHeaderList` | [TIdHeaderList](./TIdHeaderList.md) |
| `MessageParts: TIdMessageParts (read-only)` | [TIdMessageParts](./TIdMessageParts.md) |
| `MIMEBoundary: TIdMIMEBoundary (read-only)` | [TIdMIMEBoundary](./TIdMIMEBoundary.md) |
| `UID: String` | `String` |
| `IsMsgSinglePartMime: Boolean` | `Boolean` |
| `AttachmentEncoding: string` | `string` |
| `Body: TStrings` | `TStrings` |
| `BccList: TIdEmailAddressList` | [TIdEmailAddressList](./TIdEMailAddressList.md) |
| `CharSet: string` | `string` |
| `CCList: TIdEmailAddressList` | [TIdEmailAddressList](./TIdEMailAddressList.md) |
| `ContentType: string` | `string` |
| `ContentTransferEncoding: string` | `string` |
| `ContentDisposition: string` | `string` |
| `Date: TDateTime` | `TDateTime` |
| `Encoding: TIdMessageEncoding` | [TIdMessageEncoding](./TIdMessageEncoding.md) |
| `ExtraHeaders: TIdHeaderList` | [TIdHeaderList](./TIdHeaderList.md) |
| `FromList: TIdEmailAddressList` | [TIdEmailAddressList](./TIdEMailAddressList.md) |
| `From: TIdEmailAddressItem` | [TIdEmailAddressItem](./TIdEMailAddressItem.md) |
| `NewsGroups: TStrings` | `TStrings` |
| `NoEncode: Boolean` | `Boolean` |
| `NoDecode: Boolean` | `Boolean` |
| `Organization: string` | `string` |
| `Priority: TIdMessagePriority` | [TIdMessagePriority](./TIdMessagePriority.md) |
| `ReceiptRecipient: TIdEmailAddressItem` | [TIdEmailAddressItem](./TIdEMailAddressItem.md) |
| `Recipients: TIdEmailAddressList` | [TIdEmailAddressList](./TIdEMailAddressList.md) |
| `References: string` | `string` |
| `InReplyTo: String` | `String` |
| `ReplyTo: TIdEmailAddressList` | [TIdEmailAddressList](./TIdEMailAddressList.md) |
| `Subject: string` | `string` |
| `Sender: TIdEmailAddressItem` | [TIdEmailAddressItem](./TIdEMailAddressItem.md) |
| `UseNowForDate: Boolean` | `Boolean` |
| `LastGeneratedHeaders: TIdHeaderList (read-only)` | [TIdHeaderList](./TIdHeaderList.md) |
| `ConvertPreamble: Boolean` | `Boolean` |
| `ExceptionOnBlockedAttachments: Boolean` | `Boolean` |
| `AttachmentTempDirectory: string` | `string` |
| `Version: string (read-only)` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnInitializeISO: TIdInitializeIsoEvent` | [TIdInitializeIsoEvent](./TIdInitializeIsoEvent.md) |
| `OnCreateAttachment: TIdCreateAttachmentEvent` | [TIdCreateAttachmentEvent](./TIdCreateAttachmentEvent.md) |

## Methods

```pascal
procedure AddHeader(const AValue: string);
procedure Clear;
procedure ClearBody;
procedure ClearHeader;
procedure GenerateHeader;
procedure InitializeISO(var VHeaderEncoding: Char; var VCharSet: String);
function IsBodyEncodingRequired: Boolean;
function IsBodyEmpty: Boolean;
procedure LoadFromFile(const AFileName: string; const AHeadersOnly: Boolean = False);
procedure LoadFromStream(AStream: TStream; const AHeadersOnly: Boolean = False);
procedure ProcessHeaders;
procedure SaveToFile(const AFileName : string; const AHeadersOnly: Boolean = False);
procedure SaveToStream(AStream: TStream; const AHeadersOnly: Boolean = False);
procedure DoCreateAttachment(const AHeaders: TStrings; var VAttachment: TIdAttachment);
procedure RemoveFreeNotification(AComponent: TComponent);
```

