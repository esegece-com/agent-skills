# Components Index

Every component the .NET assemblies expose. The `host` column names the UI
framework of a control; `none` is a model class shared by every host. Each API
page gives the namespace for its `using` line.

The `skill` column names the skill that documents that component. Load that
skill to read its API, its option types and its example.

## sgcUI Core .NET

| Component | host | assembly | Delphi | skill |
| --- | --- | --- | --- | --- |
| `TsgcAvaloniaAIQueryBar` | Avalonia | `esegece.sgcUICore.Avalonia` | `TsgcVCLAIQueryBar`, `TsgcFMXAIQueryBar` | `sgcui-dotnet-core` |
| `TsgcAvaloniaAvatar` | Avalonia | `esegece.sgcUICore.Avalonia` | `TsgcVCLAvatar`, `TsgcFMXAvatar` | `sgcui-dotnet-core` |
| `TsgcAvaloniaAvatarGroup` | Avalonia | `esegece.sgcUICore.Avalonia` | `TsgcVCLAvatarGroup`, `TsgcFMXAvatarGroup` | `sgcui-dotnet-core` |
| `TsgcAvaloniaFormTitleBar` | Avalonia | `esegece.sgcUICore.Avalonia` | - | `sgcui-dotnet-core` |
| `TsgcAvaloniaFormTitleBarView` | Avalonia | `esegece.sgcUICore.Avalonia` | - | `sgcui-dotnet-core` |
| `TsgcAvaloniaPresenceControl` | Avalonia | `esegece.sgcUICore.Avalonia` | - | `sgcui-dotnet-core` |
| `TsgcAvaloniaPresenceIndicator` | Avalonia | `esegece.sgcUICore.Avalonia` | `TsgcVCLPresenceIndicator`, `TsgcFMXPresenceIndicator` | `sgcui-dotnet-core` |
| `TsgcAvaloniaSmartPaste` | Avalonia | `esegece.sgcUICore.Avalonia` | `TsgcVCLSmartPaste`, `TsgcFMXSmartPaste` | `sgcui-dotnet-core` |
| `TsgcAvaloniaSmartPasteButton` | Avalonia | `esegece.sgcUICore.Avalonia` | `TsgcVCLSmartPasteButton`, `TsgcFMXSmartPasteButton` | `sgcui-dotnet-core` |
| `TsgcAvaloniaValidationSummary` | Avalonia | `esegece.sgcUICore.Avalonia` | `TsgcVCLValidationSummary`, `TsgcFMXValidationSummary` | `sgcui-dotnet-core` |
| `TsgcAvaloniaValidator` | Avalonia | `esegece.sgcUICore.Avalonia` | `TsgcVCLValidator`, `TsgcFMXValidator` | `sgcui-dotnet-core` |
| `TsgcUIAIChatProvider` | none | `esegece.sgcUICore.sgcWebSockets` | `TsgcUIAIChatProvider` | `sgcui-dotnet-core` |
| `TsgcUIAIEventProvider` | none | `esegece.sgcUICore` | `TsgcUIAIEventProvider` | `sgcui-dotnet-core` |
| `TsgcUIAvaloniaControl` | Avalonia | `esegece.sgcUICore.Avalonia` | - | `sgcui-dotnet-core` |
| `TsgcUILiveSource_MQTT` | none | `esegece.sgcUICore.sgcWebSockets` | `TsgcUILiveSource_MQTT` | `sgcui-dotnet-core` |
| `TsgcUILiveSource_SSE` | none | `esegece.sgcUICore.sgcWebSockets` | `TsgcUILiveSource_SSE` | `sgcui-dotnet-core` |
| `TsgcUILiveSource_WebSocket` | none | `esegece.sgcUICore.sgcWebSockets` | `TsgcUILiveSource_WebSocket` | `sgcui-dotnet-core` |
| `TsgcUIPresenceModel` | none | `esegece.sgcUICore` | `TsgcUIPresenceModel` | `sgcui-dotnet-core` |
| `TsgcUIPrintPageViewAvalonia` | Avalonia | `esegece.sgcUICore.Avalonia` | - | `sgcui-dotnet-core` |
| `TsgcUIPrintPageViewWinForms` | WinForms | `esegece.sgcUICore.WinForms` | - | `sgcui-dotnet-core` |
| `TsgcUIPrintPageViewWpf` | Wpf | `esegece.sgcUICore.Wpf` | - | `sgcui-dotnet-core` |
| `TsgcUIPrintPreviewAvalonia` | Avalonia | `esegece.sgcUICore.Avalonia` | - | `sgcui-dotnet-core` |
| `TsgcUIPrintPreviewWinForms` | WinForms | `esegece.sgcUICore.WinForms` | - | `sgcui-dotnet-core` |
| `TsgcUIPrintPreviewWpf` | Wpf | `esegece.sgcUICore.Wpf` | - | `sgcui-dotnet-core` |
| `TsgcUISpellChecker` | none | `esegece.sgcUICore` | `TsgcUISpellChecker` | `sgcui-dotnet-core` |
| `TsgcUIWinFormsControl` | WinForms | `esegece.sgcUICore.WinForms` | - | `sgcui-dotnet-core` |
| `TsgcUIWpfControl` | Wpf | `esegece.sgcUICore.Wpf` | - | `sgcui-dotnet-core` |
| `TsgcWinFormsAIQueryBar` | WinForms | `esegece.sgcUICore.WinForms` | `TsgcVCLAIQueryBar`, `TsgcFMXAIQueryBar` | `sgcui-dotnet-core` |
| `TsgcWinFormsAvatar` | WinForms | `esegece.sgcUICore.WinForms` | `TsgcVCLAvatar`, `TsgcFMXAvatar` | `sgcui-dotnet-core` |
| `TsgcWinFormsAvatarGroup` | WinForms | `esegece.sgcUICore.WinForms` | `TsgcVCLAvatarGroup`, `TsgcFMXAvatarGroup` | `sgcui-dotnet-core` |
| `TsgcWinFormsFormFrame` | WinForms | `esegece.sgcUICore.WinForms` | - | `sgcui-dotnet-core` |
| `TsgcWinFormsFormTitleBar` | WinForms | `esegece.sgcUICore.WinForms` | - | `sgcui-dotnet-core` |
| `TsgcWinFormsPresenceControl` | WinForms | `esegece.sgcUICore.WinForms` | - | `sgcui-dotnet-core` |
| `TsgcWinFormsPresenceIndicator` | WinForms | `esegece.sgcUICore.WinForms` | `TsgcVCLPresenceIndicator`, `TsgcFMXPresenceIndicator` | `sgcui-dotnet-core` |
| `TsgcWinFormsSmartPaste` | WinForms | `esegece.sgcUICore.WinForms` | `TsgcVCLSmartPaste`, `TsgcFMXSmartPaste` | `sgcui-dotnet-core` |
| `TsgcWinFormsSmartPasteButton` | WinForms | `esegece.sgcUICore.WinForms` | `TsgcVCLSmartPasteButton`, `TsgcFMXSmartPasteButton` | `sgcui-dotnet-core` |
| `TsgcWinFormsValidationSummary` | WinForms | `esegece.sgcUICore.WinForms` | `TsgcVCLValidationSummary`, `TsgcFMXValidationSummary` | `sgcui-dotnet-core` |
| `TsgcWinFormsValidator` | WinForms | `esegece.sgcUICore.WinForms` | `TsgcVCLValidator`, `TsgcFMXValidator` | `sgcui-dotnet-core` |
| `TsgcWpfAIQueryBar` | Wpf | `esegece.sgcUICore.Wpf` | `TsgcVCLAIQueryBar`, `TsgcFMXAIQueryBar` | `sgcui-dotnet-core` |
| `TsgcWpfAvatar` | Wpf | `esegece.sgcUICore.Wpf` | `TsgcVCLAvatar`, `TsgcFMXAvatar` | `sgcui-dotnet-core` |
| `TsgcWpfAvatarGroup` | Wpf | `esegece.sgcUICore.Wpf` | `TsgcVCLAvatarGroup`, `TsgcFMXAvatarGroup` | `sgcui-dotnet-core` |
| `TsgcWpfFormTitleBar` | Wpf | `esegece.sgcUICore.Wpf` | - | `sgcui-dotnet-core` |
| `TsgcWpfFormTitleBarView` | Wpf | `esegece.sgcUICore.Wpf` | - | `sgcui-dotnet-core` |
| `TsgcWpfPresenceControl` | Wpf | `esegece.sgcUICore.Wpf` | - | `sgcui-dotnet-core` |
| `TsgcWpfPresenceIndicator` | Wpf | `esegece.sgcUICore.Wpf` | `TsgcVCLPresenceIndicator`, `TsgcFMXPresenceIndicator` | `sgcui-dotnet-core` |
| `TsgcWpfSmartPaste` | Wpf | `esegece.sgcUICore.Wpf` | `TsgcVCLSmartPaste`, `TsgcFMXSmartPaste` | `sgcui-dotnet-core` |
| `TsgcWpfSmartPasteButton` | Wpf | `esegece.sgcUICore.Wpf` | `TsgcVCLSmartPasteButton`, `TsgcFMXSmartPasteButton` | `sgcui-dotnet-core` |
| `TsgcWpfValidationSummary` | Wpf | `esegece.sgcUICore.Wpf` | `TsgcVCLValidationSummary`, `TsgcFMXValidationSummary` | `sgcui-dotnet-core` |
| `TsgcWpfValidator` | Wpf | `esegece.sgcUICore.Wpf` | `TsgcVCLValidator`, `TsgcFMXValidator` | `sgcui-dotnet-core` |

## sgcGrid .NET

| Component | host | assembly | Delphi | skill |
| --- | --- | --- | --- | --- |
| `TsgcAvaloniaFilterBuilder` | Avalonia | `esegece.sgcGrid.Avalonia` | `TsgcVCLFilterBuilder`, `TsgcFMXFilterBuilder` | `sgcui-dotnet-grid` |
| `TsgcAvaloniaGrid` | Avalonia | `esegece.sgcGrid.Avalonia` | `TsgcVCLGrid`, `TsgcFMXGrid` | `sgcui-dotnet-grid` |
| `TsgcAvaloniaGridAlarmMenu` | Avalonia | `esegece.sgcGrid.Avalonia` | `TsgcVCLGridAlarmMenu`, `TsgcFMXGridAlarmMenu` | `sgcui-dotnet-grid` |
| `TsgcAvaloniaGridCheckPopup` | Avalonia | `esegece.sgcGrid.Avalonia` | - | `sgcui-dotnet-grid` |
| `TsgcAvaloniaGridColumnChooser` | Avalonia | `esegece.sgcGrid.Avalonia` | - | `sgcui-dotnet-grid` |
| `TsgcAvaloniaGridFilterPopup` | Avalonia | `esegece.sgcGrid.Avalonia` | - | `sgcui-dotnet-grid` |
| `TsgcAvaloniaGridHeaderMenu` | Avalonia | `esegece.sgcGrid.Avalonia` | - | `sgcui-dotnet-grid` |
| `TsgcAvaloniaGridOperatorMenu` | Avalonia | `esegece.sgcGrid.Avalonia` | - | `sgcui-dotnet-grid` |
| `TsgcAvaloniaGridSheetMenu` | Avalonia | `esegece.sgcGrid.Avalonia` | - | `sgcui-dotnet-grid` |
| `TsgcGridAI` | none | `esegece.sgcGrid` | `TsgcGridAI` | `sgcui-dotnet-grid` |
| `TsgcGridAIQuery` | none | `esegece.sgcGrid.sgcHTML` | `TsgcGridAIQuery` | `sgcui-dotnet-grid` |
| `TsgcGridAlarmLink` | none | `esegece.sgcGrid` | `TsgcGridAlarmLink` | `sgcui-dotnet-grid` |
| `TsgcGridAlarmModel` | none | `esegece.sgcGrid` | `TsgcGridAlarmModel` | `sgcui-dotnet-grid` |
| `TsgcGridDataStore` | none | `esegece.sgcGrid` | `TsgcGridDataStore` | `sgcui-dotnet-grid` |
| `TsgcGridFeedSource_MQTT` | none | `esegece.sgcGrid.sgcWebSockets` | `TsgcGridFeedSource_MQTT` | `sgcui-dotnet-grid` |
| `TsgcGridFeedSource_SSE` | none | `esegece.sgcGrid.sgcWebSockets` | `TsgcGridFeedSource_SSE` | `sgcui-dotnet-grid` |
| `TsgcGridFeedSource_WebSocket` | none | `esegece.sgcGrid.sgcWebSockets` | `TsgcGridFeedSource_WebSocket` | `sgcui-dotnet-grid` |
| `TsgcGridHTML` | none | `esegece.sgcGrid.sgcHTML` | `TsgcGridHTML` | `sgcui-dotnet-grid` |
| `TsgcGridLogLink` | none | `esegece.sgcGrid` | `TsgcGridLogLink` | `sgcui-dotnet-grid` |
| `TsgcGridLogModel` | none | `esegece.sgcGrid` | `TsgcGridLogModel` | `sgcui-dotnet-grid` |
| `TsgcGridServerProvider_AdoNet` | none | `esegece.sgcGrid` | `TsgcGridServerProvider_DataSet` | `sgcui-dotnet-grid` |
| `TsgcGridServerProvider_Callback` | none | `esegece.sgcGrid` | `TsgcGridServerProvider_Callback` | `sgcui-dotnet-grid` |
| `TsgcGridSource_DataSet` | none | `esegece.sgcGrid` | `TsgcGridSource_DataSet` | `sgcui-dotnet-grid` |
| `TsgcWinFormsFilterBuilder` | WinForms | `esegece.sgcGrid.WinForms` | `TsgcVCLFilterBuilder`, `TsgcFMXFilterBuilder` | `sgcui-dotnet-grid` |
| `TsgcWinFormsGrid` | WinForms | `esegece.sgcGrid.WinForms` | `TsgcVCLGrid`, `TsgcFMXGrid` | `sgcui-dotnet-grid` |
| `TsgcWinFormsGridAlarmMenu` | WinForms | `esegece.sgcGrid.WinForms` | `TsgcVCLGridAlarmMenu`, `TsgcFMXGridAlarmMenu` | `sgcui-dotnet-grid` |
| `TsgcWinFormsGridCheckPopup` | WinForms | `esegece.sgcGrid.WinForms` | - | `sgcui-dotnet-grid` |
| `TsgcWinFormsGridColumnChooser` | WinForms | `esegece.sgcGrid.WinForms` | - | `sgcui-dotnet-grid` |
| `TsgcWinFormsGridCombo` | WinForms | `esegece.sgcGrid.WinForms` | - | `sgcui-dotnet-grid` |
| `TsgcWinFormsGridEdit` | WinForms | `esegece.sgcGrid.WinForms` | - | `sgcui-dotnet-grid` |
| `TsgcWinFormsGridFilterPopup` | WinForms | `esegece.sgcGrid.WinForms` | - | `sgcui-dotnet-grid` |
| `TsgcWinFormsGridHeaderMenu` | WinForms | `esegece.sgcGrid.WinForms` | - | `sgcui-dotnet-grid` |
| `TsgcWinFormsGridOperatorMenu` | WinForms | `esegece.sgcGrid.WinForms` | - | `sgcui-dotnet-grid` |
| `TsgcWinFormsGridSheetMenu` | WinForms | `esegece.sgcGrid.WinForms` | - | `sgcui-dotnet-grid` |
| `TsgcWpfFilterBuilder` | Wpf | `esegece.sgcGrid.Wpf` | `TsgcVCLFilterBuilder`, `TsgcFMXFilterBuilder` | `sgcui-dotnet-grid` |
| `TsgcWpfGrid` | Wpf | `esegece.sgcGrid.Wpf` | `TsgcVCLGrid`, `TsgcFMXGrid` | `sgcui-dotnet-grid` |
| `TsgcWpfGridAlarmMenu` | Wpf | `esegece.sgcGrid.Wpf` | `TsgcVCLGridAlarmMenu`, `TsgcFMXGridAlarmMenu` | `sgcui-dotnet-grid` |
| `TsgcWpfGridCheckPopup` | Wpf | `esegece.sgcGrid.Wpf` | - | `sgcui-dotnet-grid` |
| `TsgcWpfGridColumnChooser` | Wpf | `esegece.sgcGrid.Wpf` | - | `sgcui-dotnet-grid` |
| `TsgcWpfGridFilterPopup` | Wpf | `esegece.sgcGrid.Wpf` | - | `sgcui-dotnet-grid` |
| `TsgcWpfGridHeaderMenu` | Wpf | `esegece.sgcGrid.Wpf` | - | `sgcui-dotnet-grid` |
| `TsgcWpfGridOperatorMenu` | Wpf | `esegece.sgcGrid.Wpf` | - | `sgcui-dotnet-grid` |
| `TsgcWpfGridSheetMenu` | Wpf | `esegece.sgcGrid.Wpf` | - | `sgcui-dotnet-grid` |

