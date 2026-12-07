# TsgcFMXDBDateRangePicker

unit: sgcEditors_FMX_DB

Add `sgcEditors_FMX_DB` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `StartField: TField (read-only)` | `TField` | `__property TField * StartField /* read-only */;` |
| `EndField: TField (read-only)` | `TField` | `__property TField * EndField /* read-only */;` |
| `DataSource: TDataSource` | `TDataSource` | `__property TDataSource * DataSource;` |
| `StartDataField: string` | `string` | `__property UnicodeString StartDataField;` |
| `EndDataField: string` | `string` | `__property UnicodeString EndDataField;` |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` |
| `StartDate: TDate` | `TDate` | `__property TDate StartDate;` |
| `EndDate: TDate` | `TDate` | `__property TDate EndDate;` |
| `AllowEmpty: Boolean` | `Boolean` | `__property bool AllowEmpty;` |
| `MinDate: TDate` | `TDate` | `__property TDate MinDate;` |
| `MaxDate: TDate` | `TDate` | `__property TDate MaxDate;` |
| `MaxRangeDays: Integer` | `Integer` | `__property int MaxRangeDays;` |
| `DisplayFormat: string` | `string` | `__property UnicodeString DisplayFormat;` |
| `RangeSeparator: string` | `string` | `__property UnicodeString RangeSeparator;` |
| `ShowPresets: Boolean` | `Boolean` | `__property bool ShowPresets;` |
| `Presets: TsgcDateRangePresets` | [TsgcDateRangePresets](../types/TsgcDateRangePresets.md) | `__property TsgcDateRangePresets * Presets;` |
| `FirstDayOfWeek: TsgcEditorFirstDayOfWeek` | [TsgcEditorFirstDayOfWeek](../types/TsgcEditorFirstDayOfWeek.md) | `__property TsgcEditorFirstDayOfWeek FirstDayOfWeek;` |
| `ShowWeekNumbers: Boolean` | `Boolean` | `__property bool ShowWeekNumbers;` |
| `ShowTodayButton: Boolean` | `Boolean` | `__property bool ShowTodayButton;` |
| `ShowClearButton: Boolean` | `Boolean` | `__property bool ShowClearButton;` |
| `TwoDigitYearPivot: Integer` | `Integer` | `__property int TwoDigitYearPivot;` |
| `AllowDayOnly: Boolean` | `Boolean` | `__property bool AllowDayOnly;` |
| `ClampInvalidDay: Boolean` | `Boolean` | `__property bool ClampInvalidDay;` |
| `TextHint: string` | `string` | `__property UnicodeString TextHint;` |
| `RangeModel: TsgcDateRangeModel (read-only)` | [TsgcDateRangeModel](../types/TsgcDateRangeModel.md) | `__property TsgcDateRangeModel * RangeModel /* read-only */;` |
| `IsEmpty: Boolean (read-only)` | `Boolean` | `__property bool IsEmpty /* read-only */;` |
| `DroppedDown: Boolean` | `Boolean` | `__property bool DroppedDown;` |
| `FormatSettings: TFormatSettings` | `TFormatSettings` | `__property TFormatSettings FormatSettings;` |
| `Model: TsgcEditorModel (read-only)` | [TsgcEditorModel](../types/TsgcEditorModel.md) | `__property TsgcEditorModel * Model /* read-only */;` |
| `InnerEdit: TsgcFMXEditorInnerEdit (read-only)` | [TsgcFMXEditorInnerEdit](../types/TsgcFMXEditorInnerEdit.md) | `__property TsgcFMXEditorInnerEdit * InnerEdit /* read-only */;` |
| `Popup: TsgcFMXEditorPopup (read-only)` | [TsgcFMXEditorPopup](../types/TsgcFMXEditorPopup.md) | `__property TsgcFMXEditorPopup * Popup /* read-only */;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |
| `TextStyle: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * TextStyle;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `CanFocus` |  | `__property CanFocus;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Height` |  | `__property Height;` |
| `HitTest` |  | `__property HitTest;` |
| `Margins` |  | `__property Margins;` |
| `Opacity` |  | `__property Opacity;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Position` |  | `__property Position;` |
| `Size` |  | `__property Size;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Width` |  | `__property Width;` |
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
| `OnDropDown: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDropDown;` |
| `OnCloseUp: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnCloseUp;` |
| `OnGetPresetRange: TsgcDateRangeGetPresetEvent` | [TsgcDateRangeGetPresetEvent](../types/TsgcDateRangeGetPresetEvent.md) | `__property TsgcDateRangeGetPresetEvent OnGetPresetRange;` |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnChange;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |

## Methods

Delphi

```pascal
procedure SetRange(const aStart, aEnd: TDateTime);
procedure Clear;
function ApplyPreset(aIndex: Integer): Boolean;
function RangeText: string;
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

C++Builder

```cpp
void __fastcall SetRange(const System::TDateTime aStart, const System::TDateTime aEnd);
void __fastcall Clear();
bool __fastcall ApplyPreset(int aIndex);
UnicodeString __fastcall RangeText();
void __fastcall DropDown();
void __fastcall CloseUp(bool aAccept);
bool __fastcall ValidationCheck(UnicodeString &aMessage);
void __fastcall ValidationSetState(const UnicodeString aMessage, bool aRequired);
UnicodeString __fastcall ValidationGetValue();
void __fastcall SaveToPNG(TStream * aStream, double aScale = 1);
void __fastcall SaveToPNG(const UnicodeString aFileName, double aScale = 1);
void __fastcall SaveToSVG(TStream * aStream, double aScale = 1);
void __fastcall SaveToSVG(const UnicodeString aFileName, double aScale = 1);
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

