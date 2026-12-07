# TsgcVCLLayoutControl

unit: sgcEditors_VCL_Layout

Add `sgcEditors_VCL_Layout` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `ScrollY: Integer` | `Integer` | `__property int ScrollY;` |
| `MaxScrollY: Integer (read-only)` | `Integer` | `__property int MaxScrollY /* read-only */;` |
| `Model: TsgcLayoutModel (read-only)` | [TsgcLayoutModel](../types/TsgcLayoutModel.md) | `__property TsgcLayoutModel * Model /* read-only */;` |
| `Engine: TsgcLayoutEngine (read-only)` | [TsgcLayoutEngine](../types/TsgcLayoutEngine.md) | `__property TsgcLayoutEngine * Engine /* read-only */;` |
| `Items: TsgcLayoutItems` | [TsgcLayoutItems](../types/TsgcLayoutItems.md) | `__property TsgcLayoutItems * Items;` |
| `Direction: TsgcLayoutDirection` | [TsgcLayoutDirection](../types/TsgcLayoutDirection.md) | `__property TsgcLayoutDirection Direction;` |
| `Columns: Integer` | `Integer` | `__property int Columns;` |
| `CaptionPosition: TsgcLayoutCaptionPosition` | [TsgcLayoutCaptionPosition](../types/TsgcLayoutCaptionPosition.md) | `__property TsgcLayoutCaptionPosition CaptionPosition;` |
| `AlignCaptions: Boolean` | `Boolean` | `__property bool AlignCaptions;` |
| `CaptionWidth: Integer` | `Integer` | `__property int CaptionWidth;` |
| `Padding: Integer` | `Integer` | `__property int Padding;` |
| `ItemSpacing: Integer` | `Integer` | `__property int ItemSpacing;` |
| `AutoAddControls: Boolean` | `Boolean` | `__property bool AutoAddControls;` |
| `AutoTabOrder: Boolean` | `Boolean` | `__property bool AutoTabOrder;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |
| `TextStyle: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * TextStyle;` |
| `AutoScroll: Boolean` | `Boolean` | `__property bool AutoScroll;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `AutoSize` |  | `__property AutoSize;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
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
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |
| `OnLayoutChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnLayoutChange;` |
| `OnTabChange: TsgcVCLLayoutTabChangeEvent` | [TsgcVCLLayoutTabChangeEvent](../types/TsgcVCLLayoutTabChangeEvent.md) | `__property TsgcVCLLayoutTabChangeEvent OnTabChange;` |

## Methods

Delphi

```pascal
function FindItem(const aName: string): TsgcLayoutItem;
function ItemOfControl(aControl: TControl): TsgcLayoutItem;
function AddControl(aControl: TControl; const aCaption: string; aParent: TsgcLayoutItem = nil): TsgcLayoutItem;
procedure HideItem(const aName: string);
procedure ShowItem(const aName: string);
function SaveLayout: string;
function LoadLayout(const aJSON: string): Boolean;
procedure SaveLayoutToFile(const aFileName: string);
function LoadLayoutFromFile(const aFileName: string): Boolean;
procedure SaveLayoutToStream(aStream: TStream);
function LoadLayoutFromStream(aStream: TStream): Boolean;
procedure RefreshLayout;
procedure SaveToPNG(aStream: TStream; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aScale: Double = 1);
procedure ScrollInView(aControl: TControl);
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
TsgcLayoutItem * __fastcall FindItem(const UnicodeString aName);
TsgcLayoutItem * __fastcall ItemOfControl(TControl * aControl);
TsgcLayoutItem * __fastcall AddControl(TControl * aControl, const UnicodeString aCaption, TsgcLayoutItem * aParent = nil);
void __fastcall HideItem(const UnicodeString aName);
void __fastcall ShowItem(const UnicodeString aName);
UnicodeString __fastcall SaveLayout();
bool __fastcall LoadLayout(const UnicodeString aJSON);
void __fastcall SaveLayoutToFile(const UnicodeString aFileName);
bool __fastcall LoadLayoutFromFile(const UnicodeString aFileName);
void __fastcall SaveLayoutToStream(TStream * aStream);
bool __fastcall LoadLayoutFromStream(TStream * aStream);
void __fastcall RefreshLayout();
void __fastcall SaveToPNG(TStream * aStream, double aScale = 1);
void __fastcall SaveToPNG(const UnicodeString aFileName, double aScale = 1);
void __fastcall SaveToSVG(TStream * aStream, double aScale = 1);
void __fastcall SaveToSVG(const UnicodeString aFileName, double aScale = 1);
void __fastcall ScrollInView(TControl * aControl);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

