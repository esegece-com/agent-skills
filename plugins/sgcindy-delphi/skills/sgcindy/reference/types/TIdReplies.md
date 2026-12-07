# TIdReplies

kind: class
unit: IdReply

## Properties

| Delphi | Type |
| --- | --- |
| `Items[Index: Integer]: TIdReply` | [TIdReply](./TIdReply.md) |

## Methods

```pascal
function Add: TIdReply;
function Add(const ACode: Integer; const AText: string): TIdReply;
function Add(const ACode, AText: string): TIdReply;
function Find(const ACode: string; AIgnore: TIdReply = nil): TIdReply;
procedure UpdateText(AReply: TIdReply);
```

