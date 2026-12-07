# TsgcWinFormsDataForm

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.WinForms
host: WinForms
delphi: TsgcVCLDataForm, TsgcFMXDataForm (unit sgcEditors_VCL_DataForm)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AlignCaptions { get; set; }` | `bool` |
| `bool AutoAddControls { get; set; }` | `bool` |
| `bool AutoGenerate { get; set; }` | `bool` |
| `bool AutoScroll { get; set; }` | `bool` |
| `bool AutoSize { get; set; }` | `bool` |
| `bool AutoTabOrder { get; set; }` | `bool` |
| `Color BackColor { get; set; }` | `Color` |
| `TsgcDataFormBinder Binder { get; }` | [TsgcDataFormBinder](../types/TsgcDataFormBinder.md) |
| `TsgcLayoutCaptionPosition CaptionPosition { get; set; }` | [TsgcLayoutCaptionPosition](../types/TsgcLayoutCaptionPosition.md) |
| `int CaptionSpacing { get; set; }` | `int` |
| `int CaptionWidth { get; set; }` | `int` |
| `int Columns { get; set; }` | `int` |
| `string DataMember { get; set; }` | `string` |
| `object DataSource { get; set; }` | `object` |
| `TsgcLayoutDirection Direction { get; set; }` | [TsgcLayoutDirection](../types/TsgcLayoutDirection.md) |
| `TsgcDataFormFields Fields { get; }` | [TsgcDataFormFields](../types/TsgcDataFormFields.md) |
| `uint FrameCount { get; }` | `uint` |
| `int ItemSpacing { get; set; }` | `int` |
| `TsgcLayoutItems Items { get; }` | [TsgcLayoutItems](../types/TsgcLayoutItems.md) |
| `int MaxFPS { get; set; }` | `int` |
| `int MaxScrollY { get; }` | `int` |
| `TsgcLayoutModel Model { get; }` | [TsgcLayoutModel](../types/TsgcLayoutModel.md) |
| `FlowLayoutPanel Navigator { get; }` | `FlowLayoutPanel` |
| `TsgcDataFormActions NavigatorActions { get; set; }` | [TsgcDataFormActions](../types/TsgcDataFormActions.md) |
| `TsgcDataFormNavigatorPosition NavigatorPosition { get; set; }` | [TsgcDataFormNavigatorPosition](../types/TsgcDataFormNavigatorPosition.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `int Padding { get; set; }` | `int` |
| `TsgcUIAIProvider Provider { get; set; }` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) |
| `int ScrollY { get; set; }` | `int` |
| `bool ShowSummary { get; set; }` | `bool` |
| `TsgcDataFormSmartPaste SmartPasteHelper { get; }` | [TsgcDataFormSmartPaste](../types/TsgcDataFormSmartPaste.md) |
| `string SmartPasteLanguage { get; set; }` | `string` |
| `TsgcDataFormSource Source { get; }` | [TsgcDataFormSource](../types/TsgcDataFormSource.md) |
| `TsgcWinFormsValidationSummary Summary { get; }` | [TsgcWinFormsValidationSummary](../types/TsgcWinFormsValidationSummary.md) |
| `TsgcUITextStyle TextStyle { get; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `bool UseRuleBasedFallback { get; set; }` | `bool` |
| `TsgcUIValidationTrigger ValidationTrigger { get; set; }` | [TsgcUIValidationTrigger](../types/TsgcUIValidationTrigger.md) |
| `TsgcWinFormsValidator Validator { get; }` | [TsgcWinFormsValidator](../types/TsgcWinFormsValidator.md) |

## Events

| Event | Handler |
| --- | --- |
| `AfterAction` | `EventHandler<TsgcDataFormActionEventArgs>` |
| `BeforeAction` | `EventHandler<TsgcDataFormActionEventArgs>` |
| `BeforePost` | `CancelEventHandler` |
| `CreateEditor` | `EventHandler<TsgcWinFormsDataFormEditorEventArgs>` |
| `EditorCreated` | `EventHandler<TsgcWinFormsDataFormEditorEventArgs>` |
| `FormValidating` | `CancelEventHandler` |
| `LayoutChanged` | `EventHandler` |
| `SmartPasteDone` | `EventHandler` |
| `TabChanged` | [TsgcLayoutTabEvent](../types/TsgcLayoutTabEvent.md) |
| `ValidateField` | `EventHandler<TsgcDataFormValidateFieldEventArgs>` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcWinFormsLayoutItem AddControl(Control aControl, string aCaption, TsgcLayoutItem aParent)` | [TsgcWinFormsLayoutItem](../types/TsgcWinFormsLayoutItem.md) |
| `void BeginInit()` | `void` |
| `bool CanRunAction(TsgcDataFormAction aAction)` | `bool` |
| `void ClearAIFilled()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `bool CycleTab(int aStep)` | `bool` |
| `Control EditorOf(string aDataMember)` | `Control` |
| `void EndInit()` | `void` |
| `TsgcDataFormField FieldOf(Control aEditor)` | [TsgcDataFormField](../types/TsgcDataFormField.md) |
| `TsgcLayoutItem FindItem(string aName)` | [TsgcLayoutItem](../types/TsgcLayoutItem.md) |
| `void GenerateFields()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `Size GetPreferredSize(Size proposedSize)` | `Size` |
| `void HideItem(string aName)` | `void` |
| `TsgcWinFormsLayoutItem ItemOfControl(Control aControl)` | [TsgcWinFormsLayoutItem](../types/TsgcWinFormsLayoutItem.md) |
| `bool LoadLayout(string aJSON)` | `bool` |
| `bool LoadLayoutFromFile(string aFileName)` | `bool` |
| `bool LoadLayoutFromStream(Stream aStream)` | `bool` |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `Button NavigatorButton(TsgcDataFormAction aAction)` | `Button` |
| `void OverlayChanged()` | `void` |
| `void RebuildEditors()` | `void` |
| `void RefreshLayout()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void ResetBackColor()` | `void` |
| `bool RunAction(TsgcDataFormAction aAction)` | `bool` |
| `string SaveLayout()` | `string` |
| `void SaveLayoutToFile(string aFileName)` | `void` |
| `void SaveLayoutToStream(Stream aStream)` | `void` |
| `void SaveToPNG(Stream aStream, double aScale)` | `void` |
| `void SaveToPNG(string aFileName, double aScale)` | `void` |
| `void ScrollInView(Control aControl)` | `void` |
| `bool SelectTab(TsgcLayoutItem aTabs, int aTab)` | `bool` |
| `bool ShouldSerializeBackColor()` | `bool` |
| `void ShowItem(string aName)` | `void` |
| `bool SmartPaste(string aText)` | `bool` |
| `Task<bool> SmartPasteAsync(string aText, CancellationToken aToken)` | `Task<bool>` |
| `bool SmartPasteFromClipboard()` | `bool` |
| `bool SmartPasteUndo()` | `bool` |
| `bool Validate()` | `bool` |

