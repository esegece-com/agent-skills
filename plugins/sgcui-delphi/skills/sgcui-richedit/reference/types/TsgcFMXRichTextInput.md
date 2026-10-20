# TsgcFMXRichTextInput

kind: class
unit: sgcRichEdit_FMX_TextInput

## Properties

| Delphi | Type |
| --- | --- |
| `Pending: Boolean (read-only)` | `Boolean` |
| `TextService: TTextService (read-only)` | `TTextService` |

## Events

| Delphi | Type |
| --- | --- |
| `OnScale: TsgcFMXRichScaleFunc` | [TsgcFMXRichScaleFunc](./TsgcFMXRichScaleFunc.md) |

## Methods

```pascal
function GetTextService: TTextService;
function GetTargetClausePointF: TPointF;
procedure StartIMEInput;
procedure EndIMEInput;
procedure IMEStateUpdated;
function GetSelectionRect: TRectF;
function GetSelectionBounds: TRect;
procedure MarkedTextChanged(const aText: string);
function TakeChar(aChar: WideChar): Boolean;
procedure Flush;
procedure Reset;
procedure UpdateService;
function CaretLocalRect: TRectF;
```

