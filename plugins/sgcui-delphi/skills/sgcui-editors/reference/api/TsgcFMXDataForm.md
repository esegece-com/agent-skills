# TsgcFMXDataForm

unit: sgcEditors_FMX_DataForm

Add `sgcEditors_FMX_DataForm` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `SmartPasteBusy: Boolean (read-only)` | `Boolean` | `__property bool SmartPasteBusy /* read-only */;` |
| `LastSmartPasteError: string (read-only)` | `string` | `__property UnicodeString LastSmartPasteError /* read-only */;` |
| `Source: TsgcDataFormSource (read-only)` | [TsgcDataFormSource](../types/TsgcDataFormSource.md) | `__property TsgcDataFormSource Source /* read-only */;` |
| `BoundObject: TPersistent (read-only)` | `TPersistent` | `__property TPersistent * BoundObject /* read-only */;` |
| `Validator: TsgcFMXValidator (read-only)` | [TsgcFMXValidator](../types/TsgcFMXValidator.md) | `__property TsgcFMXValidator * Validator /* read-only */;` |
| `Summary: TsgcFMXValidationSummary (read-only)` | [TsgcFMXValidationSummary](../types/TsgcFMXValidationSummary.md) | `__property TsgcFMXValidationSummary * Summary /* read-only */;` |
| `Navigator: TLayout (read-only)` | `TLayout` | `__property TLayout * Navigator /* read-only */;` |
| `DataSource: TDataSource` | `TDataSource` | `__property TDataSource * DataSource;` |
| `Fields: TsgcDataFormFields` | [TsgcDataFormFields](../types/TsgcDataFormFields.md) | `__property TsgcDataFormFields * Fields;` |
| `AutoGenerate: Boolean` | `Boolean` | `__property bool AutoGenerate;` |
| `NavigatorPosition: TsgcDataFormNavigatorPosition` | [TsgcDataFormNavigatorPosition](../types/TsgcDataFormNavigatorPosition.md) | `__property TsgcDataFormNavigatorPosition NavigatorPosition;` |
| `NavigatorActions: TsgcDataFormActions` | `TsgcDataFormActions` | `__property TsgcDataFormActions NavigatorActions;` |
| `ShowSummary: Boolean` | `Boolean` | `__property bool ShowSummary;` |
| `ValidationTrigger: TsgcUIValidationTrigger` | [TsgcUIValidationTrigger](../types/TsgcUIValidationTrigger.md) | `__property TsgcUIValidationTrigger ValidationTrigger;` |
| `Items: TsgcLayoutItems` | [TsgcLayoutItems](../types/TsgcLayoutItems.md) | `__property TsgcLayoutItems * Items;` |
| `AutoAddControls: Boolean` | `Boolean` | `__property bool AutoAddControls;` |
| `Provider: TsgcUIAIProvider` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) | `__property TsgcUIAIProvider * Provider;` |
| `SmartPasteLanguage: string` | `string` | `__property UnicodeString SmartPasteLanguage;` |
| `UseRuleBasedFallback: Boolean` | `Boolean` | `__property bool UseRuleBasedFallback;` |
| `ScrollY: Single` | `Single` | `__property float ScrollY;` |
| `MaxScrollY: Single (read-only)` | `Single` | `__property float MaxScrollY /* read-only */;` |
| `Model: TsgcLayoutModel (read-only)` | [TsgcLayoutModel](../types/TsgcLayoutModel.md) | `__property TsgcLayoutModel * Model /* read-only */;` |
| `Engine: TsgcLayoutEngine (read-only)` | [TsgcLayoutEngine](../types/TsgcLayoutEngine.md) | `__property TsgcLayoutEngine * Engine /* read-only */;` |
| `Direction: TsgcLayoutDirection` | [TsgcLayoutDirection](../types/TsgcLayoutDirection.md) | `__property TsgcLayoutDirection Direction;` |
| `Columns: Integer` | `Integer` | `__property int Columns;` |
| `CaptionPosition: TsgcLayoutCaptionPosition` | [TsgcLayoutCaptionPosition](../types/TsgcLayoutCaptionPosition.md) | `__property TsgcLayoutCaptionPosition CaptionPosition;` |
| `AlignCaptions: Boolean` | `Boolean` | `__property bool AlignCaptions;` |
| `CaptionWidth: Integer` | `Integer` | `__property int CaptionWidth;` |
| `Padding: Integer` | `Integer` | `__property int Padding;` |
| `ItemSpacing: Integer` | `Integer` | `__property int ItemSpacing;` |
| `AutoTabOrder: Boolean` | `Boolean` | `__property bool AutoTabOrder;` |
| `AutoSize: Boolean` | `Boolean` | `__property bool AutoSize;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |
| `TextStyle: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * TextStyle;` |
| `AutoScroll: Boolean` | `Boolean` | `__property bool AutoScroll;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Height` |  | `__property Height;` |
| `HitTest` |  | `__property HitTest;` |
| `Margins` |  | `__property Margins;` |
| `Opacity` |  | `__property Opacity;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Position` |  | `__property Position;` |
| `Size` |  | `__property Size;` |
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
| `OnCreateEditor: TsgcFMXDataFormCreateEditorEvent` | [TsgcFMXDataFormCreateEditorEvent](../types/TsgcFMXDataFormCreateEditorEvent.md) | `__property TsgcFMXDataFormCreateEditorEvent OnCreateEditor;` |
| `OnEditorCreated: TsgcFMXDataFormEditorEvent` | [TsgcFMXDataFormEditorEvent](../types/TsgcFMXDataFormEditorEvent.md) | `__property TsgcFMXDataFormEditorEvent OnEditorCreated;` |
| `OnValidateField: TsgcFMXDataFormValidateFieldEvent` | [TsgcFMXDataFormValidateFieldEvent](../types/TsgcFMXDataFormValidateFieldEvent.md) | `__property TsgcFMXDataFormValidateFieldEvent OnValidateField;` |
| `OnValidate: TsgcFMXDataFormValidateEvent` | [TsgcFMXDataFormValidateEvent](../types/TsgcFMXDataFormValidateEvent.md) | `__property TsgcFMXDataFormValidateEvent OnValidate;` |
| `OnBeforeAction: TsgcFMXDataFormBeforeActionEvent` | [TsgcFMXDataFormBeforeActionEvent](../types/TsgcFMXDataFormBeforeActionEvent.md) | `__property TsgcFMXDataFormBeforeActionEvent OnBeforeAction;` |
| `OnAfterAction: TsgcFMXDataFormActionEvent` | [TsgcFMXDataFormActionEvent](../types/TsgcFMXDataFormActionEvent.md) | `__property TsgcFMXDataFormActionEvent OnAfterAction;` |
| `OnBeforePost: TsgcFMXDataFormBeforePostEvent` | [TsgcFMXDataFormBeforePostEvent](../types/TsgcFMXDataFormBeforePostEvent.md) | `__property TsgcFMXDataFormBeforePostEvent OnBeforePost;` |
| `OnSmartPasteDone: TsgcUISmartPasteDoneEvent` | [TsgcUISmartPasteDoneEvent](../types/TsgcUISmartPasteDoneEvent.md) | `__property TsgcUISmartPasteDoneEvent OnSmartPasteDone;` |
| `OnLayoutChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnLayoutChange;` |
| `OnTabChange: TsgcFMXLayoutTabChangeEvent` | [TsgcFMXLayoutTabChangeEvent](../types/TsgcFMXLayoutTabChangeEvent.md) | `__property TsgcFMXLayoutTabChangeEvent OnTabChange;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |

