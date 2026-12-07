# TsgcVCLDBRangeSlider

unit: sgcEditors_VCL_DB

Add `sgcEditors_VCL_DB` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Field: TField (read-only)` | `TField` | `__property TField * Field /* read-only */;` |
| `EndField: TField (read-only)` | `TField` | `__property TField * EndField /* read-only */;` |
| `DataField: string` | `string` | `__property UnicodeString DataField;` |
| `DataSource: TDataSource` | `TDataSource` | `__property TDataSource * DataSource;` |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` |
| `EndDataField: string` | `string` | `__property UnicodeString EndDataField;` |
| `Value: Double` | `Double` | `__property double Value;` |
| `EndValue: Double` | `Double` | `__property double EndValue;` |
| `SliderModel: TsgcSliderModel (read-only)` | [TsgcSliderModel](../types/TsgcSliderModel.md) | `__property TsgcSliderModel * SliderModel /* read-only */;` |
| `Min: Double` | `Double` | `__property double Min;` |
| `Max: Double` | `Double` | `__property double Max;` |
| `RangeMode: Boolean` | `Boolean` | `__property bool RangeMode;` |
| `MinRange: Double` | `Double` | `__property double MinRange;` |
| `Step: Double` | `Double` | `__property double Step;` |
| `LargeStep: Double` | `Double` | `__property double LargeStep;` |
| `Orientation: TsgcEditorOrientation` | [TsgcEditorOrientation](../types/TsgcEditorOrientation.md) | `__property TsgcEditorOrientation Orientation;` |
| `TickInterval: Double` | `Double` | `__property double TickInterval;` |
| `TickPlacement: TsgcEditorTickPlacement` | [TsgcEditorTickPlacement](../types/TsgcEditorTickPlacement.md) | `__property TsgcEditorTickPlacement TickPlacement;` |
| `ShowLabels: Boolean` | `Boolean` | `__property bool ShowLabels;` |
| `LabelFormat: string` | `string` | `__property UnicodeString LabelFormat;` |
| `ShowValueTip: Boolean` | `Boolean` | `__property bool ShowValueTip;` |
| `DroppedDown: Boolean` | `Boolean` | `__property bool DroppedDown;` |
| `FormatSettings: TFormatSettings` | `TFormatSettings` | `__property TFormatSettings FormatSettings;` |
| `Model: TsgcEditorModel (read-only)` | [TsgcEditorModel](../types/TsgcEditorModel.md) | `__property TsgcEditorModel * Model /* read-only */;` |
| `InnerEdit: TsgcVCLEditorInnerEdit (read-only)` | [TsgcVCLEditorInnerEdit](../types/TsgcVCLEditorInnerEdit.md) | `__property TsgcVCLEditorInnerEdit * InnerEdit /* read-only */;` |
| `Popup: TsgcVCLEditorPopup (read-only)` | [TsgcVCLEditorPopup](../types/TsgcVCLEditorPopup.md) | `__property TsgcVCLEditorPopup * Popup /* read-only */;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |
| `TextStyle: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * TextStyle;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnChangeComplete: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnChangeComplete;` |
| `OnFormatLabel: TsgcSliderFormatLabelEvent` | [TsgcSliderFormatLabelEvent](../types/TsgcSliderFormatLabelEvent.md) | `__property TsgcSliderFormatLabelEvent OnFormatLabel;` |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnChange;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |
| `OnKeyPress: TKeyPressEvent` | `TKeyPressEvent` | `__property TKeyPressEvent OnKeyPress;` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |

## Methods

Delphi

```pascal
procedure SetBounds(aLeft, aTop, aWidth, aHeight: Integer);
procedure GetChildren(Proc: TGetChildProc; Root: TComponent);
function Focused: Boolean;
procedure DropDown;
procedure CloseUp(aAccept: Boolean);
function ValidationCheck(out aMessage: string): Boolean;
procedure ValidationSetState(const aMessage: string; aRequired: Boolean);
function ValidationGetValue: string;
procedure SaveToPNG(aStream: TStream; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aScale: Double = 1);
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall SetBounds(int aLeft, int aTop, int aWidth, int aHeight);
void __fastcall GetChildren(TGetChildProc Proc, TComponent * Root);
bool __fastcall Focused();
void __fastcall DropDown();
void __fastcall CloseUp(bool aAccept);
bool __fastcall ValidationCheck(UnicodeString &aMessage);
void __fastcall ValidationSetState(const UnicodeString aMessage, bool aRequired);
UnicodeString __fastcall ValidationGetValue();
void __fastcall SaveToPNG(TStream * aStream, double aScale = 1);
void __fastcall SaveToPNG(const UnicodeString aFileName, double aScale = 1);
void __fastcall SaveToSVG(TStream * aStream, double aScale = 1);
void __fastcall SaveToSVG(const UnicodeString aFileName, double aScale = 1);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

