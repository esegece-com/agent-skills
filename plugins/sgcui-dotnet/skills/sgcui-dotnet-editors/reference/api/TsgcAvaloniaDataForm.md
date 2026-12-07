# TsgcAvaloniaDataForm

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.Avalonia
host: Avalonia
delphi: TsgcVCLDataForm, TsgcFMXDataForm (unit sgcEditors_VCL_DataForm)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaDataForm x:Name="AvaloniaDataForm1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `DataSourceProperty` | `object` | `TsgcAvaloniaDataForm` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AlignCaptions { get; set; }` | `bool` |
| `bool AutoGenerate { get; set; }` | `bool` |
| `bool AutoScroll { get; set; }` | `bool` |
| `TsgcDataFormBinder Binder { get; }` | [TsgcDataFormBinder](../types/TsgcDataFormBinder.md) |
| `TsgcLayoutCaptionPosition CaptionPosition { get; set; }` | [TsgcLayoutCaptionPosition](../types/TsgcLayoutCaptionPosition.md) |
| `int CaptionSpacing { get; set; }` | `int` |
| `int CaptionWidth { get; set; }` | `int` |
| `int Columns { get; set; }` | `int` |
| `string DataMember { get; set; }` | `string` |
| `object DataSource { get; set; }` | `object` |
| `TsgcLayoutDirection Direction { get; set; }` | [TsgcLayoutDirection](../types/TsgcLayoutDirection.md) |
| `TsgcLayoutEngine Engine { get; }` | [TsgcLayoutEngine](../types/TsgcLayoutEngine.md) |
| `TsgcDataFormFields Fields { get; }` | [TsgcDataFormFields](../types/TsgcDataFormFields.md) |
| `uint FrameCount { get; }` | `uint` |
| `int ItemSpacing { get; set; }` | `int` |
| `TsgcLayoutItems Items { get; }` | [TsgcLayoutItems](../types/TsgcLayoutItems.md) |
| `int MaxFPS { get; set; }` | `int` |
| `double MaxScrollY { get; }` | `double` |
| `TsgcLayoutModel Model { get; }` | [TsgcLayoutModel](../types/TsgcLayoutModel.md) |
| `WrapPanel Navigator { get; }` | `WrapPanel` |
| `TsgcDataFormActions NavigatorActions { get; set; }` | [TsgcDataFormActions](../types/TsgcDataFormActions.md) |
| `TsgcDataFormNavigatorPosition NavigatorPosition { get; set; }` | [TsgcDataFormNavigatorPosition](../types/TsgcDataFormNavigatorPosition.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `int Padding { get; set; }` | `int` |
| `TsgcUIAIProvider Provider { get; set; }` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) |
| `double ScrollY { get; set; }` | `double` |
| `bool ShowSummary { get; set; }` | `bool` |
| `TsgcDataFormSmartPaste SmartPasteHelper { get; }` | [TsgcDataFormSmartPaste](../types/TsgcDataFormSmartPaste.md) |
| `string SmartPasteLanguage { get; set; }` | `string` |
| `TsgcDataFormSource Source { get; }` | [TsgcDataFormSource](../types/TsgcDataFormSource.md) |
| `TsgcAvaloniaValidationSummary Summary { get; }` | [TsgcAvaloniaValidationSummary](../types/TsgcAvaloniaValidationSummary.md) |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `bool UseRuleBasedFallback { get; set; }` | `bool` |
| `TsgcUIValidationTrigger ValidationTrigger { get; set; }` | [TsgcUIValidationTrigger](../types/TsgcUIValidationTrigger.md) |
| `TsgcAvaloniaValidator Validator { get; }` | [TsgcAvaloniaValidator](../types/TsgcAvaloniaValidator.md) |

## Events

| Event | Handler |
| --- | --- |
| `AfterAction` | `EventHandler<TsgcDataFormActionEventArgs>` |
| `BeforeAction` | `EventHandler<TsgcDataFormActionEventArgs>` |
| `BeforePost` | `EventHandler<CancelEventArgs>` |
| `CreateEditor` | `EventHandler<TsgcAvaloniaDataFormEditorEventArgs>` |
| `EditorCreated` | `EventHandler<TsgcAvaloniaDataFormEditorEventArgs>` |
| `FormValidating` | `EventHandler<CancelEventArgs>` |
| `LayoutChanged` | `EventHandler` |
| `SmartPasteDone` | `EventHandler` |
| `TabChanged` | [TsgcAvaloniaLayoutTabChangeEvent](../types/TsgcAvaloniaLayoutTabChangeEvent.md) |
| `ValidateField` | `EventHandler<TsgcDataFormValidateFieldEventArgs>` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcAvaloniaLayoutItem AddControl(Control aControl, string aCaption, TsgcLayoutItem aParent)` | [TsgcAvaloniaLayoutItem](../types/TsgcAvaloniaLayoutItem.md) |
| `bool CanRunAction(TsgcDataFormAction aAction)` | `bool` |
| `void ClearAIFilled()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `Control EditorOf(string aDataMember)` | `Control` |
| `TsgcDataFormField FieldOf(Control aEditor)` | [TsgcDataFormField](../types/TsgcDataFormField.md) |
| `TsgcLayoutItem FindItem(string aName)` | [TsgcLayoutItem](../types/TsgcLayoutItem.md) |
| `bool GenerateFields()` | `bool` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `void HideItem(string aName)` | `void` |
| `bool HitTest(Point point)` | `bool` |
| `TsgcAvaloniaLayoutItem ItemOfControl(Control aControl)` | [TsgcAvaloniaLayoutItem](../types/TsgcAvaloniaLayoutItem.md) |
| `bool LoadLayout(string aJSON)` | `bool` |
| `bool LoadLayoutFromFile(string aFileName)` | `bool` |
| `bool LoadLayoutFromStream(Stream aStream)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `Button NavigatorButton(TsgcDataFormAction aAction)` | `Button` |
| `void OverlayChanged()` | `void` |
| `void RebuildEditors()` | `void` |
| `void RefreshLayout()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `bool RunAction(TsgcDataFormAction aAction)` | `bool` |
| `string SaveLayout()` | `string` |
| `void SaveLayoutToFile(string aFileName)` | `void` |
| `void SaveLayoutToStream(Stream aStream)` | `void` |
| `void SaveToPNG(Stream aStream, double aScale)` | `void` |
| `void SaveToPNG(string aFileName, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, double aScale)` | `void` |
| `void ScrollInView(Control aControl)` | `void` |
| `bool SelectTab(TsgcLayoutItem aTabs, int aTab)` | `bool` |
| `void ShowItem(string aName)` | `void` |
| `bool SmartPaste(string aText)` | `bool` |
| `Task<bool> SmartPasteAsync(string aText, CancellationToken aToken)` | `Task<bool>` |
| `Task<bool> SmartPasteFromClipboard()` | `Task<bool>` |
| `bool SmartPasteUndo()` | `bool` |
| `bool Validate()` | `bool` |

