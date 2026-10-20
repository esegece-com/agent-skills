# Version history

Changes per sgcUI release, newest first. Source: history.txt.

*******************************************************

 sgcUI

*******************************************************

 [*] : Bug
 [+] : New
 [-] : Deleted
 [/] : Breaking changes

Versions
--------

## 2026.11.0: 2026 November

 [+] : sgcUICore: new validation framework, a validator and a summary that check sgcEditors and standard controls on any form with required, range, length, regular expression, email, compare and custom rules.
 [+] : sgcUICore: new command source interface IsgcUICommandSource and record TsgcUICommandInfo, implemented by the navigation bar and the ribbon.
 [+] : sgcUICore: new IsgcUIChartTable and IsgcUIChartSettings interfaces, used by the pivot charts.
 [+] : sgcUICore: application wide default font for all sgcUI controls (sgcUISetDefaultFontName, sgcUISetDefaultFontFiles, sgcUIResetDefaultFont).
 [+] : sgcUICore: variable TrueType fonts (fvar, avar, gvar, HVAR), so the default font can be an instance of a variable font such as Segoe UI Variable.
 [+] : sgcUICore: PDF export embeds variable font instances as static fonts, so the regular and bold instances of Segoe UI Variable look in the PDF as on screen.
 [*] : sgcUICore: text shaping is now thread safe, so headless rendering from several threads no longer corrupts glyph output.
 [*] : sgcUICore: characters missing from the UI font (arrows, symbols, sub and superscript digits) are drawn with a fallback font instead of an empty box.
 [*] : sgcUICore: fixed the C++Builder header of sgcUICore_Canvas, which did not compile with the Clang based Win32 compiler (bcc32c).
 [+] : sgcUICore: theme presets. A theme now also defines corner radius and border width, and the new Fluent preset gives every sgcUI control the Windows 11 look in light and dark with sgcUISetApplicationThemePreset('Fluent'). Classic stays the default, so existing applications look the same. You can register your own preset (sgcUIRegisterThemePreset).
 [+] : sgcUICore: the controls can follow the Windows light and dark setting live with sgcUISetApplicationThemeFollow(utfSystem) (off by default).
 [+] : sgcUICore: the Fluent preset uses the Windows accent colour. An accent colour set by the application still wins.
 [+] : sgcUICore: dark title bar and Windows 11 rounded corners on VCL and FireMonkey forms, set by sgcUIApplyThemeToForm while Fluent or the system follow is active, or directly with sgcUIApplyWindowFrameVCL and sgcUIApplyWindowFrameFMX.
 [+] : sgcUI: the editor frames, dashboard tiles, Kanban cards and grid chips take their corner radius from the active theme preset.
 [+] : sgcUI: new Theme Gallery demo for VCL, FireMonkey and C++Builder that compares the Classic and Fluent presets in light, dark and high contrast and can save screenshots of every combination.
 [*] : sgcEditors: the text box inside the editors kept its light colours after the theme changed to dark at runtime (VCL and FireMonkey).
 [*] : sgcPlanner, sgcRichEdit: the VCL views showed a light Windows border in dark themes. The border now uses the theme colour.
 [*] : sgcGrid, sgcNavigation, sgcPivotGrid: the VCL filter popup, command palette and field list popup now draw their border in the theme colour.
 [/] : sgcUI C++Builder: enum values whose names clashed with other headers have new C++ names, for example bkNone is now bkNoHit and dmNone is now dmNoDecimation. Delphi code and .dfm files are unchanged. The full list is in the help topic Platforms.
 [+] : sgcUI: every product now takes its corner radii, frame widths and hover, pressed, selected and disabled colours from the theme preset, so the Fluent preset gives the whole suite the Windows 11 look. Classic keeps the built-in look of every product.
 [+] : sgcUICore: new utfHost follow and VCL Styles bridge (Delphi XE2 and later): with sgcUISetApplicationThemeFollow(utfHost) the sgcUI controls take their colours from the active VCL style.
 [+] : sgcUICore: the Fluent preset uses Segoe UI Variable Text (then Segoe UI, then the built-in Roboto). An application font set with sgcUISetDefaultFontName or sgcUISetDefaultFontFiles always wins.
 [+] : sgcPDF: new UseUITheme property on the VCL and FireMonkey PDF viewer, thumbnail, outline and comments views; with the sgcUIPDF package the page background, panes and annotation popup follow the sgcUI theme.
 [+] : sgcMaps: new Theme property on the VCL and FireMonkey maps; zoom buttons, compass, layer switcher, scale bar, attribution and popups follow the theme.
 [+] : sgcUI: the Theme Gallery demo has new Document, Map and Controls pages, a host follow option and a VCL style picker.
 [*] : sgcNavigation, sgcToolbar: the breadcrumb path editor and the ribbon edit showed a 3D Windows border; they now draw a 1 px frame in the theme colour.
 [*] : sgcPlanner, sgcDiagram: views and the diagram minimap kept their old colours after the preset or accent colour changed at runtime.
 [*] : sgcUI C++Builder: the sgcPlannerVCL and sgcUIPDF Win64 packages failed to link when built from the .cbproj (unresolved externals).

 [+] : sgcUI localization: all products now take their end-user text from language packs. New sgcUISetLanguage (a locale or 'auto'), sgcUILanguage, sgcUILoadLanguageFile, sgcUILoadLanguageStream, sgcUISaveLanguageTemplate and the sgcUIOnTranslate hook, with embedded packs for 12 languages.

 [+] : sgcCharts: new Bubble, BoxPlot, Waterfall and RangeArea series.
 [+] : sgcCharts: new Smooth property on Line, Area and RangeArea series (monotone spline, no overshoot).
 [+] : sgcCharts: new error bars (fixed, percent, standard deviation or custom) on Line, Area, Scatter, Bar and RangeArea series.
 [+] : sgcCharts: new annotations (text, lines, rectangle, band and callout anchored to a data point).
 [+] : sgcCharts: new ISA-101 theme preset (ApplyISA101Theme) with alarm colors for priorities 1 to 4.
 [+] : sgcCharts: new runtime chart editor (ShowEditor) to edit titles, legend, axes and series at run time.
 [+] : sgcCharts: new Live, FollowCursor and ExtraFields properties on the DataSet data source, so the chart follows the dataset.
 [+] : sgcCharts: new TsgcChartTableLink that binds a chart to a pivot or grid result table, one series per value column.
 [+] : sgcCharts: new chart designer for TsgcChartTableLink (Registered): a Data page in the VCL and FireMonkey chart editors (sgcVCLShowChartDesigner, sgcFMXShowChartDesigner and the IDE verb "Chart designer...") sets the chart type, series by columns or rows, top N, pie series, data labels, grand totals and the combo series type and axis per measure.
 [+] : sgcCharts: TsgcChartTableLink adds 100% stacked bars, pies and donuts, series by rows, top N categories, combo charts with a secondary axis, data labels with a number format, and saves its chart settings as JSON.

 [+] : sgcDashboard: new shared data layer, TsgcDashboardDataSource and TsgcDashboardDataView (group by, value columns and aggregate), bound to tiles through the DataSource property.
 [+] : sgcDashboard: new built-in tiles for sgcCharts, sgcGauges, sgcGrid, sgcPivotGrid and sgcMaps, on VCL and FireMonkey, with a tile registry (sgcDashboardRegisterTileClass).
 [+] : sgcDashboard: new cross-filtering between tiles (CrossFilterSource, CrossFilterTarget), a filter bar with removable chips, ClearFilters and OnFilterChanged (Registered edition).
 [+] : sgcDashboard: new responsive breakpoints (Breakpoints property, CompactCell and MediumCell on tiles, OnBreakpointChanged).
 [+] : sgcDashboard: new layout JSON version 2 with breakpoint cells and tile settings; version 1 layouts still load.
 [+] : sgcDashboard: new runtime designer (EditMode, undo and redo) to add, move, resize, configure and remove tiles at run time (Registered edition).
 [+] : sgcDashboard: Ask your dashboard now answers about chart, gauge, map and data tiles.

 [+] : sgcDiagram: new stencil libraries (flowchart, BPMN 2.0, UML, network and P&ID) with a stencil shape, stencil connector styles, new arrowheads and the DashDot dash.
 [+] : sgcDiagram: new swimlanes (pool and lane containers).
 [+] : sgcDiagram: new align, distribute, same size, z-order and flip commands, rulers with guides and a minimap.
 [+] : sgcDiagram: new mind map layout (TsgcDiagramMindMap) with Collapse and Expand.
 [+] : sgcDiagram: new import of draw.io, Visio (vsdx) and GraphML files (ImportFromFile, sgcDiagramImport) as one undo step (Registered edition).
 [+] : sgcDiagram: new live status binding (TsgcDiagramStatusBinding) with rules for fill, stroke, badge, blink and icon, and TsgcDiagramWSStatusSource to feed it from sgcWebSockets (Registered edition).
 [+] : sgcDiagram: new palette Libraries, SearchText and VisibleItemCount properties.
 [+] : sgcDiagram: faster connector routing while dragging, with a persistent obstacle grid and idle routing after the drop.
 [/] : sgcDiagram: S_DIAGRAM_PALETTE_FLOWCHART, S_DIAGRAM_PALETTE_BASIC and S_DIAGRAM_MINIMAP_ANNOUNCE moved to the unit sgcDiagram_Strings. Add it to the uses clause if your code references them.
 [*] : sgcDiagram: ZoomToFit now keeps the captions inside the visible area.
 [*] : sgcDiagram: setting LineStyle on a connector now applies the dash and the arrowheads of the style.
 [*] : sgcDiagram: connectors are hidden together with their hidden nodes.

 [+] : sgcEditors: new button edit, search edit, masked edit, currency edit, multi-column lookup edit and memo, on VCL and FireMonkey.
 [+] : sgcEditors: new data-aware versions of the button, masked, currency, memo and lookup edits (Registered edition).
 [+] : sgcEditors: new check group (TsgcVCLCheckGroup), a set of check boxes in columns whose checked items are read and written as one Value (item values, captions, indexes, a states string or an integer bitmask).
 [+] : sgcEditors: new data-aware check group (TsgcVCLDBCheckGroup) that stores the checked items in a string or integer field (Registered edition).
 [+] : sgcEditors: new FMX check group (TsgcFMXCheckGroup) and data-aware TsgcFMXDBCheckGroup.
 [+] : sgcEditors: new radio group control (TsgcVCLRadioGroup, TsgcFMXRadioGroup) with the data aware TsgcVCLDBRadioGroup and TsgcFMXDBRadioGroup.
 [+] : sgcEditors: check group items can show a colour swatch (Color) and an icon (ImageIndex with the new Images property).
 [+] : sgcEditors: All and None links in the check group header (ShowCheckAll) that check or uncheck every item.

 [+] : sgcGrid: new Excel mode (ExcelMode property): cell range selection, a fill handle that continues series and shifts formulas, and light formulas (SUM, AVERAGE, MIN, MAX, COUNT, IF, ROUND, ABS).
 [+] : sgcGrid: new XLSX import with LoadFromXLSX and TsgcGridXLSXReader.
 [+] : sgcGrid: new tag cells (CellKind gcdTags): a text such as "Urgent, Pending review" is shown as one colored chip per tag, with automatic colors that follow the theme or your own color per tag (TagColors, OnGetTagStyle), a "+N" chip with the full list as a hint when the tags do not fit, and a filter popup that lists each tag.
 [+] : sgcGrid: new OnCustomDrawCell event to draw any cell yourself, keeping or skipping the default content, also when printing or exporting to PDF.
 [+] : sgcGrid: check columns on stored values: TrueValue and FalseValue show text or integer fields such as 'S'/'N' or 1/0 as check boxes that toggle and write the stored value, and TsgcGridSource_DataSet.BooleanFields does it for DataSet fields.
 [+] : sgcGrid: new link cells (CellKind gcdLink) with a hand cursor and the OnLinkClick event.
 [+] : sgcGrid: new HeaderLines, RowLines and column WordWrap properties to show captions and cell text on more than one line.
 [+] : sgcGrid: new OnGetCellFont event; format rules can use italic, underline and strikeout and show an icon or an icon set (AddIconSet).
 [+] : sgcGrid: new date period filters (Today, Yesterday, This week, This month, This year, In the last N days and more) with FirstDayOfWeek.
 [+] : sgcGrid: new AutoSaveLayout restores the user layout when the grid is shown and saves it when it is destroyed, with OnLoadLayout, OnSaveLayout, SaveLayoutNow and ResetLayout.
 [+] : sgcGrid: new AutoFitColumns to fill the width of the grid, column MaxWidth and BestFitSampleRows.
 [+] : sgcGrid: new memo (gedMemo) and lookup (gedLookup) cell editors with the OnGetLookupItems event; DataSet lookup fields fill the lookup list.
 [+] : sgcGrid: image columns show images stored in BLOB fields (BMP, JPEG, GIF, PNG), with the OnGetCellImage event and a larger preview as the hint (ImagePreview).
 [+] : sgcGrid: new hints for cells and headers with truncated text (ShowTruncatedHints) and the OnGetCellHint event.
 [+] : sgcGrid: new row header (RowHeader) with a record indicator, row numbers and selection check boxes, the OnGetRowIndicator event and InvertSelection.
 [+] : sgcGrid: new header images and header buttons per column (HeaderImageIndex, HeaderButton, OnHeaderButtonClick) and the OnHeaderClick event.
 [+] : sgcGrid: selected rows can be dragged to other controls, and in VCL to Excel, Outlook or Word (RowDragMode, OnStartRowDrag).
 [+] : sgcGrid: the header menu offers a Summary submenu, Reset layout and selection commands (HeaderMenuCommands), and the footer can sum only the selected rows (SummaryScope).
 [+] : sgcGrid: TsgcGridSource_DataSet.ApplyFilter makes the DataSet follow the grid filter, and OnApplySort gives the grid sort as field names.
 [+] : sgcGrid: new design time verb on TsgcVCLGrid that imports the columns of a TDBGrid.
 [+] : sgcGrid: new OnRenderError, OnViewChange, SelectionColor and SelectionTextColor, ShowInChooser to hide a column from the column chooser, and more standard VCL and FireMonkey events are published.
 [+] : sgcGrid: master detail works without a key column (an empty MasterKeyField uses the row key of the master).
 [+] : sgcGrid: screen readers can open link cells and toggle check columns (UI Automation Hyperlink and Toggle patterns).
 [+] : sgcGrid: new OnGetDetailCellStyle and OnGetDetailCellFont events to style the cells of the detail band row by row, and link cells (gcdLink) in the detail band show the hand cursor.
 [+] : sgcGrid: new server mode (Registered): the grid pages, sorts, filters, finds, sums and groups rows through a server provider, with a block cache, prefetch, estimated row counts and placeholder rows while data loads. New TsgcGridServerProvider_Callback (events that can complete from any thread) and TsgcGridServerProvider_DataSet (any query component such as FireDAC, ADO, dbExpress, IBX, Zeos or UniDAC) with SQL for 8 dialects (SQL Server, PostgreSQL, MySQL, SQLite, Firebird, InterBase, Oracle and generic), bound parameters and edits written back to the database.
 [+] : sgcGrid: server mode grouping: grouped columns run as GROUP BY queries with group counts and summaries, the children of a group load when it is expanded (MaxGroups limit), loading groups show a busy indicator, and FindNext, FindPrevious and ScrollToRow open the collapsed groups that hold the row. In server mode the Excel filter popup lists the values without counts.
 [+] : sgcGrid: new card view (ViewStyle = gvsCard, CardOptions): each record is shown as a card with a caption, field captions and an optional image, with automatic or fixed card size and columns, keyboard and mouse navigation, in place editing, right to left, printing, saved layouts and screen reader support (Registered).
 [+] : sgcGrid: Excel mode cell formatting (Registered): font style, size and color, fill, alignment, word wrap, number format and Excel style borders per cell, set with FormatSelection, ToggleSelectionFontStyle, ClearSelectionFormat or Ctrl+B, Ctrl+I, Ctrl+U and Ctrl+5; format changes are undoable and the fill handle copies them.
 [+] : sgcGrid: Excel mode workbooks with several sheets (Registered): TsgcGridWorkbook and a sheet tab strip (ShowSheetTabs) to add, rename, delete and reorder sheets, Ctrl+PgUp and Ctrl+PgDn, and formulas that reference other sheets such as Sheet2!A1 or 'My Sheet'!A1:B5.
 [+] : sgcGrid: XLSX export now writes cell formats, formulas with their cached values and every sheet of the workbook, and XLSX import reads cell styles (Styles property) and every worksheet (LoadWorkbookFromFile, LoadWorkbookFromStream) (Registered).
 [+] : sgcGrid: new column formulas (TsgcGridColumn.Formula) that compute a whole column in memory, in Virtual mode or with a DataSet source (read only), and Excel mode formulas returned by OnGetValue now evaluate in Virtual mode (Registered).
 [+] : sgcGrid: new demos ServerModeAndCards (VCL and C++Builder, over FireDAC SQLite), ServerModeAndCardsFMX (callback provider) and Spreadsheet (VCL, FireMonkey and C++Builder), each with a --test self test.
 [*] : sgcGrid: SyncCursor moves the DataSet record when the user selects a row also when WriteBack is disabled (before, the DataSet followed the grid only with WriteBack enabled).
 [*] : sgcGrid: a cell holding image bytes now detects a changed image when the row is reloaded.
 [*] : sgcGrid: a double click on the header resize zone, the header or the empty area of the VCL grid no longer raises OnCellDblClick, or opens the editor, for the cell clicked before.

 [+] : sgcMaps: new packages for the FireMonkey map on macOS, iOS and Android and for the core units on Linux64, from Delphi 10.4.
 [+] : sgcMaps: new WMS and WMTS tile sources.
 [+] : sgcMaps: new PMTiles tile source for local files and HTTP range requests (Registered edition).
 [+] : sgcMaps: new shapefile import and WKT read and write.
 [+] : sgcMaps: vector tile road names are drawn along the streets, following the street direction and the map rotation (symbol-placement line and line-center).
 [/] : sgcMaps: the package is split into sgcMaps (core), sgcMapsVCL and sgcMapsFMX runtime packages with their design packages; projects that list the sgcMaps runtime package must also add sgcMapsVCL or sgcMapsFMX.

 [+] : sgcNavigation: new tree mode (Depth property, nbmTree) with Filter, FilterMode (contains or fuzzy), ShowSearch, ExpandAll and CollapseAll.
 [+] : sgcNavigation: new tabs (TsgcVCLNavigationTabs, TsgcFMXNavigationTabs) with close, pin, modified marker, reorder, tear-off, new and list buttons (reorder, pin and tear-off in the Registered edition).
 [+] : sgcNavigation: new breadcrumb (TsgcVCLNavigationBreadcrumb, TsgcFMXNavigationBreadcrumb) with overflow menu, child lists and path edit mode (edit mode in the Registered edition).
 [+] : sgcNavigation: new command palette (TsgcVCLCommandPalette, TsgcFMXCommandPalette) with fuzzy search, recent commands and command sources (Registered edition).
 [+] : sgcNavigation: new docking manager, TsgcVCLDockManager and TsgcFMXDockManager (Registered): docked tool panels and tabbed documents that host your own controls, drag and drop with drop guides and a preview, splitters, auto hide strips with sliding flyouts, floating windows (desktop platforms), document groups, dock keys (Ctrl+F6, Alt+F7, Shift+Esc, Alt+Minus), panel menus, right to left, HiDPI and screen reader support.
 [+] : sgcNavigation: the docking manager saves and restores layouts as JSON (SaveLayout and LoadLayout with strings, streams and files) and recreates panels through OnRestorePanel; the docking texts are translated into 11 languages.
 [+] : sgcNavigation: new DockingShell demos for VCL, FireMonkey and C++Builder.
 [+] : sgcNavigation: footer section in the navigation bar: items with Placement = nipFooter are pinned at the bottom of the bar, after a divider.
 [+] : sgcNavigation: menu button at the top of the navigation bar (ShowMenuButton) that collapses and expands the sidebar.
 [*] : sgcNavigation: fixed the Community edition build, which failed with undeclared identifiers in sgcNavigation_Model.pas.
 [+] : sgcNavigation: the tabs show the Hint of the tab under the mouse, and assigning ActiveIndex in code now fires OnTabChange.
 [+] : sgcNavigation: new EditReadOnly property in the breadcrumb, the path edit mode still opens to select and copy the path, but it cannot be edited.

 [+] : sgcPDF: new GetLayers overload on TsgcPDFRenderer and the VCL and FMX viewers that returns the layer object numbers in an array.
 [+] : sgcPDF: the viewers now show a localized page placeholder ("Page %d") while a page renders.
 [+] : sgcPDF: new OnPaintPage and OnPageMouseDown events in the VCL and FMX viewers, and their drag and drop events (and the FMX mouse events) are now published, to place items such as signature stamps on the pages (drag, move and read back their PDF position).
 [*] : sgcPDF: TrueType font subsets now keep the hinting tables (cvt, fpgm, prep, gasp), fixing blurry small text in viewers like PDF.js.
 [*] : sgcPDF: fixed access violations on ARC compilers (Linux64, Android and iOS with Delphi 10.3 and earlier) when listing layers, setting layer visibility by name or removing duplicate streams with the optimizer.
 [*] : sgcPDF: fixed a range check error in the VCL viewer text search when a page has more than 255 characters of text.
 [*] : sgcPDF: fixed the scroll bar and mouse wheel handling of the VCL viewer, which raised a range check error on Delphi 7 to XE when scrolling down with the wheel.

 [+] : sgcPivotGrid: new XLSX export (SaveToXLSX on the engine and the grids, TsgcPivotXLSXWriter) with merged headers, outline, frozen header, number formats and right to left sheets.
 [+] : sgcPivotGrid: new calculated items (Field.CalculatedItems), formulas over sibling items such as "East+West"; totals stay based on source rows.
 [+] : sgcPivotGrid: new async calculation (AsyncCalculation, RecalculateAsync, CancelCalculation, WaitForCalculation, Calculating) that keeps the UI responsive.
 [+] : sgcPivotGrid: new pivot charts (Registered): TsgcPivotChartTable exposes the pivot result as a chart table, with optional grand totals, for TsgcChartTableLink; the field list has a bar layout (Layout = pvlBar) that shows the Filters, Columns, Rows and Values field buttons above the chart with a field menu; the pivot layout JSON saves the chart settings in a "charts" member and older layouts load unchanged.
 [+] : sgcPivotGrid: new PivotChart demos (VCL and C++Builder) and a Chart tab in the SalesPivotFMX demo.
 [*] : sgcPivotGrid: fixed the VCL and FMX field list bound through the Engine property crashing or hanging when the pivot grid is freed first.
 [*] : sgcPivotGrid: fixed the Community edition packages build (GetOthersCaption).

 [+] : sgcPlanner: new year view in the Scheduler.
 [+] : sgcPlanner: new reminders, with snooze and dismiss.
 [+] : sgcPlanner: new per-item time zones.
 [+] : sgcPlanner: new undo and redo.
 [+] : sgcPlanner: new in-place editing.
 [+] : sgcPlanner: new three-tier Gantt timescale.
 [+] : sgcPlanner: new resource histogram in the Gantt.
 [+] : sgcPlanner: new Microsoft Graph (Outlook) calendar sync.
 [+] : sgcPlanner: new CalDAV calendar sync.
 [+] : sgcPlanner: scheduler tiles show an icon (Images, ImageIndex), titles over several lines (TitleLines), a footer line, flag borders per item or status, holiday names and continuation marks, and OnDrawItem / OnAfterDrawItem for custom drawing.

 [+] : sgcReports: new native report designer (TsgcVCLReportDesigner, TsgcFMXReportDesigner, sgcShowReportDesigner) with toolbox, outline, inspector, rulers, guides, snapping, undo and redo, keyboard editing and screen reader support.
 [+] : sgcReports: new engine DataSources and DataSourceCount, RefreshDataSources on the designers, and GuideColor and SmartLineColor on the renderer.
 [+] : sgcReports: new custom items (rikCustom) drawn by registered TsgcReportCustomRenderer classes, a native crosstab, and chart and pivot grid items through the sgcReportsCharts and sgcReportsPivotGrid bridges.
 [+] : sgcReports: new DOCX export (fixed and flow modes) and HTML export (paged and continuous), also available in the HTTP routes.
 [+] : sgcReports: new watermarks, skipped by the CSV export.
 [+] : sgcReports: new designer keyboard commands.
 [+] : sgcReports: the VCL report designer supports UI Automation.
 [+] : sgcReports: the report designers scale with the monitor DPI and have a new ToolbarButtonSize property.

 [+] : sgcRichEdit: new product, a rich text document editor for VCL and FireMonkey (TsgcVCLRichEdit, TsgcFMXRichEdit and the data-aware TsgcVCLDBRichEdit and TsgcFMXDBRichEdit) with styles, lists, tables, images and links, HTML, Markdown, RTF and JSON import and export, DOCX and PDF export, printing, IME and screen reader support (Enterprise edition and single package).

 [+] : sgcToolbar: new Ribbon (TsgcVCLRibbon, TsgcFMXRibbon): tabs, groups that reduce as the width shrinks, large and small items, split buttons, dropdowns, toggles, check boxes, combo and edit items, galleries, KeyTips, quick access toolbar, minimize, contextual tabs and a backstage view (Registered edition).
 [+] : sgcToolbar: new headless Ribbon model, layout and renderer (TsgcRibbonModel with SaveToPNG and SaveToSVG), layout save and restore as JSON (SaveLayout, LoadLayout) and UI Automation support.
 [+] : sgcToolbar: toolbar and ribbon items show a number badge (Badge, BadgeColor) on their icon.
 [*] : sgcToolbar: fixed ribbon icons looking jagged above 100% DPI; icons are now requested at the real pixel size and resized with smooth filtering.
 [*] : sgcToolbar: fixed the mouse handling of the ribbon combo box drop down list, which raised a range check error when the mouse was above the list while choosing an item.

 [*] : Demos: the compiled demos are now Per Monitor V2 DPI aware, so they no longer look blurry on scaled displays.

 [*] : Setup: the finished page now explains why a sgcWebSockets bridge package was not installed (platform, config and folders searched) and shows the setup log path.
 [*] : Setup: the package registration sources are no longer removed when a sgcWebSockets bridge package could not be installed, so the bridges can be built later.
 [*] : Setup: fixed the detection of the installed Delphi/C++Builder versions. The trial installer no longer shows a "has not been detected" message for every version that is not installed (starting with Delphi 7), and no longer skips building the packages of the versions that are installed. A version is now also detected when its App registry value is missing or out of date, and a version that is installed but has not been started yet with the current Windows user is now named on the versions page.
 [*] : Setup: the trial installer now installs the components in the Embarcadero Trial edition of Delphi and C++Builder, as it already did in the Community Edition. Before, the files were only extracted and the IDE showed no components (a demo failed with "Class TsgcVCLGrid not found"). When a design package to register is not found, the installer now names the missing files and their folder instead of finishing without an error.
 [*] : Setup: the installer now also installs the design packages in the RAD Studio 64-bit IDE (Delphi 12.3 and 13, C++Builder 13) when it is installed and its 64-bit Windows platform is selected, so the components are available in both IDEs. The uninstaller removes them from the 64-bit IDE too.
 [*] : sgcReports: fixed TsgcReportPreviewFMX navigation captions keeping the old reading direction after the form changed between right to left and left to right.
 [*] : sgcPlanner: fixed a ScrollToTime or other scroll requested while a Gantt, Scheduler or Timeline had no client size yet (for example on a hidden page) being lost, so the view opened at the start of the range once shown.
 [*] : sgcDashboard: fixed TsgcVCLDashboardTile child controls losing ParentFont when a non custom Theme is applied (streamed from a .dfm or created in code); they now keep following the parent font and take the theme text colour.
 [*] : sgcEditors: the range slider, rating and spin edit (VCL and FMX) no longer fire OnChange for the values applied while the form streams in or from Loaded.
 [*] : sgcEditors: the month calendar and the date, time and date-time pickers (VCL and FMX) follow the global FormatSettings until FormatSettings is assigned, so a language set after the control is created shows its month and day names.
 [*] : sgcMaps: fixed the FMX map not publishing Position, Size, Margins, Padding and the other standard FMX control properties and events, so it could not be moved or sized in the form designer and loading a form with Position raised EReadError.
 [*] : sgcToolbar: fixed the FMX ribbon and toolbar not publishing Size, so a width set in the form designer was not saved.
 [+] : sgcUI: the Suite demos (ERP, Factory, Fleet, Markets, Portfolio, RibbonSuite, RightToLeft, ThemeGallery and PrintPreview, for Delphi, FireMonkey and C++Builder) now design their user interface in the .dfm and .fmx files, so every module opens fully configured in the IDE designer.
 [*] : sgcDiagram: faster re-routing after a node move, the router reuses its search memory and the partner search tests each route point once.
 [+] : sgcDiagram: new PlainDetail and PlainDetailTextSize properties on the VCL and FireMonkey diagram views, so zoomed out views of large diagrams paint plain boxes and lines and are much faster.
 [*] : sgcPDF: check boxes, radio buttons and every other standard ZapfDingbats symbol now render as the right symbol when the font is not embedded, in the viewer, in image export and in text to outlines.
 [+] : sgcPDF: new fit height zoom mode on the VCL and FireMonkey viewers (zmFitHeight, fzmFitHeight) and new TsgcPDFViewer.ZoomFitHeight method.
 [+] : sgcPDF: new ViewRotation property and RotateLeft and RotateRight methods on the PDF viewers (VCL, FireMonkey and TsgcPDFViewer) turn the view of every page 90 degrees at a time.
 [+] : sgcPDF: new PrintDialog method on the VCL and FireMonkey PDF viewers shows the print dialog (printer, page range, copies and collate) and prints the chosen pages; it returns False when the dialog is cancelled.
 [+] : sgcPDF: the FireMonkey PDF viewer can print (new Print method) on Windows and macOS.
 [*] : sgcPDF: TsgcPDFViewer.Print and PrintPage print the number of copies chosen in the print dialog, collated when asked.
 [*] : sgcPDF: rebuilding a damaged cross reference table no longer re-parses chains of nested object headers, so a crafted file with many repeated headers loads in about a second instead of minutes.
 [+] : sgcRichEdit: new LoadFromString and SaveToString methods on the FireMonkey editors.
 [+] : sgcUI: new demo sgcGrid MigrateFromDBGrid, the TDBGrid and cxGrid migration sample, with the TDBGrid options and the cxGrid features mapped to sgcGrid.
 [+] : sgcUI: new demo sgcReports MigrateFromQuickReport, a QuickReport master detail invoice list rebuilt with sgcReports.
 [+] : sgcUI: new demo sgcPDF MigrateFromQuickPDF, the common Quick PDF Library tasks done with sgcPDF.
 [+] : sgcPDF: the PDF viewer demos have new fit height, rotate and print dialog buttons.





## 2026.10.0: 2026 October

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

