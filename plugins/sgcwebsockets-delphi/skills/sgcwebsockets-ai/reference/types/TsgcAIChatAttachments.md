# TsgcAIChatAttachments

kind: class
unit: sgcAI_Chat

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `Items[aIndex: Integer]: TsgcAIChatAttachment (read-only)` | [TsgcAIChatAttachment](./TsgcAIChatAttachment.md) |

## Methods

```pascal
function Add(const aBase64, aMediaType: string; const aFileName: string = ''): TsgcAIChatAttachment;
function AddFile(const aFileName: string): TsgcAIChatAttachment;
procedure Clear;
```

