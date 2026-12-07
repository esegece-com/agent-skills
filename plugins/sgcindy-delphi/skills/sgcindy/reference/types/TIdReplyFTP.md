# TIdReplyFTP

kind: class
unit: IdReplyFTP

## Properties

| Delphi | Type |
| --- | --- |
| `ReplyFormat: TIdReplyRFCFormat` | [TIdReplyRFCFormat](./TIdReplyRFCFormat.md) |
| `FormattedReply: TStrings` | `TStrings` |
| `NumericCode: Integer` | `Integer` |
| `Code: string` | `string` |
| `Text: TStrings` | `TStrings` |

## Methods

```pascal
constructor CreateWithReplyTexts(ACollection: TCollection = nil; AReplyTexts: TIdReplies = nil);
procedure Clear;
procedure RaiseReplyError;
class function IsEndMarker(const ALine: string): Boolean;
class function IsEndReply(const AReplyCode, ALine: string): Boolean;
function ReplyExists: Boolean;
constructor CreateWithReplyTexts(ACollection: TCollection; AReplyTexts: TIdReplies);
procedure SetReply(const ACode: Integer; const AText: string);
procedure SetReply(const ACode: string; const AText: string);
procedure UpdateText;
```

