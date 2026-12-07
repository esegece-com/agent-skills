# TsgcVCLDataForm

unit: sgcEditors_VCL_DataForm

Add `sgcEditors_VCL_DataForm` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `SmartPasteBusy: Boolean (read-only)` | `Boolean` | `__property bool SmartPasteBusy /* read-only */;` |
| `LastSmartPasteError: string (read-only)` | `string` | `__property UnicodeString LastSmartPasteError /* read-only */;` |
| `Source: TsgcDataFormSource (read-only)` | [TsgcDataFormSource](../types/TsgcDataFormSource.md) | `__property TsgcDataFormSource Source /* read-only */;` |
| `Validator: TsgcVCLValidator (read-only)` | [TsgcVCLValidator](../types/TsgcVCLValidator.md) | `__property TsgcVCLValidator * Validator /* read-only */;` |
| `Summary: TsgcVCLValidationSummary (read-only)` | [TsgcVCLValidationSummary](../types/TsgcVCLValidationSummary.md) | `__property TsgcVCLValidationSummary * Summary /* read-only */;` |
| `Navigator: TWinControl (read-only)` | `TWinControl` | `__property TWinControl * Navigator /* read-only */;` |
| `DataSource: TDataSource` | `TDataSource` | `__property TDataSource * DataSource;` |
| `Fields: TsgcDataFormFields` | [TsgcDataFormFields](../types/TsgcDataFormFields.md) | `__property TsgcDataFormFields * Fields;` |
| `AutoGenerate: Boolean` | `Boolean` | `__property bool AutoGenerate;` |
| `NavigatorPosition: TsgcDataFormNavigatorPosition` | [TsgcDataFormNavigatorPosition](../types/TsgcDataFormNavigatorPosition.md) | `__property TsgcDataFormNavigatorPosition NavigatorPosition;` |
| `NavigatorActions: TsgcDataFormActions` | `TsgcDataFormActions` | `__property TsgcDataFormActions NavigatorActions;` |
| `ShowSummary: Boolean` | `Boolean` | `__property bool ShowSummary;` |
| `ValidationTrigger: TsgcUIValidationTrigger` | [TsgcUIValidationTrigger](../types/TsgcUIValidationTrigger.md) | `__property TsgcUIValidationTrigger ValidationTrigger;` |
| `ConfirmDelete: Boolean` | `Boolean` | `__property bool ConfirmDelete;` |
| `Items: TsgcLayoutItems` | [TsgcLayoutItems](../types/TsgcLayoutItems.md) | `__property TsgcLayoutItems * Items;` |
| `AutoAddControls: Boolean` | `Boolean` | `__property bool AutoAddControls;` |
| `Provider: TsgcUIAIProvider` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) | `__property TsgcUIAIProvider * Provider;` |
| `SmartPasteLanguage: string` | `string` | `__property UnicodeString SmartPasteLanguage;` |
| `UseRuleBasedFallback: Boolean` | `Boolean` | `__property bool UseRuleBasedFallback;` |
| `ScrollY: Integer` | `Integer` | `__property int ScrollY;` |
| `MaxScrollY: Integer (read-only)` | `Integer` | `__property int MaxScrollY /* read-only */;` |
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
| `OnCreateEditor: TsgcVCLDataFormCreateEditorEvent` | [TsgcVCLDataFormCreateEditorEvent](../types/TsgcVCLDataFormCreateEditorEvent.md) | `__property TsgcVCLDataFormCreateEditorEvent OnCreateEditor;` |
| `OnEditorCreated: TsgcVCLDataFormEditorEvent` | [TsgcVCLDataFormEditorEvent](../types/TsgcVCLDataFormEditorEvent.md) | `__property TsgcVCLDataFormEditorEvent OnEditorCreated;` |
| `OnValidateField: TsgcVCLDataFormValidateFieldEvent` | [TsgcVCLDataFormValidateFieldEvent](../types/TsgcVCLDataFormValidateFieldEvent.md) | `__property TsgcVCLDataFormValidateFieldEvent OnValidateField;` |
| `OnValidate: TsgcVCLDataFormValidateEvent` | [TsgcVCLDataFormValidateEvent](../types/TsgcVCLDataFormValidateEvent.md) | `__property TsgcVCLDataFormValidateEvent OnValidate;` |
| `OnBeforeAction: TsgcVCLDataFormBeforeActionEvent` | [TsgcVCLDataFormBeforeActionEvent](../types/TsgcVCLDataFormBeforeActionEvent.md) | `__property TsgcVCLDataFormBeforeActionEvent OnBeforeAction;` |
| `OnAfterAction: TsgcVCLDataFormActionEvent` | [TsgcVCLDataFormActionEvent](../types/TsgcVCLDataFormActionEvent.md) | `__property TsgcVCLDataFormActionEvent OnAfterAction;` |
| `OnBeforePost: TsgcVCLDataFormBeforePostEvent` | [TsgcVCLDataFormBeforePostEvent](../types/TsgcVCLDataFormBeforePostEvent.md) | `__property TsgcVCLDataFormBeforePostEvent OnBeforePost;` |
| `OnSmartPasteDone: TsgcUISmartPasteDoneEvent` | [TsgcUISmartPasteDoneEvent](../types/TsgcUISmartPasteDoneEvent.md) | `__property TsgcUISmartPasteDoneEvent OnSmartPasteDone;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |
| `OnLayoutChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnLayoutChange;` |
| `OnTabChange: TsgcVCLLayoutTabChangeEvent` | [TsgcVCLLayoutTabChangeEvent](../types/TsgcVCLLayoutTabChangeEvent.md) | `__property TsgcVCLLayoutTabChangeEvent OnTabChange;` |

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
function SmartPaste(const aText: string): Boolean;
function SmartPasteAsync(const aText: string): Boolean;
function SmartPasteFromClipboard: Boolean;
procedure SmartPasteCancel;
function SmartPasteUndo: Boolean;
function CanSmartPasteUndo: Boolean;
procedure ClearAIFilled;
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
void __fastcall GenerateFields();
void __fastcall RebuildEditors();
void __fastcall BindObject(TPersistent * aObject);
void __fastcall UnbindObject();
bool __fastcall RunAction(TsgcDataFormAction aAction);
bool __fastcall CanRunAction(TsgcDataFormAction aAction);
bool __fastcall Validate();
TControl * __fastcall EditorOf(const UnicodeString aFieldName);
TsgcDataFormField * __fastcall FieldOf(TControl * aControl);
bool __fastcall SmartPaste(const UnicodeString aText);
bool __fastcall SmartPasteAsync(const UnicodeString aText);
bool __fastcall SmartPasteFromClipboard();
void __fastcall SmartPasteCancel();
bool __fastcall SmartPasteUndo();
bool __fastcall CanSmartPasteUndo();
void __fastcall ClearAIFilled();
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

