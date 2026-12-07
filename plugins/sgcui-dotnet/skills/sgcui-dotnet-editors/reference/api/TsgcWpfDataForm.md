# TsgcWpfDataForm

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.Wpf
host: Wpf
delphi: TsgcVCLDataForm, TsgcFMXDataForm (unit sgcEditors_VCL_DataForm)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfDataForm x:Name="WpfDataForm1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `DataSourceProperty` | `object` | `TsgcWpfDataForm` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AlignCaptions { get; set; }` | `bool` |
| `bool AutoGenerate { get; set; }` | `bool` |
| `bool AutoScroll { get; set; }` | `bool` |
| `TsgcDataFormBinder Binder { get; }` | [TsgcDataFormBinder](../types/TsgcDataFormBinder.md) |
| `TsgcLayoutCaptionPosition CaptionPosition { get; set; }` | [TsgcLayoutCaptionPosition](../types/TsgcLayoutCaptionPosition.md) |
| `int CaptionWidth { get; set; }` | `int` |
| `int Columns { get; set; }` | `int` |
| `string DataMember { get; set; }` | `string` |
| `object DataSource { get; set; }` | `object` |
| `TsgcLayoutDirection Direction { get; set; }` | [TsgcLayoutDirection](../types/TsgcLayoutDirection.md) |
| `TsgcLayoutEngine Engine { get; }` | [TsgcLayoutEngine](../types/TsgcLayoutEngine.md) |
| `TsgcDataFormFields Fields { get; }` | [TsgcDataFormFields](../types/TsgcDataFormFields.md) |
| `int ItemSpacing { get; set; }` | `int` |
| `TsgcLayoutItems Items { get; }` | [TsgcLayoutItems](../types/TsgcLayoutItems.md) |
| `double MaxScrollY { get; }` | `double` |
| `TsgcLayoutModel Model { get; }` | [TsgcLayoutModel](../types/TsgcLayoutModel.md) |
| `WrapPanel Navigator { get; }` | `WrapPanel` |
| `TsgcDataFormActions NavigatorActions { get; set; }` | [TsgcDataFormActions](../types/TsgcDataFormActions.md) |
| `TsgcDataFormNavigatorPosition NavigatorPosition { get; set; }` | [TsgcDataFormNavigatorPosition](../types/TsgcDataFormNavigatorPosition.md) |
| `int Padding { get; set; }` | `int` |
| `TsgcUIAIProvider Provider { get; set; }` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) |
| `double ScrollY { get; set; }` | `double` |
| `bool ShowSummary { get; set; }` | `bool` |
| `TsgcDataFormSmartPaste SmartPasteHelper { get; }` | [TsgcDataFormSmartPaste](../types/TsgcDataFormSmartPaste.md) |
| `string SmartPasteLanguage { get; set; }` | `string` |
| `TsgcWpfValidationSummary Summary { get; }` | [TsgcWpfValidationSummary](../types/TsgcWpfValidationSummary.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `bool UseRuleBasedFallback { get; set; }` | `bool` |
| `TsgcUIValidationTrigger ValidationTrigger { get; set; }` | [TsgcUIValidationTrigger](../types/TsgcUIValidationTrigger.md) |
| `TsgcWpfValidator Validator { get; }` | [TsgcWpfValidator](../types/TsgcWpfValidator.md) |

## Events

| Event | Handler |
| --- | --- |
| `AfterAction` | `EventHandler<TsgcDataFormActionEventArgs>` |
| `BeforeAction` | `EventHandler<TsgcDataFormActionEventArgs>` |
| `BeforePost` | `EventHandler<CancelEventArgs>` |
| `CreateEditor` | `EventHandler<TsgcWpfDataFormEditorEventArgs>` |
| `EditorCreated` | `EventHandler<TsgcWpfDataFormEditorEventArgs>` |
| `FormValidating` | `EventHandler<CancelEventArgs>` |
| `LayoutChanged` | `EventHandler` |
| `SmartPasteDone` | `EventHandler` |
| `TabChanged` | `EventHandler<TsgcWpfLayoutTabChangeEventArgs>` |
| `ValidateField` | `EventHandler<TsgcDataFormValidateFieldEventArgs>` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcWpfLayoutItem AddControl(UIElement aControl, string aCaption, TsgcLayoutItem aParent)` | [TsgcWpfLayoutItem](../types/TsgcWpfLayoutItem.md) |
| `void BeginInit()` | `void` |
| `bool CanRunAction(TsgcDataFormAction aAction)` | `bool` |
| `void ClearAIFilled()` | `void` |
| `UIElement EditorOf(string aDataMember)` | `UIElement` |
| `UIElement EditorOf(TsgcDataFormField aField)` | `UIElement` |
| `void EndInit()` | `void` |
| `TsgcDataFormField FieldOf(object aEditor)` | [TsgcDataFormField](../types/TsgcDataFormField.md) |
| `TsgcLayoutItem FindItem(string aName)` | [TsgcLayoutItem](../types/TsgcLayoutItem.md) |
| `void GenerateFields()` | `void` |
| `void HideItem(string aName)` | `void` |
| `TsgcWpfLayoutItem ItemOfControl(UIElement aControl)` | [TsgcWpfLayoutItem](../types/TsgcWpfLayoutItem.md) |
| `bool LoadLayout(string aJSON)` | `bool` |
| `bool LoadLayoutFromFile(string aFileName)` | `bool` |
| `bool LoadLayoutFromStream(Stream aStream)` | `bool` |
| `Button NavigatorButton(TsgcDataFormAction aAction)` | `Button` |
| `void RebuildEditors()` | `void` |
| `void RefreshLayout()` | `void` |
| `void RenderTo(TsgcUICanvas aCanvas, double aScale)` | `void` |
| `bool RunAction(TsgcDataFormAction aAction)` | `bool` |
| `string SaveLayout()` | `string` |
| `void SaveLayoutToFile(string aFileName)` | `void` |
| `void SaveLayoutToStream(Stream aStream)` | `void` |
| `void ScrollInView(UIElement aControl)` | `void` |
| `void ShowItem(string aName)` | `void` |
| `bool SmartPaste(string aText)` | `bool` |
| `Task<bool> SmartPasteAsync(string aText, CancellationToken aToken)` | `Task<bool>` |
| `bool SmartPasteFromClipboard()` | `bool` |
| `bool SmartPasteUndo()` | `bool` |
| `bool Validate()` | `bool` |

