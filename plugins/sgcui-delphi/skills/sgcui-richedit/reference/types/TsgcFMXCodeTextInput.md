# TsgcFMXCodeTextInput

kind: class
unit: sgcRichEdit_Code_FMX_TextInput

## Properties

| Delphi | Type |
| --- | --- |
| `Controller: TsgcCodeEditController (read-only)` | [TsgcCodeEditController](./TsgcCodeEditController.md) |
| `View: TsgcCodeView (read-only)` | [TsgcCodeView](./TsgcCodeView.md) |
| `Pending: Boolean (read-only)` | `Boolean` |
| `TextService: TTextService (read-only)` | `TTextService` |

## Events

| Delphi | Type |
| --- | --- |
| `OnScale: TsgcFMXCodeScaleFunc` | [TsgcFMXCodeScaleFunc](./TsgcFMXCodeScaleFunc.md) |

## Methods

```pascal
function GetTextService: TTextService;
function GetTargetClausePointF: TPointF;
procedure StartIMEInput;
procedure EndIMEInput;
procedure IMEStateUpdated;
function GetSelection: string;
function GetSelectionRect: TRectF;
function GetSelectionBounds: TRect;
function HasText: Boolean;
function ReadOnly: Boolean;
procedure MarkedTextChanged(const aText: string);
function TakeChar(aChar: WideChar): Boolean;
procedure Flush;
procedure Reset;
procedure UpdateService;
function CaretLocalRect: TRectF;
procedure ShowKeyboard(aShow: Boolean);
```

