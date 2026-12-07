# TsgcUIFMXFormFrame

kind: class
unit: sgcUICore_FormFrame_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `Applied: Boolean (read-only)` | `Boolean` |
| `Form: TCommonCustomForm (read-only)` | `TCommonCustomForm` |
| `Model: TsgcUIFormFrameModel (read-only)` | [TsgcUIFormFrameModel](./TsgcUIFormFrameModel.md) |
| `TitleBar: TsgcUIFMXFormTitleBar (read-only)` | [TsgcUIFMXFormTitleBar](./TsgcUIFMXFormTitleBar.md) |
| `Enabled: Boolean` | `Boolean` |
| `TitleBarHeight: Integer` | `Integer` |
| `ShowIcon: Boolean` | `Boolean` |
| `ShowCaption: Boolean` | `Boolean` |
| `CaptionAlignment: TsgcUIFrameCaptionAlignment` | [TsgcUIFrameCaptionAlignment](./TsgcUIFrameCaptionAlignment.md) |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnHitTest: TsgcUIFMXFormFrameHitEvent` | [TsgcUIFMXFormFrameHitEvent](./TsgcUIFMXFormFrameHitEvent.md) |
| `OnPaintTitleBar: TsgcUIFMXFormFramePaintEvent` | [TsgcUIFMXFormFramePaintEvent](./TsgcUIFMXFormFramePaintEvent.md) |

## Methods

```pascal
procedure UpdateFrame;
function FormWnd: HWND;
function Hooked: Boolean;
function ScreenToDevice(const aPoint: TPointF): TPoint;
function DeviceToTitleBar(const aPoint: TPoint): TPointF;
function TitleBarToDevice(aX, aY: Single): TPoint;
```

