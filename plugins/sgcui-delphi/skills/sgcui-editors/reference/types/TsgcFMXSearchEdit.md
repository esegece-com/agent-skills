# TsgcFMXSearchEdit

kind: class
unit: sgcEditors_FMX_Button

## Properties

| Delphi | Type |
| --- | --- |
| `SearchModel: TsgcSearchEditModel (read-only)` | [TsgcSearchEditModel](./TsgcSearchEditModel.md) |
| `Buttons: TsgcEditorButtons` | [TsgcEditorButtons](./TsgcEditorButtons.md) |
| `Text: string` | `string` |
| `TextHint: string` | `string` |
| `SearchDelay: Integer` | `Integer` |
| `History: TStrings` | `TStrings` |
| `HistoryMax: Integer` | `Integer` |
| `ShowSearchButton: Boolean` | `Boolean` |
| `ShowClearButton: Boolean` | `Boolean` |
| `ButtonEditModel: TsgcButtonEditModel (read-only)` | [TsgcButtonEditModel](./TsgcButtonEditModel.md) |
| `DroppedDown: Boolean` | `Boolean` |
| `FormatSettings: TFormatSettings` | `TFormatSettings` |
| `Model: TsgcEditorModel (read-only)` | [TsgcEditorModel](./TsgcEditorModel.md) |
| `InnerEdit: TsgcFMXEditorInnerEdit (read-only)` | [TsgcFMXEditorInnerEdit](./TsgcFMXEditorInnerEdit.md) |
| `Popup: TsgcFMXEditorPopup (read-only)` | [TsgcFMXEditorPopup](./TsgcFMXEditorPopup.md) |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `TextStyle: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) |
| `ReadOnly: Boolean` | `Boolean` |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `CanFocus` |  |
| `Enabled: Boolean` | `Boolean` |
| `Height` |  |
| `HitTest` |  |
| `Margins` |  |
| `Opacity` |  |
| `PopupMenu` |  |
| `Position` |  |
| `Size` |  |
| `TabOrder: TTabOrder` | `TTabOrder` |
| `TabStop: Boolean` | `Boolean` |
| `Hint: string` | `string` |
| `ParentShowHint: Boolean` | `Boolean` |
| `ShowHint: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
| `Width` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `MaxFPS: Integer` | `Integer` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnButtonClick: TsgcEditorButtonClickEvent` | [TsgcEditorButtonClickEvent](./TsgcEditorButtonClickEvent.md) |
| `OnDrawButton: TsgcEditorDrawButtonEvent` | [TsgcEditorDrawButtonEvent](./TsgcEditorDrawButtonEvent.md) |
| `OnSearch: TsgcEditorSearchEvent` | [TsgcEditorSearchEvent](./TsgcEditorSearchEvent.md) |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |

## Methods

```pascal
procedure Search;
procedure ClearHistory;
procedure DropDown;
procedure CloseUp(aAccept: Boolean);
function ValidationCheck(out aMessage: string): Boolean;
procedure ValidationSetState(const aMessage: string; aRequired: Boolean);
function ValidationGetValue: string;
procedure SaveToPNG(aStream: TStream; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aScale: Double = 1);
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```