## Methods

Delphi

```pascal
procedure GenerateFields;
procedure RebuildEditors;
procedure BindObject(aObject: TPersistent);
procedure UnbindObject;
function RunAction(aAction: TsgcDataFormAction): Boolean;
function CanRunAction(aAction: TsgcDataFormAction): Boolean;
function Validate: Boolean;
function EditorOf(const aFieldName: string): TControl;
function FieldOf(aControl: TControl): TsgcDataFormField;
function GetEditorValue(aEditor: TControl): string;
function SetEditorValue(aEditor: TControl; const aValue: string): Boolean;
function SmartPaste(const aText: string): Boolean;
function SmartPasteAsync(const aText: string): Boolean;
function SmartPasteFromClipboard: Boolean;
procedure SmartPasteCancel;
function SmartPasteUndo: Boolean;
function CanSmartPasteUndo: Boolean;
procedure ClearAIFilled;
function ItemOfControl(aControl: TControl): TsgcLayoutItem;
function FindItem(const aName: string): TsgcLayoutItem;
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
void __fastcall GenerateFields();
void __fastcall RebuildEditors();
void __fastcall BindObject(TPersistent * aObject);
void __fastcall UnbindObject();
bool __fastcall RunAction(TsgcDataFormAction aAction);
bool __fastcall CanRunAction(TsgcDataFormAction aAction);
bool __fastcall Validate();
TControl * __fastcall EditorOf(const UnicodeString aFieldName);
TsgcDataFormField * __fastcall FieldOf(TControl * aControl);
UnicodeString __fastcall GetEditorValue(TControl * aEditor);
bool __fastcall SetEditorValue(TControl * aEditor, const UnicodeString aValue);
bool __fastcall SmartPaste(const UnicodeString aText);
bool __fastcall SmartPasteAsync(const UnicodeString aText);
bool __fastcall SmartPasteFromClipboard();
void __fastcall SmartPasteCancel();
bool __fastcall SmartPasteUndo();
bool __fastcall CanSmartPasteUndo();
void __fastcall ClearAIFilled();
TsgcLayoutItem * __fastcall ItemOfControl(TControl * aControl);
TsgcLayoutItem * __fastcall FindItem(const UnicodeString aName);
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
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

