# Version history

```
*******************************************************

 sgcUI

*******************************************************

 [*] : Bug
 [+] : New
 [-] : Deleted
 [/] : Breaking changes

Versions
--------

2026.11.0: 2026 November

 [+] : sgcUICore: new validation framework for WinForms, WPF and Avalonia that also shows INotifyDataErrorInfo and IDataErrorInfo errors.
 [+] : sgcUICore: new command source interface IsgcUICommandSource and TsgcUICommandInfo, implemented by the navigation bar and the ribbon.
 [+] : sgcUICore: application wide default font for all sgcUI controls (sgcUIFont.SetDefaultFontName, SetDefaultFontFiles, ResetDefaultFont).
 [+] : sgcUICore: variable TrueType fonts (fvar, avar, gvar, HVAR), so the default font can be an instance of a variable font such as Segoe UI Variable.
 [+] : sgcUICore: PDF export embeds variable font instances as static fonts, so the regular and bold instances of Segoe UI Variable look in the PDF as on screen.
 [*] : sgcUICore: text shaping is now thread safe when several UI threads lay out text at the same time.
 [*] : sgcUICore: the WPF UI Automation TextChanged events now reach screen readers when only Text pattern listeners are registered.
 [*] : sgcUICore: characters missing from the UI font (arrows, symbols, sub and superscript digits) are drawn with a fallback font instead of an empty box.
 [+] : sgcUICore: theme presets. A theme now also defines corner radius and border width, and the new Fluent preset gives every sgcUI control the Windows 11 look in light and dark with sgcUIApplication.ThemePreset = "Fluent". Classic stays the default, so existing applications look the same. You can register your own preset (sgcUIApplication.RegisterThemePreset).
 [+] : sgcUICore: the Fluent preset uses the Windows accent colour, now also on WinForms, where it updates live when the user changes it. An accent colour set by the application still wins.
 [+] : sgcUICore: dark title bar and Windows 11 rounded corners on WinForms forms, set by sgcUIApplyThemeToForm while Fluent or the system follow is active, or directly with sgcUIApplyWindowFrame.
 [+] : sgcUI: the editor frames, dashboard tiles, Kanban cards and grid chips take their corner radius from the active theme preset.
 [+] : sgcUI: new Theme Gallery demo for WinForms, WPF and Avalonia that compares the Classic and Fluent presets in light, dark and high contrast and can save screenshots of every combination.
 [*] : sgcPlanner, sgcRichEdit: the WinForms views showed a light Windows border in dark themes. The border now uses the theme colour.
 [*] : sgcGrid, sgcNavigation, sgcPivotGrid: the filter popup, column chooser, command palette and pivot member popup now draw their border in the theme colour on WinForms, WPF and Avalonia.
 [*] : sgcNavigation: the Breadcrumb EditReadOnly property broke the Community edition build.
 [*] : sgcUI: the translation packs were not embedded in the .NET assemblies when the build machine lacked the external translations folder, so SetLanguage kept the English texts. The packs now live in the .NET source tree, and a missing English pack stops the build.
 [+] : sgcUI: every product now takes its corner radii, frame widths and hover, pressed, selected and disabled colours from the theme preset, so the Fluent preset gives the whole suite the Windows 11 look. Classic keeps the built-in look of every product.
 [+] : sgcUICore: under a preset other than Classic the controls take the colours of the WPF Fluent theme (.NET 9 and later) and of the Avalonia FluentTheme while they follow the host.
 [+] : sgcUICore: the Fluent preset uses Segoe UI Variable Text (then Segoe UI, then the built-in Roboto). An application default font always wins.
 [+] : sgcUICore: open WinForms forms follow theme, preset and follow changes live with their dark title bar and corners; new sgcUIApplyWindowFrame for WPF and Avalonia windows.
 [+] : sgcPDF: new UseUITheme property on the WinForms, WPF and Avalonia PDF viewers; with the sgcUICore PDF bridge the page background, panes and annotation popup follow the sgcUI theme.
 [+] : sgcMaps: new Theme property on the WinForms, WPF and Avalonia maps; zoom buttons, compass, layer switcher, scale bar, attribution and popups follow the theme.
 [+] : sgcUI: the Theme Gallery demo for WinForms, WPF and Avalonia has new Document, Map and Controls pages and a host follow option.
 [*] : sgcNavigation, sgcToolbar: the breadcrumb path editor and the ribbon edit showed a native Windows border; they now draw the theme frame, also on hover and focus.
 [*] : sgcPlanner, sgcDiagram: views and the diagram minimap kept their old colours after the preset or accent colour changed at runtime.
 [*] : sgcUICore: a theme, preset or accent change threw when a WPF control had been created on a UI thread that has ended.
 [*] : sgcPDF: a page whose rendering was cancelled by the progress handler was rendered again in a loop on the UI thread.

 [+] : sgcUI localization: all products now take their end-user text from embedded language packs for 12 languages. New sgcUILang.SetLanguage (a locale or "auto" from CurrentUICulture), LoadFile, SaveTemplate and the OnTranslate hook.

 [+] : sgcCharts: new Bubble, BoxPlot, Waterfall and RangeArea series.
 [+] : sgcCharts: new Smooth property on Line, Area and RangeArea series (monotone spline, no overshoot).
 [+] : sgcCharts: new error bars (fixed, percent, standard deviation or custom) on Line, Area, Scatter, Bar and RangeArea series.
 [+] : sgcCharts: new annotations (text, lines, rectangle, band and callout anchored to a data point).
 [+] : sgcCharts: new ISA-101 theme preset (ApplyISA101Theme) with alarm colors for priorities 1 to 4.
 [+] : sgcCharts: new runtime chart editor (ShowEditor) to edit titles, legend, axes and series at run time.
 [+] : sgcCharts: new Live and ExtraFields properties on the DataSet data source, so the chart follows the DataTable, and new ExtraMembers on the Items data source.
 [+] : sgcCharts: new TsgcChartTableLink that binds a chart to a pivot or grid result table, one series per value column.
 [+] : sgcCharts: new chart designer for TsgcChartTableLink (Registered): a Data page in the WinForms, WPF and Avalonia chart editors (ShowDesigner, ShowDesignerAsync) for the chart type, series by columns or rows, top N, pie series, data labels, grand totals and combo series.
 [+] : sgcCharts: TsgcChartTableLink adds 100% stacked bars, pies and donuts, series by rows, top N categories, combo charts with a secondary axis and data labels (Registered).

 [+] : sgcDashboard: new shared data layer, TsgcDashboardDataSource and TsgcDashboardDataView (group by, value columns and aggregate), bound to tiles through the DataSource property.
 [+] : sgcDashboard: new built-in tiles for sgcCharts, sgcGauges, sgcGrid, sgcPivotGrid and sgcMaps on WinForms, WPF and Avalonia.
 [+] : sgcDashboard: new cross-filtering between tiles, a filter bar with removable chips, ClearFilters and OnFilterChanged (Registered edition).
 [+] : sgcDashboard: new responsive breakpoints (Breakpoints property, CompactCell and MediumCell on tiles, OnBreakpointChanged).
 [+] : sgcDashboard: new layout JSON version 2 with breakpoint cells and tile settings; version 1 layouts still load.
 [+] : sgcDashboard: new runtime designer (EditMode, undo and redo) to add, move, resize, configure and remove tiles at run time (Registered edition).
 [+] : sgcDashboard: Ask your dashboard now answers about chart, gauge, map and data tiles.

 [+] : sgcDiagram: new stencil libraries (flowchart, BPMN 2.0, UML, network and P&ID) with a stencil shape, stencil connector styles, new arrowheads and the DashDot dash.
 [+] : sgcDiagram: new swimlanes (pool and lane containers).
 [+] : sgcDiagram: new align, distribute, same size, z-order and flip commands, rulers with guides and a minimap.
 [+] : sgcDiagram: new mind map layout (TsgcDiagramMindMap) with Collapse and Expand.
 [+] : sgcDiagram: new import of draw.io, Visio (vsdx) and GraphML files as one undo step (Registered edition).
 [+] : sgcDiagram: new live status binding (TsgcDiagramStatusBinding) with rules for fill, stroke, badge, blink and icon, and the package esegece.sgcDiagram.sgcWebSockets with TsgcDiagramWSStatusSource (Registered edition).
 [+] : sgcDiagram: new palette Libraries, SearchText and VisibleItemCount properties. The WinForms palette SearchBox is now public.
 [+] : sgcDiagram: faster connector routing while dragging, with a persistent obstacle grid and idle routing after the drop.
 [*] : sgcDiagram: ZoomToFit now keeps the captions inside the visible area.
 [*] : sgcDiagram: setting LineStyle on a connector now applies the dash and the arrowheads of the style.
 [*] : sgcDiagram: connectors are hidden together with their hidden nodes.
 [*] : sgcDiagram: the stencil libraries are part of the .NET source tree, so the sources and the source zip build without the Delphi tree.

 [+] : sgcEditors: new button edit, search edit, masked edit, currency edit, multi-column lookup edit and memo, on WinForms, WPF and Avalonia.
 [+] : sgcEditors: WinForms editors bind to a DataSource with DataMember and DataField (Registered edition), and the lookup edit binds its list with ItemsSource on every host.
 [+] : sgcEditors: new check group for WinForms, WPF and Avalonia, a set of check boxes in columns whose checked items are read and written as one Value, with data binding.
 [+] : sgcEditors: new radio group for WinForms, WPF and Avalonia, a set of radio buttons in columns with one selected item read and written as ItemIndex or Value, with data binding and smart paste.
 [+] : sgcEditors: check group items can show a colour swatch (Color) and an icon (ImageIndex with the new Images property), and All and None links in the header (ShowCheckAll).
 [+] : sgcEditors: the WinForms, WPF and Avalonia editors, picker lists and memos follow the application default font (sgcUIFont), and a runtime change or a reset is picked up at once.
 [*] : sgcEditors: fixed the Left and Right keys of the WinForms, WPF and Avalonia check groups in right to left mode, which moved the focus as in left to right mode.

 [+] : sgcGrid: new Excel mode (ExcelMode property): cell range selection, a fill handle that continues series and shifts formulas, and light formulas (SUM, AVERAGE, MIN, MAX, COUNT, IF, ROUND, ABS).
 [+] : sgcGrid: new XLSX import with LoadFromXLSX and TsgcGridXLSXReader.
 [+] : sgcGrid: new tag cells (CellKind gcdTags): a text such as "Urgent, Pending review" is shown as one colored chip per tag, with automatic colors that follow the theme or your own color per tag (TagColors, OnGetTagStyle), a "+N" chip with the full list as a hint when the tags do not fit, and a filter popup that lists each tag.
 [+] : sgcGrid: new OnCustomDrawCell event to draw any cell yourself, keeping or skipping the default content, also when printing or exporting to PDF.
 [+] : sgcGrid: check columns on stored values: TrueValue and FalseValue show text or integer values such as "S"/"N" or 1/0 as check boxes that toggle and write the stored value, and TsgcGridSource_DataSet.BooleanFields does it for DataTable columns.
 [+] : sgcGrid: new link cells (CellKind gcdLink) with a hand cursor and the OnLinkClick event.
 [+] : sgcGrid: new HeaderLines, RowLines and column WordWrap properties to show captions and cell text on more than one line.
 [+] : sgcGrid: new OnGetCellFont event; format rules can use italic, underline and strikeout and show an icon or an icon set (AddIconSet).
 [+] : sgcGrid: new date period filters (Today, Yesterday, This week, This month, This year, In the last N days and more) with FirstDayOfWeek.
 [+] : sgcGrid: new AutoSaveLayout restores the user layout when the grid is shown and saves it when it is closed, with OnLoadLayout, OnSaveLayout, SaveLayoutNow and ResetLayout.
 [+] : sgcGrid: new AutoFitColumns to fill the width of the grid, column MaxWidth and BestFitSampleRows.
 [+] : sgcGrid: new memo (gedMemo) and lookup (gedLookup) cell editors with the OnGetLookupItems event.
 [+] : sgcGrid: image columns show images stored as bytes (BMP, JPEG, GIF, PNG), with the OnGetCellImage event, a larger preview as the tooltip (ImagePreview) and the public sgcGridValueToImage decoder.
 [+] : sgcGrid: new hints for cells and headers with truncated text (ShowTruncatedHints) and the OnGetCellHint event.
 [+] : sgcGrid: new row header (RowHeader) with a record indicator, row numbers and selection check boxes, the OnGetRowIndicator event and InvertSelection.
 [+] : sgcGrid: new header images and header buttons per column (HeaderImageIndex, HeaderButton, OnHeaderButtonClick) and the OnHeaderClick event.
 [+] : sgcGrid: selected rows can be dragged inside the application or to Excel, Outlook or Word as text, CSV and an HTML table (RowDragMode, OnStartRowDrag).
 [+] : sgcGrid: the header menu offers a Summary submenu, Reset layout and selection commands (HeaderMenuCommands), and the footer can sum only the selected rows (SummaryScope).
 [+] : sgcGrid: TsgcGridSource_DataSet.ApplyFilter makes the DataTable view follow the grid filter, and OnApplySort gives the grid sort as a sort string.
 [+] : sgcGrid: new OnRenderError, OnViewChange, SelectionColor and SelectionTextColor, and ShowInChooser to hide a column from the column chooser.
 [+] : sgcGrid: master detail works without a key column (an empty MasterKeyField uses the row key of the master).
 [+] : sgcGrid: screen readers can open link cells and toggle check columns (UI Automation Hyperlink and Toggle patterns).
 [+] : sgcGrid: new OnGetDetailCellStyle and OnGetDetailCellFont events to style the cells of the detail band row by row, and link cells (gcdLink) in the detail band show the hand cursor.
 [+] : sgcGrid: new server mode for WinForms, WPF and Avalonia (Registered): the grid pages, sorts, filters, finds, sums and groups rows through a server provider, with a block cache, prefetch and placeholder rows while data loads. New TsgcGridServerProvider_Queryable (any IQueryable such as Entity Framework, one query at a time), TsgcGridServerProvider_AdoNet (any ADO.NET driver, SQL for 8 dialects identical to Delphi) and TsgcGridServerProvider_Callback (async handlers).
 [+] : sgcGrid: server mode grouping: groups load level by level from the provider with counts and summaries, the children of a group load when it is expanded (MaxGroups limit), loading groups show a busy indicator, and FindNext and ScrollToRow open the collapsed groups that hold the row. In server mode the Excel filter popup lists the values without counts.
 [+] : sgcGrid: new card view (ViewStyle, CardOptions) on the WinForms, WPF and Avalonia grids, with keyboard and mouse navigation, in place editing, printing, saved layouts and UI Automation (Registered).
 [+] : sgcGrid: Excel mode cell formatting (font styles, size, colors, fill, alignment, word wrap, number format and borders) with FormatSelection and Ctrl+B, Ctrl+I, Ctrl+U and Ctrl+5; format changes are undoable and the fill handle copies them (Registered).
 [+] : sgcGrid: Excel mode workbooks with several sheets (TsgcGridWorkbook, a ShowSheetTabs tab strip, the sheet API and events) and formulas that reference other sheets such as Sheet2!A1 (Registered).
 [+] : sgcGrid: XLSX export now writes cell formats, formulas with their cached values and every sheet, and XLSX import reads cell styles and every worksheet (LoadWorkbookFromStream) (Registered).
 [+] : sgcGrid: new column formulas (TsgcGridColumn.Formula) computed in memory, in virtual mode or with a data source (read only), and formulas returned by OnGetValue now evaluate in virtual mode (Registered).
 [+] : sgcGrid: new demos ServerModeAndCards, ServerModeAndCardsWpf, ServerModeAndCardsAvalonia, Spreadsheet, SpreadsheetWpf and SpreadsheetAvalonia, each with a --test self test.
 [*] : sgcGrid: a cell holding a byte array now detects a changed value when the row is updated (before, every byte array compared as equal).
 [*] : sgcGrid: a double click on the header resize zone, the header or the empty area of the WinForms grid no longer raises OnCellDblClick, or opens the editor, for the cell clicked before.

 [+] : sgcMaps: new TsgcWpfMap and TsgcAvaloniaMap controls, with layers and markers declared in XAML and markers bound with ItemsSource.
 [+] : sgcMaps: new WMS and WMTS tile sources.
 [+] : sgcMaps: new PMTiles tile source for local files and HTTP range requests (Registered edition).
 [+] : sgcMaps: new shapefile import and WKT read and write.
 [*] : sgcMaps: the bundled SQLite native library is updated to SQLitePCLRaw 2.1.14, which fixes GHSA-2m69-gcr7-jv3q.

 [+] : sgcNavigation: new tree mode (Depth property) with Filter, fuzzy search, ShowSearch, ExpandAll and CollapseAll.
 [+] : sgcNavigation: new tabs with close, pin, modified marker, reorder, tear-off, new and list buttons (reorder, pin and tear-off in the Registered edition).
 [+] : sgcNavigation: new breadcrumb with overflow menu, child lists and path edit mode (edit mode in the Registered edition).
 [+] : sgcNavigation: new command palette with fuzzy search, recent commands and command sources (Registered edition).
 [+] : sgcNavigation: new docking manager for WinForms, WPF and Avalonia, TsgcWinFormsDockManager, TsgcWpfDockManager and TsgcAvaloniaDockManager (Registered): docked tool panels and tabbed documents, drag and drop with drop guides, splitters, auto hide flyouts, floating windows, dock keys, panel menus and UI Automation; layouts are saved as JSON identical to Delphi (SaveLayout, LoadLayout, OnRestorePanel).
 [+] : sgcNavigation: new DockingShell, DockingShellWpf and DockingShellAvalonia demos.
 [+] : sgcNavigation: footer section in the navigation bar: items with Placement = nipFooter are pinned at the bottom of the bar, after a divider.
 [+] : sgcNavigation: menu button at the top of the navigation bar (ShowMenuButton) that collapses and expands the sidebar.

 [+] : sgcPDF: the viewers now show a localized page placeholder ("Page {0}") while a page renders.
 [+] : sgcPDF: damaged cross reference tables are rebuilt, so broken files load and report Repaired.
 [+] : sgcPDF: new OnPaintPage and OnPageMouseDown events in the WinForms, WPF and Avalonia viewers, to place items such as signature stamps on the pages (drag, move and read back their PDF position).
 [*] : sgcPDF: TrueType font subsets now keep the hinting tables (cvt, fpgm, prep, gasp), fixing blurry small text in viewers like PDF.js.
 [*] : sgcPDF: CMYK colors now use the SWOP approximation (selectable, with a custom hook), matching the Delphi renderer.
 [*] : sgcPDF: form XObjects are clipped to their BBox and pages render and clip to the CropBox (new PageBox property), matching the Delphi renderer.
 [*] : sgcPDF: the System.Security.Cryptography.Pkcs dependency is updated to 8.0.2, which fixes CVE-2026-84008 and CVE-2026-70162.
 [*] : sgcPDF: fixed the text search in the WinForms viewer returning a wrong highlight position for some matches on pages with more than 255 characters of text.

 [+] : sgcPivotGrid: new XLSX export (SaveToXLSX on the engine and the grids, TsgcPivotXLSXWriter) with merged headers, outline, frozen header, number formats and right to left sheets.
 [+] : sgcPivotGrid: new calculated items (Field.CalculatedItems), formulas over sibling items such as "East+West"; totals stay based on source rows.
 [+] : sgcPivotGrid: new async calculation (AsyncCalculation, RecalculateAsync, CancelCalculation, WaitForCalculation, Calculating) that keeps the UI responsive.
 [+] : sgcPivotGrid: new pivot charts (Registered): TsgcPivotChartTable for TsgcChartTableLink, field buttons above the chart through the field list bar layout (Layout = pvlBar) on WinForms, WPF and Avalonia, and chart settings saved in the pivot layout JSON, byte compatible with Delphi.
 [+] : sgcPivotGrid: new PivotChart, PivotChartWpf and PivotChartAvalonia demos.

 [+] : sgcPlanner: scheduler tiles show an icon (images, ImageIndex), titles over several lines (TitleLines), a footer line, flag borders per item or status, holiday names and continuation marks, and DrawItem / AfterDrawItem events for custom drawing.

 [+] : sgcReports: new report designer controls for WinForms, WPF (esegece.sgcReports.Wpf) and Avalonia (esegece.sgcReports.Avalonia), with toolbox, outline, inspector, rulers, guides, snapping, undo and redo, keyboard editing and screen reader support.
 [+] : sgcReports: new engine DataSources and DataSourceCount, RefreshDataSources on the designers, and GuideColor and SmartLineColor on the renderer.
 [+] : sgcReports: new custom items drawn by registered custom renderers, a native crosstab, and chart and pivot grid items through the esegece.sgcReports.sgcCharts and esegece.sgcReports.sgcPivotGrid bridges.
 [+] : sgcReports: new DOCX export (fixed and flow modes) and HTML export (paged and continuous), also available in the HTTP routes.
 [+] : sgcReports: new watermarks, skipped by the CSV export.
 [+] : sgcReports: new designer keyboard commands.
 [+] : sgcReports: the report designers scale with the monitor DPI and have a new ToolbarButtonSize property.

 [+] : sgcRichEdit: new product (Registered edition), rich text editor controls for WinForms, WPF and Avalonia with JSON, RTF, HTML and Markdown load and save, DOCX and PDF export, data binding, IME and accessibility.

 [+] : sgcToolbar: new Ribbon (TsgcWinFormsRibbon, TsgcWpfRibbon, TsgcAvaloniaRibbon): tabs, groups that reduce as the width shrinks, large and small items, split buttons, dropdowns, toggles, check boxes, combo and edit items, galleries, KeyTips, quick access toolbar, minimize, contextual tabs and a backstage view (Registered edition).
 [+] : sgcToolbar: Ribbon items can use an ICommand (Command and CommandParameter).
 [+] : sgcToolbar: toolbar and ribbon items show a number badge (Badge, BadgeColor) on their icon.
 [/] : sgcToolbar: the WinForms Toolbar constants "ribbon" were renamed to "Ribbon".
 [/] : sgcToolbar: QATAddText and the other QAT*Text properties of the WPF and Avalonia toolbar are now static properties.

 [*] : sgcWizard WPF: Enter and Esc now reach IsDefault and IsCancel buttons placed inside a wizard page.


2026.10.0: 2026 October

 [+] : First release sgcDashboard.
 [+] : First release sgcGrid.
 [+] : First release sgcNavigation.
 [+] : First release sgcToolbar.
 [+] : First release sgcWizard.
 [+] : First release sgcPivotGrid.
 [+] : First release sgcPlanner.
 [+] : First release sgcGauges.
 [+] : First release sgcEditors.
 [+] : First release sgcDiagram.
 [+] : First release sgcPDF.
 [+] : First release sgcReports.
 [+] : First release sgcMaps.
 [+] : First release sgcWizard.
```
