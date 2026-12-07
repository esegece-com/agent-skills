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
 [+] : sgcUICore: theme presets. A theme now also defines corner radius and border width, and the new Fluent preset gives every sgcUI control the Windows 11 look in light and dark with sgcUISetApplicationThemePreset('Fluent'). Classic stays the default, so existing applications look the same. You can register your own preset (sgcUIRegisterThemePreset).
 [+] : sgcUICore: the controls can follow the Windows light and dark setting live with sgcUISetApplicationThemeFollow(utfSystem) (off by default).
 [+] : sgcUICore: the Fluent preset uses the Windows accent colour. An accent colour set by the application still wins.
 [+] : sgcUICore: dark title bar and Windows 11 rounded corners on VCL and FireMonkey forms, set by sgcUIApplyThemeToForm while Fluent or the system follow is active, or directly with sgcUIApplyWindowFrameVCL and sgcUIApplyWindowFrameFMX.
 [+] : sgcUICore: new utfHost follow and VCL Styles bridge (Delphi XE2 and later): with sgcUISetApplicationThemeFollow(utfHost) the sgcUI controls take their colours from the active VCL style.
 [+] : sgcUICore: the Fluent preset uses Segoe UI Variable Text (then Segoe UI, then the built-in Roboto). An application font set with sgcUISetDefaultFontName or sgcUISetDefaultFontFiles always wins.
 [+] : sgcUICore: new ISA-101 suite preset for operator screens (unit sgcUICore_ISA101). sgcUIApplyISA101 switches the suite to the grey ISA-101 scheme where colour marks only abnormal states, and sgcUIISA101Color returns the palette colours for process states, limits and alarm priorities 1 to 4. High contrast still wins.
 [+] : sgcUICore: new IsgcUINumericInput interface (sgcUICore_Validation). A control publishes its numeric range and decimals and accepts a committed value through it, so an entry pad works with the editors of sgcEditors and the input gauges of sgcGauges without a unit dependency between the products.
 [+] : sgcUICore: new sgcUIWarningColor, sgcUIInfoColor and sgcUISuccessColor routines return the warning, info and success colours of a theme (Classic, Fluent light and dark, high contrast), next to sgcUIErrorColor.
 [+] : sgcUICore: new presence model TsgcUIPresenceModel (unit sgcUICore_Presence): users with id, name, initials, colour, avatar image, status (online, away, busy, offline), status text and last seen, observers, JSON load and save compatible with the sgcChat user JSON, and live JSON messages.
 [+] : sgcUICore: new avatar, avatar group and presence indicator controls for VCL and FireMonkey (TsgcVCLAvatar, TsgcVCLAvatarGroup, TsgcVCLPresenceIndicator and the TsgcFMX twins): initials or image, status dot, a +N overflow chip, tooltip, screen reader support, right to left and theme colours.
 [+] : sgcUICore: new ISO 8601 date routines sgcUIJSONDateToISO, sgcUIJSONISOToDate and sgcUIJSONNowUTC (unit sgcUICore_JSON).
 [+] : sgcUICore: new IsgcUILiveTarget interface (unit sgcUICore_JSON) through which a live data source hands JSON messages to a model; TsgcUIPresenceModel implements it.
 [+] : sgcUICore: new IsgcUIBadgeSource and IsgcUIBadgeObserver interfaces (unit sgcUICore_Commands) connect a count source, such as the notification model, to the badges of another product.
 [+] : sgcUICore: new live data sources TsgcUILiveSource_WebSocket, TsgcUILiveSource_MQTT and TsgcUILiveSource_SSE in the sgcUICoreWS bridge (Registered, needs sgcWebSockets) feed presence, notifications, activity and log models from JSON messages, with per binding topic, event name, filter and message path, and every message applied in the main thread.
 [+] : sgcUICore: new spell checker TsgcUISpellChecker. It reads Hunspell dictionaries (the .aff and .dic files of LibreOffice) from files or streams, checks text in several languages at once, suggests corrections, keeps a user dictionary and an ignore list, and draws red wavy underlines with a suggestions menu (Ignore, Ignore all, Add to dictionary) on VCL text fields. FireMonkey text fields get the suggestions menu for the word at the caret.
 [+] : sgcUICore: new filter conditions model, a tree of AND, OR, NOT AND and NOT OR groups with conditions per field type (text, numbers, dates with today, this week, last N days and the other periods, booleans, value lists, blank checks), validation, a readable text form in 12 languages, JSON save and load, an SQL WHERE writer with bound parameters or safe quoting for generic SQL, SQL Server, MySQL, PostgreSQL, SQLite and Oracle, and a TDataSet Filter writer.
 [+] : sgcUICore: new TsgcUIRegEx.Find method that finds the first match of a pattern inside a text from a start position.
 [+] : sgcUICore: new sgcUIGetIconFont (unit sgcUICore_Font) returns the Windows icon font, Segoe Fluent Icons when it is installed, else Segoe MDL2 Assets.
 [+] : sgcUICore: new shared formula engine (units sgcUICore_Calc, sgcUICore_Calc_Math, sgcUICore_Calc_Text, sgcUICore_Calc_Lookup and sgcUICore_Calc_Graph) with 211 worksheet functions, a dependency graph that recalculates only the cells that depend on a change, dynamic array formulas that spill into the neighbouring cells (#SPILL! and A1# references), defined names and a cache of parsed formulas. sgcGrid and sgcSpreadsheet use it.
 [+] : sgcUICore: new themed window frame, TsgcUIVCLFormFrame and TsgcUIFMXFormFrame (units sgcUICore_FormFrame, sgcUICore_FormFrame_VCL and sgcUICore_FormFrame_FMX), the base of the tabbed form and the ribbon form. sgcUI draws the title bar and the caption buttons with the theme colours, and the window keeps its native borders, shadow, resizing, maximized behaviour and the Windows 11 snap layouts on the maximize button. The caption button names are translated into the 12 sgcUI languages.
 [+] : sgcUICore: application zoom (sgcUISetApplicationZoom, VCL): every sgcUI control scales its text, icons and spacing by the zoom on top of the DPI scale. Prints and exports stay at the unzoomed size (new DoGetBasePPI, the PPI without the zoom); the form frame title bar and the AI query bar box, buttons and height follow the zoom.
 [*] : sgcUICore: text shaping is now thread safe, so headless rendering from several threads no longer corrupts glyph output.
 [*] : sgcUICore: characters missing from the UI font (arrows, symbols, sub and superscript digits) are drawn with a fallback font instead of an empty box.
 [*] : sgcUICore: fixed the C++Builder header of sgcUICore_Canvas, which did not compile with the Clang based Win32 compiler (bcc32c).
 [*] : sgcUICore: plain text measured and drew about 5 percent slower since the font fallback for missing characters was added, because every character was looked up in the font table again on each frame; the glyph of the first 256 code points is now cached per font (#2581).
 [*] : sgcUICore: TsgcVCLAIQueryBar and TsgcFMXAIQueryBar follow the sgcUI theme in all their children. The box and the Ask and Undo buttons take the theme fill at rest, hover, pressed and disabled, the border, text, focus stroke and corner radius, so a dark or Fluent dark theme no longer shows light children. High contrast uses the system colours. On VCL the box keeps its dark native frame and arrow, also after its window is recreated.

 [+] : sgcUICore: FireMonkey accessibility on macOS (NSAccessibility), iOS (UIAccessibility) and Android (TalkBack; add sgcUIAccess.jar to the Libraries of the Android target), so the sgcUI FireMonkey controls, the grid first, are exposed to screen readers on every platform.
 [+] : sgcUICore: the FireMonkey controls follow the application zoom (sgcUISetApplicationZoom): the content is laid out and drawn at the scene scale times the zoom into a bitmap of the unzoomed size (new DoGetBaseScale, which prints and exports keep, and the sgcUIFMXZoomedScale and sgcUIFMXBaseScale helpers); the FMX form frame title bar and the AI query bar follow the zoom.
 [+] : sgcUI: the editor frames, dashboard tiles, Kanban cards and grid chips take their corner radius from the active theme preset.
 [+] : sgcUI: new Theme Gallery demo for VCL, FireMonkey and C++Builder that compares the Classic and Fluent presets in light, dark and high contrast and can save screenshots of every combination.
 [+] : sgcUI: every product now takes its corner radii, frame widths and hover, pressed, selected and disabled colours from the theme preset, so the Fluent preset gives the whole suite the Windows 11 look. Classic keeps the built-in look of every product.
 [+] : sgcUI: the Theme Gallery demo has new Document, Map and Controls pages, a host follow option and a VCL style picker.
 [+] : sgcUI localization: all products now take their end-user text from language packs. New sgcUISetLanguage (a locale or 'auto'), sgcUILanguage, sgcUILoadLanguageFile, sgcUILoadLanguageStream, sgcUISaveLanguageTemplate and the sgcUIOnTranslate hook, with embedded packs for 12 languages.
 [+] : sgcUI: the Suite demos (ERP, Factory, Fleet, Markets, Portfolio, RibbonSuite, RightToLeft, ThemeGallery and PrintPreview, for Delphi, FireMonkey and C++Builder) now design their user interface in the .dfm and .fmx files, so every module opens fully configured in the IDE designer.
 [+] : sgcUI: new demo sgcGrid MigrateFromDBGrid, the TDBGrid and cxGrid migration sample, with the TDBGrid options and the cxGrid features mapped to sgcGrid.
 [+] : sgcUI: new demo sgcReports MigrateFromQuickReport, a QuickReport master detail invoice list rebuilt with sgcReports.
 [+] : sgcUI: new demo sgcPDF MigrateFromQuickPDF, the common Quick PDF Library tasks done with sgcPDF.
 [*] : sgcUI C++Builder: the sgcPlannerVCL and sgcUIPDF Win64 packages failed to link when built from the .cbproj (unresolved externals).
 [*] : sgcUI: the accessibility demo names its tab controls (sgcUI products, Planner views), so a screen reader announces them.
 [/] : sgcUI C++Builder: enum values whose names clashed with other headers have new C++ names, for example bkNone is now bkNoHit and dmNone is now dmNoDecimation. Delphi code and .dfm files are unchanged. The full list is in the help topic Platforms.
 [*] : sgcUI C++Builder: C++Builder 13 Win64x runtime packages, fixed an access violation when freeing any control with runtime packages (the Win64x linker marks interface type information as code in the .bpi; the build now corrects every .bpi).
 [*] : sgcUI C++Builder: C++Builder 13 Win64x, calling a method whose name is also a Windows A/W macro (TsgcPDFPage.DrawText, TsgcPDFCanvas.TextOut, the FindText, GetCharWidth and GetObject methods of sgcPDF and sgcReports, TsgcUICanvas.DrawText, TsgcUIFont.DrawText and GetGlyphOutline, TsgcGaugePainter.DrawText) failed to link with an undefined DrawTextW (or FindTextW, ...) symbol, because bcc64x ignores #pragma alias; the headers now forward these methods inline on Win64x as they already did on bcc32c.
 [*] : sgcUI C++Builder: more methods named like a Windows A/W macro now link from C++ on every platform (bcc32, bcc32c, bcc64 and bcc64x): TsgcChatTransport.SendMessage, TsgcDiagramPaletteModel.LoadLibrary, TsgcDiagramStencil.AddPort, TsgcRichEditCommands.ReplaceText, TsgcRichHTMLNode.SetProp, GetObject of the property grids, TsgcUIAccTextProvider.FindText, the WideString overloads of TsgcPDFPage.DrawText, and the Message and TimeFormat properties of the busy overlays, splash screens and activity views.
 [*] : sgcUI C++Builder: building a C++Builder package for Win64 in the IDE failed with F2613 Unit 'Windows' not found, because the Win64 options of the package projects were split in two groups and the IDE read only the first one, without the Winapi unit scope.
 [*] : sgcUI C++Builder: the components were disabled in the form designer for the Windows 64-bit (Modern) platform when the packages were built from the .dpk files, because the package .res files did not declare Win64x.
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
 [+] : sgcCharts: charts follow the ISA-101 suite preset (sgcUIApplyISA101) with the ApplyISA101Theme colours, and restore their colours when the preset changes back.
 [+] : sgcCharts: TsgcChart.FormatSettings sets the decimal and thousand separators, month and day names and date and time separators of axis labels, data labels, tooltips, crosshair readouts and drawing labels. It is invariant by default (sgcChartDefaultFormatSettings), so existing output is unchanged.
 [+] : sgcCharts: TsgcChart.LegendEntryCount, LegendEntryRect, LegendEntryAt and LegendHiddenCount return the legend entries of the last render and the series under a point of the legend.
 [+] : sgcCharts: new RangeSelector, a strip below the plot with an overview of the whole data range and a draggable window that zooms the X axis, with live follow (FollowLatest), MinWindow and the OnRangeChange event.
 [+] : sgcCharts: new Bullet series (TsgcChartSeries_Bullet) for KPI dashboards, with qualitative bands, a target marker, horizontal or vertical rows and a per row or shared scale.
 [+] : sgcCharts: new Sankey series (TsgcChartSeries_Sankey) for flows between nodes, with source, target, gradient or fixed link colours.
 [+] : sgcCharts: new Sunburst series (TsgcChartSeries_Sunburst) for hierarchies as concentric rings, with drill down on click and an optional centre hole.
 [+] : sgcCharts: new Tornado series (TsgcChartSeries_Tornado) for population pyramids and sensitivity analysis, with two sided bars around a baseline and optional sorting by span.
 [+] : sgcCharts: gaps in line series. A point with a NaN Y (AddXY(X, NaN) or AddY(NaN)) breaks the line of TsgcChartSeries_Line, TsgcChartSeries_FastLine and TsgcChartSeries_StepLine, and the line and fill of TsgcChartSeries_Area. Gaps are ignored by the automatic axis range and kept by decimation.
 [+] : sgcCharts: new standalone sparkline, TsgcVCLSparkline and TsgcFMXSparkline, with line, area, column and win and loss kinds, first, last, high, low and negative markers, a reference band and reference line, auto or fixed range, gaps for NaN values, a value tooltip and the sgcUI theme. The framework neutral model and painter TsgcChartSparkline (AddValue, SetValues, HitTest, Render) draws on any sgcUI canvas.
 [*] : sgcCharts: FastLine renders large live buffers faster, mostly on Linux64: the pixel column search no longer jumps across the whole buffer and the per point rounding was removed (same pixels on every platform).
 [*] : sgcCharts: a left or right legend taller than the plot was clipped. Now it flows into more columns, and the entries that still do not fit are shown as one "+N more" entry.
 [*] : sgcCharts: ddd and dddd in a date LabelFormat print the day name, as FormatDateTime does, instead of a padded day number.
 [+] : sgcCharts: the VCL chart follows the application zoom on screen, while SaveToPNG, SaveToSVG and printing keep the unzoomed size.
 [+] : sgcCharts: the FMX chart and chart editor follow the application zoom; SaveToPNG and SaveToSVG keep the unzoomed size.

 [+] : sgcChat: new framework neutral Markdown view (TsgcChatMarkdownDocument) for chat answers, with streaming append, code blocks with language label, syntax highlight and copy button, task lists, links, images, selection and theme colours.
 [+] : sgcChat: new TsgcVCLMarkdownViewer and TsgcFMXMarkdownViewer controls that show streamed Markdown answers with code highlight and copy buttons, links, selection, clipboard, context menu, themes, stick to bottom scrolling and UI Automation.
 [+] : sgcChat: the Delphi packages embed the translated texts in the 12 sgcUI languages (sgcChat_Lang.res), so sgcUISetLanguage switches the chat view, input, panel and Markdown viewer without a language file.
 [+] : sgcChat: new framework neutral conversation model (users, messages, attachments, reactions, tool calls, JSON load and save), virtualized chat view (bubbles, avatars, date separators, grouping, replies, attachments, reactions, tool cards, typing indicator, streaming with stick to bottom, new messages pill, message actions, RTL) and input bar core.
 [+] : sgcChat: new TsgcVCLChatView / TsgcFMXChatView, TsgcVCLChatInput / TsgcFMXChatInput and TsgcVCLChatPanel / TsgcFMXChatPanel controls: a themed conversation view with link, attachment, reaction, action and code copy events, text selection and copy inside messages, new messages pill, an input bar that grows with the text (Enter sends, Shift+Enter new line, stop button while busy, typing events), a panel with a header and presence, and UI Automation of the message list.
 [+] : sgcChat: TsgcVCLChatInput and TsgcFMXChatInput get a TypingTimeout property (default 3000 ms), the FMX input grows with wrapped lines too, and the chat view and input read their translated texts once and again after a language change.
 [+] : sgcChat: new AI assistant binding TsgcChatAI with streaming answers on a worker thread (throttled updates on the main thread), Stop, Regenerate, Edit and resend, tool call cards, errors and history trimming; providers for events, any sgcUICore AI provider and, in sgcChatWS, every LLM of TsgcAIChat of sgcWebSockets.
 [+] : sgcChat: team chat support: edited and deleted messages, read receipts per user ("read by N"), reactions per user, presence with last seen, reply lookup, and a new transport TsgcChatEventTransport with a documented JSON wire format, optimistic send with acks and retry, echo de-duplication and thread safe delivery, so any backend (HTTP, MQTT, custom sockets) can connect two or more chats.
 [+] : sgcChat: the chat view shows deleted and edited messages (edit time in the tooltip and accessible name), stopped AI answers, sending, sent, delivered, read and failed ticks with a Retry action, "read by N" in group chats, reaction chips that toggle the current user, reply quotes of deleted or not loaded messages, and clears a typing user after TypingTimeout; TsgcVCLChatPanel and TsgcFMXChatPanel get AI and Transport properties that route sending, stop, regenerate, edit, delete, reactions, typing and read receipts, and show the presence and last seen of the header user; TsgcChatConversation, TsgcChatAI, its providers and TsgcChatEventTransport are on the component palette.
 [+] : sgcChat: team chat over sgcWebSockets, a WebSocket transport (TsgcChatTransport_WebSocket on a TsgcWebSocketClient, reconnects with its WatchDog) and a relay server (TsgcChatServer_WebSocket on any sgcWebSockets server) with channels, welcome with the users online, history for late joiners, acks, presence offline on disconnect, frame validation and moderation, thread safe for services.
 [+] : sgcChat: chat users are now users of the sgcUICore presence model. The public API and the JSON files are unchanged, and the new Conversation.Presence property connects the avatar, avatar group and presence indicator controls to a conversation.
 [+] : sgcChat: the chat view draws avatars and status dots with the shared sgcUICore presence renderer. The panel header status dot uses the shared status colours, and dark and high contrast themes get their own status colours.
 [+] : sgcChat: spell checking in the chat input, new SpellChecker property of TsgcVCLChatInput, TsgcFMXChatInput and the chat panels.
 [*] : sgcChat, sgcPivotGrid: the AI demos use current model ids (claude-sonnet-5-5, gpt-6-luna, gemini-3.6-flash, grok-4.3, deepseek-flash), because the old ones are retired.
 [*] : sgcChat: a user lastSeen time with a +hh:mm or -hh:mm offset is now converted to UTC, and a malformed lastSeen value is read as unknown.
 [*] : sgcChat: Users.Assign raised EConvertError instead of copying the users.
 [*] : sgcChat: the input of a TsgcVCLChatPanel placed at design time with a size other than the default kept the default width until the window was resized.
 [*] : sgcChat: the Markdown viewer and the chat bubbles no longer show an empty gap above a first heading, the first block now starts at the top padding.
 [*] : sgcChat: the chat input placeholder is drawn with the input font at the position of the first typed line, on a single line with an ellipsis, so it is no longer cut at the bottom with larger fonts or DPI and it also shows in PaintTo and WM_PRINT captures.
 [+] : sgcChat: the VCL chat input memo follows the application zoom.
 [+] : sgcChat: the FMX markdown viewer, chat view, chat input and panel header follow the application zoom; a font set on the input memo is kept.

 [+] : sgcDashboard: new shared data layer, TsgcDashboardDataSource and TsgcDashboardDataView (group by, value columns and aggregate), bound to tiles through the DataSource property.
 [+] : sgcDashboard: new built-in tiles for sgcCharts, sgcGauges, sgcGrid, sgcPivotGrid and sgcMaps, on VCL and FireMonkey, with a tile registry (sgcDashboardRegisterTileClass).
 [+] : sgcDashboard: new cross-filtering between tiles (CrossFilterSource, CrossFilterTarget), a filter bar with removable chips, ClearFilters and OnFilterChanged (Registered edition).
 [+] : sgcDashboard: new responsive breakpoints (Breakpoints property, CompactCell and MediumCell on tiles, OnBreakpointChanged).
 [+] : sgcDashboard: new layout JSON version 2 with breakpoint cells and tile settings; version 1 layouts still load.
 [+] : sgcDashboard: new runtime designer (EditMode, undo and redo) to add, move, resize, configure and remove tiles at run time (Registered edition).
 [+] : sgcDashboard: Ask your dashboard now answers about chart, gauge, map and data tiles.
 [+] : sgcDashboard: TsgcDashboardDataSource follows its DataSet live (Live, default False, and Throttle), so new, changed and deleted rows reload the tiles and keep the cross filters.
 [+] : sgcDashboard: a dashboard can be published to the web. AsHTML, SaveToHTML and SaveToHTMLStream write a self contained HTML page with every visible tile as inline SVG, themed by HTMLOptions, on VCL and FireMonkey.
 [+] : sgcDashboard: new activity model TsgcDashboardActivityModel (unit sgcDashboard_Activity): who did what and when, with verbs, outcomes and before and after values per field for audit trails, actor names and colours from the sgcUICore presence model, load older paging, JSON load and save, and live JSON messages in Registered.
 [+] : sgcDashboard: new activity feed TsgcVCLActivityFeed and audit trail TsgcVCLAuditTrail for VCL: virtualized, grouped by day, relative times in 12 languages, filters by actor, verb, object type and text, load older paging, actor avatars from the presence model, before and after values per field in the audit trail, keyboard, clipboard, screen reader support and right to left.
 [+] : sgcDashboard: the activity feed and the audit trail are also available for FireMonkey (TsgcFMXActivityFeed, TsgcFMXAuditTrail).
 [+] : sgcDashboard: new Activity Feed and Audit Trail dashboard tiles (kinds activity and audit) for VCL and FireMonkey, with a search box, saved in the dashboard layout JSON.
 [+] : sgcDashboard: new TrendPolarity property on the KPI card (TsgcDashboardKPI, TsgcVCLKPICard, TsgcFMXKPICard) with ktpHigherIsBetter, ktpLowerIsBetter and ktpNeutral. Metrics where a rise is bad (failed tests, error rate, latency, cost) paint an up trend red and a down trend green. The arrow still follows Trend, and the default keeps the current colours.
 [+] : sgcDashboard: new tile launcher, TsgcVCLDashboardTileLauncher and TsgcFMXDashboardTileLauncher, a start menu style launcher with grouped tiles in four sizes (Small, Medium, Wide, Large) packed first fit, horizontal or vertical scrolling, badges, images, palette colours, keyboard navigation across groups, OnTileClick and accessibility as a list of buttons. The framework neutral model TsgcDashboardTileLauncher draws on any sgcUI canvas.
 [*] : sgcDashboard: fixed TsgcVCLDashboardTile child controls losing ParentFont when a non custom Theme is applied (streamed from a .dfm or created in code); they now keep following the parent font and take the theme text colour.
 [*] : sgcDashboard: the map tiles (TsgcVCLMap, TsgcFMXMap) are drawn in the dashboard HTML export, print and PDF instead of staying blank; the map controls get a public DrawTo method.
 [+] : sgcDashboard: the VCL dashboard, its tiles, KPI cards and filter bar chips follow the application zoom.
 [+] : sgcDashboard: the FMX dashboard follows the application zoom: the tile grid, tile headers, filter bar, Activity, Tile Launcher and Design panel grow with it, native child controls are scaled, and print, preview, PDF and publish to web keep the unzoomed size.

 [+] : sgcDiagram: new stencil libraries (flowchart, BPMN 2.0, UML, network and P&ID) with a stencil shape, stencil connector styles, new arrowheads and the DashDot dash.
 [+] : sgcDiagram: new swimlanes (pool and lane containers).
 [+] : sgcDiagram: new align, distribute, same size, z-order and flip commands, rulers with guides and a minimap.
 [+] : sgcDiagram: new mind map layout (TsgcDiagramMindMap) with Collapse and Expand.
 [+] : sgcDiagram: new import of draw.io, Visio (vsdx) and GraphML files (ImportFromFile, sgcDiagramImport) as one undo step (Registered edition).
 [+] : sgcDiagram: new live status binding (TsgcDiagramStatusBinding) with rules for fill, stroke, badge, blink and icon, and TsgcDiagramWSStatusSource to feed it from sgcWebSockets (Registered edition).
 [+] : sgcDiagram: new palette Libraries, SearchText and VisibleItemCount properties.
 [+] : sgcDiagram: faster connector routing while dragging, with a persistent obstacle grid and idle routing after the drop.
 [+] : sgcDiagram: new PlainDetail and PlainDetailTextSize properties on the VCL and FireMonkey diagram views, so zoomed out views of large diagrams paint plain boxes and lines and are much faster.
 [+] : sgcDiagram: live two way data binding. A DataSet source syncs the nodes by Id and keeps them while rows change (Throttle, X, Y, Width and Height fields, link DataSet or ParentField) and writes diagram changes back (WriteBack, OnBeforeWriteBack, OnWriteBack, OnWriteBackError).
 [+] : sgcDiagram: diagrams follow the ISA-101 suite preset with grey nodes, connectors, background and fixed stencil parts.
 [+] : sgcDiagram: the P&ID library is extended toward ISA-5.1 with motor, fan, agitator, cone roof and floating roof tanks, auxiliary and shared panel instrument bubbles, and a transit state on the valves.
 [+] : sgcDiagram: process states and animated pipes on the live status binding (Registered). Status rules set a node State (off, on, fault, open, closed, transit) and a connector Flow (stopped, forward, reverse). Flowing pipes move their dashes on the status ticker, faults get a mark, screen readers hear the state and the ISA-101 preset gives the colours.
 [+] : sgcDiagram: new import of Mermaid flowcharts (graph and flowchart headers, every node shape, link kind and label, chains, subgraphs as containers, classDef, class, style and linkStyle), laid out with the layered layout in the direction of the text (ImportFromFile and sgcDiagramImport with dgfMermaid, sgcDiagramImportMermaid). The import detects Mermaid text automatically (dgfAuto) and reports other Mermaid diagram types as warnings. Registered edition.
 [*] : sgcDiagram: ZoomToFit now keeps the captions inside the visible area.
 [*] : sgcDiagram: setting LineStyle on a connector now applies the dash and the arrowheads of the style.
 [*] : sgcDiagram: connectors are hidden together with their hidden nodes.
 [*] : sgcDiagram: faster re-routing after a node move, the router reuses its search memory and the partner search tests each route point once.
 [*] : sgcDiagram: zoom to fit and dragging nodes repaint faster on large diagrams. A drag frame keeps the unchanged content and restores only the tiles it touches, and sgcUICore caches the coverage of small and moved paths, with the same pixels as before.
 [/] : sgcDiagram: S_DIAGRAM_PALETTE_FLOWCHART, S_DIAGRAM_PALETTE_BASIC and S_DIAGRAM_MINIMAP_ANNOUNCE moved to the unit sgcDiagram_Strings. Add it to the uses clause if your code references them.
 [*] : sgcDiagram: C++Builder, sgcDiagram_Lang.res was missing from the C++ library folders, so C++ projects using sgcDiagram failed to link.
 [*] : sgcDiagram: C++Builder 13 Win64x, the 64-bit IDE no longer raises an access violation in rtl370.bpl when it registers the dclsgcDiagramC13 package (TsgcDiagramDataBinding).

 [+] : sgcEditors: new button edit, search edit, masked edit, currency edit, multi-column lookup edit and memo, on VCL and FireMonkey.
 [+] : sgcEditors: new data-aware versions of the button, masked, currency, memo and lookup edits (Registered edition).
 [+] : sgcEditors: new check group (TsgcVCLCheckGroup), a set of check boxes in columns whose checked items are read and written as one Value (item values, captions, indexes, a states string or an integer bitmask).
 [+] : sgcEditors: new data-aware check group (TsgcVCLDBCheckGroup) that stores the checked items in a string or integer field (Registered edition).
 [+] : sgcEditors: new FMX check group (TsgcFMXCheckGroup) and data-aware TsgcFMXDBCheckGroup.
 [+] : sgcEditors: new radio group control (TsgcVCLRadioGroup, TsgcFMXRadioGroup) with the data aware TsgcVCLDBRadioGroup and TsgcFMXDBRadioGroup.
 [+] : sgcEditors: check group items can show a colour swatch (Color) and an icon (ImageIndex with the new Images property).
 [+] : sgcEditors: All and None links in the check group header (ShowCheckAll) that check or uncheck every item.
 [+] : sgcEditors: new NumPad for touch panels and HMI screens. TsgcVCLNumPad and TsgcFMXNumPad are docked keypads, TsgcVCLNumPadPopup and TsgcFMXNumPadPopup open the pad as a drop-down under its associate control (AutoPopup on tap). Digits, sign, decimal separator, backspace, clear, OK and cancel, the range and decimals of the target (ShowLimits), right to left layout, themes, high contrast, keyboard and UI Automation. The pad commits to the spin edit, the currency edit, a standard edit and any IsgcUINumericInput control.
 [+] : sgcEditors: new layout control (TsgcVCLLayoutControl, TsgcFMXLayoutControl) that arranges labels and editors in groups, tabbed groups and splitters, with auto layout, right to left, themes, and the layout saved to and restored from JSON. Every edition (in Community as code, with no palette component).
 [+] : sgcEditors: new data form (TsgcVCLDataForm, TsgcFMXDataForm) that builds a validated edit form from a TDataSet or from a class through RTTI, with lookups, choices, groups and tabs, the validation summary, a navigator and Smart Paste, which fills every field from clipboard text through the sgcUICore AI layer or a rule based parser (Registered edition).
 [+] : sgcEditors: new property grid (TsgcVCLPropertyGrid, TsgcFMXPropertyGrid), an object inspector for the published properties of any object with categorized and alphabetical views, search, a description pane, nested objects and collections, editors for text, numbers, booleans, enumerations, sets, colours, fonts and dates, custom rows, and multi-object selection in the Registered edition. New demos PropertyGrid and PropertyGridFMX, also for C++Builder.
 [+] : sgcEditors: spell checking in the memo, new SpellChecker property of TsgcVCLMemo, TsgcFMXMemo and the data-aware memos, with red wavy underlines on VCL and the suggestions menu on VCL and FireMonkey. New demos SpellCheck and SpellCheckFMX, also for C++Builder.
 [+] : sgcEditors: new on-screen keyboard, TsgcVCLKeyboard and TsgcFMXKeyboard (docked) with TsgcVCLKeyboardPopup and TsgcFMXKeyboardPopup (drop-down), built on the NumPad input path: letters, symbols and numeric pages, Shift, Caps Lock, AltGr, dead keys, ten built in layouts (en-US, en-GB, es-ES, fr-FR, de-DE, it-IT, pt-BR, nl-NL, pl-PL, tr-TR) plus custom layouts, follow focus or Associate, AutoPopup, themes, right to left and accessibility.
 [+] : sgcEditors: new toggle switch, TsgcVCLToggleSwitch and TsgcFMXToggleSwitch, with Checked, OnChange and OnChanging (veto), captions left or right, ShowText with On and Off texts inside the track, ReadOnly, an animated thumb, drag, keyboard and right to left support, theme colours and the Toggle pattern for accessibility. The framework neutral model TsgcEditorsToggleSwitch draws on any sgcUI canvas.
 [+] : sgcEditors: new IP address edit, TsgcVCLIPAddressEdit and TsgcFMXIPAddressEdit, with IPv4 octet fields (dot and auto advance, clamping, paste of a full address) or an IPv6 field normalized to the RFC 5952 canonical form, Address, Octets, IsValid, Required with the theme error frame, keyboard and right to left support and the Value pattern for accessibility.
 [+] : sgcEditors: new time span edit, TsgcVCLTimeSpanEdit and TsgcFMXTimeSpanEdit, with Value in milliseconds, a configurable set of days, hours, minutes, seconds and milliseconds segments, clock or units display, MinValue, MaxValue, AllowNegative, Increment, auto repeating spin buttons, keyboard and wheel stepping with carry and the RangeValue pattern for accessibility.
 [+] : sgcEditors: new font picker, TsgcVCLFontPicker and TsgcFMXFontPicker, a drop-down of the installed font families with type-ahead filtering, a preview of each family on Windows, PreviewText, a recent fonts section (RecentCount, RecentFonts), a fixed pitch filter, an application assigned Fonts list and combo box accessibility.
 [+] : sgcEditors: new checked list box, TsgcVCLCheckListBox and TsgcFMXCheckListBox, with Checked, State (grayed with AllowGrayed) and ItemEnabled per item, a tri-state Select all row, a filter box that keeps the check states, CheckAll, UncheckAll, CheckedCount, OnClickCheck, virtualized painting for large lists and list item accessibility.
 [+] : sgcEditors: new dual list box, TsgcVCLDualListBox and TsgcFMXDualListBox, with AvailableItems and SelectedItems lists, move, move all and reorder buttons, multi selection, double click and drag and drop between and inside the lists, SortAvailable, filter boxes, OnMoving (veto) and one OnChange per operation, keyboard, right to left and accessibility support.
 [*] : sgcEditors: the text box inside the editors kept its light colours after the theme changed to dark at runtime (VCL and FireMonkey).
 [*] : sgcEditors: the range slider, rating and spin edit (VCL and FMX) no longer fire OnChange for the values applied while the form streams in or from Loaded.
 [*] : sgcEditors: the month calendar and the date, time and date-time pickers (VCL and FMX) follow the global FormatSettings until FormatSettings is assigned, so a language set after the control is created shows its month and day names.
 [*] : sgcEditors: on VCL the screen readers read the label of an editor (spin, date, token, button, search, mask, currency, lookup, color, DB and memo) instead of its value when the inner edit has the focus.
 [*] : sgcEditors: freeing a focused VCL editor raised an access violation, because the inner edit lost the focus after the editor model was already freed.
 [*] : sgcEditors: FMX, fixed an access violation when a TEdit painted for the first time after an sgcEditors FMX editor was freed (Delphi 13, the FMX style cache kept the paint handler of the freed inner edit).
 [*] : sgcEditors: in TsgcVCLDataForm and TsgcFMXDataForm a choice field shown as a radio group kept the default radio group height, leaving empty space below the options; it is now sized to its rows.
 [*] : sgcEditors: fixed TsgcFMXMemo with WordWrap keeping the wrap width it had when its style was first applied, so a memo made wider (Align, Anchors or a resize) still broke its lines at the old width. 
 [*] : sgcEditors: TsgcVCLMemo and TsgcFMXMemo now recolour their inner memo when the application theme changes and the Theme property is left at its default.
 [+] : sgcEditors: TsgcVCLDBLookupEdit and TsgcFMXDBLookupEdit publish Items, ColumnDelimiter, KeyColumn and DisplayColumn for a fixed value list used when ListSource is not assigned.
 [*] : sgcEditors: the DB lookup edits no longer replace the Items loaded from the form when no ListSource is assigned.
 [+] : sgcEditors: design time editor for the Items of the lookup edits, a grid with one column per value.
 [+] : sgcEditors: new PickOnly property of the lookup edits (VCL, FMX and data-aware), a drop-down list mode where typing jumps to the matching item, a click opens the list and Delete clears the value.
 [+] : sgcEditors: the date and date-time pickers accept dates typed with digits only (15102026, 151026, 1510), split in the order of the display format.
 [+] : sgcEditors: new AllowDayOnly, ClampInvalidDay, DayStepKeys and TwoDigitYearPivot properties and OnShortcutKey event in the date and date-time pickers (VCL, FMX and data-aware).
 [+] : sgcEditors: optional Today and Clear buttons in the drop-down calendar of the date and date-time pickers (ShowTodayButton, ShowClearButton).
 [+] : sgcEditors: new date range picker, TsgcVCLDateRangePicker and TsgcFMXDateRangePicker, with a range calendar drop-down and presets (Today, Yesterday, This week, Last week, This month, Last month, This year and custom presets), and the data-aware TsgcVCLDBDateRangePicker and TsgcFMXDBDateRangePicker with StartDataField and EndDataField (Registered edition).
 [+] : sgcEditors: new check box, TsgcVCLCheckBox and TsgcFMXCheckBox, drawn with the theme, with a wrapping caption on either side, AllowGrayed with a third state, OnChanging, Smart Paste and the Toggle pattern for accessibility.
 [+] : sgcEditors: new data-aware toggle switch and check box, TsgcVCLDBToggleSwitch, TsgcFMXDBToggleSwitch, TsgcVCLDBCheckBox and TsgcFMXDBCheckBox, with ValueChecked and ValueUnchecked lists as in TDBCheckBox (Registered edition).
 [+] : sgcEditors: the toggle switch publishes its value to Smart Paste.
 [+] : sgcEditors: new card container, TsgcVCLCard, that hosts any child controls with rounded corners, an optional drop shadow, theme colours with dark mode, an optional header with caption and icon, and padding.
 [*] : sgcEditors: the text of the single line VCL editors is now vertically centred, the inner edit height is the real line height of the font.
 [+] : sgcEditors: the drop-downs and the Keyboard and NumPad popups open at the application zoom; an open drop-down closes when the zoom changes.
 [+] : sgcEditors: the FMX editors, Keyboard and NumPad follow the application zoom: layout, mouse mapping, inner edit and memo, drop-downs and accessible bounds scale with it, open drop-downs and popups close on a zoom change, and exports keep the unzoomed size.

 [+] : sgcGauges: gauge skins. The Skin and SkinData properties of every gauge recolour the face, bezel, needle, ticks and text; the built-in skins (Classic, Modern, Industrial, ISA101, Dark) can be extended with sgcGaugesRegisterSkin and set application wide with sgcGaugesSetDefaultSkin. High contrast always wins and without a skin the gauges look as before.
 [+] : sgcGauges: new input gauges TsgcVCLKnobGauge, TsgcVCLSliderGauge, TsgcVCLToggleSwitchGauge and TsgcVCLPushButtonGauge (momentary or latching) and the FireMonkey twins, with Step and detent snapping, keyboard, pointer, touch and wheel input, ReadOnly, OnChange for user changes only, right to left mirroring, UI Automation slider, toggle and invoke support and palette icons.
 [+] : sgcGauges: new non visual TsgcGaugeDataLink shows a DataSet field on any gauge, VCL or FireMonkey (DataSource, DataField, PointerIndex, Animate, ReadOnly), and in the Registered edition writes the changes of an input gauge back to the field (OnBeforeWriteBack, OnWriteBack, OnWriteBackError).
 [+] : sgcGauges: gauges follow the ISA-101 suite preset and paint the ISA101 skin unless the gauge or the application sets another skin.
 [+] : sgcGauges: new tank and vessel gauge TsgcVCLTankGauge and TsgcFMXTankGauge (model TsgcTankGauge) with vertical, horizontal, cone bottom and sphere shapes, HH, H, L and LL limit marks with hysteresis and alarm colouring, the level as a percent or in engineering units, the gauge animation, skins, the ISA-101 preset, high contrast, printing and UI Automation.
 [+] : sgcGauges: new process symbol gauge TsgcVCLSymbolGauge and TsgcFMXSymbolGauge (model TsgcSymbolGauge) for valve, pump, motor, fan, heat exchanger and sensor with the states off, on, fault, open, closed and transit. Pumps and fans spin on the gauge animation clock, faults flash and get a mark, and the ISA-101 preset, high contrast, printing and UI Automation are supported.
 [+] : sgcGauges: the gauge bridge (sgcGaugesWS MQTT, WebSocket and SSE sources) drives the new tank and process symbol gauges. TsgcGaugeFeedBinding gets the new ValueMap property, key=number lines that turn a text or a plant code into the gauge value (0=4 and 1=3 make a PLC bit close and open a valve), and a symbol gauge accepts its state names (off, on, fault, open, closed, transit) with no map.
 [+] : sgcGauges: the VCL and FireMonkey input gauge hosts implement IsgcUINumericInput, so the sgcEditors NumPad sets the value of a knob or a slider as a user change (snapped and clamped by the model, OnChange and the data link write back fire).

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
 [+] : sgcGrid: card templates (Registered): CardOptions.Template places text, field and image items anywhere on the card, anchored to its edges, with {FieldName} tokens in the text, so a card can show several fields on one line and images on both sides.
 [+] : sgcGrid: card styles (Registered): CardOptions.Style sets the corner radius, colours, border and padding of the cards, the new OnGetCardStyle event colours each card and the new OnCardItemClick event reports a click or tap on a template item. CardWidth 0 stretches the cards to the view width.
 [+] : sgcGrid: FireMonkey swipe actions (Registered): SwipeActions shows buttons behind a card swiped left or right, with the new OnSwipeAction and OnCardSwipe events.
 [+] : sgcGrid: FireMonkey kinetic scrolling (new KineticScrolling property, on by default): a touch pan follows the finger pixel by pixel and keeps gliding after the finger lifts.
 [+] : sgcGrid: FireMonkey overlay scroll bars (new ScrollBarStyle property): on Android and iOS the grid shows a thin scroll bar over the content that fades out when scrolling stops. Desktop applications keep the classic bars.
 [+] : sgcGrid: the images of a FireMonkey image list keep their 2x and 3x bitmaps, so image cells, card images and header glyphs stay sharp on high density screens.
 [+] : sgcGrid: detail cards (Registered): with Detail active, the new gctExpander template item opens the detail rows of a card right under it, as smaller cards with their own template and style (CardOptions.Detail) joined by tree lines. ExpandDetail, CollapseDetail, OnDetailExpandChange and OnDetailCellClick also work in the card view.
 [+] : sgcGrid: new OnGetCardItem event (Registered) changes the text, image, colour or visibility of every card template item per record, and the new TsgcGridData.FieldValue reads a field of a row by name.
 [+] : sgcGrid: new demo CardTemplateFMX, a phone list of rounded record cards with images, swipe actions, tap to print and detail cards with the tests of each sample, for Android and Windows.
 [+] : sgcGrid: new ISA-18.2 alarm list. TsgcGridAlarmModel holds the alarms the application raises, with priorities 1 to 4, the states unacknowledged active, acknowledged active, unacknowledged return to normal, normal, shelved and suppressed, the Acknowledge, Acknowledge all, Shelve, Unshelve and Suppress commands, filters, a sound hook and JSON and CSV export. The acknowledge log is in the Registered edition.
 [+] : sgcGrid: new TsgcGridAlarmLink shows an alarm model in a VCL or FireMonkey grid with priority row colours (ISA-101 preset aware), blinking unacknowledged rows and shelve expiry. TsgcVCLGridAlarmMenu and TsgcFMXGridAlarmMenu add Acknowledge, Acknowledge all, Shelve (15 minutes, 1 hour, 8 hours) and Unshelve on the selected alarms.
 [+] : sgcGrid: new TsgcGridLogModel (unit sgcGrid_Log), a thread safe ring buffer log model (levels trace to fatal, source, message, properties) with level, source and text filters, batched change notices and text, JSON and CSV export; live JSON messages in Registered.
 [+] : sgcGrid: new TsgcGridLogLink (unit sgcGrid_LogLink), a log viewer on any VCL or FMX grid: level colours from the theme, text and regular expression highlights, follow tail that pauses when the user scrolls up, pause and resume, copy lines, with the visible lines kept in place while new lines arrive.
 [+] : sgcGrid: new IsgcGridViewportHost interface on the VCL and FMX grids tells whether the last row is visible, scrolls to the end, and keeps the visible rows in place when a virtual source drops its oldest rows.
 [+] : sgcGrid: TsgcGridLogModel implements IsgcUILiveTarget (Registered), so a live data source can feed it log messages.
 [+] : sgcGrid: spell checking in the in-place text and memo editors, new SpellChecker property of the grid and SpellCheck property of the columns.
 [+] : sgcGrid: new filter builder, TsgcVCLFilterBuilder and TsgcFMXFilterBuilder, to build nested AND and OR filters with add, remove and move, operators per column type, a readable text form, keyboard, screen reader support, themes, high DPI and right to left.
 [+] : sgcGrid: the filter builder applies to the grid as column filters when it can, or as a filter condition of the grid data otherwise, reaches the DataSet through TsgcGridSource_DataSet.ApplyFilter, and loads the current grid filter and the filters of TsgcGridAI.
 [+] : sgcGrid: server mode sends the filter builder condition to the database as part of the WHERE clause, with bound parameters (Registered edition).
 [+] : sgcGrid: new filter builder dialog, sgcVCLFilterBuilderExecute and sgcFMXFilterBuilderExecute, with OK, Cancel and Clear.
 [+] : sgcGrid: the Clear all filters command of the column header menu also clears the filter builder condition.
 [+] : sgcGrid: new FilterBuilder demos for VCL, FireMonkey and C++Builder.
 [+] : sgcGrid: Excel mode formulas run on the new sgcUICore formula engine, with 211 functions, recalculation of the dependent cells only, and dynamic array formulas through the new DynamicArrays property of TsgcGridData and TsgcGridWorkbook (spill ranges, #SPILL! and A1# references).
 [+] : sgcGrid: defined names in the workbook (TsgcGridWorkbook.Names), usable in the formulas of every sheet and loaded from and saved to XLSX.
 [+] : sgcGrid: new QuotePrefix property of TsgcGridCellFormat. A value typed with a leading apostrophe ('=1+1, '007) stays text instead of becoming a formula or a number, as in Excel, and the flag is read from and written to XLSX.
 [+] : sgcGrid: new FrozenRows property of TsgcVCLGrid, TsgcFMXGrid and the grid renderer, the top rows stay in place while the grid scrolls.
 [+] : sgcGrid: new OnEditorChange event of TsgcVCLGrid and TsgcFMXGrid, raised when the text of the in-place editor changes.
 [+] : sgcGrid: XLSX import and export of dynamic array formulas, array formulas, the _xlfn and _xlws function prefixes, frozen panes, and the width of every column, also of the columns past the used range.
 [+] : sgcGrid: new XLSX extension point (TsgcGridXLSXExtension, TsgcGridWorkbook.XLSXExtension) to read and write extra sheet parts, such as charts, while a workbook is loaded or saved.
 [*] : sgcGrid, sgcNavigation, sgcPivotGrid: the VCL filter popup, command palette and field list popup now draw their border in the theme colour.
 [*] : sgcGrid: SyncCursor moves the DataSet record when the user selects a row also when WriteBack is disabled (before, the DataSet followed the grid only with WriteBack enabled).
 [*] : sgcGrid: a cell holding image bytes now detects a changed image when the row is reloaded.
 [*] : sgcGrid: a double click on the header resize zone, the header or the empty area of the VCL grid no longer raises OnCellDblClick, or opens the editor, for the cell clicked before.
 [*] : sgcGrid: with an application font set (sgcUISetDefaultFontName), the group panel chips, drag chip, find panel, sheet tabs, header best fit and header hint measured with the built-in Roboto instead of the drawn font, so a caption such as "Parte" was truncated (#2725).
 [*] : sgcGrid: VCL and FMX grid accessibility, selecting a row or a cell through the accessibility provider now works in the single selection modes (gsmRow, gsmCell) and selects like a mouse click (focus, selection, OnSelectionChange), and the Selected and Focused states are current when no UI Automation client is listening.
 [*] : sgcGrid: VCL and FMX grid accessibility, the provider exposes the rows the grid shows after a scroll, a filter, a group or tree collapse and a resize when no UI Automation client is listening (it used the scroll position of its last state refresh).
 [*] : sgcGrid: the FMX image preview popup is placed below the mouse point instead of at the cursor position, so it no longer opens with a wrong size or at a random place when the cursor position cannot be read (locked or disconnected session).
 [*] : sgcGrid: fixed Delphi 2007 and C++Builder 2007 design packages failing to load because sgcGridVCL contained the GIFImg unit of vclimg100.
 [/] : sgcGrid: in Excel mode the XLSX import and export follow the Excel sheet layout, so row 1 of the sheet is a data row and no header row is written. A file saved by an older sgcGrid (no docProps/app.xml, a frozen first row of text) still loads with that row as the column captions.
 [+] : sgcGrid: new RowCellNavigation property of TsgcVCLGrid and TsgcFMXGrid. With SelectionMode gsmRow the whole row stays selected and a focused cell, framed as in gsmCell, moves between the columns of the row: Left, Right, Home, End and a mouse click move it to another column, Up, Down, PgUp and PgDn keep the column, and F2 and in place editing work on the focused cell. The grid renderer draws the frame with the new RowCellFocus option.
 [*] : sgcGrid: fixed the FMX column filter popup, the column chooser and the cell image preview popup drawn without a background (transparent). They now use the FMX combopopupstyle, the style of the TComboBox drop down, so they show the platform background on Windows, macOS, iOS and Android.

 [+] : sgcGrid: new data bars and colour scales in the format rules (Kind gfkDataBar and gfkColorScale) with automatic or fixed ranges, negative bars, solid or gradient fill, right to left and high contrast, also in print and PDF.
 [+] : sgcGrid: new declarative validation per column (Validation with Required, MinValue, MaxValue, EditMask, Pattern and ErrorText), checked on commit and on paste before OnValidate, with an error marker and hint in the cell and ShowValidationErrors to mark existing values that break a rule.
 [+] : sgcGrid: new HTML and Word export (SaveToHTML, SaveToDOCX) with group rows, summaries, bands, colours and right to left. Word export needs the Registered edition.
 [+] : sgcGrid: new CSV and JSON export as shown (SaveToCSV, SaveToJSON, and the gioGroupRows, gioGroupFooters and gioFooter options of GridSaveToCSV and GridSaveToJSON) with group rows, group summaries and the footer.
 [+] : sgcGrid: new cell merging (CellMerging per column) that merges equal adjacent values, also in print, PDF and XLSX (merged ranges).
 [+] : sgcGrid: new preview row (ShowPreview, PreviewColumn, PreviewLines, PreviewIndent, PreviewExport): a memo text drawn under each data row across all columns, also in print, PDF, XLSX, HTML and Word, and read by screen readers.
 [+] : sgcGrid: new pinned rows at the top or the bottom of the grid (PinRow, UnpinRow, ClearPinnedRows, GetPinnedRows, OnRowPinned), saved in the layout.
 [+] : sgcGrid: new row reordering by drag and with Ctrl+Shift+Up and Ctrl+Shift+Down (AllowRowMove, MoveRow, MoveRows, OnRowMoving, OnRowMoved), with undo.
 [+] : sgcGrid: new importer for cxGrid, DBGridEh and TDBGrid (TsgcGridImporter) that turns a DFM into columns and a layout and lists what could not be mapped, with the design time verbs "Import from a grid on this form" and "Import from a DFM file" and the sgcGridMigrate command line tool.
 [+] : sgcGrid: new TsgcGridHTML component (sgcGridWS) that shows the grid in the browser through sgcHTML with the same layout, server paging and sorting and throttled live updates.
 [+] : sgcGrid: touch on the VCL grid (Delphi 2010 and later): finger pan with inertia (KineticScrolling) and swipe actions in card view (SwipeActions, OnCardSwipe, OnSwipeAction), as in FireMonkey.
 [*] : sgcGrid: fixed the Community edition failing to compile sgcGrid_Render because RenderFrame, HitTestFrame and FrozenLineCount were declared only for the Registered edition.
 [*] : sgcGrid: an empty SwipeActions collection of TsgcFMXGrid is no longer written to the form file.
 [+] : sgcGrid: when the application zoom changes, the in-place editors, the filter row and the find box take the new font and bounds, the sheet rename ends and the filter and column chooser popups close.
 [+] : sgcGrid: the FMX grid follows the application zoom: layout in logical pixels, mouse and touch mapped through the zoom, cell editors, filter row, find box and sheet rename take the zoomed font and bounds; the filter popup, column chooser, image preview and filter builder are sized with the zoom.
 [*] : sgcGrid: the VCL filter popup and the column chooser follow the theme of the grid (dark, light and high contrast): background, value list, counts, check boxes, selection, conditions, buttons and scroll bars no longer stay light in a dark application.
 [+] : sgcMaps: new Theme property on the VCL and FireMonkey maps; zoom buttons, compass, layer switcher, scale bar, attribution and popups follow the theme.
 [+] : sgcMaps: new packages for the FireMonkey map on macOS, iOS and Android and for the core units on Linux64, from Delphi 10.4.
 [+] : sgcMaps: new WMS and WMTS tile sources.
 [+] : sgcMaps: new PMTiles tile source for local files and HTTP range requests (Registered edition).
 [+] : sgcMaps: new shapefile import and WKT read and write.
 [+] : sgcMaps: vector tile road names are drawn along the streets, following the street direction and the map rotation (symbol-placement line and line-center).
 [*] : sgcMaps: fixed the FMX map not publishing Position, Size, Margins, Padding and the other standard FMX control properties and events, so it could not be moved or sized in the form designer and loading a form with Position raised EReadError.
 [/] : sgcMaps: the package is split into sgcMaps (core), sgcMapsVCL and sgcMapsFMX runtime packages with their design packages; projects that list the sgcMaps runtime package must also add sgcMapsVCL or sgcMapsFMX.
 [*] : sgcMaps: fixed a C++Builder Win64 application with runtime packages crashing with an access violation, instead of raising a catchable exception, when the WMS or WMTS capabilities, a GPX file or a KML file is invalid XML or not a document of that kind.

 [+] : sgcNavigation: new tree mode (Depth property, nbmTree) with Filter, FilterMode (contains or fuzzy), ShowSearch, ExpandAll and CollapseAll.
 [+] : sgcNavigation: new tabs (TsgcVCLNavigationTabs, TsgcFMXNavigationTabs) with close, pin, modified marker, reorder, tear-off, new and list buttons (reorder, pin and tear-off in the Registered edition).
 [+] : sgcNavigation: new breadcrumb (TsgcVCLNavigationBreadcrumb, TsgcFMXNavigationBreadcrumb) with overflow menu, child lists and path edit mode (edit mode in the Registered edition).
 [+] : sgcNavigation: new command palette (TsgcVCLCommandPalette, TsgcFMXCommandPalette) with fuzzy search, recent commands and command sources (Registered edition).
 [+] : sgcNavigation: new docking manager, TsgcVCLDockManager and TsgcFMXDockManager (Registered): docked tool panels and tabbed documents that host your own controls, drag and drop with drop guides and a preview, splitters, auto hide strips with sliding flyouts, floating windows (desktop platforms), document groups, dock keys (Ctrl+F6, Alt+F7, Shift+Esc, Alt+Minus), panel menus, right to left, HiDPI and screen reader support.
 [+] : sgcNavigation: the docking manager saves and restores layouts as JSON (SaveLayout and LoadLayout with strings, streams and files) and recreates panels through OnRestorePanel; the docking texts are translated into 11 languages.
 [+] : sgcNavigation: new DockingShell demos for VCL, FireMonkey and C++Builder.
 [+] : sgcNavigation: footer section in the navigation bar: items with Placement = nipFooter are pinned at the bottom of the bar, after a divider.
 [+] : sgcNavigation: menu button at the top of the navigation bar (ShowMenuButton) that collapses and expands the sidebar.
 [+] : sgcNavigation: the tabs show the Hint of the tab under the mouse, and assigning ActiveIndex in code now fires OnTabChange.
 [+] : sgcNavigation: new EditReadOnly property in the breadcrumb, the path edit mode still opens to select and copy the path, but it cannot be edited.
 [+] : sgcNavigation: the tabs can be placed on the bottom, left or right edge (TabPosition). On the left and right edges the captions are horizontal or rotated (TabTextOrientation), and TabHeight sets the height of the stacked side tabs and of every row.
 [+] : sgcNavigation: the tabs can wrap into several rows (MultiLine) instead of scrolling, and the tabs size themselves to show every row.
 [+] : sgcNavigation: every tab can have its own background colour (Color), and the active tab can use its own font size, weight and colour (ActiveTabFont).
 [+] : sgcNavigation: new OnTabChanging event in the tabs, it fires before the user selects another tab and can cancel the change.
 [+] : sgcNavigation: new notebooks TsgcVCLNavigationNotebook and TsgcFMXNavigationNotebook with pages (TsgcVCLNavigationNotebookPage, TsgcFMXNavigationNotebookPage) where the controls are dropped at design time, a component editor to add, delete and browse the pages, OnPageChanging and OnPageChange events, a tab colour per page and PageUsesTabColor.
 [+] : sgcNavigation: new Notebook demos for Delphi VCL, FireMonkey and C++Builder.
 [+] : sgcNavigation: new notification model TsgcNotificationModel (unit sgcNavigation_Notification): notifications with title, body, severity, time, read state, actions, group and source, unread count, mark read, mark all read and dismiss, JSON load and save, and live JSON messages in Registered.
 [+] : sgcNavigation: new notification preferences TsgcNotificationPreferences (unit sgcNavigation_NotifyPrefs): channels (in app, toast, email, push) per category with defaults, saved as JSON compatible with the sgcHTML notification preferences.
 [+] : sgcNavigation: new toast manager TsgcVCLToastManager: stacked toasts at a corner of the form or the screen that never take the focus, auto hide with pause on hover, action buttons, severity colours from the theme, screen reader announcements, right to left, and toasts for new notifications of a TsgcNotificationModel filtered by the notification preferences.
 [+] : sgcNavigation: the toast manager is also available for FireMonkey (TsgcFMXToastManager), with the toasts drawn inside the form.
 [+] : sgcNavigation: new notification inbox TsgcVCLNotificationInbox: a virtualized list of the notifications of a TsgcNotificationModel grouped by day, read and unread state, All and Unread filters plus group and severity filters, mark all read, dismiss, action buttons, keyboard, screen reader support and right to left.
 [+] : sgcNavigation: new notification preferences editor TsgcVCLNotificationPrefsEditor: a grid of categories and channels (in app, toast, email, push) with check boxes bound to TsgcNotificationPreferences, keyboard, screen reader support and right to left.
 [+] : sgcNavigation: the notification inbox is also available for FireMonkey (TsgcFMXNotificationInbox).
 [+] : sgcNavigation: the notification preferences editor is also available for FireMonkey (TsgcFMXNotificationPrefsEditor).
 [+] : sgcNavigation: new themed task dialog, TsgcVCLTaskDialog and TsgcFMXTaskDialog, with main instruction, content, icon, custom buttons, command links, radio buttons, a verification check box, expandable details, footer, progress bar, input fields, default and cancel buttons and a timeout with countdown, in the sgcUI theme presets, high contrast, right to left and high DPI, with keyboard access keys, Ctrl+C to copy the text and screen reader support.
 [+] : sgcNavigation: new themed message and input boxes, sgcVCLMessageDlg, sgcVCLShowMessage, sgcVCLInputQuery, sgcVCLInputBox and their FireMonkey twins, drop-in replacements of MessageDlg, ShowMessage, InputQuery and InputBox with the same arguments, asynchronous on Android and iOS.
 [+] : sgcNavigation: new busy overlay, TsgcVCLBusyOverlay and TsgcFMXBusyOverlay, that dims a form or a control, blocks its input and shows a spinner or a progress ring with a message and an optional Cancel button, with nested BeginBusy and EndBusy calls and a Run method that runs your code in a background thread.
 [+] : sgcNavigation: new splash screen, TsgcVCLSplashScreen and TsgcFMXSplashScreen, with logo, title, version, message and progress bar, that shows while the main form is created and fades out.
 [+] : sgcNavigation: new Dialogs demos for VCL, FireMonkey and C++Builder.
 [+] : sgcNavigation: new tabbed form, TsgcVCLNavigationTabbedForm and TsgcFMXNavigationTabbedForm, that puts the tabs of TsgcVCLNavigationTabs or TsgcFMXNavigationTabs in the themed title bar of the form, browser style, with the new tab button, empty title bar space to drag the window, and in the Registered edition tear off of a tab into a new window or onto another tabbed form (TearOffMode, OnCreateTearOffForm). The FireMonkey frame applies on Windows. New TabbedForm demos for VCL, FireMonkey and C++Builder.
 [*] : sgcNavigation, sgcToolbar: the breadcrumb path editor and the ribbon edit showed a 3D Windows border; they now draw a 1 px frame in the theme colour.
 [*] : sgcNavigation: fixed the Community edition build, which failed with undeclared identifiers in sgcNavigation_Model.pas.
 [*] : sgcNavigation: a flat navigation without groups reports a List role to screen readers instead of a Tree role, as its items do.
 [*] : sgcNavigation: the VCL notebook no longer paints its background over the active page, and the notebook and its pages follow the application theme (no light flash in a dark theme).
 [+] : sgcNavigation: custom header tabs in the notification inbox (Tabs, ActiveTab, OnTabChange, OnFilterItem), with tab kinds for all, unread, dismissed and custom items, filters by group and severity and an optional counter per tab.
 [+] : sgcNavigation: the notification model keeps dismissed notifications when KeepDismissed is True (Dismissed item flag), so a dismissed tab can list them and Restore brings one back; their toasts close on dismiss.
 [+] : sgcNavigation: new OnDismissQuery and OnMarkReadQuery events in the notification inbox, a CanDismiss item property and a RowButton per tab (dismiss, restore, custom or none) with OnRowButtonClick. Screen readers announce every tab and the restore button.
 [*] : sgcNavigation: a group header of the navigation bar did not paint its ImageIndex image.
 [+] : sgcNavigation: the toasts, the command palette, the floating windows of the dock manager and the breadcrumb editor follow the application zoom (sgcUISetApplicationZoom).
 [+] : sgcNavigation: the FMX Toast, Busy, Splash, Dialog, Dock, Command Palette, Tabs, Breadcrumb, TabbedForm, Notification Inbox and Notification Preferences follow the application zoom.

 [+] : sgcPDF: new UseUITheme property on the VCL and FireMonkey PDF viewer, thumbnail, outline and comments views; with the sgcUIPDF package the page background, panes and annotation popup follow the sgcUI theme.
 [+] : sgcPDF: new GetLayers overload on TsgcPDFRenderer and the VCL and FMX viewers that returns the layer object numbers in an array.
 [+] : sgcPDF: the viewers now show a localized page placeholder ("Page %d") while a page renders.
 [+] : sgcPDF: new OnPaintPage and OnPageMouseDown events in the VCL and FMX viewers, and their drag and drop events (and the FMX mouse events) are now published, to place items such as signature stamps on the pages (drag, move and read back their PDF position).
 [+] : sgcPDF: new fit height zoom mode on the VCL and FireMonkey viewers (zmFitHeight, fzmFitHeight) and new TsgcPDFViewer.ZoomFitHeight method.
 [+] : sgcPDF: new ViewRotation property and RotateLeft and RotateRight methods on the PDF viewers (VCL, FireMonkey and TsgcPDFViewer) turn the view of every page 90 degrees at a time.
 [+] : sgcPDF: new PrintDialog method on the VCL and FireMonkey PDF viewers shows the print dialog (printer, page range, copies and collate) and prints the chosen pages; it returns False when the dialog is cancelled.
 [+] : sgcPDF: the FireMonkey PDF viewer can print (new Print method) on Windows and macOS.
 [+] : sgcPDF: the PDF viewer demos have new fit height, rotate and print dialog buttons.
 [+] : sgcPDF: new signature pad, TsgcPDFSignaturePad and TsgcPDFSignaturePadFMX, that captures a handwritten signature with pen pressure, velocity based width, smoothing and undo and redo, exports it as PNG, SVG or JSON, and puts it into the visible appearance of a PDF signature as vector ink and image (ApplyToSignature). New SignaturePad demos for VCL, FireMonkey and C++Builder.
 [+] : sgcPDF: new image viewer and editor, TsgcPDFImageEditor and TsgcPDFImageEditorFMX, with zoom, pan and fit, rotate, flip and crop, pen, line, arrow, rectangle, ellipse, text and highlight annotations, undo and redo, save as PNG, JPEG or BMP, export to PDF with vector annotations, edits saved as JSON and a read only viewer mode. New ImageEditor demos for VCL, FireMonkey and C++Builder. 
 [+] : sgcPDF: custom document information properties (Info.CustomProperties, SetCustomProperty, GetCustomProperty, HasCustomProperty, DeleteCustomProperty, ClearCustomProperties), read when a file is loaded and kept by full and incremental saves.
 [+] : sgcPDF: new TsgcPDFThumbnailViewFMX and TsgcPDFOutlineViewFMX, the FireMonkey page thumbnails pane and bookmarks tree for TsgcPDFViewerFMX, like TsgcPDFThumbnailView and TsgcPDFOutlineView on VCL (#2808).
 [*] : sgcPDF: TrueType font subsets now keep the hinting tables (cvt, fpgm, prep, gasp), fixing blurry small text in viewers like PDF.js.
 [*] : sgcPDF: fixed access violations on ARC compilers (Linux64, Android and iOS with Delphi 10.3 and earlier) when listing layers, setting layer visibility by name or removing duplicate streams with the optimizer.
 [*] : sgcPDF: fixed a range check error in the VCL viewer text search when a page has more than 255 characters of text.
 [*] : sgcPDF: fixed the scroll bar and mouse wheel handling of the VCL viewer, which raised a range check error on Delphi 7 to XE when scrolling down with the wheel.
 [*] : sgcPDF: check boxes, radio buttons and every other standard ZapfDingbats symbol now render as the right symbol when the font is not embedded, in the viewer, in image export and in text to outlines.
 [*] : sgcPDF: TsgcPDFViewer.Print and PrintPage print the number of copies chosen in the print dialog, collated when asked.
 [*] : sgcPDF: rebuilding a damaged cross reference table no longer re-parses chains of nested object headers, so a crafted file with many repeated headers loads in about a second instead of minutes.
 [*] : sgcPDF: TsgcPDFTable used only the FontSize of a cell Style; the cell style now also overrides alignment, font, text colour, background, padding, border and word wrap of the header or default style, and a text colour set on one header cell is no longer ignored.
 [*] : sgcPDF: the ImageData of TsgcPDFSignatureAppearance is now drawn in the visible appearance of the signature.
 [*] : sgcPDF: TsgcPDFViewerFMX no longer paints pages over the controls around it when the document is scrolled and the application does not use Skia, because Direct2D ignored the clipping of the viewer (#2809).
 [+] : sgcPDF: the FMX viewer finds text with FindText, FindNext and FindPrevious, highlighting the matches with SearchColor and SearchCurrentColor as the VCL viewer does, with OnSearchProgress to follow or cancel the search.
 [+] : sgcPDF: TsgcPDFViewerFMX, new property ViewMode (single page, continuous, two page), like the VCL viewer.
 [+] : sgcPDF: TsgcPDFViewerFMX supports text selection: SelectText, SelectPage, SelectAll, ClearSelection, CopyToClipboard, SelectedText, HasSelection, SelectionColor, and TextSelection to select text with the mouse.
 [*] : sgcPDF: annotation dates (/M and /CreationDate), XMP dates and PDF/A document information dates now carry the UTC offset of the date itself instead of the offset of today, so a summer date saved in winter (or the reverse) no longer comes out one hour off, and reading a PDF date converts it with the offset valid at that date.

 [+] : sgcPivotGrid: new XLSX export (SaveToXLSX on the engine and the grids, TsgcPivotXLSXWriter) with merged headers, outline, frozen header, number formats and right to left sheets.
 [+] : sgcPivotGrid: new calculated items (Field.CalculatedItems), formulas over sibling items such as "East+West"; totals stay based on source rows.
 [+] : sgcPivotGrid: new async calculation (AsyncCalculation, RecalculateAsync, CancelCalculation, WaitForCalculation, Calculating) that keeps the UI responsive.
 [+] : sgcPivotGrid: new pivot charts (Registered): TsgcPivotChartTable exposes the pivot result as a chart table, with optional grand totals, for TsgcChartTableLink; the field list has a bar layout (Layout = pvlBar) that shows the Filters, Columns, Rows and Values field buttons above the chart with a field menu; the pivot layout JSON saves the chart settings in a "charts" member and older layouts load unchanged.
 [+] : sgcPivotGrid: new PivotChart demos (VCL and C++Builder) and a Chart tab in the SalesPivotFMX demo.
 [+] : sgcPivotGrid: captions for source columns. TsgcPivotSource_DataSet uses TField.DisplayLabel as the column caption (new UseDisplayLabels property, True by default) and the new Pivot.ColumnCaptions property (Name=Caption) sets captions for any source. The field list, headers, member filter, exports, print and accessibility names show the caption, and layouts keep saving the column name.
 [+] : sgcPivotGrid: date grouping in the field list. Date chips in Rows, Columns and Filters have a Group by menu (None, Year, Quarter, Month, Week, Day) in the panel and the bar layout, the grouping is shown in the caption, for example "Order Date (Month)", the new DefaultDateGrouping property sets the grouping of a date column dropped from the list, and dropping a grouped date column again adds the next finer level.
 [+] : sgcPivotGrid: TsgcPivotSource_DataSet has a Throttle property (ms) that coalesces the live updates of the DataSet into one reload.
 [*] : sgcPivotGrid: fixed the VCL and FMX field list bound through the Engine property crashing or hanging when the pivot grid is freed first.
 [*] : sgcPivotGrid: fixed the Community edition packages build (GetOthersCaption).
 [*] : sgcPivotGrid: C++Builder 13 Win64x, the 64-bit IDE no longer raises an access violation in rtl370.bpl when it registers the dclsgcPivotGridC13 package (TsgcPivotChartTable).
 [*] : sgcPivotGrid: fixed the FMX field list filter popup drawn without a background (transparent). It now uses the FMX combopopupstyle, the style of the TComboBox drop down, so it shows the platform background on Windows, macOS, iOS and Android.
 [+] : sgcPivotGrid: 8 new show values as modes from Excel (Field.ShowAs): pvwPercentOfParentRow, pvwPercentOfParentColumn, pvwPercentOfParent, pvwPercentOf, pvwPercentDifferenceFrom, pvwPercentRunningTotal, pvwRankAscending and pvwIndex, saved in the layout JSON.
 [+] : sgcPivotGrid: Top N filter like Excel Top 10 (Registered): Field.TopNMode keeps N items, the members that make N percent of the total or the members whose running sum reaches N, and Field.TopNBottom keeps the smallest values instead (Bottom N), also in the layout JSON and the AI layout assistant.
 [+] : sgcPivotGrid: SaveToXLSX can write a live Excel PivotTable (aPivotTable True, or TsgcPivotXLSXWriter.PivotTable) with the source rows, the pivot cache and the current layout.
 [+] : sgcPivotGrid: new aggregations from Excel (Field.Aggregation): Product, Count Numbers, population StdDevP and VarP, Median, Percentile (Field.Percentile, PERCENTILE.INC) and Mode, plus pvfCustom with the new OnCustomAggregate event; totals use the source values.
 [+] : sgcPivotGrid: numeric ranges and manual groups like the Excel Group command: Field.GroupInterval, GroupStart, GroupEnd, GroupAutoStart and GroupAutoEnd group integer and float members in ranges (0-9, 10-19, <0, >100), and Field.Groups joins members in named groups that filter, sort and expand like any member, both saved in the layout JSON, exported to the native Excel PivotTable with the grid labels, and the AI assistant sets numeric bands ("sales by price band of 100"); in the VCL and FireMonkey field lists a number chip has Group... (Starting at, Ending at, By, with Auto) and Ungroup, and the member checklist groups the checked members, renames and ungroups a group from its context menu.
 [+] : sgcPivotGrid: new TsgcPivotSource_SQL server mode, the database groups the rows with one GROUP BY statement per layout (SQL Server, MySQL, PostgreSQL, SQLite, Oracle), drill down and filter member lists query the database, optional SQL parameters and async calculation in the worker.
 [+] : sgcPivotGrid: new ParallelCalculation, MaxThreads and ParallelThreshold engine properties split large recalculations into fixed row chunks computed on worker threads and merged in chunk order, so 10M rows recalculate in about the time of 1M.
 [+] : sgcPivotGrid: data bars and icon sets in the format rules like Excel (Kind pvrDataBar, pvrIconSet): bars with automatic, lowest/highest, number, percent or percentile bounds, gradient or solid fill, border, negative colour and axis, and 11 vector icon sets (arrows, traffic lights, signs, symbols, flags, ratings, quarters) with percent, number or percentile thresholds, reverse order and show bar or icon only, drawn by the grids, print and PDF, PNG and SVG export, high contrast and right to left aware.
 [+] : sgcPivotGrid: copy to clipboard of the whole pivot or of a rectangular selection (Shift+arrows, Shift+click, Ctrl+C, Ctrl+Insert) with the row and column labels of the copied cells, as tab separated text, HTML and CSV so it pastes as a table into Excel and mail.
 [+] : sgcPivotGrid: new outline row layout (RowLayout pvlOutline), RepeatItemLabels and BlankRowAfterItem like the Excel report layouts, in the grids, the exports and the native PivotTable export.
 [+] : sgcPivotGrid: new Prefilter on the engine, a source level filter tree with nested AND, OR and NOT groups that filters the source rows before the aggregation, is pushed into the WHERE clause of the SQL server mode, applies to the Data sheet of the native Excel PivotTable and is saved in the layout JSON.
 [+] : sgcPivotGrid: new VCL and FireMonkey prefilter editor, a canvas drawn filter tree dialog opened by EditPrefilter on the grid and the field list (Prefilter item of the right click menu), and the optional ShowPrefilterBar on the VCL and FMX grids that shows the prefilter text with an enable check box and a clear button at the bottom of the grid.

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
 [+] : sgcPlanner: TsgcPlannerSource_DataSet two way editing adds OnBeforeWriteBack, OnWriteBack and OnWriteBackError (a refused or failed write reverts the planner), Throttle for live updates, FollowCursor, undo and redo written back to the DataSet and ResourceFields.CapacityField.
 [+] : sgcPlanner: the Microsoft Graph sync now maps Outlook recurring series, a series master becomes one recurring item with its RRULE, exceptions become modified occurrences and cancelled occurrences become recurrence exceptions, and local series, exception dates and modified occurrences are pushed back to Outlook.
 [+] : sgcPlanner: resource capacity. TsgcPlannerResource.Capacity (default 1, one full time person) scales the load of the resource histogram, moves the capacity line and marks the overallocation above it, and is saved in JSON and as MaxUnits in Microsoft Project files.
 [+] : sgcPlanner: Google Calendar sync sends reminder changes when an event is updated and reads reminder changes made in Google.
 [*] : sgcPlanner, sgcRichEdit: the VCL views showed a light Windows border in dark themes. The border now uses the theme colour.
 [*] : sgcPlanner, sgcDiagram: views and the diagram minimap kept their old colours after the preset or accent colour changed at runtime.
 [*] : sgcPlanner: fixed a ScrollToTime or other scroll requested while a Gantt, Scheduler or Timeline had no client size yet (for example on a hidden page) being lost, so the view opened at the start of the range once shown.
 [*] : sgcPlanner: auto schedule and Kanban drops with thousands of items were up to 6 times slower since undo and redo were added; the undo recorder no longer searches lists linearly (#2581).

 [+] : sgcReports: new native report designer (TsgcVCLReportDesigner, TsgcFMXReportDesigner, sgcShowReportDesigner) with toolbox, outline, inspector, rulers, guides, snapping, undo and redo, keyboard editing and screen reader support.
 [+] : sgcReports: new engine DataSources and DataSourceCount, RefreshDataSources on the designers, and GuideColor and SmartLineColor on the renderer.
 [+] : sgcReports: new custom items (rikCustom) drawn by registered TsgcReportCustomRenderer classes, a native crosstab, and chart and pivot grid items through the sgcReportsCharts and sgcReportsPivotGrid bridges.
 [+] : sgcReports: new DOCX export (fixed and flow modes) and HTML export (paged and continuous), also available in the HTTP routes.
 [+] : sgcReports: new watermarks, skipped by the CSV export.
 [+] : sgcReports: new designer keyboard commands.
 [+] : sgcReports: the VCL report designer supports UI Automation.
 [+] : sgcReports: the report designers scale with the monitor DPI and have a new ToolbarButtonSize property.
 [+] : sgcReports: scripting. A Pascal subset script (TsgcReport.Script, StartScript, FinishScript, BeforePrintScript and AfterPrintScript of bands and items, AfterDataScript of bands) changes visibility, text, colour and height while the report prints, with variables, a step limit and OnScriptError.
 [+] : sgcReports: the VCL and FireMonkey report designers edit scripts, with a script editor that checks the syntax with line and column and pick lists of the script procedures for the script events.
 [+] : sgcReports: the FireMonkey preview runs on macOS, iOS and Android, Print and Save PDF open the share sheet of the system on iOS and Android, and the new RenderPage renders a page to a bitmap on every platform.
 [*] : sgcReports: fixed TsgcReportPreviewFMX navigation captions keeping the old reading direction after the form changed between right to left and left to right.
 [*] : sgcReports: fixed the C++Builder 13 Win64x (Clang) header of sgcReports_Designer_VCL, TsgcVCLReportScriptEditor failed with "no matching constructor for initialization of TForm".
 [*] : sgcReports: fixed the C++Builder header of sgcReports_Designer_FMX, TsgcFMXReportScriptEditor failed with "no matching constructor for initialization of TForm".
 [+] : sgcReports: new Bookmark property on bands and items; the PDF export writes the bookmarks as the document outline, nested by group, and the VCL and FireMonkey previews show them in an outline pane (ShowOutline).
 [+] : sgcReports: the expression library grows to 68 functions and 10 aggregates: date arithmetic, padding and formatting, Choose, ToWords in the 12 sgcUI languages, SumIf, CountIf, Previous, RunningSum and RunningCount.
 [+] : sgcReports: the PDF export embeds an e-invoice XML supplied by the application (Factur-X, ZUGFeRD, XRechnung) as a PDF/A-3 associated file through the new EInvoice property, also as PDF/A-3a with PDF/UA.
 [+] : sgcReports: new Hyperlink property on items (a web or mailto address, or #name to jump to an anchor) and Anchor property on bands and items, kept as links in the PDF, HTML, DOCX and XLSX exports.
 [+] : sgcReports: new Highlights on items, conditional styles without a script: the first condition that is true replaces the item style, for example negative totals in red, editable in the VCL, FireMonkey and HTML designers.
 [*] : sgcReports: fixed the VCL report designer created at run time on Delphi 7, which raised "Control '' has no parent window".
 [*] : sgcReports: the designer language packs now translate the script editor captions, which showed in English.
 [+] : sgcReports: new OnProgress event with the page and record counts and a Cancel method on the engine; the previews show the progress with a Cancel button (also Esc), and the HTTP endpoint has new MaxPages and Timeout limits.
 [+] : sgcReports: report definitions can inherit from a base definition with the new InheritsFrom property ("inheritsFrom" in the JSON), so one letterhead feeds every invoice, statement and delivery note; pages, bands, items and styles merge by name and saving writes only the differences from the base.
 [+] : sgcReports: the VCL, FMX and HTML designers mark inherited objects, edit them as overrides and create a new report from a base report.
 [+] : sgcReports: the VCL and FMX previews have a find bar (Ctrl+F, F3, match case, whole word) with the matches highlighted, a page thumbnails pane and an Export menu for PDF, XLSX, CSV, PNG, HTML and DOCX with an OnExport event to change the options or cancel.
 [+] : sgcReports: report parameters, typed (text, integer, number, date, date and time, yes or no) with a default value or expression, required and multiple values, and a value list from a static list or a data source; expressions read them as :Name and data sets receive them in their SQL parameters.
 [+] : sgcReports: the VCL and FMX previews and designers ask for the report parameters before a report is prepared, the HTML viewer shows a typed parameter form and the HTTP endpoint binds ?param.Name=value, answering 400 on a bad value.
 [+] : sgcReports: new table item with fixed, percent and automatic column widths, header rows repeated on every page, data rows from its own data source, footer rows with totals, row and column spans, and rows that grow with their content.
 [+] : sgcReports: table cells have styles, Highlights and hyperlinks, and tables are exported as tagged PDF tables with header scope and spans, HTML tables, Word tables and XLSX merged cells.
 [+] : sgcReports: the VCL, FMX and HTML report designers insert tables and edit their rows, columns, cell texts, styles and merged cells.
 [+] : sgcReports: new check box item, checked by a Boolean expression, vector in PDF and a TRUE or FALSE value in XLSX and CSV.
 [+] : sgcReports: image items print SVG pictures, as vector graphics in PDF, as SVG images in HTML and as sharp raster images in DOCX.
 [+] : sgcReports: sparkline item drawn by sgcCharts, line, area, column or win and loss.
 [+] : sgcReports: gauge item drawn by sgcGauges, radial or linear with colored ranges (new sgcReportsGauges bridge).
 [+] : sgcReports: the settings of custom items accept expressions, evaluated for every printed band.
 [+] : sgcReports: new TsgcReportImporter converts FastReport .fr3 reports into report definitions and lists every object, property, expression and script it could not map.
 [+] : sgcReports: TsgcReportImporter also reads QuickReport forms (.dfm with a TQuickRep) and ReportBuilder templates (.rtm), as text or binary, and maps their check boxes to the new check box item.
 [+] : sgcReports: the VCL and FMX report designers have an Import command for FastReport, QuickReport and ReportBuilder files.
 [*] : sgcReports: fixed the C++Builder 2007 to XE2 header of sgcReports_Expressions, ESgcReportExpressionError failed with "Multiple declaration" (E2238), which broke every C++ unit that uses sgcReports.
 [*] : sgcReports: fixed the OK and Cancel buttons of the VCL designer dialogs (table, highlights, parameters and script editors, and the designer form), which sat between the list and the fields or moved to the bottom left at high DPI.
 [*] : sgcReports: fixed the VCL preview toolbar, find bar and progress at high DPI: they are now sized from the monitor DPI and laid out again after a DPI change, so at 200% the buttons no longer overlap and the page label and Cancel are no longer clipped.
 [*] : sgcReports: the VCL report designer is no longer drawn at double size on a high DPI primary monitor, when it is placed on a form or created in code (toolbar, panels, inspector rows, tree icons and their texts), and the OK and Cancel buttons of the designer window follow the monitor scale too.
 [*] : sgcReports: the dialogs of the VCL designer (script, highlights, parameters and table editors, the text editor and the import issues list), the parameters prompt of the VCL preview and the design surface of the designer window are now scaled to the screen on a high DPI primary monitor, instead of showing small windows with clipped buttons and a design page drawn at 100%.
 [*] : sgcReports: fixed the HTML export, which drew QR codes, Data Matrix and PDF417 symbols as a solid square because the white background of the symbol was written in the bar colour.
 [+] : sgcReports: new TsgcReportODSExport saves a report as an OpenDocument spreadsheet (.ods) with typed number and check box cells, merged cells, cell styles, links and right to left sheets, in every edition.
 [+] : sgcReports: new TsgcReportTextExport saves the prepared pages as plain text on a character grid, with the column width or column count, line height, page range, form feeds, line break and byte order mark under your control.
 [+] : sgcReports: new TsgcReportSVGExport writes every prepared page as a standalone SVG file with selectable text, vector shapes, barcodes and check boxes, embedded pictures and clickable links.
 [+] : sgcReports: new TsgcReportODTExport saves a report as an OpenDocument text document (.odt), either keeping the page layout (text frames, shapes, pictures, barcodes, check boxes, links, bookmarks, watermarks, mixed page sizes and table items as real tables) or as a flow layout of editable tables whose header rows repeat on every page (Registered editions).
 [+] : sgcReports: new TsgcReportRTFExport saves a report as a Rich Text Format document (pure ASCII), either keeping the page layout (positioned text frames, shapes, pictures, links and bookmarks) or as a flow layout of editable Word tables, with table items as real tables whose header rows repeat on every page (Registered editions).
 [+] : sgcReports: group header bands have DrillDown and DrillExpanded and report items a SortExpression; in Interactive mode the report engine expands and collapses those groups through DrillToggles with totals of the full data, sorts the records inside their groups by a sort header (SortHeader), and report: hyperlinks open another report with their values percent encoded.
 [+] : sgcReports: TsgcReportHTTPEndpoint serves the interactive web viewer: GET page/<n>.json returns the clickable areas of a page (drill down groups, sort headers, links, anchors and report: targets), view.interactive, view.drill and view.sort set the view state of /info, the page images and the downloads, every bad view key answers 400 naming the key, and a parameter 400 names the parameter in the X-Report-Parameter header.
 [+] : sgcReports: TsgcReportHTMLViewer has an Interactive mode: group headers with DrillDown expand and collapse, column headers with a SortExpression sort the report, links, anchors and report: links are keyboard reachable buttons over the page (drill through with Back), and the parameters move to a panel (ParametersPosition top, start or end) that reruns the report in place and marks the field a server error names.
 [+] : sgcReports: the VCL and FMX previews list ODT, ODS, RTF, SVG and plain text in the Export menu (ODT and RTF in the Registered edition), and TsgcReportHTTPEndpoint serves the .odt, .ods, .rtf and .txt downloads and one SVG document per page at page/<n>.svg.

 [+] : sgcRichEdit: new product, a rich text document editor for VCL and FireMonkey (TsgcVCLRichEdit, TsgcFMXRichEdit and the data-aware TsgcVCLDBRichEdit and TsgcFMXDBRichEdit) with styles, lists, tables, images and links, HTML, Markdown, RTF and JSON import and export, DOCX and PDF export, printing, IME and screen reader support (Enterprise edition and single package).
 [+] : sgcRichEdit: new LoadFromString and SaveToString methods on the FireMonkey editors.
 [+] : sgcRichEdit: new SpellChecker property that links a TsgcUISpellChecker, for the spelling underlines, the suggestions in the context menu (Ignore, Ignore all, Add to dictionary) and the spelling errors reported to screen readers, on VCL and FireMonkey. The Editor demos get a View, Proofing, Spelling switch.
 [+] : sgcRichEdit: new code editor, TsgcVCLCodeEdit and TsgcFMXCodeEdit, with line numbers, code folding, find and replace with regular expressions, go to line, bracket matching, current line highlight, smart indentation, tabs or spaces, toggle comment and multi level undo and redo, fast with files of hundreds of thousands of lines.
 [+] : sgcRichEdit: new syntax highlighters for JSON, SQL, Pascal, C#, JavaScript, XML and Markdown, and an API to register your own highlighters.
 [+] : sgcRichEdit: the code editor supports the sgcUI theme presets and high contrast, high DPI, IME input, screen readers through UI Automation and 12 languages.
 [+] : sgcRichEdit: new CodeEditor demos for VCL, FireMonkey and C++Builder.
 [*] : sgcRichEdit: C++Builder headers fixed for older versions (C++Builder 2007 to XE).
 [*] : sgcRichEdit: fixed Delphi 2007 and C++Builder 2007 design packages failing to load because sgcRichEditVCL contained the GIFImg unit of vclimg100.
 [+] : sgcRichEdit: new recInsertHorizontalRule command and InsertHorizontalRule actions (VCL and FireMonkey) that insert a horizontal line, written as --- to Markdown.
 [+] : sgcRichEdit: SVG images in Markdown and HTML documents (files, OnGetImage and data URIs), drawn as vectors on screen, in print and in PDF, and written as PNG to RTF and DOCX.

 [+] : sgcSpreadsheet: new product, an Excel style spreadsheet for VCL and FireMonkey (TsgcVCLSpreadsheet, TsgcFMXSpreadsheet) built on sgcGrid and the sgcUICore formula engine, with several sheets, 211 worksheet functions, dynamic arrays, defined names, forced text, custom functions and XLSX load and save (Enterprise edition and single package).
 [+] : sgcSpreadsheet: new formula bar, TsgcVCLSpreadsheetFormulaBar and TsgcFMXSpreadsheetFormulaBar, that shows and edits the formula of the selected cell; Enter, Shift+Enter, Tab and Esc commit or cancel the edit and move the selection as in Excel.
 [+] : sgcSpreadsheet: charts from cell ranges (TsgcSpreadsheetCharts) in 7 chart types, drawn with sgcCharts on a layer over the sheet, moved and resized with the mouse, updated when the cells change, and saved to XLSX as charts that Excel opens and loaded back.
 [+] : sgcSpreadsheet: packages for Delphi 7 to 13 and C++Builder 2007 to 13.
 [*] : sgcSpreadsheet: XLOOKUP, XMATCH, MATCH, VLOOKUP, HLOOKUP and LOOKUP with an array lookup value (a spilled range like A1#, a range or an array expression) spill one result per element, as Excel does.

 [+] : sgcToolbar: new Ribbon (TsgcVCLRibbon, TsgcFMXRibbon): tabs, groups that reduce as the width shrinks, large and small items, split buttons, dropdowns, toggles, check boxes, combo and edit items, galleries, KeyTips, quick access toolbar, minimize, contextual tabs and a backstage view (Registered edition).
 [+] : sgcToolbar: new headless Ribbon model, layout and renderer (TsgcRibbonModel with SaveToPNG and SaveToSVG), layout save and restore as JSON (SaveLayout, LoadLayout) and UI Automation support.
 [+] : sgcToolbar: toolbar and ribbon items show a number badge (Badge, BadgeColor) on their icon.
 [+] : sgcToolbar: new TsgcToolbarBadgeLink (unit sgcToolbar_BadgeLink) shows the count of any IsgcUIBadgeSource, such as the unread notifications of TsgcNotificationModel, as the badge of a toolbar item or a ribbon item (ribbon in Registered), with a 99+ limit and an OnFormat event.
 [+] : sgcToolbar: new ribbon form, TsgcVCLRibbonForm and TsgcFMXRibbonForm, that shows the Quick Access Toolbar and the centred caption of the ribbon in the themed title bar of the form, with the ribbon right below, and keeps the normal layout when the Quick Access Toolbar is below the ribbon. Registered edition. New RibbonForm demos for VCL, FireMonkey and C++Builder.
 [*] : sgcToolbar: fixed ribbon icons looking jagged above 100% DPI; icons are now requested at the real pixel size and resized with smooth filtering.
 [*] : sgcToolbar: fixed the mouse handling of the ribbon combo box drop down list, which raised a range check error when the mouse was above the list while choosing an item.
 [*] : sgcToolbar: fixed the FMX ribbon and toolbar not publishing Size, so a width set in the form designer was not saved.
 [*] : sgcToolbar: TsgcVCLToolbar, TsgcFMXToolbar and TsgcFMXRibbon did not run the OnUpdate event of actions linked only to their items, so Enabled, Checked and Caption changes made in OnUpdate never reached the bar.
 [*] : sgcToolbar: a Glyph made of icon font code points (Unicode private use area, as #$E768 or #$E74E) is now drawn with Segoe Fluent Icons, or Segoe MDL2 Assets when it is not installed, on the toolbar and the ribbon instead of showing empty boxes. In the overflow menu such a glyph is shown as the item image and is no longer used as the item caption.
 [+] : sgcToolbar: the toolbar, the status bar (also one created or loaded while the application is already zoomed) and the ribbon size their height to the application zoom; the ribbon closes its popup and in-place editor when the zoom changes.
 [+] : sgcToolbar: the FMX Toolbar, StatusBar and Ribbon follow the application zoom: heights scale with it, ribbon popups and the in-place editor close on a zoom change.

 [+] : sgcWizard: page transitions. Transition (wtNone, wtSlide, wtFade, wtSlideFade), TransitionDuration, ReduceMotion (follows the Windows animation setting), OnTransitionStart and OnTransitionEnd animate Next, Back and page jumps in VCL and FireMonkey, mirrored in right to left.
 [+] : sgcWizard: summary page. ShowSummary adds a last page that lists the captions and values of the fields of every visited page, with an Edit link per page that returns to the summary (SummaryTitle, SummaryCaption, ReturnToSummary), themed, accessible and translated in the 12 languages, in VCL and FireMonkey.
 [+] : sgcWizard: TsgcVCLWizard new ShowHelp, HelpCaption and OnHelp, a Help button at the right of the button bar after Cancel (mirrored in right to left) that raises OnHelp without changing the page.
 [+] : sgcWizard: TsgcVCLWizard new Watermark, a picture band at the far left of the wizard (at the right in right to left) from the top down to the button bar, tiled vertically and DPI scaled, with the stepper band and the pages beside it, like the Wizard97 watermark.
 [+] : sgcWizard: TsgcVCLWizard new ShowPageHeader, a strip at the top of the page area with the Caption (bold) and the Description of the active page and a separator line, themed, with the page placed below it. With ShowPageHeader or a Watermark the page content is inset by the DevExpress Wizard97 margin (11, 12, 11 and 8 pixels at 96 DPI, scaled, mirrored in right to left).
 [+] : sgcWizard: the button captions (Back, Next, Finish, Cancel, Help) accept & accelerators: the character is drawn underlined, && draws a literal &, Alt+key clicks the button in VCL and the accessible name drops the &.

 [+] : Demos: new sgcChat demos MarkdownViewer (VCL, FMX, C++Builder), AIAssistant (VCL, FMX, C++Builder: offline scripted provider or any LLM of sgcWebSockets), TeamChatServer (console relay with moderation) and TeamChat (VCL team chat client over WebSocket).
 [+] : Demos: new Suite demo HMI for Delphi VCL, FireMonkey (HMIFMX) and C++Builder. A tank farm P&ID with live states and flowing pipes, tank and process symbol gauges, an ISA-18.2 alarm list with its menu, the NumPad on the setpoint knob, the ISA-101 preset switch and a deterministic simulator with 31 self test checks.
 [+] : Demos: new Realtime operations Suite demo for VCL, FireMonkey and C++Builder: presence roster and avatars, toasts with the notification inbox and preferences, a bell badge, the activity feed and audit trail, and a live log viewer, driven by a built in simulator, with a self test.
 [+] : Demos: new RealtimeLive VCL Suite demo feeds the presence, notification, activity and log models through TsgcUILiveSource_WebSocket, from an in-process WebSocket server or a real server URL, with a self test.
 [+] : Demos: new sgcEditors demos DataForm and DataFormFMX for Delphi and C++Builder: the layout control, a data form on a TClientDataSet and on an object, Smart Paste, themes and right to left.
 [+] : Demos: new sgcGrid QuickStart, five beginner Delphi VCL demos in Demos\Grid\Delphi\00.QuickStart, and the sgcGrid Getting Started guide (sgcGrid_GettingStarted.pdf and Manual\index.html).
 [+] : Demos: new sgcPivotGrid QuickStart, five beginner Delphi VCL demos in Demos\PivotGrid\Delphi\00.QuickStart, and the sgcPivotGrid Getting Started guide (sgcPivotGrid_GettingStarted.pdf and Manual\index.html).
 [+] : Demos: new sgcCharts QuickStart, five beginner Delphi VCL demos in Demos\Charts\Delphi\00.QuickStart, and the sgcCharts Getting Started guide (sgcCharts_GettingStarted.pdf and Manual\index.html).
 [+] : Demos: new sgcChat QuickStart, five beginner Delphi VCL demos in Demos\Chat\Delphi\00.QuickStart, and the sgcChat Getting Started guide (sgcChat_GettingStarted.pdf and Manual\index.html).
 [+] : Demos: new sgcDiagram QuickStart, five beginner Delphi VCL demos in Demos\Diagram\Delphi\00.QuickStart, and the sgcDiagram Getting Started guide (sgcDiagram_GettingStarted.pdf and Manual\index.html).
 [+] : Demos: new sgcGauges QuickStart, five beginner Delphi VCL demos in Demos\Gauges\Delphi\00.QuickStart, and the sgcGauges Getting Started guide (sgcGauges_GettingStarted.pdf and Manual\index.html).
 [+] : Demos: new sgcDashboard QuickStart, five beginner Delphi VCL demos in Demos\Dashboard\Delphi\00.QuickStart, and the sgcDashboard Getting Started guide (sgcDashboard_GettingStarted.pdf and Manual\index.html).
 [+] : Demos: new sgcEditors QuickStart, five beginner Delphi VCL demos in Demos\Editors\Delphi\00.QuickStart, and the sgcEditors Getting Started guide (sgcEditors_GettingStarted.pdf and Manual\index.html).
 [+] : Demos: new sgcNavigation QuickStart, five beginner Delphi VCL demos in Demos\Navigation\Delphi\00.QuickStart, and the sgcNavigation Getting Started guide (sgcNavigation_GettingStarted.pdf and Manual\index.html).
 [+] : Demos: new sgcPDF QuickStart, five beginner Delphi VCL demos in Demos\PDF\Delphi\00.QuickStart, and the sgcPDF Getting Started guide (sgcPDF_GettingStarted.pdf and Manual\index.html).
 [+] : Demos: new sgcPlanner QuickStart, five beginner Delphi VCL demos in Demos\Planner\Delphi\00.QuickStart, and the sgcPlanner Getting Started guide (sgcPlanner_GettingStarted.pdf and Manual\index.html).
 [+] : Demos: new sgcMaps QuickStart, five beginner Delphi VCL demos in Demos\Maps\00.QuickStart, and the sgcMaps Getting Started guide (sgcMaps_GettingStarted.pdf and Manual\index.html).
 [+] : Demos: new sgcToolbar QuickStart, five beginner Delphi VCL demos in Demos\Toolbar\Delphi\00.QuickStart, and the sgcToolbar Getting Started guide (sgcToolbar_GettingStarted.pdf and Manual\index.html).
 [+] : Demos: new sgcRichEdit QuickStart, five beginner Delphi VCL demos in Demos\RichEdit\Delphi\00.QuickStart, and the sgcRichEdit Getting Started guide (sgcRichEdit_GettingStarted.pdf and Manual\index.html).
 [+] : Demos: new sgcWizard QuickStart, five beginner Delphi VCL demos in Demos\Wizard\Delphi\00.QuickStart, and the sgcWizard Getting Started guide (sgcWizard_GettingStarted.pdf and Manual\index.html).
 [+] : Demos: new sgcReports QuickStart, five beginner Delphi VCL demos in Demos\Reports\Delphi\00.QuickStart, and the sgcReports Getting Started guide (sgcReports_GettingStarted.pdf and Manual\index.html).
 [+] : Demos: new sgcSpreadsheet QuickStart, five beginner Delphi VCL demos in Demos\Spreadsheet\Delphi\00.QuickStart, and the sgcSpreadsheet Getting Started guide (sgcSpreadsheet_GettingStarted.pdf and Manual\index.html).
 [+] : Demos: new sgcSpreadsheet demos for Delphi VCL (Basic, Functions, Charts, CustomFunction), FireMonkey (BasicFMX, ChartsFMX) and C++Builder (Basic, Charts).
 [*] : Demos: the compiled demos are now Per Monitor V2 DPI aware, so they no longer look blurry on scaled displays.
 [*] : Demos: the sgcToolbar C++Builder RibbonForm and RibbonFormFMX demos did not link (undefined TsgcVCLRibbon and TsgcFMXRibbon symbols), their projects now link the sgcToolbar and sgcUICore libraries.
 [+] : Demos: every C++Builder demo now also targets C++Builder 13 Win64x (Modern), linked statically, and the code that mixed try/catch with __finally (rejected by the Modern compiler) was rewritten.
 [*] : Demos: C++Builder, fixed the link of DashboardGauges, Dashboard Basic and SaveLayout, SidebarApp, FilterBuilderFMX (Data.DB), ICalendarSync, ProjectPlanner and TeamScheduler (Vcl.VirtualImageList), and the build of the ImageEditorFMX, SignaturePadFMX, PDFViewerFMX and ReportDesignerFMX demos.
 [+] : Demos: new sgcMaps C++Builder demos in Demos\Maps\CBuilder, ports of the 16 Delphi demos (HelloMap, MapMarkers, MapShapes, MapEvents, MapStoreApp, OfflineMap, MapFeatures, Services, OfflineServices, StaticRender, FMX, VectorTiles, FMXMobile, OGCServices, PMTiles, ShapefileWKT) for Win32, Win64 and Win64x.
 [*] : Demos: the C++Builder demos now link statically on Win64 too (no runtime packages), because the classic Win64 linker breaks Delphi exception handlers in an application that links with runtime packages, which then stops with an access violation instead of raising the exception.
 [*] : Demos: the sgcReports and Suite C++Builder demos failed to link for Windows 64-bit Modern (Win64x) with "File does not exist ..._Lang.res"; their Win32, Win64 and Win64x library path now includes the Source folder.
 [*] : Demos: the DiagramStudioFMX demo self test (Delphi and C++Builder) now finds its draw.io and Visio sample files in the data folder of the demo, so it passes in an installed copy that has no QA folder.
 [+] : Demos: new sgcReports ReportEInvoice demo for Delphi and C++Builder: a Factur-X invoice saved as PDF/A-3, and Verifactu (Spain) and KSeF (Poland) QR code templates built with report expressions.
 [+] : Demos: new sgcReports ReportImport demo for Delphi and C++Builder: imports FastReport, QuickReport and ReportBuilder reports, lists the issues, previews the result and opens it in the designer.
 [+] : Demos: new sgcReports ReportParameters demo for Delphi and C++Builder: report parameters in a JSON definition (a required date with a default expression, a value list from a data source, an optional number), the preview prompt, PromptParameters, values set in code and OnApplyParameters.
 [+] : Demos: new sgcReports ReportTables demo for Delphi and C++Builder: a static table with merged cells and a data bound table with a header row on every page, rows that grow, footer totals and a highlighted cell, built with the fluent table builder.
 [+] : Demos: new sgcReports ReportVisualItems demo for Delphi and C++Builder: check boxes bound to a Boolean field, an SVG logo kept as vector in the PDF, and sparkline and gauge items per row with an average gauge in the summary.
 [+] : Demos: new sgcReports ReportInheritance demo for Delphi and C++Builder: an invoice and a delivery note inherit the page header, page footer and styles of a letterhead base report, with an override, a removed item, a band placed first and the merged Flat definition.
 [*] : Demos: the sgcReports demos wrote "1 pages prepared" for a one page report.
 [+] : Demos: the sgcReports ReportHTTPServer demo for Delphi and C++Builder uses the interactive web viewer: region groups expand and collapse, the Customer and Amount columns sort on the server, a Customers link opens a second "region" report with Back, and a parameter panel (Regions, Minimum amount) sits beside the page.
 [+] : Demos: sgcReports ReportExports for Delphi and C++Builder also exports the prepared report to ODT, ODS, RTF, one SVG per page and plain text.
 [*] : Demos: the sgcReports C++Builder demos ReportTables, ReportInvoice, ReportEInvoice, ReportVisualItems, ReportImport, ReportInheritance and ReportParameters did not compile with the Clang based compilers (bcc32c on Win32, bcc64 on Win64, bcc64x on Win64x) because of ambiguous TVarRec, Variant and TStream.Read conversions and of try/catch blocks in the same function as __finally.
 [*] : Demos: the sgcReports ReportHTTPServer demo for Delphi and C++Builder serves the Bootstrap files its viewer page links (bootstrap.min.css, bootstrap.bundle.min.js) from the copies bundled with sgcHTML and answers favicon.ico with 204, so the browser console no longer shows three 404 errors on every page load.

 [+] : Setup: sgcChat component (installs sgcRichEdit and sgcPDF) and sgcChat for sgcWebSockets bridge component, packages for Delphi 7 to 13 and C++Builder 2007 to 13, included in the Enterprise edition and not in Community.
 [+] : Setup: the sgcUICoreWS bridge (live data sources) is offered also when the installed sgcWebSockets has no AI; it is then built without TsgcUIAIChatProvider.
 [+] : Setup: new sgcUI_Basic installer, compiled files without source code, one setup for the Standard, Professional and Enterprise editions.
 [+] : Setup: Delphi 13 WinARM64EC platform for the sgcUI runtime packages, compiled by the registered installer and shipped prebuilt in the Trial and Basic installers.
 [+] : Setup: sgcSpreadsheet component (installs sgcGrid and sgcCharts), packages for Delphi 7 to 13 and C++Builder 2007 to 13, included in the Enterprise edition and not in Community.
 [*] : Setup: the finished page now explains why a sgcWebSockets bridge package was not installed (platform, config and folders searched) and shows the setup log path.
 [*] : Setup: the package registration sources are no longer removed when a sgcWebSockets bridge package could not be installed, so the bridges can be built later.
 [*] : Setup: fixed the detection of the installed Delphi/C++Builder versions. The trial installer no longer shows a "has not been detected" message for every version that is not installed (starting with Delphi 7), and no longer skips building the packages of the versions that are installed. A version is now also detected when its App registry value is missing or out of date, and a version that is installed but has not been started yet with the current Windows user is now named on the versions page.
 [*] : Setup: the trial installer now installs the components in the Embarcadero Trial edition of Delphi and C++Builder, as it already did in the Community Edition. Before, the files were only extracted and the IDE showed no components (a demo failed with "Class TsgcVCLGrid not found"). When a design package to register is not found, the installer now names the missing files and their folder instead of finishing without an error.
 [*] : Setup: the installer now also installs the design packages in the RAD Studio 64-bit IDE (Delphi 12.3 and 13, C++Builder 13) when it is installed and its 64-bit Windows platform is selected, so the components are available in both IDEs. The uninstaller removes them from the 64-bit IDE too.
 [*] : Setup: a Basic license installs only with sgcUI_Basic.exe, which now accepts only a Basic license; the registered installer with source code refuses a Basic license, also when it is the stored license.
 [*] : Setup: the uninstaller no longer tries to delete the packages of Delphi and C++Builder versions that were not installed (for example the Delphi 7 BPLs after an install for Delphi 13 only), and reports a package it could not delete only for the versions it installed.
 [*] : Setup: the installer now builds the sgcReportsDesignerVCL package that the sgcReports design package requires, so sgcReports installs from the registered installer.
 [*] : Setup: the sgcUICore Accessibility demo (Demos\UICore) is now installed.
 [*] : Setup: C++Builder 13 64-bit IDE, the Win64x (Windows 64-bit Modern) design packages failed to load with "The procedure entry point __pk_init_record_... could not be located" because the Win64 packages of the same name were found first in the PATH. The installer now adds the Win64x package folder at the start of the PATH of the 64-bit IDE, and the uninstaller removes it.
 [*] : Setup: the trial is now one installer per Delphi and C++Builder version (for example sgcUI_Trial_D13.exe and sgcUI_Trial_C13.exe), a much smaller download, installed by default in Documents\esegece\sgcUI_Trial_<version>. The registered installer uninstalls the per version trials, as it already did with the former trial.
 [*] : Setup: the C++Builder installer now installs the C++Builder demos in Demos\<Product>\CBuilder, the folder layout their projects expect, and also installs the Delphi demo units, forms and resources that the C++Builder Suite demos (ERP, RibbonSuite, Factory, Fleet, HMI, Markets, Portfolio, PrintPreview, Realtime) compile, so those demos build after a C++Builder only install.
 [*] : Setup: the C++Builder Win64 packages are now compiled on the customer machine from the package source with dcc64, the same way as the release build, instead of the C++Builder project with the Win64 linker, which failed with "Unable to open file ..\libD13\Win64" and could produce packages with broken exception handling.
 [*] : Setup: the registered and beta installers now also compile the C++Builder 13 Win64x packages on the customer machine, like Win32 and Win64; before, no Win64x libraries were installed.
 [*] : Setup: the registered installer now removes a previously installed sgcUI trial completely: the C++Builder library and include paths of the trial are removed from the IDE (the trial uninstaller left them, so C++Builder projects kept compiling against the trial), and when the trial cannot be uninstalled its IDE paths are removed and the user is told to uninstall it.
 [*] : Setup: the registered installer now offers the Windows 64 modern (Win64x) platform when C++Builder is selected.
 [*] : Setup: the Back button of the Delphi versions page now returns to the IDE page; before, it stayed on the versions page. The Options page is still shown only after the Options button of the IDE page.
 [*] : Setup: when C++Builder is selected on the IDE page, the versions page no longer lists Delphi 7, 2007 and 2009, which C++Builder does not support; selecting Delphi again lists them.
 [*] : Setup: the sgcWebSockets bridges for Delphi 7 now compile when sgcWebSockets is installed with sgcIndy, the build finds IndyProtocols70, IndyCore70 and IndySystem70 in the sgcIndy LibD7 folder.





## 2026.10.0: 2026 October

 [+] : First release sgcCharts.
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

