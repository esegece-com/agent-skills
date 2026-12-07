# TsgcHTMLComponent_Form

unit: sgcHTML_Component_Form
Edition: All-Access

Add `sgcHTML_Component_Form` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Fields: TsgcHTMLFormFields` | [TsgcHTMLFormFields](../types/TsgcHTMLFormFields.md) | `__property TsgcHTMLFormFields * Fields;` |
| `Action: string` | `string` | `__property UnicodeString Action;` |
| `Method: TsgcHTMLFormMethod` | [TsgcHTMLFormMethod](../types/TsgcHTMLFormMethod.md) | `__property TsgcHTMLFormMethod Method;` |
| `FormID: string` | `string` | `__property UnicodeString FormID;` |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `Description: string` | `string` | `__property UnicodeString Description;` |
| `Layout: TsgcHTMLFormLayout` | [TsgcHTMLFormLayout](../types/TsgcHTMLFormLayout.md) | `__property TsgcHTMLFormLayout Layout;` |
| `LabelColWidth: Integer` | `Integer` | `__property int LabelColWidth;` |
| `FieldColWidth: Integer` | `Integer` | `__property int FieldColWidth;` |
| `CSSClass: string` | `string` | `__property UnicodeString CSSClass;` |
| `SubmitText: string` | `string` | `__property UnicodeString SubmitText;` |
| `SubmitClass: string` | `string` | `__property UnicodeString SubmitClass;` |
| `ShowReset: Boolean` | `Boolean` | `__property bool ShowReset;` |
| `ResetText: string` | `string` | `__property UnicodeString ResetText;` |
| `SubmitStyle: TsgcHTMLButtonStyle` | [TsgcHTMLButtonStyle](../types/TsgcHTMLButtonStyle.md) | `__property TsgcHTMLButtonStyle SubmitStyle;` |
| `AIBuildEnabled: Boolean` | `Boolean` | `__property bool AIBuildEnabled;` |
| `AIBuildPlaceholder: string` | `string` | `__property UnicodeString AIBuildPlaceholder;` |
| `SmartPasteEnabled: Boolean` | `Boolean` | `__property bool SmartPasteEnabled;` |
| `SmartPasteHint: string` | `string` | `__property UnicodeString SmartPasteHint;` |
| `AIAssistant: TsgcHTMLAIAssistant` | [TsgcHTMLAIAssistant](../types/TsgcHTMLAIAssistant.md) | `__property TsgcHTMLAIAssistant * AIAssistant;` |
| `LiveValidation: Boolean` | `Boolean` | `__property bool LiveValidation;` |
| `HTML: string (read-only)` | `string` | `__property UnicodeString HTML /* read-only */;` |
| `ColumnWidthSet: Boolean (read-only)` | `Boolean` | `__property bool ColumnWidthSet /* read-only */;` |
| `PageBuilder: TsgcHTMLPageBuilder` | [TsgcHTMLPageBuilder](../types/TsgcHTMLPageBuilder.md) | `__property TsgcHTMLPageBuilder * PageBuilder;` |
| `Section: string` | `string` | `__property UnicodeString Section;` |
| `SectionTitle: string` | `string` | `__property UnicodeString SectionTitle;` |
| `SectionOrder: Integer` | `Integer` | `__property int SectionOrder;` |
| `ColumnWidth: TsgcHTMLColWidth` | [TsgcHTMLColWidth](../types/TsgcHTMLColWidth.md) | `__property TsgcHTMLColWidth ColumnWidth;` |
| `RowGroup: Integer` | `Integer` | `__property int RowGroup;` |
| `ComponentVisible: Boolean` | `Boolean` | `__property bool ComponentVisible;` |
| `DataSource: TDataSource` | `TDataSource` | `__property TDataSource * DataSource;` |
| `DataAutoRefresh: Boolean` | `Boolean` | `__property bool DataAutoRefresh;` |
| `HTMXEngine: TComponent` | `TComponent` | `__property TComponent * HTMXEngine;` |
| `ElementID: string` | `string` | `__property UnicodeString ElementID;` |
| `Style: string` | `string` | `__property UnicodeString Style;` |
| `Attributes: string` | `string` | `__property UnicodeString Attributes;` |
| `Slot: string` | `string` | `__property UnicodeString Slot;` |
| `AriaLabel: string` | `string` | `__property UnicodeString AriaLabel;` |
| `AriaRole: string` | `string` | `__property UnicodeString AriaRole;` |
| `AriaDescribedBy: string` | `string` | `__property UnicodeString AriaDescribedBy;` |
| `Left` |  | `__property Left;` |
| `Top` |  | `__property Top;` |
| `Width` |  | `__property Width;` |
| `Height` |  | `__property Height;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnAIBuildForm: TsgcFormAIBuildEvent` | [TsgcFormAIBuildEvent](../types/TsgcFormAIBuildEvent.md) | `__property TsgcFormAIBuildEvent OnAIBuildForm;` |
| `OnValidate: TsgcHTMLFormValidateEvent` | [TsgcHTMLFormValidateEvent](../types/TsgcHTMLFormValidateEvent.md) | `__property TsgcHTMLFormValidateEvent OnValidate;` |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |

## Methods

Delphi

```pascal
procedure LoadFromDataSet(aDataSet: TDataSet);
procedure LoadValuesFromDataSet(aDataSet: TDataSet);
procedure BuildFromAIDescription(const aDescription: string);
procedure LoadFieldsFromJSON(const aJSON: string);
procedure LoadFromJSON(const aJSON: string);
function SaveToJSON: string;
function GetJSONSchema: string;
function GetValuesJSON(const aParams: TStrings): string;
procedure Lock;
procedure Unlock;
procedure ProcessSmartPaste(const aText: string);
procedure LoadValuesFromJSON(const aJSON: string);
procedure ClearAIFilled;
function Validate(const aParams: TStrings; const aErrors: TStrings) : Boolean;
function GetValidationResponse(const aErrors: TStrings): string;
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
void __fastcall LoadFromDataSet(TDataSet * aDataSet);
void __fastcall LoadValuesFromDataSet(TDataSet * aDataSet);
void __fastcall BuildFromAIDescription(const UnicodeString aDescription);
void __fastcall LoadFieldsFromJSON(const UnicodeString aJSON);
void __fastcall LoadFromJSON(const UnicodeString aJSON);
UnicodeString __fastcall SaveToJSON();
UnicodeString __fastcall GetJSONSchema();
UnicodeString __fastcall GetValuesJSON(TStrings * const aParams);
void __fastcall Lock();
void __fastcall Unlock();
void __fastcall ProcessSmartPaste(const UnicodeString aText);
void __fastcall LoadValuesFromJSON(const UnicodeString aJSON);
void __fastcall ClearAIFilled();
bool __fastcall Validate(TStrings * const aParams, TStrings * const aErrors);
UnicodeString __fastcall GetValidationResponse(TStrings * const aErrors);
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

