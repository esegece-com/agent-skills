# TIdReplyPOP3

kind: class
unit: IdReplyPOP3

## Properties

| Delphi | Type |
| --- | --- |
| `EnhancedCode: String` | `String` |
| `FormattedReply: TStrings` | `TStrings` |
| `NumericCode: Integer` | `Integer` |
| `Code: string` | `string` |
| `Text: TStrings` | `TStrings` |

## Methods

```pascal
constructor CreateWithReplyTexts( ACollection: TCollection = nil; AReplyTexts: TIdReplies = nil);
procedure Assign(ASource: TPersistent);
procedure Clear;
procedure RaiseReplyError;
class function IsEndMarker(const ALine: string): Boolean;
constructor CreateWithReplyTexts(ACollection: TCollection; AReplyTexts: TIdReplies);
function ReplyExists: Boolean;
procedure SetReply(const ACode: Integer; const AText: string);
procedure SetReply(const ACode: string; const AText: string);
procedure UpdateText;
```