## sgcEditors .NET

| Component | host | assembly | Delphi | skill |
| --- | --- | --- | --- | --- |
| `TsgcAvaloniaButtonEdit` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLButtonEdit`, `TsgcFMXButtonEdit` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaCheckGroup` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLCheckGroup`, `TsgcFMXCheckGroup` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaCheckListBox` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLCheckListBox`, `TsgcFMXCheckListBox` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaColorPicker` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLColorPicker`, `TsgcFMXColorPicker` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaCurrencyEdit` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLCurrencyEdit`, `TsgcFMXCurrencyEdit` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaCustomButtonEdit` | Avalonia | `esegece.sgcEditors.Avalonia` | - | `sgcui-dotnet-editors` |
| `TsgcAvaloniaCustomCurrencyEdit` | Avalonia | `esegece.sgcEditors.Avalonia` | - | `sgcui-dotnet-editors` |
| `TsgcAvaloniaCustomDatePicker` | Avalonia | `esegece.sgcEditors.Avalonia` | - | `sgcui-dotnet-editors` |
| `TsgcAvaloniaCustomEditor` | Avalonia | `esegece.sgcEditors.Avalonia` | - | `sgcui-dotnet-editors` |
| `TsgcAvaloniaCustomLookupEdit` | Avalonia | `esegece.sgcEditors.Avalonia` | - | `sgcui-dotnet-editors` |
| `TsgcAvaloniaCustomMaskEdit` | Avalonia | `esegece.sgcEditors.Avalonia` | - | `sgcui-dotnet-editors` |
| `TsgcAvaloniaCustomMemo` | Avalonia | `esegece.sgcEditors.Avalonia` | - | `sgcui-dotnet-editors` |
| `TsgcAvaloniaDataForm` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLDataForm`, `TsgcFMXDataForm` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaDatePicker` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLDatePicker`, `TsgcFMXDatePicker` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaDateTimePicker` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLDateTimePicker`, `TsgcFMXDateTimePicker` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaDualListBox` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLDualListBox`, `TsgcFMXDualListBox` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaEditorInnerEdit` | Avalonia | `esegece.sgcEditors.Avalonia` | - | `sgcui-dotnet-editors` |
| `TsgcAvaloniaEditorPopup` | Avalonia | `esegece.sgcEditors.Avalonia` | - | `sgcui-dotnet-editors` |
| `TsgcAvaloniaEditorPopupView` | Avalonia | `esegece.sgcEditors.Avalonia` | - | `sgcui-dotnet-editors` |
| `TsgcAvaloniaFontPicker` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLFontPicker`, `TsgcFMXFontPicker` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaIPAddressEdit` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLIPAddressEdit`, `TsgcFMXIPAddressEdit` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaKeyboard` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLKeyboard`, `TsgcFMXKeyboard` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaKeyboardPopup` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLKeyboardPopup`, `TsgcFMXKeyboardPopup` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaLayoutControl` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLLayoutControl`, `TsgcFMXLayoutControl` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaLookupEdit` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLLookupEdit`, `TsgcFMXLookupEdit` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaMaskEdit` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLMaskEdit`, `TsgcFMXMaskEdit` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaMemo` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLMemo`, `TsgcFMXMemo` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaMonthCalendar` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLMonthCalendar`, `TsgcFMXMonthCalendar` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaNumPad` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLNumPad`, `TsgcFMXNumPad` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaNumPadPopup` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLNumPadPopup`, `TsgcFMXNumPadPopup` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaPropertyGrid` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLPropertyGrid`, `TsgcFMXPropertyGrid` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaRadioGroup` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLRadioGroup`, `TsgcFMXRadioGroup` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaRangeSlider` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLRangeSlider`, `TsgcFMXRangeSlider` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaRating` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLRating`, `TsgcFMXRating` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaSearchEdit` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLSearchEdit`, `TsgcFMXSearchEdit` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaSpinEdit` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLSpinEdit`, `TsgcFMXSpinEdit` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaTimePicker` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLTimePicker`, `TsgcFMXTimePicker` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaTimeSpanEdit` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLTimeSpanEdit`, `TsgcFMXTimeSpanEdit` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaToggleSwitch` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLToggleSwitch`, `TsgcFMXToggleSwitch` | `sgcui-dotnet-editors` |
| `TsgcAvaloniaTokenEdit` | Avalonia | `esegece.sgcEditors.Avalonia` | `TsgcVCLTokenEdit`, `TsgcFMXTokenEdit` | `sgcui-dotnet-editors` |
| `TsgcWinFormsButtonEdit` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLButtonEdit`, `TsgcFMXButtonEdit` | `sgcui-dotnet-editors` |
| `TsgcWinFormsCheckGroup` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLCheckGroup`, `TsgcFMXCheckGroup` | `sgcui-dotnet-editors` |
| `TsgcWinFormsCheckListBox` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLCheckListBox`, `TsgcFMXCheckListBox` | `sgcui-dotnet-editors` |
| `TsgcWinFormsColorPicker` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLColorPicker`, `TsgcFMXColorPicker` | `sgcui-dotnet-editors` |
| `TsgcWinFormsCurrencyEdit` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLCurrencyEdit`, `TsgcFMXCurrencyEdit` | `sgcui-dotnet-editors` |
| `TsgcWinFormsCustomButtonEdit` | WinForms | `esegece.sgcEditors.WinForms` | - | `sgcui-dotnet-editors` |
| `TsgcWinFormsCustomCurrencyEdit` | WinForms | `esegece.sgcEditors.WinForms` | - | `sgcui-dotnet-editors` |
| `TsgcWinFormsCustomDatePicker` | WinForms | `esegece.sgcEditors.WinForms` | - | `sgcui-dotnet-editors` |
| `TsgcWinFormsCustomEditor` | WinForms | `esegece.sgcEditors.WinForms` | - | `sgcui-dotnet-editors` |
| `TsgcWinFormsCustomLookupEdit` | WinForms | `esegece.sgcEditors.WinForms` | - | `sgcui-dotnet-editors` |
| `TsgcWinFormsCustomMaskEdit` | WinForms | `esegece.sgcEditors.WinForms` | - | `sgcui-dotnet-editors` |
| `TsgcWinFormsCustomMemo` | WinForms | `esegece.sgcEditors.WinForms` | - | `sgcui-dotnet-editors` |
| `TsgcWinFormsDataForm` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLDataForm`, `TsgcFMXDataForm` | `sgcui-dotnet-editors` |
| `TsgcWinFormsDatePicker` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLDatePicker`, `TsgcFMXDatePicker` | `sgcui-dotnet-editors` |
| `TsgcWinFormsDateTimePicker` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLDateTimePicker`, `TsgcFMXDateTimePicker` | `sgcui-dotnet-editors` |
| `TsgcWinFormsDualListBox` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLDualListBox`, `TsgcFMXDualListBox` | `sgcui-dotnet-editors` |
| `TsgcWinFormsEditorInnerEdit` | WinForms | `esegece.sgcEditors.WinForms` | - | `sgcui-dotnet-editors` |
| `TsgcWinFormsEditorInnerMemo` | WinForms | `esegece.sgcEditors.WinForms` | - | `sgcui-dotnet-editors` |
| `TsgcWinFormsEditorPopup` | WinForms | `esegece.sgcEditors.WinForms` | - | `sgcui-dotnet-editors` |
| `TsgcWinFormsEditorPopupView` | WinForms | `esegece.sgcEditors.WinForms` | - | `sgcui-dotnet-editors` |
| `TsgcWinFormsFontPicker` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLFontPicker`, `TsgcFMXFontPicker` | `sgcui-dotnet-editors` |
| `TsgcWinFormsIPAddressEdit` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLIPAddressEdit`, `TsgcFMXIPAddressEdit` | `sgcui-dotnet-editors` |
| `TsgcWinFormsKeyboard` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLKeyboard`, `TsgcFMXKeyboard` | `sgcui-dotnet-editors` |
| `TsgcWinFormsKeyboardPopup` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLKeyboardPopup`, `TsgcFMXKeyboardPopup` | `sgcui-dotnet-editors` |
| `TsgcWinFormsLayoutControl` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLLayoutControl`, `TsgcFMXLayoutControl` | `sgcui-dotnet-editors` |
| `TsgcWinFormsLookupEdit` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLLookupEdit`, `TsgcFMXLookupEdit` | `sgcui-dotnet-editors` |
| `TsgcWinFormsMaskEdit` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLMaskEdit`, `TsgcFMXMaskEdit` | `sgcui-dotnet-editors` |
| `TsgcWinFormsMemo` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLMemo`, `TsgcFMXMemo` | `sgcui-dotnet-editors` |
| `TsgcWinFormsMonthCalendar` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLMonthCalendar`, `TsgcFMXMonthCalendar` | `sgcui-dotnet-editors` |
| `TsgcWinFormsNumPad` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLNumPad`, `TsgcFMXNumPad` | `sgcui-dotnet-editors` |
| `TsgcWinFormsNumPadPopup` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLNumPadPopup`, `TsgcFMXNumPadPopup` | `sgcui-dotnet-editors` |
| `TsgcWinFormsPropertyGrid` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLPropertyGrid`, `TsgcFMXPropertyGrid` | `sgcui-dotnet-editors` |
| `TsgcWinFormsRadioGroup` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLRadioGroup`, `TsgcFMXRadioGroup` | `sgcui-dotnet-editors` |
| `TsgcWinFormsRangeSlider` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLRangeSlider`, `TsgcFMXRangeSlider` | `sgcui-dotnet-editors` |
| `TsgcWinFormsRating` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLRating`, `TsgcFMXRating` | `sgcui-dotnet-editors` |
| `TsgcWinFormsSearchEdit` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLSearchEdit`, `TsgcFMXSearchEdit` | `sgcui-dotnet-editors` |
| `TsgcWinFormsSpinEdit` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLSpinEdit`, `TsgcFMXSpinEdit` | `sgcui-dotnet-editors` |
| `TsgcWinFormsTimePicker` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLTimePicker`, `TsgcFMXTimePicker` | `sgcui-dotnet-editors` |
| `TsgcWinFormsTimeSpanEdit` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLTimeSpanEdit`, `TsgcFMXTimeSpanEdit` | `sgcui-dotnet-editors` |
| `TsgcWinFormsToggleSwitch` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLToggleSwitch`, `TsgcFMXToggleSwitch` | `sgcui-dotnet-editors` |
| `TsgcWinFormsTokenEdit` | WinForms | `esegece.sgcEditors.WinForms` | `TsgcVCLTokenEdit`, `TsgcFMXTokenEdit` | `sgcui-dotnet-editors` |
| `TsgcWpfButtonEdit` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLButtonEdit`, `TsgcFMXButtonEdit` | `sgcui-dotnet-editors` |
| `TsgcWpfCheckGroup` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLCheckGroup`, `TsgcFMXCheckGroup` | `sgcui-dotnet-editors` |
| `TsgcWpfCheckListBox` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLCheckListBox`, `TsgcFMXCheckListBox` | `sgcui-dotnet-editors` |
| `TsgcWpfColorPicker` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLColorPicker`, `TsgcFMXColorPicker` | `sgcui-dotnet-editors` |
| `TsgcWpfCurrencyEdit` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLCurrencyEdit`, `TsgcFMXCurrencyEdit` | `sgcui-dotnet-editors` |
| `TsgcWpfCustomButtonEdit` | Wpf | `esegece.sgcEditors.Wpf` | - | `sgcui-dotnet-editors` |
| `TsgcWpfCustomCurrencyEdit` | Wpf | `esegece.sgcEditors.Wpf` | - | `sgcui-dotnet-editors` |
| `TsgcWpfCustomDatePicker` | Wpf | `esegece.sgcEditors.Wpf` | - | `sgcui-dotnet-editors` |
| `TsgcWpfCustomEditor` | Wpf | `esegece.sgcEditors.Wpf` | - | `sgcui-dotnet-editors` |
| `TsgcWpfCustomLookupEdit` | Wpf | `esegece.sgcEditors.Wpf` | - | `sgcui-dotnet-editors` |
| `TsgcWpfCustomMaskEdit` | Wpf | `esegece.sgcEditors.Wpf` | - | `sgcui-dotnet-editors` |
| `TsgcWpfCustomMemo` | Wpf | `esegece.sgcEditors.Wpf` | - | `sgcui-dotnet-editors` |
| `TsgcWpfDataForm` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLDataForm`, `TsgcFMXDataForm` | `sgcui-dotnet-editors` |
| `TsgcWpfDatePicker` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLDatePicker`, `TsgcFMXDatePicker` | `sgcui-dotnet-editors` |
| `TsgcWpfDateTimePicker` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLDateTimePicker`, `TsgcFMXDateTimePicker` | `sgcui-dotnet-editors` |
| `TsgcWpfDualListBox` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLDualListBox`, `TsgcFMXDualListBox` | `sgcui-dotnet-editors` |
| `TsgcWpfEditorInnerEdit` | Wpf | `esegece.sgcEditors.Wpf` | - | `sgcui-dotnet-editors` |
| `TsgcWpfEditorInnerMemo` | Wpf | `esegece.sgcEditors.Wpf` | - | `sgcui-dotnet-editors` |
| `TsgcWpfEditorPopup` | Wpf | `esegece.sgcEditors.Wpf` | - | `sgcui-dotnet-editors` |
| `TsgcWpfEditorPopupView` | Wpf | `esegece.sgcEditors.Wpf` | - | `sgcui-dotnet-editors` |
| `TsgcWpfFontPicker` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLFontPicker`, `TsgcFMXFontPicker` | `sgcui-dotnet-editors` |
| `TsgcWpfIPAddressEdit` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLIPAddressEdit`, `TsgcFMXIPAddressEdit` | `sgcui-dotnet-editors` |
| `TsgcWpfKeyboard` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLKeyboard`, `TsgcFMXKeyboard` | `sgcui-dotnet-editors` |
| `TsgcWpfKeyboardPopup` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLKeyboardPopup`, `TsgcFMXKeyboardPopup` | `sgcui-dotnet-editors` |
| `TsgcWpfLayoutControl` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLLayoutControl`, `TsgcFMXLayoutControl` | `sgcui-dotnet-editors` |
| `TsgcWpfLookupEdit` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLLookupEdit`, `TsgcFMXLookupEdit` | `sgcui-dotnet-editors` |
| `TsgcWpfMaskEdit` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLMaskEdit`, `TsgcFMXMaskEdit` | `sgcui-dotnet-editors` |
| `TsgcWpfMemo` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLMemo`, `TsgcFMXMemo` | `sgcui-dotnet-editors` |
| `TsgcWpfMonthCalendar` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLMonthCalendar`, `TsgcFMXMonthCalendar` | `sgcui-dotnet-editors` |
| `TsgcWpfNumPad` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLNumPad`, `TsgcFMXNumPad` | `sgcui-dotnet-editors` |
| `TsgcWpfNumPadPopup` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLNumPadPopup`, `TsgcFMXNumPadPopup` | `sgcui-dotnet-editors` |
| `TsgcWpfPropertyGrid` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLPropertyGrid`, `TsgcFMXPropertyGrid` | `sgcui-dotnet-editors` |
| `TsgcWpfRadioGroup` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLRadioGroup`, `TsgcFMXRadioGroup` | `sgcui-dotnet-editors` |
| `TsgcWpfRangeSlider` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLRangeSlider`, `TsgcFMXRangeSlider` | `sgcui-dotnet-editors` |
| `TsgcWpfRating` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLRating`, `TsgcFMXRating` | `sgcui-dotnet-editors` |
| `TsgcWpfSearchEdit` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLSearchEdit`, `TsgcFMXSearchEdit` | `sgcui-dotnet-editors` |
| `TsgcWpfSpinEdit` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLSpinEdit`, `TsgcFMXSpinEdit` | `sgcui-dotnet-editors` |
| `TsgcWpfTimePicker` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLTimePicker`, `TsgcFMXTimePicker` | `sgcui-dotnet-editors` |
| `TsgcWpfTimeSpanEdit` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLTimeSpanEdit`, `TsgcFMXTimeSpanEdit` | `sgcui-dotnet-editors` |
| `TsgcWpfToggleSwitch` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLToggleSwitch`, `TsgcFMXToggleSwitch` | `sgcui-dotnet-editors` |
| `TsgcWpfTokenEdit` | Wpf | `esegece.sgcEditors.Wpf` | `TsgcVCLTokenEdit`, `TsgcFMXTokenEdit` | `sgcui-dotnet-editors` |

## sgcNavigation .NET

| Component | host | assembly | Delphi | skill |
| --- | --- | --- | --- | --- |
| `TsgcAvaloniaBusyOverlay` | Avalonia | `esegece.sgcNavigation.Avalonia` | `TsgcVCLBusyOverlay`, `TsgcFMXBusyOverlay` | `sgcui-dotnet-navigation` |
| `TsgcAvaloniaBusyView` | Avalonia | `esegece.sgcNavigation.Avalonia` | - | `sgcui-dotnet-navigation` |
| `TsgcAvaloniaCommandPalette` | Avalonia | `esegece.sgcNavigation.Avalonia` | `TsgcVCLCommandPalette`, `TsgcFMXCommandPalette` | `sgcui-dotnet-navigation` |
| `TsgcAvaloniaCommandPaletteList` | Avalonia | `esegece.sgcNavigation.Avalonia` | - | `sgcui-dotnet-navigation` |
| `TsgcAvaloniaCommandPalettePopup` | Avalonia | `esegece.sgcNavigation.Avalonia` | - | `sgcui-dotnet-navigation` |
| `TsgcAvaloniaDockManager` | Avalonia | `esegece.sgcNavigation.Avalonia` | `TsgcVCLDockManager`, `TsgcFMXDockManager` | `sgcui-dotnet-navigation` |
| `TsgcAvaloniaNavigationBar` | Avalonia | `esegece.sgcNavigation.Avalonia` | `TsgcVCLNavigationBar`, `TsgcFMXNavigationBar` | `sgcui-dotnet-navigation` |
| `TsgcAvaloniaNavigationBreadcrumb` | Avalonia | `esegece.sgcNavigation.Avalonia` | `TsgcVCLNavigationBreadcrumb`, `TsgcFMXNavigationBreadcrumb` | `sgcui-dotnet-navigation` |
| `TsgcAvaloniaNavigationTabbedTitleHost` | Avalonia | `esegece.sgcNavigation.Avalonia` | - | `sgcui-dotnet-navigation` |
| `TsgcAvaloniaNavigationTabs` | Avalonia | `esegece.sgcNavigation.Avalonia` | `TsgcVCLNavigationTabs`, `TsgcFMXNavigationTabs` | `sgcui-dotnet-navigation` |
| `TsgcAvaloniaNotificationInbox` | Avalonia | `esegece.sgcNavigation.Avalonia` | `TsgcVCLNotificationInbox`, `TsgcFMXNotificationInbox` | `sgcui-dotnet-navigation` |
| `TsgcAvaloniaNotificationPrefsEditor` | Avalonia | `esegece.sgcNavigation.Avalonia` | `TsgcVCLNotificationPrefsEditor`, `TsgcFMXNotificationPrefsEditor` | `sgcui-dotnet-navigation` |
| `TsgcAvaloniaSplashScreen` | Avalonia | `esegece.sgcNavigation.Avalonia` | `TsgcVCLSplashScreen`, `TsgcFMXSplashScreen` | `sgcui-dotnet-navigation` |
| `TsgcAvaloniaSplashView` | Avalonia | `esegece.sgcNavigation.Avalonia` | - | `sgcui-dotnet-navigation` |
| `TsgcAvaloniaTaskDialog` | Avalonia | `esegece.sgcNavigation.Avalonia` | `TsgcVCLTaskDialog`, `TsgcFMXTaskDialog` | `sgcui-dotnet-navigation` |
| `TsgcAvaloniaTaskDialogEdit` | Avalonia | `esegece.sgcNavigation.Avalonia` | - | `sgcui-dotnet-navigation` |
| `TsgcAvaloniaTaskDialogView` | Avalonia | `esegece.sgcNavigation.Avalonia` | - | `sgcui-dotnet-navigation` |
| `TsgcAvaloniaToastManager` | Avalonia | `esegece.sgcNavigation.Avalonia` | `TsgcVCLToastManager`, `TsgcFMXToastManager` | `sgcui-dotnet-navigation` |
| `TsgcAvaloniaToastView` | Avalonia | `esegece.sgcNavigation.Avalonia` | - | `sgcui-dotnet-navigation` |
| `TsgcNotificationModel` | none | `esegece.sgcNavigation` | `TsgcNotificationModel` | `sgcui-dotnet-navigation` |
| `TsgcNotificationPreferences` | none | `esegece.sgcNavigation` | `TsgcNotificationPreferences` | `sgcui-dotnet-navigation` |
| `TsgcWinFormsBusyOverlay` | WinForms | `esegece.sgcNavigation.WinForms` | `TsgcVCLBusyOverlay`, `TsgcFMXBusyOverlay` | `sgcui-dotnet-navigation` |
| `TsgcWinFormsBusyView` | WinForms | `esegece.sgcNavigation.WinForms` | - | `sgcui-dotnet-navigation` |
| `TsgcWinFormsCommandPalette` | WinForms | `esegece.sgcNavigation.WinForms` | `TsgcVCLCommandPalette`, `TsgcFMXCommandPalette` | `sgcui-dotnet-navigation` |
| `TsgcWinFormsCommandPaletteEdit` | WinForms | `esegece.sgcNavigation.WinForms` | - | `sgcui-dotnet-navigation` |
| `TsgcWinFormsCommandPaletteList` | WinForms | `esegece.sgcNavigation.WinForms` | - | `sgcui-dotnet-navigation` |
| `TsgcWinFormsCommandPalettePopup` | WinForms | `esegece.sgcNavigation.WinForms` | - | `sgcui-dotnet-navigation` |
| `TsgcWinFormsDockFloatForm` | WinForms | `esegece.sgcNavigation.WinForms` | - | `sgcui-dotnet-navigation` |
| `TsgcWinFormsDockFloatSite` | WinForms | `esegece.sgcNavigation.WinForms` | - | `sgcui-dotnet-navigation` |
| `TsgcWinFormsDockFlyout` | WinForms | `esegece.sgcNavigation.WinForms` | - | `sgcui-dotnet-navigation` |
| `TsgcWinFormsDockManager` | WinForms | `esegece.sgcNavigation.WinForms` | `TsgcVCLDockManager`, `TsgcFMXDockManager` | `sgcui-dotnet-navigation` |
| `TsgcWinFormsDockOverlay` | WinForms | `esegece.sgcNavigation.WinForms` | - | `sgcui-dotnet-navigation` |
| `TsgcWinFormsNavigationBar` | WinForms | `esegece.sgcNavigation.WinForms` | `TsgcVCLNavigationBar`, `TsgcFMXNavigationBar` | `sgcui-dotnet-navigation` |
| `TsgcWinFormsNavigationBreadcrumb` | WinForms | `esegece.sgcNavigation.WinForms` | `TsgcVCLNavigationBreadcrumb`, `TsgcFMXNavigationBreadcrumb` | `sgcui-dotnet-navigation` |
| `TsgcWinFormsNavigationBreadcrumbEdit` | WinForms | `esegece.sgcNavigation.WinForms` | - | `sgcui-dotnet-navigation` |
| `TsgcWinFormsNavigationTabbedForm` | WinForms | `esegece.sgcNavigation.WinForms` | `TsgcVCLNavigationTabbedForm`, `TsgcFMXNavigationTabbedForm` | `sgcui-dotnet-navigation` |
| `TsgcWinFormsNavigationTabs` | WinForms | `esegece.sgcNavigation.WinForms` | `TsgcVCLNavigationTabs`, `TsgcFMXNavigationTabs` | `sgcui-dotnet-navigation` |
| `TsgcWinFormsNotificationInbox` | WinForms | `esegece.sgcNavigation.WinForms` | `TsgcVCLNotificationInbox`, `TsgcFMXNotificationInbox` | `sgcui-dotnet-navigation` |
| `TsgcWinFormsNotificationPrefsEditor` | WinForms | `esegece.sgcNavigation.WinForms` | `TsgcVCLNotificationPrefsEditor`, `TsgcFMXNotificationPrefsEditor` | `sgcui-dotnet-navigation` |
| `TsgcWinFormsSplashScreen` | WinForms | `esegece.sgcNavigation.WinForms` | `TsgcVCLSplashScreen`, `TsgcFMXSplashScreen` | `sgcui-dotnet-navigation` |
| `TsgcWinFormsSplashView` | WinForms | `esegece.sgcNavigation.WinForms` | - | `sgcui-dotnet-navigation` |
| `TsgcWinFormsTaskDialog` | WinForms | `esegece.sgcNavigation.WinForms` | `TsgcVCLTaskDialog`, `TsgcFMXTaskDialog` | `sgcui-dotnet-navigation` |
| `TsgcWinFormsTaskDialogEdit` | WinForms | `esegece.sgcNavigation.WinForms` | - | `sgcui-dotnet-navigation` |
| `TsgcWinFormsTaskDialogView` | WinForms | `esegece.sgcNavigation.WinForms` | - | `sgcui-dotnet-navigation` |
| `TsgcWinFormsToastManager` | WinForms | `esegece.sgcNavigation.WinForms` | `TsgcVCLToastManager`, `TsgcFMXToastManager` | `sgcui-dotnet-navigation` |
| `TsgcWinFormsToastView` | WinForms | `esegece.sgcNavigation.WinForms` | - | `sgcui-dotnet-navigation` |
| `TsgcWpfBusyOverlay` | Wpf | `esegece.sgcNavigation.Wpf` | `TsgcVCLBusyOverlay`, `TsgcFMXBusyOverlay` | `sgcui-dotnet-navigation` |
| `TsgcWpfBusyView` | Wpf | `esegece.sgcNavigation.Wpf` | - | `sgcui-dotnet-navigation` |
| `TsgcWpfCommandPalette` | Wpf | `esegece.sgcNavigation.Wpf` | `TsgcVCLCommandPalette`, `TsgcFMXCommandPalette` | `sgcui-dotnet-navigation` |
| `TsgcWpfCommandPaletteEdit` | Wpf | `esegece.sgcNavigation.Wpf` | - | `sgcui-dotnet-navigation` |
| `TsgcWpfCommandPaletteList` | Wpf | `esegece.sgcNavigation.Wpf` | - | `sgcui-dotnet-navigation` |
| `TsgcWpfCommandPalettePopup` | Wpf | `esegece.sgcNavigation.Wpf` | - | `sgcui-dotnet-navigation` |
| `TsgcWpfDockFloatForm` | Wpf | `esegece.sgcNavigation.Wpf` | - | `sgcui-dotnet-navigation` |
| `TsgcWpfDockManager` | Wpf | `esegece.sgcNavigation.Wpf` | `TsgcVCLDockManager`, `TsgcFMXDockManager` | `sgcui-dotnet-navigation` |
| `TsgcWpfDockOverlay` | Wpf | `esegece.sgcNavigation.Wpf` | - | `sgcui-dotnet-navigation` |
| `TsgcWpfNavigationBar` | Wpf | `esegece.sgcNavigation.Wpf` | `TsgcVCLNavigationBar`, `TsgcFMXNavigationBar` | `sgcui-dotnet-navigation` |
| `TsgcWpfNavigationBreadcrumb` | Wpf | `esegece.sgcNavigation.Wpf` | `TsgcVCLNavigationBreadcrumb`, `TsgcFMXNavigationBreadcrumb` | `sgcui-dotnet-navigation` |
| `TsgcWpfNavigationTabbedTitleHost` | Wpf | `esegece.sgcNavigation.Wpf` | - | `sgcui-dotnet-navigation` |
| `TsgcWpfNavigationTabs` | Wpf | `esegece.sgcNavigation.Wpf` | `TsgcVCLNavigationTabs`, `TsgcFMXNavigationTabs` | `sgcui-dotnet-navigation` |
| `TsgcWpfNotificationInbox` | Wpf | `esegece.sgcNavigation.Wpf` | `TsgcVCLNotificationInbox`, `TsgcFMXNotificationInbox` | `sgcui-dotnet-navigation` |
| `TsgcWpfNotificationPrefsEditor` | Wpf | `esegece.sgcNavigation.Wpf` | `TsgcVCLNotificationPrefsEditor`, `TsgcFMXNotificationPrefsEditor` | `sgcui-dotnet-navigation` |
| `TsgcWpfSplashScreen` | Wpf | `esegece.sgcNavigation.Wpf` | `TsgcVCLSplashScreen`, `TsgcFMXSplashScreen` | `sgcui-dotnet-navigation` |
| `TsgcWpfSplashView` | Wpf | `esegece.sgcNavigation.Wpf` | - | `sgcui-dotnet-navigation` |
| `TsgcWpfTaskDialog` | Wpf | `esegece.sgcNavigation.Wpf` | `TsgcVCLTaskDialog`, `TsgcFMXTaskDialog` | `sgcui-dotnet-navigation` |
| `TsgcWpfTaskDialogView` | Wpf | `esegece.sgcNavigation.Wpf` | - | `sgcui-dotnet-navigation` |
| `TsgcWpfTaskDialogWindow` | Wpf | `esegece.sgcNavigation.Wpf` | - | `sgcui-dotnet-navigation` |
| `TsgcWpfToastManager` | Wpf | `esegece.sgcNavigation.Wpf` | `TsgcVCLToastManager`, `TsgcFMXToastManager` | `sgcui-dotnet-navigation` |
| `TsgcWpfToastView` | Wpf | `esegece.sgcNavigation.Wpf` | - | `sgcui-dotnet-navigation` |

## sgcToolbar .NET

| Component | host | assembly | Delphi | skill |
| --- | --- | --- | --- | --- |
| `TsgcAvaloniaRibbon` | Avalonia | `esegece.sgcToolbar.Avalonia` | `TsgcVCLRibbon`, `TsgcFMXRibbon` | `sgcui-dotnet-toolbar` |
| `TsgcAvaloniaRibbonBackstage` | Avalonia | `esegece.sgcToolbar.Avalonia` | `TsgcVCLRibbonBackstage`, `TsgcFMXRibbonBackstage` | `sgcui-dotnet-toolbar` |
| `TsgcAvaloniaRibbonBackstageNav` | Avalonia | `esegece.sgcToolbar.Avalonia` | - | `sgcui-dotnet-toolbar` |
| `TsgcAvaloniaRibbonBackstagePage` | Avalonia | `esegece.sgcToolbar.Avalonia` | - | `sgcui-dotnet-toolbar` |
| `TsgcAvaloniaRibbonPopupBody` | Avalonia | `esegece.sgcToolbar.Avalonia` | - | `sgcui-dotnet-toolbar` |
| `TsgcAvaloniaRibbonTitleBarQAT` | Avalonia | `esegece.sgcToolbar.Avalonia` | - | `sgcui-dotnet-toolbar` |
| `TsgcAvaloniaStatusBar` | Avalonia | `esegece.sgcToolbar.Avalonia` | `TsgcVCLStatusBar`, `TsgcFMXStatusBar` | `sgcui-dotnet-toolbar` |
| `TsgcAvaloniaToolbar` | Avalonia | `esegece.sgcToolbar.Avalonia` | `TsgcVCLToolbar`, `TsgcFMXToolbar` | `sgcui-dotnet-toolbar` |
| `TsgcToolbarBadgeLink` | none | `esegece.sgcToolbar` | `TsgcToolbarBadgeLink` | `sgcui-dotnet-toolbar` |
| `TsgcWinFormsRibbon` | WinForms | `esegece.sgcToolbar.WinForms` | `TsgcVCLRibbon`, `TsgcFMXRibbon` | `sgcui-dotnet-toolbar` |
| `TsgcWinFormsRibbonBackstage` | WinForms | `esegece.sgcToolbar.WinForms` | `TsgcVCLRibbonBackstage`, `TsgcFMXRibbonBackstage` | `sgcui-dotnet-toolbar` |
| `TsgcWinFormsRibbonBackstagePage` | WinForms | `esegece.sgcToolbar.WinForms` | - | `sgcui-dotnet-toolbar` |
| `TsgcWinFormsRibbonEdit` | WinForms | `esegece.sgcToolbar.WinForms` | - | `sgcui-dotnet-toolbar` |
| `TsgcWinFormsRibbonForm` | WinForms | `esegece.sgcToolbar.WinForms` | `TsgcVCLRibbonForm`, `TsgcFMXRibbonForm` | `sgcui-dotnet-toolbar` |
| `TsgcWinFormsRibbonPopupBody` | WinForms | `esegece.sgcToolbar.WinForms` | - | `sgcui-dotnet-toolbar` |
| `TsgcWinFormsRibbonTitleBarQAT` | WinForms | `esegece.sgcToolbar.WinForms` | - | `sgcui-dotnet-toolbar` |
| `TsgcWinFormsStatusBar` | WinForms | `esegece.sgcToolbar.WinForms` | `TsgcVCLStatusBar`, `TsgcFMXStatusBar` | `sgcui-dotnet-toolbar` |
| `TsgcWinFormsToolbar` | WinForms | `esegece.sgcToolbar.WinForms` | `TsgcVCLToolbar`, `TsgcFMXToolbar` | `sgcui-dotnet-toolbar` |
| `TsgcWpfRibbon` | Wpf | `esegece.sgcToolbar.Wpf` | `TsgcVCLRibbon`, `TsgcFMXRibbon` | `sgcui-dotnet-toolbar` |
| `TsgcWpfRibbonBackstageNav` | Wpf | `esegece.sgcToolbar.Wpf` | - | `sgcui-dotnet-toolbar` |
| `TsgcWpfRibbonBackstagePage` | Wpf | `esegece.sgcToolbar.Wpf` | - | `sgcui-dotnet-toolbar` |
| `TsgcWpfRibbonPopupBody` | Wpf | `esegece.sgcToolbar.Wpf` | - | `sgcui-dotnet-toolbar` |
| `TsgcWpfRibbonTitleBarQAT` | Wpf | `esegece.sgcToolbar.Wpf` | - | `sgcui-dotnet-toolbar` |
| `TsgcWpfStatusBar` | Wpf | `esegece.sgcToolbar.Wpf` | `TsgcVCLStatusBar`, `TsgcFMXStatusBar` | `sgcui-dotnet-toolbar` |
| `TsgcWpfToolbar` | Wpf | `esegece.sgcToolbar.Wpf` | `TsgcVCLToolbar`, `TsgcFMXToolbar` | `sgcui-dotnet-toolbar` |

## sgcCharts .NET

| Component | host | assembly | Delphi | skill |
| --- | --- | --- | --- | --- |
| `TsgcAvaloniaChart` | Avalonia | `esegece.sgcCharts.Avalonia` | `TsgcVCLChart`, `TsgcFMXChart` | `sgcui-dotnet-charts` |
| `TsgcAvaloniaChartEditor` | Avalonia | `esegece.sgcCharts.Avalonia` | - | `sgcui-dotnet-charts` |
| `TsgcAvaloniaSparkline` | Avalonia | `esegece.sgcCharts.Avalonia` | `TsgcVCLSparkline`, `TsgcFMXSparkline` | `sgcui-dotnet-charts` |
| `TsgcChart` | none | `esegece.sgcCharts` | `TsgcChart` | `sgcui-dotnet-charts` |
| `TsgcChartAggregator` | none | `esegece.sgcCharts` | `TsgcChartAggregator` | `sgcui-dotnet-charts` |
| `TsgcChartDataSource_Binance` | none | `esegece.sgcCharts.sgcWebSockets` | `TsgcChartDataSource_Binance` | `sgcui-dotnet-charts` |
| `TsgcChartDataSource_CSV` | none | `esegece.sgcCharts` | `TsgcChartDataSource_CSV` | `sgcui-dotnet-charts` |
| `TsgcChartDataSource_DataSet` | none | `esegece.sgcCharts` | `TsgcChartDataSource_DataSet` | `sgcui-dotnet-charts` |
| `TsgcChartDataSource_JSON` | none | `esegece.sgcCharts` | `TsgcChartDataSource_JSON` | `sgcui-dotnet-charts` |
| `TsgcChartDataSource_MQTT` | none | `esegece.sgcCharts.sgcWebSockets` | `TsgcChartDataSource_MQTT` | `sgcui-dotnet-charts` |
| `TsgcChartDataSource_Manual` | none | `esegece.sgcCharts` | `TsgcChartDataSource_Manual` | `sgcui-dotnet-charts` |
| `TsgcChartDataSource_SSE` | none | `esegece.sgcCharts.sgcWebSockets` | `TsgcChartDataSource_SSE` | `sgcui-dotnet-charts` |
| `TsgcChartDataSource_Table` | none | `esegece.sgcCharts` | `TsgcChartDataSource_Table` | `sgcui-dotnet-charts` |
| `TsgcChartDataSource_WebSocket` | none | `esegece.sgcCharts.sgcWebSockets` | `TsgcChartDataSource_WebSocket` | `sgcui-dotnet-charts` |
| `TsgcChartRenderer` | none | `esegece.sgcCharts.Rendering` | `TsgcChartRenderer` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_ATR` | none | `esegece.sgcCharts` | `TsgcChartSeries_ATR` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_Area` | none | `esegece.sgcCharts` | `TsgcChartSeries_Area` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_Bar` | none | `esegece.sgcCharts` | `TsgcChartSeries_Bar` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_Bollinger` | none | `esegece.sgcCharts` | `TsgcChartSeries_Bollinger` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_BoxPlot` | none | `esegece.sgcCharts` | `TsgcChartSeries_BoxPlot` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_Bubble` | none | `esegece.sgcCharts` | `TsgcChartSeries_Bubble` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_Bullet` | none | `esegece.sgcCharts` | `TsgcChartSeries_Bullet` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_Candlestick` | none | `esegece.sgcCharts` | `TsgcChartSeries_Candlestick` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_EMA` | none | `esegece.sgcCharts` | `TsgcChartSeries_EMA` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_FastLine` | none | `esegece.sgcCharts` | `TsgcChartSeries_FastLine` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_Funnel` | none | `esegece.sgcCharts` | `TsgcChartSeries_Funnel` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_Heatmap` | none | `esegece.sgcCharts` | `TsgcChartSeries_Heatmap` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_Line` | none | `esegece.sgcCharts` | `TsgcChartSeries_Line` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_MACD` | none | `esegece.sgcCharts` | `TsgcChartSeries_MACD` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_OHLC` | none | `esegece.sgcCharts` | `TsgcChartSeries_OHLC` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_Pie` | none | `esegece.sgcCharts` | `TsgcChartSeries_Pie` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_RSI` | none | `esegece.sgcCharts` | `TsgcChartSeries_RSI` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_Radar` | none | `esegece.sgcCharts` | `TsgcChartSeries_Radar` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_RangeArea` | none | `esegece.sgcCharts` | `TsgcChartSeries_RangeArea` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_SMA` | none | `esegece.sgcCharts` | `TsgcChartSeries_SMA` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_Sankey` | none | `esegece.sgcCharts` | `TsgcChartSeries_Sankey` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_Scatter` | none | `esegece.sgcCharts` | `TsgcChartSeries_Scatter` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_StepLine` | none | `esegece.sgcCharts` | `TsgcChartSeries_StepLine` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_Stochastic` | none | `esegece.sgcCharts` | `TsgcChartSeries_Stochastic` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_Sunburst` | none | `esegece.sgcCharts` | `TsgcChartSeries_Sunburst` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_Tornado` | none | `esegece.sgcCharts` | `TsgcChartSeries_Tornado` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_Treemap` | none | `esegece.sgcCharts` | `TsgcChartSeries_Treemap` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_VWAP` | none | `esegece.sgcCharts` | `TsgcChartSeries_VWAP` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_Volume` | none | `esegece.sgcCharts` | `TsgcChartSeries_Volume` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_WMA` | none | `esegece.sgcCharts` | `TsgcChartSeries_WMA` | `sgcui-dotnet-charts` |
| `TsgcChartSeries_Waterfall` | none | `esegece.sgcCharts` | `TsgcChartSeries_Waterfall` | `sgcui-dotnet-charts` |
| `TsgcChartTableLink` | none | `esegece.sgcCharts` | `TsgcChartTableLink` | `sgcui-dotnet-charts` |
| `TsgcWinFormsChart` | WinForms | `esegece.sgcCharts.WinForms` | `TsgcVCLChart`, `TsgcFMXChart` | `sgcui-dotnet-charts` |
| `TsgcWinFormsChartEditor` | WinForms | `esegece.sgcCharts.WinForms` | - | `sgcui-dotnet-charts` |
| `TsgcWinFormsChartSeries` | WinForms | `esegece.sgcCharts.WinForms` | - | `sgcui-dotnet-charts` |
| `TsgcWinFormsSparkline` | WinForms | `esegece.sgcCharts.WinForms` | `TsgcVCLSparkline`, `TsgcFMXSparkline` | `sgcui-dotnet-charts` |
| `TsgcWpfChart` | Wpf | `esegece.sgcCharts.Wpf` | `TsgcVCLChart`, `TsgcFMXChart` | `sgcui-dotnet-charts` |
| `TsgcWpfChartEditor` | Wpf | `esegece.sgcCharts.Wpf` | - | `sgcui-dotnet-charts` |
| `TsgcWpfSparkline` | Wpf | `esegece.sgcCharts.Wpf` | `TsgcVCLSparkline`, `TsgcFMXSparkline` | `sgcui-dotnet-charts` |

## sgcGauges .NET

| Component | host | assembly | Delphi | skill |
| --- | --- | --- | --- | --- |
| `TsgcAvaloniaAnnunciatorGauge` | Avalonia | `esegece.sgcGauges.Avalonia` | `TsgcVCLAnnunciatorGauge`, `TsgcFMXAnnunciatorGauge` | `sgcui-dotnet-gauges` |
| `TsgcAvaloniaClockGauge` | Avalonia | `esegece.sgcGauges.Avalonia` | `TsgcVCLClockGauge`, `TsgcFMXClockGauge` | `sgcui-dotnet-gauges` |
| `TsgcAvaloniaCompassGauge` | Avalonia | `esegece.sgcGauges.Avalonia` | `TsgcVCLCompassGauge`, `TsgcFMXCompassGauge` | `sgcui-dotnet-gauges` |
| `TsgcAvaloniaDigitalGauge` | Avalonia | `esegece.sgcGauges.Avalonia` | `TsgcVCLDigitalGauge`, `TsgcFMXDigitalGauge` | `sgcui-dotnet-gauges` |
| `TsgcAvaloniaKnobGauge` | Avalonia | `esegece.sgcGauges.Avalonia` | `TsgcVCLKnobGauge`, `TsgcFMXKnobGauge` | `sgcui-dotnet-gauges` |
| `TsgcAvaloniaLEDBarGauge` | Avalonia | `esegece.sgcGauges.Avalonia` | `TsgcVCLLEDBarGauge`, `TsgcFMXLEDBarGauge` | `sgcui-dotnet-gauges` |
| `TsgcAvaloniaLEDGauge` | Avalonia | `esegece.sgcGauges.Avalonia` | `TsgcVCLLEDGauge`, `TsgcFMXLEDGauge` | `sgcui-dotnet-gauges` |
| `TsgcAvaloniaLinearGauge` | Avalonia | `esegece.sgcGauges.Avalonia` | `TsgcVCLLinearGauge`, `TsgcFMXLinearGauge` | `sgcui-dotnet-gauges` |
| `TsgcAvaloniaProgressRingGauge` | Avalonia | `esegece.sgcGauges.Avalonia` | `TsgcVCLProgressRingGauge`, `TsgcFMXProgressRingGauge` | `sgcui-dotnet-gauges` |
| `TsgcAvaloniaPushButtonGauge` | Avalonia | `esegece.sgcGauges.Avalonia` | `TsgcVCLPushButtonGauge`, `TsgcFMXPushButtonGauge` | `sgcui-dotnet-gauges` |
| `TsgcAvaloniaRadialGauge` | Avalonia | `esegece.sgcGauges.Avalonia` | `TsgcVCLRadialGauge`, `TsgcFMXRadialGauge` | `sgcui-dotnet-gauges` |
| `TsgcAvaloniaSliderGauge` | Avalonia | `esegece.sgcGauges.Avalonia` | `TsgcVCLSliderGauge`, `TsgcFMXSliderGauge` | `sgcui-dotnet-gauges` |
| `TsgcAvaloniaSymbolGauge` | Avalonia | `esegece.sgcGauges.Avalonia` | `TsgcVCLSymbolGauge`, `TsgcFMXSymbolGauge` | `sgcui-dotnet-gauges` |
| `TsgcAvaloniaTankGauge` | Avalonia | `esegece.sgcGauges.Avalonia` | `TsgcVCLTankGauge`, `TsgcFMXTankGauge` | `sgcui-dotnet-gauges` |
| `TsgcAvaloniaToggleSwitchGauge` | Avalonia | `esegece.sgcGauges.Avalonia` | `TsgcVCLToggleSwitchGauge`, `TsgcFMXToggleSwitchGauge` | `sgcui-dotnet-gauges` |
| `TsgcAvaloniaVUMeterGauge` | Avalonia | `esegece.sgcGauges.Avalonia` | `TsgcVCLVUMeterGauge`, `TsgcFMXVUMeterGauge` | `sgcui-dotnet-gauges` |
| `TsgcGaugeDataLink` | none | `esegece.sgcGauges` | `TsgcGaugeDataLink` | `sgcui-dotnet-gauges` |
| `TsgcGaugeFeedSource_MQTT` | none | `esegece.sgcGauges.sgcWebSockets` | `TsgcGaugeFeedSource_MQTT` | `sgcui-dotnet-gauges` |
| `TsgcGaugeFeedSource_SSE` | none | `esegece.sgcGauges.sgcWebSockets` | `TsgcGaugeFeedSource_SSE` | `sgcui-dotnet-gauges` |
| `TsgcGaugeFeedSource_WebSocket` | none | `esegece.sgcGauges.sgcWebSockets` | `TsgcGaugeFeedSource_WebSocket` | `sgcui-dotnet-gauges` |
| `TsgcWinFormsAnnunciatorGauge` | WinForms | `esegece.sgcGauges.WinForms` | `TsgcVCLAnnunciatorGauge`, `TsgcFMXAnnunciatorGauge` | `sgcui-dotnet-gauges` |
| `TsgcWinFormsClockGauge` | WinForms | `esegece.sgcGauges.WinForms` | `TsgcVCLClockGauge`, `TsgcFMXClockGauge` | `sgcui-dotnet-gauges` |
| `TsgcWinFormsCompassGauge` | WinForms | `esegece.sgcGauges.WinForms` | `TsgcVCLCompassGauge`, `TsgcFMXCompassGauge` | `sgcui-dotnet-gauges` |
| `TsgcWinFormsDigitalGauge` | WinForms | `esegece.sgcGauges.WinForms` | `TsgcVCLDigitalGauge`, `TsgcFMXDigitalGauge` | `sgcui-dotnet-gauges` |
| `TsgcWinFormsGaugeDataLink` | WinForms | `esegece.sgcGauges.WinForms` | - | `sgcui-dotnet-gauges` |
| `TsgcWinFormsKnobGauge` | WinForms | `esegece.sgcGauges.WinForms` | `TsgcVCLKnobGauge`, `TsgcFMXKnobGauge` | `sgcui-dotnet-gauges` |
| `TsgcWinFormsLEDBarGauge` | WinForms | `esegece.sgcGauges.WinForms` | `TsgcVCLLEDBarGauge`, `TsgcFMXLEDBarGauge` | `sgcui-dotnet-gauges` |
| `TsgcWinFormsLEDGauge` | WinForms | `esegece.sgcGauges.WinForms` | `TsgcVCLLEDGauge`, `TsgcFMXLEDGauge` | `sgcui-dotnet-gauges` |
| `TsgcWinFormsLinearGauge` | WinForms | `esegece.sgcGauges.WinForms` | `TsgcVCLLinearGauge`, `TsgcFMXLinearGauge` | `sgcui-dotnet-gauges` |
| `TsgcWinFormsProgressRingGauge` | WinForms | `esegece.sgcGauges.WinForms` | `TsgcVCLProgressRingGauge`, `TsgcFMXProgressRingGauge` | `sgcui-dotnet-gauges` |
| `TsgcWinFormsPushButtonGauge` | WinForms | `esegece.sgcGauges.WinForms` | `TsgcVCLPushButtonGauge`, `TsgcFMXPushButtonGauge` | `sgcui-dotnet-gauges` |
| `TsgcWinFormsRadialGauge` | WinForms | `esegece.sgcGauges.WinForms` | `TsgcVCLRadialGauge`, `TsgcFMXRadialGauge` | `sgcui-dotnet-gauges` |
| `TsgcWinFormsSliderGauge` | WinForms | `esegece.sgcGauges.WinForms` | `TsgcVCLSliderGauge`, `TsgcFMXSliderGauge` | `sgcui-dotnet-gauges` |
| `TsgcWinFormsSymbolGauge` | WinForms | `esegece.sgcGauges.WinForms` | `TsgcVCLSymbolGauge`, `TsgcFMXSymbolGauge` | `sgcui-dotnet-gauges` |
| `TsgcWinFormsTankGauge` | WinForms | `esegece.sgcGauges.WinForms` | `TsgcVCLTankGauge`, `TsgcFMXTankGauge` | `sgcui-dotnet-gauges` |
| `TsgcWinFormsToggleSwitchGauge` | WinForms | `esegece.sgcGauges.WinForms` | `TsgcVCLToggleSwitchGauge`, `TsgcFMXToggleSwitchGauge` | `sgcui-dotnet-gauges` |
| `TsgcWinFormsVUMeterGauge` | WinForms | `esegece.sgcGauges.WinForms` | `TsgcVCLVUMeterGauge`, `TsgcFMXVUMeterGauge` | `sgcui-dotnet-gauges` |
| `TsgcWpfAnnunciatorGauge` | Wpf | `esegece.sgcGauges.Wpf` | `TsgcVCLAnnunciatorGauge`, `TsgcFMXAnnunciatorGauge` | `sgcui-dotnet-gauges` |
| `TsgcWpfClockGauge` | Wpf | `esegece.sgcGauges.Wpf` | `TsgcVCLClockGauge`, `TsgcFMXClockGauge` | `sgcui-dotnet-gauges` |
| `TsgcWpfCompassGauge` | Wpf | `esegece.sgcGauges.Wpf` | `TsgcVCLCompassGauge`, `TsgcFMXCompassGauge` | `sgcui-dotnet-gauges` |
| `TsgcWpfDigitalGauge` | Wpf | `esegece.sgcGauges.Wpf` | `TsgcVCLDigitalGauge`, `TsgcFMXDigitalGauge` | `sgcui-dotnet-gauges` |
| `TsgcWpfKnobGauge` | Wpf | `esegece.sgcGauges.Wpf` | `TsgcVCLKnobGauge`, `TsgcFMXKnobGauge` | `sgcui-dotnet-gauges` |
| `TsgcWpfLEDBarGauge` | Wpf | `esegece.sgcGauges.Wpf` | `TsgcVCLLEDBarGauge`, `TsgcFMXLEDBarGauge` | `sgcui-dotnet-gauges` |
| `TsgcWpfLEDGauge` | Wpf | `esegece.sgcGauges.Wpf` | `TsgcVCLLEDGauge`, `TsgcFMXLEDGauge` | `sgcui-dotnet-gauges` |
| `TsgcWpfLinearGauge` | Wpf | `esegece.sgcGauges.Wpf` | `TsgcVCLLinearGauge`, `TsgcFMXLinearGauge` | `sgcui-dotnet-gauges` |
| `TsgcWpfProgressRingGauge` | Wpf | `esegece.sgcGauges.Wpf` | `TsgcVCLProgressRingGauge`, `TsgcFMXProgressRingGauge` | `sgcui-dotnet-gauges` |
| `TsgcWpfPushButtonGauge` | Wpf | `esegece.sgcGauges.Wpf` | `TsgcVCLPushButtonGauge`, `TsgcFMXPushButtonGauge` | `sgcui-dotnet-gauges` |
| `TsgcWpfRadialGauge` | Wpf | `esegece.sgcGauges.Wpf` | `TsgcVCLRadialGauge`, `TsgcFMXRadialGauge` | `sgcui-dotnet-gauges` |
| `TsgcWpfSliderGauge` | Wpf | `esegece.sgcGauges.Wpf` | `TsgcVCLSliderGauge`, `TsgcFMXSliderGauge` | `sgcui-dotnet-gauges` |
| `TsgcWpfSymbolGauge` | Wpf | `esegece.sgcGauges.Wpf` | `TsgcVCLSymbolGauge`, `TsgcFMXSymbolGauge` | `sgcui-dotnet-gauges` |
| `TsgcWpfTankGauge` | Wpf | `esegece.sgcGauges.Wpf` | `TsgcVCLTankGauge`, `TsgcFMXTankGauge` | `sgcui-dotnet-gauges` |
| `TsgcWpfToggleSwitchGauge` | Wpf | `esegece.sgcGauges.Wpf` | `TsgcVCLToggleSwitchGauge`, `TsgcFMXToggleSwitchGauge` | `sgcui-dotnet-gauges` |
| `TsgcWpfVUMeterGauge` | Wpf | `esegece.sgcGauges.Wpf` | `TsgcVCLVUMeterGauge`, `TsgcFMXVUMeterGauge` | `sgcui-dotnet-gauges` |

## sgcDashboard .NET

| Component | host | assembly | Delphi | skill |
| --- | --- | --- | --- | --- |
| `TsgcAvaloniaActivityFeed` | Avalonia | `esegece.sgcDashboard.Avalonia` | `TsgcVCLActivityFeed`, `TsgcFMXActivityFeed` | `sgcui-dotnet-dashboard` |
| `TsgcAvaloniaAuditTrail` | Avalonia | `esegece.sgcDashboard.Avalonia` | `TsgcVCLAuditTrail`, `TsgcFMXAuditTrail` | `sgcui-dotnet-dashboard` |
| `TsgcAvaloniaCustomActivityView` | Avalonia | `esegece.sgcDashboard.Avalonia` | - | `sgcui-dotnet-dashboard` |
| `TsgcAvaloniaDashboard` | Avalonia | `esegece.sgcDashboard.Avalonia` | `TsgcVCLDashboard`, `TsgcFMXDashboard` | `sgcui-dotnet-dashboard` |
| `TsgcAvaloniaDashboardAI` | Avalonia | `esegece.sgcDashboard.Avalonia` | `TsgcVCLDashboardAI`, `TsgcFMXDashboardAI` | `sgcui-dotnet-dashboard` |
| `TsgcAvaloniaDashboardActivityTile` | Avalonia | `esegece.sgcDashboard.Avalonia` | `TsgcVCLDashboardActivityTile`, `TsgcFMXDashboardActivityTile` | `sgcui-dotnet-dashboard` |
| `TsgcAvaloniaDashboardAuditTile` | Avalonia | `esegece.sgcDashboard.Avalonia` | `TsgcVCLDashboardAuditTile`, `TsgcFMXDashboardAuditTile` | `sgcui-dotnet-dashboard` |
| `TsgcAvaloniaDashboardChartTile` | Avalonia | `esegece.sgcDashboard.Charts.Avalonia` | `TsgcVCLDashboardChartTile`, `TsgcFMXDashboardChartTile` | `sgcui-dotnet-dashboard` |
| `TsgcAvaloniaDashboardDataTile` | Avalonia | `esegece.sgcDashboard.Avalonia` | - | `sgcui-dotnet-dashboard` |
| `TsgcAvaloniaDashboardDesignPanel` | Avalonia | `esegece.sgcDashboard.Avalonia` | `TsgcVCLDashboardDesignPanel`, `TsgcFMXDashboardDesignPanel` | `sgcui-dotnet-dashboard` |
| `TsgcAvaloniaDashboardFilterBar` | Avalonia | `esegece.sgcDashboard.Avalonia` | - | `sgcui-dotnet-dashboard` |
| `TsgcAvaloniaDashboardGaugeTile` | Avalonia | `esegece.sgcDashboard.Gauges.Avalonia` | `TsgcVCLDashboardGaugeTile`, `TsgcFMXDashboardGaugeTile` | `sgcui-dotnet-dashboard` |
| `TsgcAvaloniaDashboardGridTile` | Avalonia | `esegece.sgcDashboard.Grid.Avalonia` | `TsgcVCLDashboardGridTile`, `TsgcFMXDashboardGridTile` | `sgcui-dotnet-dashboard` |
| `TsgcAvaloniaDashboardMapTile` | Avalonia | `esegece.sgcDashboard.Maps.Avalonia` | `TsgcVCLDashboardMapTile`, `TsgcFMXDashboardMapTile` | `sgcui-dotnet-dashboard` |
| `TsgcAvaloniaDashboardPivotTile` | Avalonia | `esegece.sgcDashboard.PivotGrid.Avalonia` | `TsgcVCLDashboardPivotTile`, `TsgcFMXDashboardPivotTile` | `sgcui-dotnet-dashboard` |
| `TsgcAvaloniaDashboardTile` | Avalonia | `esegece.sgcDashboard.Avalonia` | `TsgcVCLDashboardTile`, `TsgcFMXDashboardTile` | `sgcui-dotnet-dashboard` |
| `TsgcAvaloniaDashboardTileLauncher` | Avalonia | `esegece.sgcDashboard.Avalonia` | `TsgcVCLDashboardTileLauncher`, `TsgcFMXDashboardTileLauncher` | `sgcui-dotnet-dashboard` |
| `TsgcAvaloniaKPICard` | Avalonia | `esegece.sgcDashboard.Avalonia` | `TsgcVCLKPICard`, `TsgcFMXKPICard` | `sgcui-dotnet-dashboard` |
| `TsgcDashboardActivityModel` | none | `esegece.sgcDashboard` | `TsgcDashboardActivityModel` | `sgcui-dotnet-dashboard` |
| `TsgcDashboardSource_MQTT` | none | `esegece.sgcDashboard.sgcWebSockets` | `TsgcDashboardSource_MQTT` | `sgcui-dotnet-dashboard` |
| `TsgcDashboardSource_SSE` | none | `esegece.sgcDashboard.sgcWebSockets` | `TsgcDashboardSource_SSE` | `sgcui-dotnet-dashboard` |
| `TsgcDashboardSource_WebSocket` | none | `esegece.sgcDashboard.sgcWebSockets` | `TsgcDashboardSource_WebSocket` | `sgcui-dotnet-dashboard` |
| `TsgcWinFormsActivityFeed` | WinForms | `esegece.sgcDashboard.WinForms` | `TsgcVCLActivityFeed`, `TsgcFMXActivityFeed` | `sgcui-dotnet-dashboard` |
| `TsgcWinFormsAuditTrail` | WinForms | `esegece.sgcDashboard.WinForms` | `TsgcVCLAuditTrail`, `TsgcFMXAuditTrail` | `sgcui-dotnet-dashboard` |
| `TsgcWinFormsCustomActivityView` | WinForms | `esegece.sgcDashboard.WinForms` | - | `sgcui-dotnet-dashboard` |
| `TsgcWinFormsDashboard` | WinForms | `esegece.sgcDashboard.WinForms` | `TsgcVCLDashboard`, `TsgcFMXDashboard` | `sgcui-dotnet-dashboard` |
| `TsgcWinFormsDashboardAI` | WinForms | `esegece.sgcDashboard.WinForms` | `TsgcVCLDashboardAI`, `TsgcFMXDashboardAI` | `sgcui-dotnet-dashboard` |
| `TsgcWinFormsDashboardActivityTile` | WinForms | `esegece.sgcDashboard.WinForms` | `TsgcVCLDashboardActivityTile`, `TsgcFMXDashboardActivityTile` | `sgcui-dotnet-dashboard` |
| `TsgcWinFormsDashboardAuditTile` | WinForms | `esegece.sgcDashboard.WinForms` | `TsgcVCLDashboardAuditTile`, `TsgcFMXDashboardAuditTile` | `sgcui-dotnet-dashboard` |
| `TsgcWinFormsDashboardChartTile` | WinForms | `esegece.sgcDashboard.Charts.WinForms` | `TsgcVCLDashboardChartTile`, `TsgcFMXDashboardChartTile` | `sgcui-dotnet-dashboard` |
| `TsgcWinFormsDashboardDataTile` | WinForms | `esegece.sgcDashboard.WinForms` | - | `sgcui-dotnet-dashboard` |
| `TsgcWinFormsDashboardDesignPanel` | WinForms | `esegece.sgcDashboard.WinForms` | `TsgcVCLDashboardDesignPanel`, `TsgcFMXDashboardDesignPanel` | `sgcui-dotnet-dashboard` |
| `TsgcWinFormsDashboardFilterBar` | WinForms | `esegece.sgcDashboard.WinForms` | - | `sgcui-dotnet-dashboard` |
| `TsgcWinFormsDashboardGaugeTile` | WinForms | `esegece.sgcDashboard.Gauges.WinForms` | `TsgcVCLDashboardGaugeTile`, `TsgcFMXDashboardGaugeTile` | `sgcui-dotnet-dashboard` |
| `TsgcWinFormsDashboardGridTile` | WinForms | `esegece.sgcDashboard.Grid.WinForms` | `TsgcVCLDashboardGridTile`, `TsgcFMXDashboardGridTile` | `sgcui-dotnet-dashboard` |
| `TsgcWinFormsDashboardMapTile` | WinForms | `esegece.sgcDashboard.Maps.WinForms` | `TsgcVCLDashboardMapTile`, `TsgcFMXDashboardMapTile` | `sgcui-dotnet-dashboard` |
| `TsgcWinFormsDashboardPivotTile` | WinForms | `esegece.sgcDashboard.PivotGrid.WinForms` | `TsgcVCLDashboardPivotTile`, `TsgcFMXDashboardPivotTile` | `sgcui-dotnet-dashboard` |
| `TsgcWinFormsDashboardTile` | WinForms | `esegece.sgcDashboard.WinForms` | `TsgcVCLDashboardTile`, `TsgcFMXDashboardTile` | `sgcui-dotnet-dashboard` |
| `TsgcWinFormsDashboardTileLauncher` | WinForms | `esegece.sgcDashboard.WinForms` | `TsgcVCLDashboardTileLauncher`, `TsgcFMXDashboardTileLauncher` | `sgcui-dotnet-dashboard` |
| `TsgcWinFormsKPICard` | WinForms | `esegece.sgcDashboard.WinForms` | `TsgcVCLKPICard`, `TsgcFMXKPICard` | `sgcui-dotnet-dashboard` |
| `TsgcWpfActivityFeed` | Wpf | `esegece.sgcDashboard.Wpf` | `TsgcVCLActivityFeed`, `TsgcFMXActivityFeed` | `sgcui-dotnet-dashboard` |
| `TsgcWpfAuditTrail` | Wpf | `esegece.sgcDashboard.Wpf` | `TsgcVCLAuditTrail`, `TsgcFMXAuditTrail` | `sgcui-dotnet-dashboard` |
| `TsgcWpfCustomActivityView` | Wpf | `esegece.sgcDashboard.Wpf` | - | `sgcui-dotnet-dashboard` |
| `TsgcWpfDashboard` | Wpf | `esegece.sgcDashboard.Wpf` | `TsgcVCLDashboard`, `TsgcFMXDashboard` | `sgcui-dotnet-dashboard` |
| `TsgcWpfDashboardAI` | Wpf | `esegece.sgcDashboard.Wpf` | `TsgcVCLDashboardAI`, `TsgcFMXDashboardAI` | `sgcui-dotnet-dashboard` |
| `TsgcWpfDashboardActivityTile` | Wpf | `esegece.sgcDashboard.Wpf` | `TsgcVCLDashboardActivityTile`, `TsgcFMXDashboardActivityTile` | `sgcui-dotnet-dashboard` |
| `TsgcWpfDashboardAuditTile` | Wpf | `esegece.sgcDashboard.Wpf` | `TsgcVCLDashboardAuditTile`, `TsgcFMXDashboardAuditTile` | `sgcui-dotnet-dashboard` |
| `TsgcWpfDashboardChartTile` | Wpf | `esegece.sgcDashboard.Charts.Wpf` | `TsgcVCLDashboardChartTile`, `TsgcFMXDashboardChartTile` | `sgcui-dotnet-dashboard` |
| `TsgcWpfDashboardDataTile` | Wpf | `esegece.sgcDashboard.Wpf` | - | `sgcui-dotnet-dashboard` |
| `TsgcWpfDashboardDesignPanel` | Wpf | `esegece.sgcDashboard.Wpf` | `TsgcVCLDashboardDesignPanel`, `TsgcFMXDashboardDesignPanel` | `sgcui-dotnet-dashboard` |
| `TsgcWpfDashboardFilterBar` | Wpf | `esegece.sgcDashboard.Wpf` | - | `sgcui-dotnet-dashboard` |
| `TsgcWpfDashboardGaugeTile` | Wpf | `esegece.sgcDashboard.Gauges.Wpf` | `TsgcVCLDashboardGaugeTile`, `TsgcFMXDashboardGaugeTile` | `sgcui-dotnet-dashboard` |
| `TsgcWpfDashboardGridTile` | Wpf | `esegece.sgcDashboard.Grid.Wpf` | `TsgcVCLDashboardGridTile`, `TsgcFMXDashboardGridTile` | `sgcui-dotnet-dashboard` |
| `TsgcWpfDashboardMapTile` | Wpf | `esegece.sgcDashboard.Maps.Wpf` | `TsgcVCLDashboardMapTile`, `TsgcFMXDashboardMapTile` | `sgcui-dotnet-dashboard` |
| `TsgcWpfDashboardPivotTile` | Wpf | `esegece.sgcDashboard.PivotGrid.Wpf` | `TsgcVCLDashboardPivotTile`, `TsgcFMXDashboardPivotTile` | `sgcui-dotnet-dashboard` |
| `TsgcWpfDashboardTile` | Wpf | `esegece.sgcDashboard.Wpf` | `TsgcVCLDashboardTile`, `TsgcFMXDashboardTile` | `sgcui-dotnet-dashboard` |
| `TsgcWpfDashboardTileLauncher` | Wpf | `esegece.sgcDashboard.Wpf` | `TsgcVCLDashboardTileLauncher`, `TsgcFMXDashboardTileLauncher` | `sgcui-dotnet-dashboard` |
| `TsgcWpfKPICard` | Wpf | `esegece.sgcDashboard.Wpf` | `TsgcVCLKPICard`, `TsgcFMXKPICard` | `sgcui-dotnet-dashboard` |

## sgcPivotGrid .NET

| Component | host | assembly | Delphi | skill |
| --- | --- | --- | --- | --- |
| `TsgcAvaloniaPivotFieldList` | Avalonia | `esegece.sgcPivotGrid.Avalonia` | `TsgcVCLPivotFieldList`, `TsgcFMXPivotFieldList` | `sgcui-dotnet-pivotgrid` |
| `TsgcAvaloniaPivotGrid` | Avalonia | `esegece.sgcPivotGrid.Avalonia` | `TsgcVCLPivotGrid`, `TsgcFMXPivotGrid` | `sgcui-dotnet-pivotgrid` |
| `TsgcAvaloniaPivotGroupPopup` | Avalonia | `esegece.sgcPivotGrid.Avalonia` | - | `sgcui-dotnet-pivotgrid` |
| `TsgcAvaloniaPivotMemberPopup` | Avalonia | `esegece.sgcPivotGrid.Avalonia` | - | `sgcui-dotnet-pivotgrid` |
| `TsgcAvaloniaPivotPrefilterBuilder` | Avalonia | `esegece.sgcPivotGrid.Avalonia` | - | `sgcui-dotnet-pivotgrid` |
| `TsgcAvaloniaPivotPrefilterWindow` | Avalonia | `esegece.sgcPivotGrid.Avalonia` | - | `sgcui-dotnet-pivotgrid` |
| `TsgcPivotChartTable` | none | `esegece.sgcPivotGrid` | `TsgcPivotChartTable` | `sgcui-dotnet-pivotgrid` |
| `TsgcPivotGridAI` | none | `esegece.sgcPivotGrid` | `TsgcPivotGridAI` | `sgcui-dotnet-pivotgrid` |
| `TsgcPivotGridAIQuery` | none | `esegece.sgcPivotGrid.sgcWebSockets` | `TsgcPivotGridAIQuery` | `sgcui-dotnet-pivotgrid` |
| `TsgcPivotSource_DataSet` | none | `esegece.sgcPivotGrid` | `TsgcPivotSource_DataSet` | `sgcui-dotnet-pivotgrid` |
| `TsgcPivotSource_SQL` | none | `esegece.sgcPivotGrid` | `TsgcPivotSource_SQL` | `sgcui-dotnet-pivotgrid` |
| `TsgcPivotSource_Table` | none | `esegece.sgcPivotGrid` | `TsgcPivotSource_Table` | `sgcui-dotnet-pivotgrid` |
| `TsgcWinFormsPivotFieldList` | WinForms | `esegece.sgcPivotGrid.WinForms` | `TsgcVCLPivotFieldList`, `TsgcFMXPivotFieldList` | `sgcui-dotnet-pivotgrid` |
| `TsgcWinFormsPivotGrid` | WinForms | `esegece.sgcPivotGrid.WinForms` | `TsgcVCLPivotGrid`, `TsgcFMXPivotGrid` | `sgcui-dotnet-pivotgrid` |
| `TsgcWinFormsPivotGroupPopup` | WinForms | `esegece.sgcPivotGrid.WinForms` | - | `sgcui-dotnet-pivotgrid` |
| `TsgcWinFormsPivotMemberPopup` | WinForms | `esegece.sgcPivotGrid.WinForms` | - | `sgcui-dotnet-pivotgrid` |
| `TsgcWinFormsPivotPopup` | WinForms | `esegece.sgcPivotGrid.WinForms` | - | `sgcui-dotnet-pivotgrid` |
| `TsgcWinFormsPivotPrefilterBuilder` | WinForms | `esegece.sgcPivotGrid.WinForms` | - | `sgcui-dotnet-pivotgrid` |
| `TsgcWinFormsPivotPrefilterForm` | WinForms | `esegece.sgcPivotGrid.WinForms` | - | `sgcui-dotnet-pivotgrid` |
| `TsgcWpfPivotFieldList` | Wpf | `esegece.sgcPivotGrid.Wpf` | `TsgcVCLPivotFieldList`, `TsgcFMXPivotFieldList` | `sgcui-dotnet-pivotgrid` |
| `TsgcWpfPivotGrid` | Wpf | `esegece.sgcPivotGrid.Wpf` | `TsgcVCLPivotGrid`, `TsgcFMXPivotGrid` | `sgcui-dotnet-pivotgrid` |
| `TsgcWpfPivotGroupPopup` | Wpf | `esegece.sgcPivotGrid.Wpf` | - | `sgcui-dotnet-pivotgrid` |
| `TsgcWpfPivotMemberPopup` | Wpf | `esegece.sgcPivotGrid.Wpf` | - | `sgcui-dotnet-pivotgrid` |
| `TsgcWpfPivotPrefilterBuilder` | Wpf | `esegece.sgcPivotGrid.Wpf` | - | `sgcui-dotnet-pivotgrid` |
| `TsgcWpfPivotPrefilterWindow` | Wpf | `esegece.sgcPivotGrid.Wpf` | - | `sgcui-dotnet-pivotgrid` |

## sgcPlanner .NET

| Component | host | assembly | Delphi | skill |
| --- | --- | --- | --- | --- |
| `TsgcAvaloniaGantt` | Avalonia | `esegece.sgcPlanner.Avalonia` | `TsgcVCLGantt`, `TsgcFMXGantt` | `sgcui-dotnet-planner` |
| `TsgcAvaloniaKanban` | Avalonia | `esegece.sgcPlanner.Avalonia` | `TsgcVCLKanban`, `TsgcFMXKanban` | `sgcui-dotnet-planner` |
| `TsgcAvaloniaScheduler` | Avalonia | `esegece.sgcPlanner.Avalonia` | `TsgcVCLScheduler`, `TsgcFMXScheduler` | `sgcui-dotnet-planner` |
| `TsgcPlannerAvaloniaView` | Avalonia | `esegece.sgcPlanner.Avalonia` | - | `sgcui-dotnet-planner` |
| `TsgcPlannerCalDAVSync` | none | `esegece.sgcPlanner.sgcWebSockets` | `TsgcPlannerCalDAVSync` | `sgcui-dotnet-planner` |
| `TsgcPlannerData` | none | `esegece.sgcPlanner` | `TsgcPlannerData` | `sgcui-dotnet-planner` |
| `TsgcPlannerGoogleSync` | none | `esegece.sgcPlanner.sgcWebSockets` | `TsgcPlannerGoogleSync` | `sgcui-dotnet-planner` |
| `TsgcPlannerGraphSync` | none | `esegece.sgcPlanner.sgcWebSockets` | `TsgcPlannerGraphSync` | `sgcui-dotnet-planner` |
| `TsgcPlannerICalSubscription` | none | `esegece.sgcPlanner.sgcWebSockets` | `TsgcPlannerICalSubscription` | `sgcui-dotnet-planner` |
| `TsgcPlannerICalendar` | none | `esegece.sgcPlanner` | `TsgcPlannerICalendar` | `sgcui-dotnet-planner` |
| `TsgcPlannerMSProject` | none | `esegece.sgcPlanner` | `TsgcPlannerMSProject` | `sgcui-dotnet-planner` |
| `TsgcPlannerRenderer` | none | `esegece.sgcPlanner.Rendering` | `TsgcPlannerRenderer` | `sgcui-dotnet-planner` |
| `TsgcPlannerSource_DataSet` | none | `esegece.sgcPlanner` | `TsgcPlannerSource_DataSet` | `sgcui-dotnet-planner` |
| `TsgcPlannerWinFormsView` | WinForms | `esegece.sgcPlanner.WinForms` | - | `sgcui-dotnet-planner` |
| `TsgcPlannerWpfView` | Wpf | `esegece.sgcPlanner.Wpf` | - | `sgcui-dotnet-planner` |
| `TsgcWinFormsGantt` | WinForms | `esegece.sgcPlanner.WinForms` | `TsgcVCLGantt`, `TsgcFMXGantt` | `sgcui-dotnet-planner` |
| `TsgcWinFormsKanban` | WinForms | `esegece.sgcPlanner.WinForms` | `TsgcVCLKanban`, `TsgcFMXKanban` | `sgcui-dotnet-planner` |
| `TsgcWinFormsScheduler` | WinForms | `esegece.sgcPlanner.WinForms` | `TsgcVCLScheduler`, `TsgcFMXScheduler` | `sgcui-dotnet-planner` |
| `TsgcWpfGantt` | Wpf | `esegece.sgcPlanner.Wpf` | `TsgcVCLGantt`, `TsgcFMXGantt` | `sgcui-dotnet-planner` |
| `TsgcWpfKanban` | Wpf | `esegece.sgcPlanner.Wpf` | `TsgcVCLKanban`, `TsgcFMXKanban` | `sgcui-dotnet-planner` |
| `TsgcWpfScheduler` | Wpf | `esegece.sgcPlanner.Wpf` | `TsgcVCLScheduler`, `TsgcFMXScheduler` | `sgcui-dotnet-planner` |

## sgcDiagram .NET

| Component | host | assembly | Delphi | skill |
| --- | --- | --- | --- | --- |
| `TsgcAvaloniaDiagramMinimap` | Avalonia | `esegece.sgcDiagram.Avalonia` | `TsgcVCLDiagramMinimap`, `TsgcFMXDiagramMinimap` | `sgcui-dotnet-diagram` |
| `TsgcAvaloniaDiagramPalette` | Avalonia | `esegece.sgcDiagram.Avalonia` | `TsgcVCLDiagramPalette`, `TsgcFMXDiagramPalette` | `sgcui-dotnet-diagram` |
| `TsgcAvaloniaDiagramView` | Avalonia | `esegece.sgcDiagram.Avalonia` | `TsgcVCLDiagramView`, `TsgcFMXDiagramView` | `sgcui-dotnet-diagram` |
| `TsgcDiagramDataBinding` | none | `esegece.sgcDiagram` | `TsgcDiagramDataBinding` | `sgcui-dotnet-diagram` |
| `TsgcDiagramStatusBinding` | none | `esegece.sgcDiagram` | `TsgcDiagramStatusBinding` | `sgcui-dotnet-diagram` |
| `TsgcDiagramWSStatusSource` | none | `esegece.sgcDiagram.sgcWebSockets` | `TsgcDiagramWSStatusSource` | `sgcui-dotnet-diagram` |
| `TsgcWinFormsDiagramMinimap` | WinForms | `esegece.sgcDiagram.WinForms` | `TsgcVCLDiagramMinimap`, `TsgcFMXDiagramMinimap` | `sgcui-dotnet-diagram` |
| `TsgcWinFormsDiagramPalette` | WinForms | `esegece.sgcDiagram.WinForms` | `TsgcVCLDiagramPalette`, `TsgcFMXDiagramPalette` | `sgcui-dotnet-diagram` |
| `TsgcWinFormsDiagramView` | WinForms | `esegece.sgcDiagram.WinForms` | `TsgcVCLDiagramView`, `TsgcFMXDiagramView` | `sgcui-dotnet-diagram` |
| `TsgcWpfDiagramMinimap` | Wpf | `esegece.sgcDiagram.Wpf` | `TsgcVCLDiagramMinimap`, `TsgcFMXDiagramMinimap` | `sgcui-dotnet-diagram` |
| `TsgcWpfDiagramPalette` | Wpf | `esegece.sgcDiagram.Wpf` | `TsgcVCLDiagramPalette`, `TsgcFMXDiagramPalette` | `sgcui-dotnet-diagram` |
| `TsgcWpfDiagramView` | Wpf | `esegece.sgcDiagram.Wpf` | `TsgcVCLDiagramView`, `TsgcFMXDiagramView` | `sgcui-dotnet-diagram` |

## sgcWizard .NET

| Component | host | assembly | Delphi | skill |
| --- | --- | --- | --- | --- |
| `TsgcAvaloniaStepper` | Avalonia | `esegece.sgcWizard.Avalonia` | `TsgcVCLStepper`, `TsgcFMXStepper` | `sgcui-dotnet-wizard` |
| `TsgcAvaloniaWizard` | Avalonia | `esegece.sgcWizard.Avalonia` | `TsgcVCLWizard`, `TsgcFMXWizard` | `sgcui-dotnet-wizard` |
| `TsgcAvaloniaWizardButtonBar` | Avalonia | `esegece.sgcWizard.Avalonia` | - | `sgcui-dotnet-wizard` |
| `TsgcAvaloniaWizardPage` | Avalonia | `esegece.sgcWizard.Avalonia` | - | `sgcui-dotnet-wizard` |
| `TsgcAvaloniaWizardSummary` | Avalonia | `esegece.sgcWizard.Avalonia` | - | `sgcui-dotnet-wizard` |
| `TsgcAvaloniaWizardSummaryPage` | Avalonia | `esegece.sgcWizard.Avalonia` | - | `sgcui-dotnet-wizard` |
| `TsgcWinFormsStepper` | WinForms | `esegece.sgcWizard.WinForms` | `TsgcVCLStepper`, `TsgcFMXStepper` | `sgcui-dotnet-wizard` |
| `TsgcWinFormsWizard` | WinForms | `esegece.sgcWizard.WinForms` | `TsgcVCLWizard`, `TsgcFMXWizard` | `sgcui-dotnet-wizard` |
| `TsgcWinFormsWizardButtonBar` | WinForms | `esegece.sgcWizard.WinForms` | - | `sgcui-dotnet-wizard` |
| `TsgcWinFormsWizardPage` | WinForms | `esegece.sgcWizard.WinForms` | - | `sgcui-dotnet-wizard` |
| `TsgcWinFormsWizardSummary` | WinForms | `esegece.sgcWizard.WinForms` | - | `sgcui-dotnet-wizard` |
| `TsgcWinFormsWizardSummaryPage` | WinForms | `esegece.sgcWizard.WinForms` | - | `sgcui-dotnet-wizard` |
| `TsgcWpfStepper` | Wpf | `esegece.sgcWizard.Wpf` | `TsgcVCLStepper`, `TsgcFMXStepper` | `sgcui-dotnet-wizard` |
| `TsgcWpfWizard` | Wpf | `esegece.sgcWizard.Wpf` | `TsgcVCLWizard`, `TsgcFMXWizard` | `sgcui-dotnet-wizard` |
| `TsgcWpfWizardButtonBar` | Wpf | `esegece.sgcWizard.Wpf` | - | `sgcui-dotnet-wizard` |
| `TsgcWpfWizardPage` | Wpf | `esegece.sgcWizard.Wpf` | - | `sgcui-dotnet-wizard` |
| `TsgcWpfWizardSummary` | Wpf | `esegece.sgcWizard.Wpf` | - | `sgcui-dotnet-wizard` |
| `TsgcWpfWizardSummaryPage` | Wpf | `esegece.sgcWizard.Wpf` | - | `sgcui-dotnet-wizard` |

## sgcMaps .NET

| Component | host | assembly | Delphi | skill |
| --- | --- | --- | --- | --- |
| `Directions` | none | `esegece.sgcMaps` | `TsgcMapDirections` | `sgcui-dotnet-maps` |
| `Elevation` | none | `esegece.sgcMaps` | `TsgcMapElevation` | `sgcui-dotnet-maps` |
| `GeoIndexBuilder` | none | `esegece.sgcMaps.Offline` | `TsgcMapGeoIndexBuilder` | `sgcui-dotnet-maps` |
| `Geocoder` | none | `esegece.sgcMaps` | `TsgcMapGeocoder` | `sgcui-dotnet-maps` |
| `MapTimeZone` | none | `esegece.sgcMaps` | `TsgcMapTimeZone` | `sgcui-dotnet-maps` |
| `OfflineGeocoder` | none | `esegece.sgcMaps.Offline` | `TsgcMapOfflineGeocoder` | `sgcui-dotnet-maps` |
| `OfflineRouter` | none | `esegece.sgcMaps.Offline` | `TsgcMapOfflineRouter` | `sgcui-dotnet-maps` |
| `Places` | none | `esegece.sgcMaps` | `TsgcMapPlaces` | `sgcui-dotnet-maps` |
| `RouteCalculator` | none | `esegece.sgcMaps` | `TsgcMapRouteCalculator` | `sgcui-dotnet-maps` |
| `SgcMapControl` | WinForms | `esegece.sgcMaps.WinForms` | `TsgcVCLMap` | `sgcui-dotnet-maps` |
| `TsgcAvaloniaMap` | Avalonia | `esegece.sgcMaps.Avalonia` | `TsgcVCLMap`, `TsgcFMXMap` | `sgcui-dotnet-maps` |
| `TsgcWpfMap` | Wpf | `esegece.sgcMaps.Wpf` | `TsgcVCLMap`, `TsgcFMXMap` | `sgcui-dotnet-maps` |

## sgcPDF .NET

| Component | host | assembly | Delphi | skill |
| --- | --- | --- | --- | --- |
| `TsgcAvaloniaPDFBarcodeControl` | Avalonia | `esegece.sgcPDF.Avalonia` | - | `sgcui-dotnet-pdf` |
| `TsgcAvaloniaPDFImageEditor` | Avalonia | `esegece.sgcPDF.Avalonia` | `TsgcPDFImageEditorFMX` | `sgcui-dotnet-pdf` |
| `TsgcAvaloniaPDFOutlineView` | Avalonia | `esegece.sgcPDF.Avalonia` | `TsgcPDFOutlineViewFMX` | `sgcui-dotnet-pdf` |
| `TsgcAvaloniaPDFSignaturePad` | Avalonia | `esegece.sgcPDF.Avalonia` | `TsgcPDFSignaturePadFMX` | `sgcui-dotnet-pdf` |
| `TsgcAvaloniaPDFThumbnailView` | Avalonia | `esegece.sgcPDF.Avalonia` | `TsgcPDFThumbnailViewFMX` | `sgcui-dotnet-pdf` |
| `TsgcAvaloniaPDFViewer` | Avalonia | `esegece.sgcPDF.Avalonia` | `TsgcPDFViewerFMX` | `sgcui-dotnet-pdf` |
| `TsgcPDFBarcodeControl` | WinForms | `esegece.sgcPDF.WinForms` | `TsgcPDFBarcodeControl`, `TsgcPDFBarcodeFMX` | `sgcui-dotnet-pdf` |
| `TsgcPDFCommentsView` | WinForms | `esegece.sgcPDF.WinForms` | `TsgcPDFCommentsView`, `TsgcPDFCommentsViewFMX` | `sgcui-dotnet-pdf` |
| `TsgcPDFDocument` | none | `esegece.sgcPDF` | `TsgcPDFDocument` | `sgcui-dotnet-pdf` |
| `TsgcPDFEditor` | none | `esegece.sgcPDF` | `TsgcPDFEditor` | `sgcui-dotnet-pdf` |
| `TsgcPDFExporter` | WinForms | `esegece.sgcPDF.WinForms` | `TsgcPDFExporter` | `sgcui-dotnet-pdf` |
| `TsgcPDFHTMLRenderer` | none | `esegece.sgcPDF` | `TsgcPDFHTMLRenderer` | `sgcui-dotnet-pdf` |
| `TsgcPDFImageEditor` | WinForms | `esegece.sgcPDF.WinForms` | `TsgcPDFImageEditor` | `sgcui-dotnet-pdf` |
| `TsgcPDFImageExtractor` | none | `esegece.sgcPDF` | `TsgcPDFImageExtractor` | `sgcui-dotnet-pdf` |
| `TsgcPDFOptimizer` | none | `esegece.sgcPDF` | `TsgcPDFOptimizer` | `sgcui-dotnet-pdf` |
| `TsgcPDFOutlineView` | WinForms | `esegece.sgcPDF.WinForms` | `TsgcPDFOutlineView` | `sgcui-dotnet-pdf` |
| `TsgcPDFRedactor` | none | `esegece.sgcPDF` | `TsgcPDFRedactor` | `sgcui-dotnet-pdf` |
| `TsgcPDFSignatureHandler` | none | `esegece.sgcPDF` | `TsgcPDFSignatureHandler` | `sgcui-dotnet-pdf` |
| `TsgcPDFSignaturePad` | WinForms | `esegece.sgcPDF.WinForms` | `TsgcPDFSignaturePad` | `sgcui-dotnet-pdf` |
| `TsgcPDFSignatureVerifier` | none | `esegece.sgcPDF` | `TsgcPDFSignatureVerifier` | `sgcui-dotnet-pdf` |
| `TsgcPDFTextExtractor` | none | `esegece.sgcPDF` | `TsgcPDFTextExtractor` | `sgcui-dotnet-pdf` |
| `TsgcPDFTextOutliner` | none | `esegece.sgcPDF` | `TsgcPDFTextOutliner` | `sgcui-dotnet-pdf` |
| `TsgcPDFThumbnailView` | WinForms | `esegece.sgcPDF.WinForms` | `TsgcPDFThumbnailView` | `sgcui-dotnet-pdf` |
| `TsgcPDFViewer` | WinForms | `esegece.sgcPDF.WinForms` | `TsgcPDFViewer` | `sgcui-dotnet-pdf` |
| `TsgcPDFViewerControl` | WinForms | `esegece.sgcPDF.WinForms` | `TsgcPDFViewerControl` | `sgcui-dotnet-pdf` |
| `TsgcWpfPDFBarcodeControl` | Wpf | `esegece.sgcPDF.Wpf` | - | `sgcui-dotnet-pdf` |
| `TsgcWpfPDFImageEditor` | Wpf | `esegece.sgcPDF.Wpf` | `TsgcPDFImageEditorFMX` | `sgcui-dotnet-pdf` |
| `TsgcWpfPDFOutlineView` | Wpf | `esegece.sgcPDF.Wpf` | `TsgcPDFOutlineViewFMX` | `sgcui-dotnet-pdf` |
| `TsgcWpfPDFSignaturePad` | Wpf | `esegece.sgcPDF.Wpf` | `TsgcPDFSignaturePadFMX` | `sgcui-dotnet-pdf` |
| `TsgcWpfPDFThumbnailView` | Wpf | `esegece.sgcPDF.Wpf` | `TsgcPDFThumbnailViewFMX` | `sgcui-dotnet-pdf` |
| `TsgcWpfPDFViewer` | Wpf | `esegece.sgcPDF.Wpf` | `TsgcPDFViewerFMX` | `sgcui-dotnet-pdf` |

## sgcReports .NET

| Component | host | assembly | Delphi | skill |
| --- | --- | --- | --- | --- |
| `TsgcAvaloniaReportDesignSurface` | Avalonia | `esegece.sgcReports.Avalonia` | - | `sgcui-dotnet-reports` |
| `TsgcAvaloniaReportDesigner` | Avalonia | `esegece.sgcReports.Avalonia` | `TsgcVCLReportDesigner`, `TsgcFMXReportDesigner` | `sgcui-dotnet-reports` |
| `TsgcAvaloniaReportDesignerWindow` | Avalonia | `esegece.sgcReports.Avalonia` | - | `sgcui-dotnet-reports` |
| `TsgcAvaloniaReportHighlightsEditor` | Avalonia | `esegece.sgcReports.Avalonia` | - | `sgcui-dotnet-reports` |
| `TsgcAvaloniaReportParametersDialog` | Avalonia | `esegece.sgcReports.Avalonia` | - | `sgcui-dotnet-reports` |
| `TsgcAvaloniaReportParametersEditor` | Avalonia | `esegece.sgcReports.Avalonia` | - | `sgcui-dotnet-reports` |
| `TsgcAvaloniaReportPreview` | Avalonia | `esegece.sgcReports.Avalonia` | `TsgcReportPreviewVCL`, `TsgcReportPreviewFMX` | `sgcui-dotnet-reports` |
| `TsgcAvaloniaReportScriptEditor` | Avalonia | `esegece.sgcReports.Avalonia` | - | `sgcui-dotnet-reports` |
| `TsgcAvaloniaReportTableEditor` | Avalonia | `esegece.sgcReports.Avalonia` | - | `sgcui-dotnet-reports` |
| `TsgcReport` | none | `esegece.sgcReports` | `TsgcReport` | `sgcui-dotnet-reports` |
| `TsgcReportCSVExport` | none | `esegece.sgcReports` | `TsgcReportCSVExport` | `sgcui-dotnet-reports` |
| `TsgcReportDataTableSource` | none | `esegece.sgcReports` | `TsgcReportDataSetSource` | `sgcui-dotnet-reports` |
| `TsgcReportEngine` | none | `esegece.sgcReports` | `TsgcReportEngine` | `sgcui-dotnet-reports` |
| `TsgcReportEventSource` | none | `esegece.sgcReports` | `TsgcReportEventSource` | `sgcui-dotnet-reports` |
| `TsgcReportHTMLDesigner` | none | `esegece.sgcReports.HTML` | `TsgcReportHTMLDesigner` | `sgcui-dotnet-reports` |
| `TsgcReportHTMLViewer` | none | `esegece.sgcReports.HTML` | `TsgcReportHTMLViewer` | `sgcui-dotnet-reports` |
| `TsgcReportHTTPEndpoint` | none | `esegece.sgcReports.HTML` | `TsgcReportHTTPEndpoint` | `sgcui-dotnet-reports` |
| `TsgcReportImageExport` | none | `esegece.sgcReports` | `TsgcReportImageExport` | `sgcui-dotnet-reports` |
| `TsgcReportJSONSource` | none | `esegece.sgcReports` | `TsgcReportJSONSource` | `sgcui-dotnet-reports` |
| `TsgcReportODSExport` | none | `esegece.sgcReports` | `TsgcReportODSExport` | `sgcui-dotnet-reports` |
| `TsgcReportODTExport` | none | `esegece.sgcReports` | `TsgcReportODTExport` | `sgcui-dotnet-reports` |
| `TsgcReportPDFExport` | none | `esegece.sgcReports` | `TsgcReportPDFExport` | `sgcui-dotnet-reports` |
| `TsgcReportPreviewVCL` | WinForms | `esegece.sgcReports.WinForms` | `TsgcReportPreviewVCL` | `sgcui-dotnet-reports` |
| `TsgcReportRTFExport` | none | `esegece.sgcReports` | `TsgcReportRTFExport` | `sgcui-dotnet-reports` |
| `TsgcReportSVGExport` | none | `esegece.sgcReports` | `TsgcReportSVGExport` | `sgcui-dotnet-reports` |
| `TsgcReportTextExport` | none | `esegece.sgcReports` | `TsgcReportTextExport` | `sgcui-dotnet-reports` |
| `TsgcReportXLSXExport` | none | `esegece.sgcReports` | `TsgcReportXLSXExport` | `sgcui-dotnet-reports` |
| `TsgcWinFormsReportDesignSurface` | WinForms | `esegece.sgcReports.WinForms` | - | `sgcui-dotnet-reports` |
| `TsgcWinFormsReportDesigner` | WinForms | `esegece.sgcReports.WinForms` | `TsgcVCLReportDesigner`, `TsgcFMXReportDesigner` | `sgcui-dotnet-reports` |
| `TsgcWinFormsReportDesignerForm` | WinForms | `esegece.sgcReports.WinForms` | - | `sgcui-dotnet-reports` |
| `TsgcWinFormsReportHighlightsEditor` | WinForms | `esegece.sgcReports.WinForms` | - | `sgcui-dotnet-reports` |
| `TsgcWinFormsReportParametersDialog` | WinForms | `esegece.sgcReports.WinForms` | - | `sgcui-dotnet-reports` |
| `TsgcWinFormsReportParametersEditor` | WinForms | `esegece.sgcReports.WinForms` | - | `sgcui-dotnet-reports` |
| `TsgcWinFormsReportScriptEditor` | WinForms | `esegece.sgcReports.WinForms` | - | `sgcui-dotnet-reports` |
| `TsgcWinFormsReportTableEditor` | WinForms | `esegece.sgcReports.WinForms` | - | `sgcui-dotnet-reports` |
| `TsgcWpfReportDesignSurface` | Wpf | `esegece.sgcReports.Wpf` | - | `sgcui-dotnet-reports` |
| `TsgcWpfReportDesigner` | Wpf | `esegece.sgcReports.Wpf` | `TsgcVCLReportDesigner`, `TsgcFMXReportDesigner` | `sgcui-dotnet-reports` |
| `TsgcWpfReportDesignerWindow` | Wpf | `esegece.sgcReports.Wpf` | - | `sgcui-dotnet-reports` |
| `TsgcWpfReportHighlightsEditor` | Wpf | `esegece.sgcReports.Wpf` | - | `sgcui-dotnet-reports` |
| `TsgcWpfReportParametersDialog` | Wpf | `esegece.sgcReports.Wpf` | - | `sgcui-dotnet-reports` |
| `TsgcWpfReportParametersEditor` | Wpf | `esegece.sgcReports.Wpf` | - | `sgcui-dotnet-reports` |
| `TsgcWpfReportPreview` | Wpf | `esegece.sgcReports.Wpf` | `TsgcReportPreviewVCL`, `TsgcReportPreviewFMX` | `sgcui-dotnet-reports` |
| `TsgcWpfReportScriptEditor` | Wpf | `esegece.sgcReports.Wpf` | - | `sgcui-dotnet-reports` |
| `TsgcWpfReportTableEditor` | Wpf | `esegece.sgcReports.Wpf` | - | `sgcui-dotnet-reports` |

## sgcRichEdit .NET

| Component | host | assembly | Delphi | skill |
| --- | --- | --- | --- | --- |
| `TsgcAvaloniaCodeEdit` | Avalonia | `esegece.sgcRichEdit.Avalonia` | `TsgcVCLCodeEdit`, `TsgcFMXCodeEdit` | `sgcui-dotnet-richedit` |
| `TsgcAvaloniaCodeFindBar` | Avalonia | `esegece.sgcRichEdit.Avalonia` | - | `sgcui-dotnet-richedit` |
| `TsgcAvaloniaRichEdit` | Avalonia | `esegece.sgcRichEdit.Avalonia` | `TsgcVCLRichEdit`, `TsgcFMXRichEdit` | `sgcui-dotnet-richedit` |
| `TsgcWinFormsCodeEdit` | WinForms | `esegece.sgcRichEdit.WinForms` | `TsgcVCLCodeEdit`, `TsgcFMXCodeEdit` | `sgcui-dotnet-richedit` |
| `TsgcWinFormsCodeFindBar` | WinForms | `esegece.sgcRichEdit.WinForms` | - | `sgcui-dotnet-richedit` |
| `TsgcWinFormsRichEdit` | WinForms | `esegece.sgcRichEdit.WinForms` | `TsgcVCLRichEdit`, `TsgcFMXRichEdit` | `sgcui-dotnet-richedit` |
| `TsgcWpfCodeEdit` | Wpf | `esegece.sgcRichEdit.Wpf` | `TsgcVCLCodeEdit`, `TsgcFMXCodeEdit` | `sgcui-dotnet-richedit` |
| `TsgcWpfCodeFindBar` | Wpf | `esegece.sgcRichEdit.Wpf` | - | `sgcui-dotnet-richedit` |
| `TsgcWpfRichEdit` | Wpf | `esegece.sgcRichEdit.Wpf` | `TsgcVCLRichEdit`, `TsgcFMXRichEdit` | `sgcui-dotnet-richedit` |

