# TsgcFMXRibbonForm

kind: class
unit: sgcToolbar_RibbonForm_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `TitleBarQAT: TsgcFMXRibbonTitleBarQAT (read-only)` | [TsgcFMXRibbonTitleBarQAT](./TsgcFMXRibbonTitleBarQAT.md) |
| `QATInTitleBar: Boolean (read-only)` | `Boolean` |
| `Ribbon: TsgcFMXRibbon` | [TsgcFMXRibbon](./TsgcFMXRibbon.md) |
| `CaptionAlignment: TsgcUIFrameCaptionAlignment` | [TsgcUIFrameCaptionAlignment](./TsgcUIFrameCaptionAlignment.md) |
| `Applied: Boolean (read-only)` | `Boolean` |
| `Form: TCommonCustomForm (read-only)` | `TCommonCustomForm` |
| `Model: TsgcUIFormFrameModel (read-only)` | [TsgcUIFormFrameModel](./TsgcUIFormFrameModel.md) |
| `TitleBar: TsgcUIFMXFormTitleBar (read-only)` | [TsgcUIFMXFormTitleBar](./TsgcUIFMXFormTitleBar.md) |
| `Enabled: Boolean` | `Boolean` |
| `TitleBarHeight: Integer` | `Integer` |
| `ShowIcon: Boolean` | `Boolean` |
| `ShowCaption: Boolean` | `Boolean` |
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

