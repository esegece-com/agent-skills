# TsgcUIFilter

kind: class
unit: sgcUICore_Filter

## Properties

| Delphi | Type |
| --- | --- |
| `JSON: string` | `string` |
| `root: TsgcUIFilterGroup (read-only)` | [TsgcUIFilterGroup](./TsgcUIFilterGroup.md) |
| `fields: TsgcUIFilterFields` | [TsgcUIFilterFields](./TsgcUIFilterFields.md) |
| `Version: Cardinal (read-only)` | `Cardinal` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure BeginUpdate;
procedure EndUpdate;
procedure Clear;
function IsEmpty: Boolean;
function FindNode(aId: Integer): TsgcUIFilterNode;
function Validate(aErrors: TStrings = nil): Boolean;
function NodeError(aNode: TsgcUIFilterNode): TsgcUIFilterErrorKind;
function AsText: string;
function ToText(const aFormatSettings: TFormatSettings): string;
function SaveToJSON: string;
function LoadFromJSON(const aJSON: string; out aError: string): Boolean;
```

