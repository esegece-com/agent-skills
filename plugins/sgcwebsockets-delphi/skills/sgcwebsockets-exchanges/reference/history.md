# Version history

Changes per sgcWebSockets release, newest first. Source: history.txt.

*******************************************************

 sgcWebSockets

*******************************************************

 [*] : Bug
 [+] : New
 [-] : Deleted
 [/] : Breaking changes

Versions
--------

## 2026.11.0: 2026 November

 [+] : New OpenPGP support in the sgcCrypto pack, in pure Object Pascal with no external library and no Indy dependency: generate, import and export keys and keyrings (RSA, Ed25519, Ed448, X25519, X448, NIST P-256/384/521 and Brainpool), encrypt and decrypt with public keys or passphrases, sign, clearsign and verify, detached and inline signatures, ASCII armor and ZIP/ZLIB compression. Supports v4 keys (compatible with GnuPG) and the new v6 keys and AEAD encryption of RFC 9580 (OCB, EAX, GCM), and reads the OCB encrypted messages written by GnuPG 2.4. New OpenPGP demos in Demos\18.Cryptography\09.OpenPGP (keys, text encryption and signatures) and Demos\18.Cryptography\10.OpenPGP_Files (encrypt and decrypt any file with public keys or a passphrase).
 [+] : OpenPGP: new stream based API in sgcCrypto_PGP_Stream to encrypt, decrypt, sign and verify data of any size with constant memory, for example large email attachments or files: sgcPGP_EncryptStream, sgcPGP_EncryptSymmetricStream, sgcPGP_SignStream, sgcPGP_DecryptStream, sgcPGP_VerifyStream and sgcPGP_VerifyDetachedStream. Works with any TStream, v4 and v6 keys, SEIPD v1 and v2 (AEAD), the GnuPG 2.4 OCB messages, ASCII armor and ZIP/ZLIB compression.
 [+] : OpenPGP: new PGP/MIME (RFC 3156) helpers in sgcCrypto_PGP_MIME to create and read multipart/signed and multipart/encrypted email messages (including signed and encrypted, and nested signatures), detect inline PGP messages, and Autocrypt Level 1 support: build and parse the Autocrypt and Autocrypt-Gossip headers and create and import the Autocrypt Setup Message. Works with any mail library, no Indy dependency.
 [+] : sgcCrypto: new HPKE, Hybrid Public Key Encryption (RFC 9180), in pure Object Pascal in the new sgcCrypto_HPKE unit: base, psk, auth and auth_psk modes, DHKEM with X25519, X448, P-256, P-384 and P-521, HKDF-SHA256/384/512, AES-128-GCM, AES-256-GCM, ChaCha20-Poly1305 and export only, single shot and context based encryption and secret export. Validated with the official RFC 9180 test vectors.
 [+] : sgcCrypto: new incremental DEFLATE/ZLIB compressor and decompressor (TsgcDeflateStreamCompressor and TsgcDeflateStreamDecompressor) and new HKDF-SHA512 functions.
 [+] : sgcCrypto: new AES-OCB (RFC 7253) and AES-EAX authenticated encryption modes, and a new sgcCrypto_Deflate unit with DEFLATE and ZLIB compression in pure Object Pascal.
 [+] : Servers can now load a renewed TLS certificate without a restart. Call the new ReloadCertificates method after the certificate is renewed (for example by Let's Encrypt): new connections use the new certificate and connections that are already open keep working. A certificate that cannot be loaded is rejected and the server keeps the previous one. Works with OpenSSL, SChannel, the native TLS, IOCP, EPOLL and the http.sys server.
 [+] : Statically linked OpenSSL (sgcIdSSLOpenSSL_Static): new functions available in sgcIdSSLOpenSSLHeaders for Win32 and Win64: X509_get0_notBefore, X509_get0_notAfter, X509_getm_notBefore, X509_getm_notAfter, ASN1_TIME_diff, SSL_get_shutdown, d2i_PKCS7_bio, PKCS7_free, d2i_CMS_bio, CMS_get0_type, CMS_get0_content, CMS_get0_eContentType, CMS_ContentInfo_free, RAND_priv_bytes and RSA_pkey_ctx_ctrl. They are also loaded from the OpenSSL DLLs when the static unit is not used.
 [+] : Servers: new public event OnMaxConnectionsExceeded on TsgcWebSocketServer, TsgcWebSocketHTTPServer and TsgcHTTPServer, raised with the peer IP and port every time a connection is rejected because MaxConnections has been reached, on every IOHandler (Default, IOCP and EPOLL). It runs in the thread that rejects the connection and is not synchronized.
 [+] : Kerberos single sign-on for servers (Enterprise edition): with Authentication.Negotiate enabled, users of an Active Directory or MIT Kerberos domain are signed in without a password prompt, on Windows and on Linux, for HTTP requests and WebSocket connections. The new OnNegotiateAuthentication event lets the application accept or reject each user (off by default).
 [+] : sgcHTML RichEditor: export the document to PDF. Set the new ExportPDF property to show an Export PDF button that sends the content of the editor to ExportPDFURL, and call the new SaveToPDFStream method on the server to return it as a PDF with selectable text, keeping headings, bold, italic, underline, strikethrough, colors, font sizes, serif and monospace fonts, lists, alignment, indents, quotes, code blocks and images. TsgcHTMLExportPDF has a new AddHTML method to write HTML content into a PDF report, and new italic and bold Courier fonts.
 [+] : New TsgcHTTPGateway component: the HTTP server can now forward requests to FastCGI backends (PHP-FPM, php-cgi and others) and SCGI backends over TCP, so Apache or nginx is no longer needed in front of them. Each handler is selected by path, prefix or extension (for example *.php to PHP-FPM and /app/ to a Python SCGI application), the CGI environment variables are built from the request following RFC 3875, the backend output is returned with its status and headers, FastCGI connections can be kept open and reused, the FastCGI error output is delivered to the OnStdErr event, and the gateway answers 502, 503 and 504 when a backend cannot be reached, is overloaded or does not answer in time. Call the Process method from OnCommandGet and OnCommandOther. New demo in Demos\20.HTTP_Protocol\18.FastCGI_SCGI_Gateway.
 [+] : TsgcHTTPGateway: new DirectoryIndex and FallbackResource properties for the handlers, like DirectoryIndex and FallbackResource in Apache (index and try_files in nginx). DirectoryIndex sends a request for a folder, such as / or /blog/, to its index file, for example index.php, and redirects a folder requested without the final slash. FallbackResource sends the requests that are not an existing file or folder to a script such as /index.php, so the pretty URLs of WordPress, Laravel and similar PHP applications work without rewrite rules.
 [+] : AI: new TsgcAIVoiceTranslator component, realtime speech to speech translation with OpenAI gpt-realtime-translate: streams the microphone, plays the translated speech and raises live transcripts of the source and the translated text. Language sets the target language and can change during a session, SendAudio accepts audio from your own source.
 [+] : sgcHTML: Bootstrap Icons 1.11.3 are now embedded and served at /bootstrap-icons.min.css, with the font inlined, so pages can use bi icons without a CDN. 
 [+] : sgcHTML: server events. Tabs, Select and Rating have a new OnChange event, TreeView, Calendar, Scheduler and Stepper a new OnSelect event, Modal new OnButtonClick and OnClose events and Toast new OnBodyClick and OnClose events. They fire on the server when the user acts on the component in the browser. Link the component to the engine with its HTMXEngine property and assign the event: the browser posts to the new ComponentEvents.Endpoint of the engine (/htmx-event by default) with the CSRF token and the session of the request, and the handler can return elements with hx-swap-oob to update the page. Pages without event handlers are not changed.
 [+] : sgcHTML: form validation. Every field of TsgcHTMLComponent_Form has a new Rules collection with required, range, length, regex, email and custom rules. The rules are written as HTML5 constraints with localized messages, so the browser checks them before the form is sent and shows the message under the field. The new Validate method runs the same rules on the server and fires the new OnValidate event for the custom rules, and GetValidationResponse returns the errors as htmx out of band elements that show inline. With the new LiveValidation property and the form linked to the engine with HTMXEngine, each field is checked on the server as soon as it changes. Forms without rules are not changed.
 [+] : sgcHTML: input masks. TsgcHTMLComponent_Edit and the fields of TsgcHTMLComponent_Form have new Mask and MaskChar properties with the characters of the Delphi EditMask (0, 9, #, L, l, A, a, C, c, >, < and \), so the EditMask of a TMaskEdit can be copied as is, for example (000) 000-0000. The browser formats the value as the user types and shows the mask as the placeholder, and phones open the numeric keypad when the mask only has digits. A masked form field is checked in the browser and on the server by Validate and LiveValidation. The DFM importer carries the EditMask of a TMaskEdit across. The new helpers sgcHTMLMaskApply, sgcHTMLMaskMatches and sgcHTMLMaskStrip format a database value, check a posted value and remove the literals before saving. The 24.FormValidation demo has a masked phone field. Inputs without a mask are not changed.
 [+] : sgcHTML: New TsgcHTMLComponent_QueryBuilder component, a visual query and filter builder with conditions grouped by AND and OR, over the columns of a linked Grid or its own Fields, with the operators of the AI Data Pack and value inputs that follow the type of each field. Ask a question in plain language and the AI Assistant turns it into rules the user can see and edit, also offline with the rule based fallback. GetSQLWhere writes the condition for your database with parameters only, Matches filters rows in memory, ToJSON and LoadFromJSON keep the rules in the session, and the new OnApply event receives the rules of each request. The Grid has a new RowFilter hook for in memory filtering. The texts are localized in the 17 sgcHTML languages. New demo 25.QueryBuilder.
 [+] : sgcHTML: accessibility (WCAG 2.2). Every component has new AriaLabel, AriaRole and AriaDescribedBy properties, written on its root element (on the input itself for the form controls), and the values set by the author always win. Turn on the new accessibility mode once at startup: Modal and Offcanvas are announced as dialogs with their title, Toast and Snackbar become live regions, pages get a skip link to the main content, and a keyboard engine adds arrow key navigation to Tabs, TreeView, Calendar, MultiSelect, ContextMenu and the menus, with the WAI-ARIA roles and states they need. With the mode off, pages are not changed. The help has a new Accessibility topic and an Accessibility Conformance Report (VPAT 2.5, WCAG 2.2 A and AA). Call sgcHTMLSetAccessibility(True) to turn the mode on.
 [+] : sgcHTML: DatePicker upgrade. New Size and Disabled properties like the TimePicker, presets (Today and 7 days ago by default, or your own captions and day offsets), disabled dates and disabled week days checked in the browser and on the server with the new IsDateAllowed method, and a new CalendarPopup mode: a text input formatted with the date pattern of the locale (or DisplayFormat), typed through the input mask, and a popup calendar that starts on the first day of the week of the locale (or FirstDayOfWeek), greys out the dates that cannot be chosen, shows ISO week numbers with WeekNumbers and can be used from the keyboard. The posted value is always the ISO date. GetDisplayValue and ParseDisplayDate format and read dates in any pattern. Date patterns, first day of week and captions in the 17 sgcHTML languages. A DatePicker that uses none of this is not changed.
 [+] : sgcHTML: Scheduler upgrade: resources (Resources, GroupByResource), recurring events (RecurrenceRule in RFC 5545 format and RecurrenceExceptions), a new Timeline view next to Day, Week and Month, a localized toolbar, drag to move and resize (AllowDrag, AllowResize, OnEventMove, OnEventResize) that also works from the keyboard with Alt and the arrow keys, SlotMinutes, FirstDayOfWeek and MaxEventsPerDay. With LiveSync the application broadcasts GetLiveSyncFragmentHTML after a change and every user refreshes their own view. Lock, Unlock and SharedLock make the shared events safe for several users. A scheduler that uses none of this is not changed. New demo 26.Scheduler, a live meeting room scheduler.
 [+] : sgcHTML: Calendar: events by date (Date, EndDate) and recurring events, navigation (previous, today, next) handled on the server without PrevURL and NextURL, drag an event to another day (AllowDrag, OnEventMove) also with the keyboard, FirstDayOfWeek, LiveSync, GetMonthHTML, Lock, Unlock and SharedLock. With an HTMX engine linked and no PrevURL or NextURL, the header now shows working navigation buttons instead of empty spans.
 [+] : sgcHTML: new recurrence rule engine for the RFC 5545 rules (DAILY, WEEKLY, MONTHLY and YEARLY with INTERVAL, COUNT, UNTIL, BYDAY with ordinals, BYMONTHDAY, BYMONTH, WKST and exception dates), used by the Scheduler and the Calendar: new unit sgcHTML_Recurrence with TsgcHTMLRecurrenceRule, sgcHTMLRecurrenceExpand, sgcHTMLRecurrenceNext, sgcHTMLRecurrenceIsValid and sgcHTMLRecurrenceAddException.
 [+] : sgcHTML: FileUpload upgrade: chunked and resumable uploads through the component events endpoint (ChunkedUpload, ChunkSize) with a progress bar, so large files reach the server in small parts and continue after a dropped connection, size and count limits (MaxFileSize, MaxFiles) and AllowedExtensions checked in the browser and on the server, image thumbnails (ShowThumbnails), paste from the clipboard (AllowPaste), AutoUpload, UploadFolder and the new OnUploadStart and OnUploadComplete events, which can refuse a file or return its URL. A resent last part never completes the upload twice. A JavaScript API lets other components upload through it, the RichEditor uses it for images. A FileUpload that uses none of this is not changed.
 [+] : sgcHTML: RichEditor upgrade: a new Standard toolbar preset and CustomToolbar for your own buttons, images uploaded through a linked FileUpload (ImageUpload) instead of being stored inline (AllowInlineImages), mentions with @ from a list or from the server with OnMentionSearch, a character limit with a counter (MaxLength, IsWithinMaxLength) and a server side HTML sanitizer: the new sgcHTMLSanitizeHTML function and GetSanitizedValue keep only the tags and attributes the editor produces and remove scripts, event handlers and unsafe links, also when the value is loaded with SanitizeOnLoad. A RichEditor that uses none of this is not changed.
 [+] : sgcHTML: Diagram upgrade: automatic tree and layered layouts (Layout, LayoutDirection, NodeSpacing, LevelSpacing), straight, orthogonal and curved connectors (ConnectorStyle), an org chart mode with photo and subtitle cards (OrgChart), export to SVG and JSON (GetSVG, ToJSON, LoadFromJSON, ShowExportButton) and editing in the browser: move, add, delete, connect and rename nodes with the mouse or the keyboard (Editable, ShowToolbar, SnapToGrid), with a server event for every change (OnNodeMove, OnNodeAdd, OnNodeDelete, OnConnect, OnDisconnect, OnLabelChange, OnLayout). With LiveSync every user sees the changes of the others, and Lock, Unlock and SharedLock make the shared diagram safe. A Diagram that uses none of this is not changed.
 [+] : sgcHTML: Map upgrade: markers from a dataset (LoadFromDataSet, MarkerID), marker clustering with the embedded Leaflet.markercluster 1.5.3 (Clustering, ClusterRadius), GeoJSON layers (GeoJSONLayers), your own tile server (TileURL, TileAttribution, TileSubdomains, MinZoom, MaxZoom) and live markers that move, appear and disappear for every user through fragments (LiveMarkers). The Leaflet files can be served from your own paths. A Map that uses none of this is not changed.
 [+] : sgcHTML: Grid: range selection with the mouse or Shift and the arrow keys and copy to Excel (CellSelection), paste from Excel with the new OnPaste event to accept or refuse the values (AllowPaste), a right click row menu through a linked ContextMenu (RowContextMenu), whose new OnItemClick event receives the row, and import of CSV, TSV and XLSX files (AllowImport, ImportMaxSize, ImportHasHeader, OnImport). The new sgcHTMLReadXLSX function reads any sheet of an Excel file. A Grid that uses none of this is not changed. New demo 27.Workbench with the upgraded FileUpload, RichEditor, Diagram, Map and Grid.
 [+] : sgcHTML: New TsgcHTMLComponent_FileManager component, a file manager for document portals with a folder tree, a breadcrumb, details and thumbnails views and a details pane that previews images, PDF files (embedded pdf.js) and text files. Users create folders, upload with drag and drop (chunked and resumable, with progress), download, rename, delete, move and copy with the mouse, the keyboard, the context menu or copy and paste, and search by name. Storage goes through a provider: the built in file system provider works on RootFolder, and a subclass of TsgcHTMLFileManagerProvider can keep the files in a database or a cloud store. Secure by default: only downloads are allowed until Permissions enables more, every path is validated on the server, and files are served through signed links that expire (TokenLifetime, TokenSecret). GetShareURL creates download links that work without a session, and OnGetPermissions, OnBeforeOperation and OnAfterOperation apply roles per user and feed an audit trail. CustomCommands with an Extensions filter and OnItemDetails add your own actions and details, and LiveSync refreshes every browser that shows a changed folder. The HTMX engine serves the files at <ComponentEvents.Endpoint>/file and streams them in the Indy, HTTP.sys and WebBroker servers. The texts are localized in the 17 sgcHTML languages. New demo 28.FileManager, a document portal with users and roles, a live audit trail, presence, storage statistics and PDF signing.
 [+] : sgcHTML: New TsgcHTMLComponent_Tooltip component, which attaches tooltips to any element by CSS selector or by component, with placement, trigger, delay, colour variant, width and HTML content that is sanitized on the server. Tooltips can be hovered, are dismissed with Esc and also show on keyboard focus (WCAG 1.4.13), and elements swapped in by htmx get their tooltips too.
 [+] : sgcHTML: New TsgcHTMLComponent_Tour component, a guided product tour for first-run onboarding: a spotlight on the target of each step, a step card with Back, Next, Skip and Done buttons and progress, keyboard navigation with focus moved into the card and returned at the end, right to left support, AutoStart remembered per browser, and the OnStepChange, OnSkip and OnComplete server events to record the onboarding of each user. The texts are localized in the 17 sgcHTML languages. New demo 29.Tour, a SaaS console with tooltips, two tours and a live onboarding funnel.
 [+] : sgcHTML: New TsgcHTMLComponent_CodeEditor component, a code editor built on CodeMirror 6, embedded and loaded once per page with no CDN, with syntax highlighting for SQL (Standard, PostgreSQL, MySQL, MSSQL and SQLite dialects), JSON, JavaScript, HTML, CSS, XML, Markdown, Python and Pascal. It has line numbers, folding, find and replace, autocomplete with SQL table and column completion from SQLSchema or a linked Grid, JSON checking in the browser and on the server (ValidateJSONValue), light and dark themes that follow the page, and a read-only mode. The editor posts its value with the form like any other field, works with the Form validation rules and raises the OnChange server event. The texts are localized in the 17 sgcHTML languages. New demo 30.CodeEditor, an admin console with a SQL console, JSON settings applied live and code snippets.
 [+] : sgcHTML: New TsgcHTMLReport component, a banded report engine that prints to PDF with the own PDF engine, with no external reporting tool. Report, page and group headers and footers and a detail band, designed in the Object Inspector or in code; text, image, line, rectangle, rich text, chart, barcode and QR code items; data from a TDataSet, a Grid, a JSON array or an event; expressions such as [Customer], [Amount:#,##0.00], [Sum(Amount)], [Count], [Report.Page] of [Report.Pages] and [Param.Region]; nested groups with subtotals, a grand total, KeepTogether, page breaks and repeated group headers; report parameters; PrintIf conditions; charts per group or for the whole report (bar, horizontal bar, stacked, line, area, pie and doughnut) drawn into the PDF on the server; number and date formats that do not depend on the regional settings of the server; LoadFromGrid builds a ready report from a Grid in one call, and ExportToXLSX writes the data to Excel.
 [+] : sgcHTML: New TsgcHTMLComponent_ReportViewer component that shows a TsgcHTMLReport in the browser: a parameters panel (text, number, date, date range, list and checkbox), a preview through the embedded pdf.js so the preview and the printout are the same PDF, Print, Download PDF and Export to Excel. The files are generated on request through signed links that expire and are bound to the session, OnGetReport returns a report per user and OnBeforeGenerate checks permissions and values. New PDF drawing methods (polygon, ellipse, arc, pie, rounded rectangle, dashed lines, rotated text) and the sgcHTMLReportDrawChart, sgcHTMLReportDrawBarcode and sgcHTMLReportDrawQRCode helpers. The texts are localized in the 17 sgcHTML languages. New demo 31.ReportViewer with an invoice, a sales report by region with charts and printing of a grid.
 [*] : sgcHTML PDFViewer: replacing a viewer on the page, for example with an htmx swap, left the window resize listener of the previous viewer in place.
 [+] : sgcHTML: IDE palette bitmaps for the FileManager, Tooltip, Tour, CodeEditor, Report and ReportViewer components.
 [+] : sgcHTML PDF export: Unicode text with TrueType fonts. AddFont and AddFontFromStream load .ttf and .ttc files, SetFontName draws with them, FallbackFonts and AutoFallback (fonts installed on the system) cover characters the current font lacks, fonts are subset and the text can be copied and searched, Chinese, Japanese and Korean lines break correctly, and Arabic and Hebrew print right to left with Arabic letters joined. New HTML layout API (LayoutHTML, DrawLayout, MeasureLayout). PDFs that use no TrueType font are unchanged.
 [+] : sgcHTML: TsgcHTMLReport subreports (SubReport and LinkFields on a subreport item, OnBeforeSubReport, nested subreports that continue across pages), rich text items with AutoHeight that flow across pages, report fonts (Fonts, FontsFolder, DefaultFontName, FallbackFonts, AutoFallback, item FontName) so reports print Chinese, Japanese, Korean, Arabic, Hebrew, Cyrillic and Greek text, and the report definition as JSON (SaveToJSON, LoadFromJSON, OnGetSubReport). A report can be generated from several threads while its definition changes, with no locking in the application.
 [+] : sgcHTML: New TsgcHTMLComponent_ReportDesigner, a visual report designer in the browser for developers and end users: toolbox, data fields, bands, drag and resize of items between bands, property inspector, parameters, fonts, undo and redo, live preview and save through OnSave, with designs per user. In the Delphi IDE (10.4 and later) a double click on a TsgcHTMLReport opens the same designer and saves the report into the form. Components can accept larger server event bodies (MaxComponentEventBody). The texts are localized in the 17 sgcHTML languages. New demo 32.ReportDesigner with orders and nested subreports, a letter whose text flows across pages, an invoice in six languages and per user designs.
 [+] : sgcHTML: New TsgcHTMLComponent_ImageCropper for profile photos and scanned documents. Photo mode: crop box with handles, aspect ratio presets, circle shape for avatars, zoom, pan, rotate, straighten, flip and a live preview. Document mode: four corners with a magnifier, perspective correction and the Grayscale, Black and white and Enhance filters. Images come from a file, drag and drop, paste, the camera or a URL, and the result is rendered from the original pixels as JPEG, PNG or WebP at the size you set. OnCrop and UploadFolder save it on the server, which checks the format, the size and the image header before it accepts it, and FieldName and TargetSelector put it into a form or an image. Keyboard accessible and localized in the 17 sgcHTML languages. New demo 33.ImageCropper.
 [+] : sgcHTML: New TsgcHTMLComponent_FormBuilder, a form designer in the browser for end users. Users add text, choice, date, file and layout fields from a toolbox, arrange them on a 12 column grid, set labels, options, validation rules, input masks and conditional visibility, preview the real form and save it. The design is a JSON definition of a TsgcHTMLComponent_Form, so the published form keeps validation, masks and live validation; OnSave and OnGetForm store and load designs per user, and the server checks every posted definition. TsgcHTMLComponent_Form adds LoadFromJSON, SaveToJSON, GetJSONSchema (JSON Schema 2020-12), GetValuesJSON, conditional fields, heading, text block and divider items, Title, Description and ColSpan columns. Localized in the 17 sgcHTML languages. New demo 34.FormBuilder.
 [+] : sgcHTML: New TsgcHTMLComponent_Spreadsheet, a grid with formulas for web apps. Cells take formulas with 54 functions (math, logic, text, lookups with VLOOKUP, HLOOKUP, INDEX and MATCH, SUMIF and COUNTIF, dates and PMT, FV, PV and NPV), number, currency, percent and date formats, bold, italic, alignment and colors, and the keyboard and clipboard work like Excel, copy and paste included. Inserting and deleting rows and columns adjusts every reference. The server calculates every change, checks every limit and sends back the changed cells; OnCellChange validates and persists, OnGetSheet gives each user their own sheet, and LiveSync updates every open browser. XLSX import and export keep formulas, styles, column widths and frozen panes. New unit sgcHTML_Formula with the formula engine and TsgcHTMLSpreadsheetSheet, also usable without the component. Localized in the 17 sgcHTML languages. New demo 35.Spreadsheet.
 [*] : sgcHTML XLSX export: cells can now carry formulas, styles, column widths and frozen panes; a new sgcHTMLReadXLSXSheet reads them back. Workbooks written the existing way are unchanged.
 [+] : AI: MCP client tool pinning, the client keeps a SHA-256 fingerprint of every tool it lists and blocks a tool whose description, input schema or annotations change until you accept the change, with the new synchronous GetToolsList and CallTool methods.
 [+] : AI: TsgcAIChat supports tool calling on all providers with ChatWithTools and AddToolResult (OpenAI, Anthropic, Gemini, DeepSeek, Ollama, Grok and Mistral).
 [+] : AI: new TsgcAIAgent component, runs the tool loop for you on every provider: offers your tools and the tools of your MCP servers to the model, executes the calls, asks approval for tools that change data, and stops on the answer, MaxSteps, Cancel, the token limit or an error, with OnStep and OnUsage events.
 [+] : AI: TsgcAIChat model aliases, ChatOptions.Model can be a name like smart or fast mapped to a model and provider in ModelAliases, loaded from a file, JSON or a URL.
 [+] : AI: TsgcAIChat Fallbacks, when a provider fails with a connection error, HTTP 5xx, HTTP 429 or an unknown model, the request is sent to the next provider and model of the list, OnFallback reports it.
 [+] : AI: TsgcAIChat reports the input, output and cached tokens of every request in LastUsage and OnChatUsage, with UserId and SessionId.
 [+] : AI: new TsgcAIUsageMeter component, assign it to TsgcAIChat.UsageMeter to price every request by provider and model, keep the totals per user and session and enforce total, daily or monthly budgets.
 [+] : AI: TsgcAIUsageMeter exports the usage to CSV or to any TDataSet and can send every request as an OpenTelemetry span (GenAI conventions) to an OTLP/HTTP collector without blocking the chat.
 [+] : AI: new TsgcAIGuardrails for TsgcAIChat and the agent: allowed and denied tools with wildcards, tool approval, redaction of e-mails, phones, cards, IBANs, IP addresses and custom patterns before the request with the originals restored in the answer, and JSON schema validation of structured answers.
 [+] : Demos: new AI Agent demo (15.AI\02.Applications\11.AIAgent), an agent that answers questions about a list of invoices with local tools and an approval dialog, optional MCP tools with tool pinning, model aliases and a fallback provider, PII redaction and a usage meter with a session budget and CSV export.
 [+] : AI: TsgcAIChat.LastFinishReason returns why the provider ended the last answer, and TsgcAIAgent stops with aasrMaxTokens when the final answer was cut by the token limit.


 [*] : Delphi 7 to Delphi 2009 with the Indy that ships with Delphi: decoding base64 into bytes no longer damages binary data, which broke JWT signatures among other things.
 [*] : HTTP/3 server: a request with an Authorization header no longer fails with an access violation, so Basic and Bearer authentication now work over HTTP/3.
 [*] : http.sys server on Delphi 7: the server now starts (it failed with "parameter is incorrect") and binding an SSL certificate no longer crashes.
 [*] : http.sys server: logins with a Windows account through Basic authentication no longer leak a handle per login.
 [*] : http.sys server: a request whose headers do not fit in the receive buffer (very large cookies or Kerberos tokens, long query strings) is now read correctly; it could be read from freed memory or never answered.
 [*] : http.sys server: an unexpected error while receiving requests is now reported in OnException and the server either keeps working or reports Active = False so it can be restarted; it used to stop answering silently while still reporting Active.
 [*] : OpenSSL: fixed a sporadic access violation at address 00000001 when loading a PKCS#12 (.p12) certificate with a password, when several components using OpenSSL run in the same process. The password callback is now read with the official OpenSSL API.
 [*] : OpenSSL: fixed IOCP and EPOLL TLS servers that never closed a connection whose first bytes are not TLS (for example a plain HTTP request) when AllowPlainText is disabled, so the socket kept a MaxConnections slot until the client gave up. While such connections were open, other TLS clients could also fail during the handshake.
 [*] : madExcept no longer reports an InitializeCriticalSection leak on shutdown from sgcWebSocket_Helpers. On Windows the NotifyMethod lock is now an SRW lock, which needs no cleanup (a critical section is kept as the fallback for Windows XP).
 [*] : Setup: fixed the detection of the installed Delphi/C++Builder versions. The trial installer for all versions no longer shows a "has not been detected" message for every version that is not installed (starting with Delphi 7), and no longer skips building the packages of the versions that are installed. The Lazarus trial no longer reports that Delphi 13 has not been detected. A version is now also detected when its App registry value is missing or out of date, and a version that is installed but has not been started yet with the current Windows user is now named on the versions page.
 [*] : Setup: the trial installer now installs the components in the Embarcadero Trial edition of Delphi and C++Builder, as it already did in the Community Edition. Before, the files were only extracted and the IDE showed no components. When a design package to register is not found, the installer now names the missing files and their folder instead of finishing without an error.
 [*] : Setup: with the "Build Rad Studio IDE Win64" option, the trial installer now copies the 64-bit BPLs to the Win64 BPL folder, where it used to copy the 32-bit ones, so the components load in the RAD Studio 64-bit IDE.
 [*] : Setup: when a package fails to compile, the error message now shows the compiler error from the log instead of a generic Windows message such as "Incorrect function". When the output file cannot be written because Delphi or another application is using it, the installer now says so and offers to retry the compilation. The installer also detects a running Delphi/C++Builder IDE when its Object Inspector is docked, and asks to close it before installing.
 [*] : Setup: the C++Builder 10.1 Berlin and later Win64 package is now compiled on the customer machine from the package source with dcc64, the same way as the release build, instead of the C++Builder project with the Win64 linker, which could produce a package with broken exception handling.
 [*] : Setup: the Back button of the Delphi versions page now returns to the IDE page; before, it stayed on the versions page. The Options page is still shown only after the Options button of the IDE page.
 [*] : HTML designer, Delphi 10.4 and later: opening Tools > Options in the IDE no longer fails with "Resource TsgcHTMLDesignAIOptionsFrame not found".
 [*] : sgcHTML: the Bootstrap and htmx resources (sgcHTMLResources.RES) are now linked into the application. Before, the application failed at runtime with "Resource SGC_CSS_BOOTSTRAP not found" or "Resource SGC_JS_HTMX not found".
 [*] : sgcHTML: PDFViewer: fixed a security issue (CVE-2024-4367) where opening a crafted PDF could run JavaScript in the page. The viewer now opens documents with isEvalSupported set to false, which closes the issue for the bundled pdf.js 3.11.174 and for any pdf.js version set in PDFJSLibURL.
 [*] : sgcHTML: the Kanban (SortableJS), RichEditor (Quill), Map (Leaflet) and PDFViewer (pdf.js) components now load their JavaScript libraries from the application itself, embedded as resources, instead of a public CDN, so pages work on intranets and offline networks. Each library is linked only when its component is used. The Site component now uses the embedded Bootstrap too. SortableJSPath, PDFJSLibURL and PDFJSWorkerURL can still point to a CDN.
 [*] : sgcHTML: PDFViewer: pdf.js updated from 3.11.174 to 5.7.284 (legacy build, embedded). JPEG 2000, JBIG2 and CCITT images decode without WebAssembly through the embedded fallbacks. Supported browsers are Chrome and Edge 125+, Firefox ESR and Safari 18+. PDFJSLibURL can still point to a pdf.js 3.x file.
 [*] : sgcHTML: PDFViewer: Download and Print of a PDF set through Base64 data produced an empty file.
 [*] : sgcHTML: Offcanvas: the panel was rendered without the offcanvas class that Bootstrap needs, so it was neither hidden nor positioned as a side panel. The root element now has the offcanvas class together with the placement class.
 [*] : sgcHTML: TreeView: a node with children was rendered with two style attributes, so the browser ignored the second one and the pointer cursor never showed. The row now has a single style attribute with both values.
 [*] : sgcHTML: DatePicker: the Build class function set the component name instead of the ElementName, so the input was rendered without a name and with the id dp_. It now sets ElementName.
 [*] : sgcHTML: SignaturePad: a pad rendered while hidden, for example inside a Modal or a Tab that is not shown yet, had a canvas of 0x0 pixels, so nothing could be drawn and an empty signature was posted. The canvas now takes its size when it becomes visible and keeps the drawing when it is resized.
 [*] : AI: the default models now use current model ids, because the old ones are retired: TsgcHTTPOpenAIChatBot_Transcription.Model whisper-1 to gpt-transcribe, TsgcHTTPOpenAIChatBot_ChatCompletion.Model gpt-4o-mini to gpt-6-luna, TsgcAIVoiceAgent transcription gpt-4o-mini-transcribe to gpt-transcribe, the OpenAI speech request tts-1 to gpt-4o-mini-tts and TsgcHTMLComponent_AIChat.ModelName gpt-4o to gpt-6-astra. The translation endpoint keeps whisper-1.
 [*] : AI: the demos, help and samples use current model ids of OpenAI, Anthropic, Google Gemini, xAI Grok, Mistral and DeepSeek.
 [*] : AI: TsgcAIOpenAITranslator no longer depends on whisper-1, which OpenAI removes with the /v1/audio/translations endpoint on 2027-02-26. It now transcribes with gpt-transcribe and translates the text with a chat model: new TranslatorOptions.Translation.ChatModel (gpt-6-luna) and Language (English by default, so the output is the same as before).
 [*] : AI: TsgcHTTP_API_OpenAI CreateTranscription and CreateTranslation with a request FileName now record the microphone into that file. Before, they recorded to an empty path and raised "The audio file has not been created.".
 [*] : C++Builder: the runtime packages link again. The Negotiate (Kerberos) authentication unit now loads secur32.dll on first use instead of importing it statically, which left 8 unresolved SSPI externals in every C++Builder version. 
 [*] : HTTP/2 server: connection-specific header fields (Connection, Keep-Alive, Proxy-Connection, Transfer-Encoding, Upgrade, and TE with any value other than trailers) are no longer sent in HTTP/2 responses, as RFC 9113 requires. They were sent when the response set CloseConnection or added them to CustomHeaders, and strict clients treat such a response as malformed.
 [*] : HTTP/2 server: Safari closed the connection with a COMPRESSION_ERROR after a few responses, so every request in flight failed with "The network connection was lost". The HPACK encoder halved and regrew its dynamic table once it was full, sending a table size update on almost every response to clients that keep the default header table size. The table now only grows up to the size the peer allows, and is only reduced when the peer lowers its setting.
 [*] : HTTP/2: the HPACK encoder no longer carries on when a pending table size update does not fit in the header block, which could leave the dynamic table of the peer out of sync.
 [*] : Fixed WebRTC connections that sometimes failed with "DTLS error: Handshake failed. the ServerKeyExchange signature does not verify" on one peer and "the peer sent the fatal alert 51" on the other. When ICE moved between the direct path and the TURN relay during the handshake, the peer answering the handshake started a second one for the same peer and the two answers got mixed. All the paths of a peer connection now share one DTLS session.
 [*] : C++Builder: C++Builder 12 and 13 Win64x runtime packages, fixed an access violation when freeing an object with an interface field declared in another package (the Win64x linker marks interface type information as code in the .bpi; the build now corrects every .bpi).
 [*] : C++Builder: the components were disabled in the form designer for the Windows 64-bit (Modern) platform when the packages were built from the .dpk files, because the package .res files did not declare Win64x.
 [*] : Setup: fixed the /platforms= command-line switch, "all" was ignored and could raise an out-of-range error.
 [*] : HTTP Gateway: fixed the compilation error "Undeclared identifier: URI" when building with Delphi 7 to 2010 and the Indy 10 version that ships with the IDE.
 [*] : HTTP client: TLSOptions.Assign now copies VerifyDepth and Preset, so a custom VerifyDepth set on TsgcAIChat, the API clients or any component that assigns these options is no longer reset to 0.
 [*] : WebSocket server: SSLOptions.Assign now copies VerifyCertificate_Options and the OpenSSL options shared with the client (APIVersion, LibPath, VersionMin, CurveList, LegacyProvider).
 [*] : UDP: DTLSOptions.Assign now copies VerifyCertificate_Options.
 [*] : AI: MCP client: the tools listed by a server now keep their input schema exactly as received in RawInputSchema, so nested objects, enums, type arrays and additionalProperties are no longer lost, and a server that relists those tools sends the same schema.
 [*] : AI: MCP client: assigning MCPOptions (or HeartBeat) no longer raises "Cannot assign a TsgcAI_MCP_Client_HeartBeatOptions", and assigning the authentication options now copies the ApiKey value and the CustomHeader header and value.
 [*] : AI: Anthropic answers that start with a thinking block (Claude Haiku 5.5, Sonnet 5.5, Opus 5.5) returned an empty text, now every text block is read and the thinking blocks of a tool turn are sent back unchanged to Anthropic.
 [*] : AI: TsgcAIChat structured output with Anthropic (ChatJSON, ResponseFormat rfJSONSchema) failed on Claude Sonnet 5.5, Opus 5.5 and Fable 5.1, which reject a forced tool, now the schema is sent as output_config.format, so it also works together with tools and with ChatStream.
 [*] : AI: TsgcAIChat with Anthropic structured output no longer fails with HTTP 400 when the JSON schema uses keywords the API does not support, like minimum, maximum, minLength, maxLength or maxItems: they are moved into the description of the field, the way the official SDKs do, and Guardrails.Schema can still validate them in the answer.
 [*] : AI: TsgcAIChat sends max_completion_tokens instead of max_tokens to OpenAI, required by the gpt-5 family and the o-series reasoning models, DeepSeek, Grok, Mistral and Ollama keep max_tokens.
 [*] : HTTP Client: Fixed GetSSE and PostSSE raising an error, or losing text on older Delphi versions, when a UTF-8 character (accents, CJK, emoji) was split between two network reads.
 [*] : AI: Fixed streamed answers losing the last line when the server closed the stream without a final line end.
 [*] : AI: Fixed the MCP client streamable HTTP transport losing a server event split between two network reads. OnMCPStreamMessage is now raised once per event, in order, and logging and progress notifications received on that stream now raise OnMCPLoggingMessage and OnMCPProgress.
 [*] : OpenAPI Server: Fixed a spec file saved as UTF-8 without BOM being read in the ANSI code page. TsgcWebSocketServer_HTTPAPI: Fixed text responses sending every character outside the Windows code page as ? when the content type declared utf-8.
 [*] : AI: Fixed the compilation of the AI components for iOS, Android and Linux64 in the Enterprise and All-Access editions, and the chat, OCR, document extractor and WebRTC voice agent units now read strings with the right offset on iOS and Android.
 [*] : Demos: fixed the compilation of the Stream Video demo and of the DataSnap HTML server demo.
 [*] : C++Builder: the 10.1 and 10.2 packages now link the system libraries they need.




## 2026.10.0: 2026 October

 [+] : TsgcOpenAPI_Client: new property UserAgent to set the User-Agent header sent with every request, set it to an empty string to omit the header.
 [+] : New OnBeforeHeartBeat event on the WinHTTP WebSocket client, so the application can send its own keep-alive message every HeartBeat interval.
 [+] : WebSocket client: when the server refuses the connection (for example 401 Unauthorized because the access token has expired), the body of the server answer is now available in the OnException event with TsgcWSConnectionClient(Connection).HandshakeResponseBody, so the application can see why it was refused.
 [+] : New QueueOptions.DrainedMode property, to choose when the OnQueueDrained event is raised. qdmTransition (default) keeps the current behaviour: the event is raised when the outgoing queue of a connection becomes empty. qdmEveryPass raises it on every pass of the connection loop, on the connection's own thread, even when no queue level is enabled, so the application can send its own pending data from that thread. It applies to the WebSocket client, server and HTTP server with the default IOHandler.
 [+] : AI Chat images: ChatWithImage sends an image to the AI, the new OnChatImage event is raised when the AI answers with an image, and the new ImageOutput option lets Gemini answer with images and keep editing them message after message. The OpenAI image edit request now supports the gpt-image-1 options and several input images.
 [+] : AI Chat can ask the AI to answer with JSON that follows a schema you provide, on OpenAI, Anthropic, Gemini, DeepSeek, Ollama, Grok and Mistral. The new ChatJSON method asks again when an answer cannot be read.
 [+] : New TsgcAIDocumentExtractor component: give it a PDF or an image and a JSON schema, and get validated JSON back from OpenAI, Anthropic, Gemini and the other vision models. Built in presets for invoices, receipts and identity documents, a confidence value for every field, one automatic retry when the answer does not follow the schema, and an optional local OCR with the new TsgcAIOCRTesseract component, used always or only when the vision request fails.
 [+] : AI Chat accepts PDF documents and several files in one message: new ChatWithDocument, ChatWithAttachments and ChatJSONWithAttachments methods. PDF files are sent to OpenAI, Anthropic and Gemini as they are.
 [+] : AI Chat: new TLSOptions property to choose the OpenSSL version and the TLS options used by the provider requests.
 [+] : New TsgcAIOCRWindows component: local OCR with the text recognition built into Windows 10 and later, no installation needed. The document extractor can use it or Tesseract.
 [+] : MCP server and client now support the MCP 2026-07-28 specification. The same server answers both the new stateless clients and the existing 2025-11-25 clients such as VS Code and Claude, so nothing changes for the clients you already have. New in 2026-07-28: server/discover, the protocol version and client details sent with every request, the Mcp-Method and Mcp-Name request headers (checked by the server), cache hints on list results and the new error codes. New MCPOptions.Cache, Instructions and Extensions options on the server.
 [+] : MCP subscriptions/listen: a client can open one long lived stream to receive tools, prompts and resources list changes and resource updates. The existing Send notification methods reach these clients too, the stream is closed cleanly when the server stops, and the new ListenersCount and NotifySubscriptions members are available on the server component (MCPOptions.Subscriptions, enabled by default).
 [+] : MCP multi round trip requests: a tool, prompt or resource can now ask the client for input (a form, a web page, an AI answer or the client roots) and continue when the client calls again with the answers. The state kept between calls is signed and expires (MCPOptions.MRTR, 600 seconds by default). On the client, the new OnMCPInputRequired event answers these requests, and the existing roots, sampling and elicitation handlers answer them automatically.
 [+] : MCP Tasks extension: a long running tool can return a task that the client checks until it finishes, can answer when the task needs input, and can cancel (MCPOptions.Tasks on the server, off by default; CreateTask and the OnMCPTaskCancel and OnMCPTaskUpdate events). The client declares support with MCPOptions.Tasks.Enabled and follows the task automatically, raising OnMCPTaskCreated, OnMCPTaskStatus and OnMCPTaskCompleted.
 [+] : MCP client: new MCPOptions.ProtocolEra (Auto by default). Auto tries the 2026-07-28 protocol first and falls back to 2025-11-25 when the server does not support it, remembering the answer per server. New Discover method, OnMCPDiscover and OnMCPListChanged events, and tool parameters marked with x-mcp-header are sent as request headers.
 [+] : MCP client authorization (MCPOptions.Authorization, off by default): on a 401 the client finds the authorization server by itself, registers with a client id metadata document or dynamic registration, signs in with PKCE, checks the issuer of the answer and keeps the credentials per authorization server, refreshing the token when it expires. New OnMCPAuthorizationURL and OnMCPAuthorizationCredentials events. The built-in authorization server of the MCP server now sends and advertises the issuer, and checks client registrations more strictly.
 [+] : New TsgcAIVoiceAgent: a realtime voice agent that listens, detects turns, talks back and calls tools, over OpenAI Realtime or Gemini Live, on WebSocket or WebRTC. Built in audio on Windows, Android and iOS, a G.711 path for telephony, server, semantic or client voice activity detection, barge-in, live transcripts, and tools from the OnToolCall event or from an MCP client.
 [+] : New TsgcHTMLAuth component and session stores for sgcHTML applications: session cookie, login and logout, idle session close and failed login limit. sgcHTML pages are also protected against cross site request forgery when the authentication component is used.
 [+] : sgcHTML routes accept path parameters, for example /customers/{id}/edit, can be limited to the HTTP methods you choose, and read the headers, cookies and body of the request. New DispatchDirect method and a new unit to test sgcHTML pages without a socket.
 [+] : sgcHTML realtime and navigation: server sent events can now carry the updates instead of WebSocket, with automatic fallback and replay of the updates missed while disconnected, also on the plain HTTP server. New navigation options in the page template change pages without a full reload, keeping the scroll position and what the user was typing.
 [+] : New AI Data Pack for sgcHTML. Ask a grid, a data table or a pivot a question in plain language and it filters, sorts, groups, limits or highlights the rows, fills a form from pasted text and suggests values for a column. It works with no API key, does not send your rows to the AI provider unless you allow it, and every suggestion is checked against your own columns and accepted by a person. Includes the new TsgcHTMLComponent_InlineAIPrompt component and the demo 18.AIData.
 [+] : New Web Push for sgcHTML applications, to reach a user whose browser is closed (Enterprise and All-Access editions only). New notification inbox and notification preferences components on every edition, over WebSocket or server sent events. The notification component delivers in the page when the user is looking at it and as a web push when not.
 [+] : New AI page generator in the visual designer. Describe the page in plain language, or point it at a screenshot, a mockup or a photo of a sketch, and it builds the page out of your own components and applies it only when you accept. The settings are under Tools, Options, Third Party. The design surface now reads and writes the page as JSON.
 [+] : New MCP Apps support: an sgcHTML page can be shown inside Claude, ChatGPT and VS Code. The MCP server behind TsgcWSAPIServer_MCP is reachable as MCPServer, so MCP Apps can be published over HTTP and WebSocket, and the new InlineAssets option writes the stylesheet and the script inside the document. New demo 19.MCPApp.
 [+] : New TsgcHTMLComponent_Geolocation component for sgcHTML: reads the GPS position of the browser once or continuously and sends latitude, longitude, accuracy, altitude, heading and speed to the server, by form post, WebSocket or redirect. It can show a locate button with the current position or work hidden in the page.
 [+] : sgcHTML Lazarus demos: the run time demos are now available for Lazarus and Free Pascal, each one as a console server and an optional desktop window. The Lazarus package now includes the sgcHTML CRUD and MCP Apps units.
 [+] : New CRUD component for sgcHTML: the list with search and paging, the form, the delete and the code that writes in one component, over a dataset or your own SQL, with a version field against overwrites, child lists and CSV export. New IDE wizard Tools, New sgcHTML CRUD page, the new sgcHTMLGen command line tool that writes a CRUD page in Object Pascal or C#, and the new MessageSession method on the HTMX engine to check a form sent over the socket against the session behind it.
 [+] : sgcHTML CameraScanner: new RedirectURL property, after a scan the browser opens that page with the scanned code, for example a search page (empty by default).
 [+] : sgcHTML CameraScanner: new PolyfillURL property, loads a barcode decoder on browsers that have none built in, like every browser on iPhone and iPad (empty by default).
 [+] : sgcHTML Pagination: new HTMXGet, HTMXTarget and HTMXInclude properties, the page links load the next page with htmx (hx-get with page=N) and keep the normal link for browsers without JavaScript (empty by default, the output is unchanged).
 [+] : sgcHTML AutoComplete: new acHTTP mode and SearchURL property, the suggestions are requested over plain HTTP with htmx while the user types, with the same debounce and minimum length, and the server answers with GetResultsFragmentHTML.
 [+] : sgcHTML Grid: new SortMode (gsmServer), SortURL, SortField, SortDescending, HTMXTarget, HTMXInclude and ServerFilter properties, the header cells sort on the server with htmx (hx-get with sort=Field or sort=-Field) and an optional filter row sends one f.<Field> input per column while the user types, keeping the current sort (client sort by default, the output is unchanged).
 [+] : sgcHTML Grid: new column properties Sortable, Filterable and FilterKind (gfkText, gfkRange), with the server sort a column that is not Sortable keeps a plain title, with ServerFilter a column that is not Filterable gets an empty cell and a gfkRange column gets two inputs f.<Field>.from and f.<Field>.to, the browser side sort skips a column that is not Sortable, and the server pager now keeps the current server sort and HTMXInclude (defaults keep the output unchanged).
 [+] : New htmx attribute constants for hx-put, hx-delete, hx-vals and hx-include.
 [+] : sgcHTML pages switch to a right-to-left layout automatically for Arabic, Hebrew, Persian, Urdu and the other right-to-left languages: the page reads from the right, loads the right-to-left Bootstrap stylesheet (now included in the library) and the components mirror, from the sidebar and the steppers to the chat and the grid. Left-to-right pages do not change. New HtmlDir and Dir properties force a direction when you need one (empty, automatic, by default). New demo 22.RTL.
 [+] : sgcHTML Presence: the Online, Away, Busy and Offline status words are now translated in the 17 built-in languages.
 [+] : New post-quantum cryptography in the sgcCrypto pack, in pure Object Pascal with no external library: ML-KEM (FIPS 203), ML-DSA (FIPS 204) and SLH-DSA (FIPS 205) keys as SubjectPublicKeyInfo, PKCS#8 and PEM, the X-Wing hybrid key encapsulation, X.509 certificates and requests with post-quantum keys, and JWT signing with ML-DSA (RFC 9964). Checked with the NIST known answer tests, with new demos.
 [+] : The cryptography of the library is hardened against timing attacks (RSA blinding, constant time elliptic curve and Ed25519, AES and GHASH without secret indexed tables). Private keys are verified on import, signatures that are not minimal DER are rejected, and the certificate chain validation enforces path length and name constraints. HMAC signed JWT tokens accept a binary secret through the new SecretBase64URL property.
 [+] : New native TLS 1.3 and TLS 1.2 engine in Object Pascal, client and server, with no OpenSSL and no SChannel, on the Indy handler and on the IOCP and EPOLL servers. It negotiates the hybrid post-quantum groups (X25519MLKEM768, SecP256r1MLKEM768, SecP384r1MLKEM1024), ALPN, SNI and client certificates, and the new UseSystemRoots property uses the certificates the operating system already trusts. TLSOptions.Version is the lowest version allowed: tls1_2, the default, negotiates TLS 1.2 and TLS 1.3, and tls1_3 only TLS 1.3. For TLS 1.2 only, list only TLS 1.2 suites in NativeTLS_Options.CipherSuites.
 [+] : The IOCP and EPOLL servers can now use a TLS library other than OpenSSL. Write a TLS provider for your library, for example SecureBlackbox, and the event-driven engine drives it exactly like the built-in one.
 [+] : Servers: new SSLOptions.AllowPlainText property (disabled by default) lets a TLS server also accept plain HTTP and WebSocket connections on the same port, detecting TLS from the first byte the client sends. SSLOptions.PlainTextPolicy serves, redirects (308 to https) or rejects (400) the plain connections, SSLOptions.PlainTextTimeout sets how long to wait for the first byte, and the new Connection.TLS property and Server.IsTLS(AContext) method (usable in OnCommandGet) tell which transport is in use. Works with the default, IOCP and EPOLL IOHandlers.
 [+] : New SAML 2.0 service provider, TsgcSAMLServiceProvider: single sign-on with Entra ID, Okta, AD FS, Google Workspace, Keycloak or any SAML identity provider.
 [+] : New LDAP and Active Directory client, TsgcLDAPClient: sign users in with their directory password over LDAPS or StartTLS, search the directory and read group membership, nested groups included.
 [+] : New TsgcTOTPAuthenticator: one-time codes for Google Authenticator, Microsoft Authenticator and similar apps, with the enrolment link for the QR code, replay protection and recovery codes.
 [+] : New OpenID Connect client, TsgcHTTP_OIDC_Client: sign in with Google, Microsoft or any OpenID provider with automatic discovery, and validate ID tokens and bearer tokens on your server.
 [+] : New TsgcMailOAuth2: OAuth2 tokens for Microsoft 365 and Gmail, ready to send and read mail over SMTP, IMAP and POP3 without storing passwords.
 [+] : Passkeys in the WebAuthn server: several passkeys per user, sign in without a user name, passkey autofill, synced passkey detection and a new event to keep passkeys in your own database.
 [+] : The new authentication components are included in the Enterprise and All-Access editions and in the sgcAuth pack, with a demo for each one in Demos.Authentication.
 [+] : New TsgcSSEClient: Server-Sent Events (EventSource) client with automatic reconnect and Last-Event-ID resume, the server retry field honoured, typed events, reconnect backoff with jitter, and OnBeforeConnect to set TLS, proxy and authentication. The new TsgcSSEParser reads any text/event-stream, for example LLM streaming responses and MCP Streamable HTTP.
 [+] : New HSTS option for the HTTP servers (SecurityOptions.HSTS_Options, off by default). When enabled, every response sent over TLS includes the Strict-Transport-Security header, which is what SSL Labs needs to give an A+ grade. The header is never sent over plain HTTP, and it is not added twice when your code already sets it.

 [*] : C++Builder: the headers generated for sgcSSL_DTLS, sgcQUIC_TLS and sgcQUIC_Crypto failed to compile with "Type name expected" on PEVP_PKEY, PEVP_MD and PSSL_SESSION when DTLS or QUIC is enabled. The OpenSSL header unit now declares these OpenSSL types for C++.
 [*] : C++Builder 10 to 13 runtime packages failed to link with "Unable to open file VCL.MENUS.OBJ" because they did not import the vcl package used by the HTML units. The C++Builder packages now import the same VCL, image, internet and REST packages as the Delphi packages.
 [*] : Fixed the C++ header generated for sgcSSL_SChannel_Indy failing to compile with the classic C++Builder compiler bcc32 (E2347 on the Chain and Context properties of TsgcSChannelContext).
 [*] : OpenAPI Server: the local Swagger UI assets set in SwaggerUIAssetsPath were not loaded and served as UTF-8, so the characters of recent swagger-ui-bundle.js versions were mangled.
 [*] : OpenAPI Server: Endpoint.BasePath replaced the server url of the spec instead of being prepended to it, so the class route of a code first API was lost, and the served spec still advertised the old server url, so the Swagger UI requests did not reach the routes. BasePath is now prepended to the spec server url and the served spec advertises the effective base path.
 [*] : Fixed the servers silently ignoring errors raised by Start, Stop or ReStart, for example when the port is already in use. They are now reported through OnException.
 [*] : Fixed ReStart, also used by the WatchDog, waiting forever when the server could not be stopped.
 [*] : Fixed stopping a TCP server, and every server built on it, possibly waiting forever.
 [*] : Fixed the HTTP.sys WebSocket server freezing on WriteData with a connection Guid, or when a client disconnected during Broadcast or WriteData, a regression of 2026.9.0.
 [*] : Fixed the HTTP.sys server reporting Active as True after a failed start, never releasing its URL reservations when stopped (error 183 on the next start), and failing to start with OAuth2 when the URLs are set only through Bindings.
 [*] : Fixed several crashes, memory leaks and memory corruption in the HTTP.sys server, mainly with Asynchronous enabled, in HighPerf mode and in 64-bit applications.
 [*] : Fixed possible deadlocks in the WebSocket, HTTP, HTTP/2, TCP, UDP and protocol components, with NotifyEvents neAsynchronous or neSynchronous, when an event handler used the component while other connections were reporting events or disconnecting.
 [*] : Fixed possible crashes when queued events were delivered for a component or connection that had already been freed, with NotifyEvents neAsynchronous or SGC_EVENT_DISPATCH enabled.
 [*] : Fixed QueueMessages never delivering fragmented messages, delivering a message twice when its handler raised an exception, and delivering messages for connections already freed.
 [*] : Fixed a small memory leak in the WebSocket and HTTP servers when several clients connected at the same time to a newly started server.
 [*] : Fixed a small memory leak in servers using the IOCP or EPOLL IOHandler when connections were closed while the server was starting.
 [*] : Fixed possible memory corruption and crashes when a WebSocket or HTTP server was stopped while clients were sending data, and on Linux with the EPOLL IOHandler the stop could never return.
 [*] : Fixed servers using the EPOLL IOHandler on Linux leaving file descriptors open every time they were stopped, so a server restarted many times could run out of them.
 [*] : Fixed a small memory leak and an open socket handle in servers using the IOCP IOHandler when stopped while new connections were being accepted.
 [*] : Fixed a broadcast that excluded a connection reaching nobody at all.
 [*] : Fixed a WebSocket client with Authentication.Token.JWT never connecting, it failed with the message that a host is required.
 [*] : Fixed a connection accepted by a Linux server using the EPOLL IOHandler being left unserved now and then, so the client waited until its own timeout and the server reported nothing. The IO threads could end up watching the same event queue and leaving another queue with no thread on it, and every connection handed to that queue was never read.
 [*] : Fixed an access violation when a WebSocket client is destroyed while it is still connected, for example when the application is closed without disconnecting first. The read thread could still be reading through the TLS handler, which was freed before the thread had stopped. It happened with every NotifyEvents mode, most often with the native TLS 1.3 handler.
 [*] : Fixed a race when a server connection is closed with Close from a thread other than its own, for example from a timer or another connection. The connection thread went on reading the socket and closed it while the Close frame was being sent and the peer answer was being read, which raised an access violation that was hidden.
 [*] : Fixed memory leaks in the MCP server (one connection per session), in WriteData when the stream could not be read, and in queued messages and pending notifications when a component is destroyed.
 [*] : Fixed the mask file not being uploaded when editing an image with OpenAI. It was sent as normal text instead of as a file, so edits using a mask never worked.
 [*] : Fixed a crash in the AI Chat component when Gemini answered with an image instead of text.
 [*] : Fixed several AI components reading a field from the answer and getting the whole JSON block instead of the value. It affected the function call name in Gemini, the container details in Anthropic, and the message role and the message text in DeepSeek and Ollama.
 [*] : Fixed the AI Chat component dropping the maximum tokens setting when a temperature was set too with Gemini, so only the temperature was sent.
 [*] : Fixed OpenAI image requests failing with a 'Missing required parameter' error when the prompt, or any other text, contained a double quote. The text is now escaped correctly.
 [*] : Fixed the text of OpenAI image and audio requests travelling with the spaces replaced by %20, so the AI received a distorted prompt.
 [*] : Fixed the requests sent to the AI providers being invalid when the text held a double quote, a backslash or a line break, so the provider answered with an error. It affected the chat messages, the prompts, the instructions and the system messages of OpenAI, Anthropic, Gemini, DeepSeek, Grok, Mistral and Ollama, and also the AI Chat component.
 [*] : Fixed the system message getting lost when it was sent together with the user message to Ollama, only the user message travelled.
 [*] : Fixed a crash in the AI Chat component while receiving a streamed answer from Gemini, when the answer started with an image instead of text.
 [*] : Fixed the BaseUrl of the AI Chat options being ignored by every provider except Ollama, so the requests could not be sent through a proxy or a local gateway.
 [*] : Fixed the MCP client not answering roots, sampling and elicitation requests from a 2025-11-25 server, and the MCP server not processing those answers. The client now also declares these capabilities when the handler is assigned, and answers Method not found when it is not.
 [*] : Fixed the MCP client 2025-11-25 notification stream over HTTP not raising any event.
 [*] : Fixed the MCP server over stdio not answering a request for an unknown method.
 [*] : Fixed an MCP server engine assigned to the MCPServer property losing its events, so for example subscriptions answered with an empty response.
 [*] : Fixed the built-in MCP authorization server consent page failing, the PKCE check needing the OpenSSL libraries on Delphi 7, and the metadata advertising https on a plain HTTP local server.
 [*] : Fixed the MCP client raising an unclear error when the server answers an HTTP error without a JSON body, for example a plain 401.
 [*] : Fixed the form of the CRUD component saving nothing. It was written without the fields that say which component and which record it belongs to, and without the mark that sends it to the server, so pressing Save reloaded the page and wrote nothing.
 [*] : Fixed component properties whose value was written to the page without encoding, so a value holding HTML or a script could change the page. It affected element identifiers, CSS classes and values, links, titles, placeholders and several collection items.
 [*] : Fixed the heading of a section of a designed page being written to the page without encoding.
 [*] : Fixed sgcHTML pages opening two WebSocket connections, so every update pushed by the server was applied twice.
 [*] : Fixed an error when copying the columns of a grid or the layout of a pivot.
 [*] : Fixed multi line text losing its line breaks when a page sent it to the server.
 [*] : Fixed a grid losing the settings of its columns, for example the width or the title, every time it was loaded again from a dataset.
 [*] : Fixed a multi line edit writing its content twice, once as an attribute and once as the text.
 [*] : Fixed the pivot writing numbers with the decimal separator of the computer, so the same page looked different on another machine.
 [*] : Fixed the demo server that hosts the online demos closing the connection when a page sent a message without a type.
 [*] : Fixed the sgcHTML CameraScanner camera image covering its own buttons when the scanner is shown inside a Modal or another component.
 [*] : Fixed ML-KEM reading past the end of a ciphertext that was too short, and both encapsulation and decapsulation now run the input checks the standard requires.
 [*] : Fixed the SChannel IO handler leaving a copy of the private key in the Windows key store for every connection using a PFX file, and not sending the client certificate on Windows 11 and Windows Server 2022.
 [*] : Fixed concurrent SChannel connections using a certificate from the Windows certificate store failing the handshake or crashing.
 [*] : Fixed 64-bit SChannel applications negotiating TLS 1.2 instead of TLS 1.3 on Windows 11 and Windows Server 2022.
 [*] : Fixed TLS servers using the IOCP or EPOLL IOHandler hanging every connection when a custom SSL handler was assigned in OnSSLGetHandler, and ignoring the TCPKeepAlive settings.
 [*] : Fixed the BIO_ADDRINFO record of the OpenSSL headers using the field order of Linux on Windows.
 [*] : Fixed an access violation on TLS servers using the IOCP or EPOLL IOHandler when the server writes to a client that has just disconnected abruptly. The failed write closed the connection and freed its TLS session while that session was still encrypting the message.
 [*] : Fixed SChannel (sgcSSL_WinSSPI) assertion failure on Win64 when compiling the sources with a Record field alignment different from 8.
 [*] : Fixed JWT signing and validation with RSA and ECDSA keys, and memory corruption in 32-bit applications, when OpenSSL is linked statically with sgcIdSSLOpenSSL_Static.
 [*] : Fixed the OAuth2 server rejecting DPoP proofs signed with RSA keys on Delphi 2009 and newer.
 [*] : Fixed JWT tokens being signed with a signature that was plain Base64 instead of base64url, and the header being read without decoding it, so tokens holding certain characters were rejected by other libraries and by this one.
 [*] : Fixed non-ASCII claims written by other JWT libraries being read one character per byte, so a name holding an accent came back as two wrong characters. Claims written as escapes are now read as well, including the alg header itself.
 [*] : Fixed the custom claims of a JWT header or payload getting lost when the options were copied.
 [*] : Fixed RS256, RS384 and RS512 JWT verification always failing on Delphi 7.
 [*] : Fixed the metadata list of WebAuthn being read with plain Base64 instead of base64url, so the FIDO metadata could not be loaded.
 [*] : Fixed the HTTP.sys server, and TsgcHTTPServer over HTTP/2, not answering requests for a missing file, so the client waited until its timeout. They now respond with 404 or 500.
 [*] : Fixed the HTTP/2 client resending already answered requests after a reconnection, and reconnecting in an endless loop when a pending request could not be sent.
 [*] : Fixed the HTTP/2 async requests and the MQTT QoS 1 and QoS 2 publish raising an exception when the stream was not at position 0.
 [*] : Fixed server sent events on the HTTP.sys server, which never worked because the response headers were sent as content, and on Linux the header lines ended with the wrong character.
 [*] : Fixed an HTTP POST request with the header Accept: text/event-stream being answered as a server sent events connection instead of reaching the server.
 [*] : Fixed HTTP header values not being read when there is no space after the colon.
 [*] : Fixed request bodies with accented or other non ASCII characters arriving as question marks on Delphi 7 to Delphi 2007.
 [*] : Fixed the CloudFront signed URLs of TsgcHTTP_Amazon_AWS_SignedURL, whose signature was not URL safe encoded as Amazon requires.
 [*] : Fixed \uXXXX escapes in JSON being decoded to the wrong character on Delphi 7.
 [*] : Fixed DecodeBase64URLAsString returning garbage on Delphi 7.
 [*] : Fixed a crash on Delphi 2009 when a stream was created from a byte array, the text encoding was left empty.
 [*] : Fixed the QUIC OpenSSL imports, the QUIC TLS callbacks and the Opus codec declaring 8 byte parameters on Delphi 7, where they must be 4.
 [*] : Fixed the sgcWebSockets packages failing to compile in sgcQUIC_TLS.pas (undeclared TsgcTLS13Context and GQUICNativeTickets) when the native crypto engine is enabled but QUIC is not, for example with the standard Indy library or an edition without the QUIC pack.
 [*] : The package project files now list every unit of the library, several were missing.
 [*] : TsgcWebView2: fixed ZoomFactor being lost when set at design time or before the browser finished initializing.
 [*] : Fixed WebRTC connections that sometimes failed to start (about 1 in 10) because the session id in the offer was too large, so browsers rejected it.
 [*] : Fixed the sgcWebSockets packages failing to compile in sgcSSL_NativeTLS_Indy.pas with Delphi 2007, the native TLS IOHandlers are now disabled on the Indy 10.1 shipped with Delphi 2006 and 2007.





## 2026.9.0: 2026 September

 [+] : New sgcWebRTC package: a native WebRTC media engine for Delphi and C++ Builder, TsgcRTCPeerConnection, with audio and video calls, screen sharing and SCTP data channels. It runs as pure code, with no browser or WebView control, on Windows, Linux, macOS, iOS and Android.
 [+] : New sgcCrypto package: AES and ChaCha20/XChaCha20-Poly1305 AEAD, SHA-2/SHA-3, Argon2, scrypt, HKDF, Ed25519, Ed448, X25519, X448, secp256k1, RSA key generation, X.509 certificate and CSR generation, and the post-quantum ML-KEM, ML-DSA and SLH-DSA algorithms.
 [+] : New sgcHTML components: CameraScanner, a live camera panel that reads barcodes and QR codes with the browser's own built in scanner and always offers a manual entry fallback, NumPad, CommandPalette and EmptyState.
 [+] : New sgcHTML demos, five complete applications with sign in, a database and printable reports, under Demos\60.HTML\01.RunTime: warehouse management (13.Warehouse), point of sale (14.POS), reporting portal (15.Reports), multi tenant SaaS control plane (16.SaaS) and field service dispatch (17.FieldService).
 [+] : New "Runtime vs Design-Time" help topic and demos, showing how to build sgcHTML pages by dropping the same components on a VCL form instead of composing them in code.
 [+] : New ExportFolder property on the sgcHTML design host, where the designed page is written when the export route runs. It is empty by default, and while it is empty an export writes nothing.
 [+] : New PartialRequestTimeout option on the EPOLL and IOCP IOHandlerOptions, off by default. An HTTP request body that does not all arrive within a single readiness event or completion, for example a large POST split across packets, used to be dropped with the connection closed and no reply. The server now waits for the rest of it, on a separate thread pool so a slow client cannot hold up the others.
 [+] : New ForwardedHeaders property on TsgcWebSocketFirewall, off by default, which recovers the real client address when the server sits behind a reverse proxy. The address carried in X-Forwarded-For or X-Real-IP is only believed when the connection itself arrives from an address listed in TrustedProxies, so a client cannot invent one, and the chain is read from the right, past the number of proxies given in TrustedHops, because the leftmost entry is the one the client supplied. Once resolved it replaces the connection IP, so the blacklist, the whitelist, GeoIP, the custom rules, the events and your own handler code all see the end client instead of the proxy, and the original socket address stays available as PeerIP. Resolution runs on every request, because a proxy reuses one connection for requests from different clients. RateLimit.MaxConnectionsPerIP still counts the sockets opened by the proxy, since it measures connections rather than callers. The settings behave the same way on the http.sys server as on the Indy one.
 [+] : New Kraken WebSocket v2 API component, TsgcWSAPI_Kraken_V2, alongside the existing v1 one. It implements the method/params/req_id protocol across the six public channels, the executions and balances private channels, and the add, amend, edit, cancel, cancel all, cancel all after, batch add and batch cancel verbs, with its own events. The v1 component is unchanged.
 [+] : The Huobi WebSocket API component now opens a second connection internally when an ApiKey is configured, so one component instance serves public market data and private account data at the same time. The public API is unchanged.
 [+] : New UseServerTimeOffset option on the Binance REST and WebSocket clients, off by default. REST_API.SyncServerTime measures the difference between the exchange clock and the local one and applies it to every signed request from then on, so a client whose clock has drifted no longer has its private requests rejected.
 [+] : New Throttle.PaceBatch option on the WebSocket API clients, True by default. A subscription which carries more streams than fit in one frame is split into several, and that burst is now paced like any other, so a single call with hundreds of streams no longer trips the message rate limit of the exchange.
 [+] : New Throttle.AsyncResubscribe option on the WebSocket API clients, True by default. The paced replay after a reconnect now runs on a background worker, so the connect notification returns straight away instead of waiting for the whole watchlist to be sent.
 [+] : The Deribit WebSocket client now reads expires_in and refresh_token from the authentication reply and refreshes the authorisation before it expires, so a long lived session no longer loses it silently.
 [+] : New AllowUnsignedWebhooks option on the Cryptohopper client, False by default. The webhook signature is now always verified, and this option is the explicit way to accept an unsigned payload when no ClientSecret is configured.
 [+] : New overloads of NewMarketOrder and NewLimitOrder on the Cex Plus WebSocket client which take the amount of the order.
 [+] : Improved OpenAPI Server: the request validation now also checks the header and the cookie parameters, with the new ValidateHeaderParams, ValidateCookieParams and EnforceRequired options, and the schema keywords the validator does not implement are reported when the specification is loaded, through the new Validation.Warnings property.
 [+] : Improved OpenAPI Client: added support for cookie parameters and for the complete OpenAPI parameter serialization rules, matrix, label, simple, form, spaceDelimited, pipeDelimited and deepObject, with explode and allowReserved. New AddArray and AddObject methods.
 [+] : Improved JWT Server: new Validations.Leeway option, the clock skew allowed when the exp, nbf and iat claims are checked. It defaults to 60 seconds.
 [+] : The QUIC and HTTP/3 client and server now support IPv6. An address that carries a colon, such as ::1, is treated as an IPv6 address, and a URL can carry it in brackets, https://[::1]:443/. A host name is now resolved over both families, where before only IPv4 was tried, so a name published with AAAA records only can now be reached. The HTTP/3 listener with no Host set serves both families through a single socket.
 [+] : New Host property on HTTP3Options, the address the HTTP/3 listener binds. It is empty by default, which binds every interface, and it takes an IPv4 address, an IPv6 address or a host name. Use it when the HTTP/3 listener has to stay on one interface, because that listener owns a single socket and does not read Bindings.
 [+] : New OnQueueDrained event on the WebSocket client, server and HTTP server, raised when the outgoing queue of a connection goes from holding messages to being empty. It is raised on the connection thread, right after the queue is drained and before the next read, so a relay can hand out the next credit without waiting. Because it is not marshalled through NotifyEvents, the handler must not touch the user interface.
 [+] : New PendingCount property on TsgcWSConnection, the number of messages still queued for that connection, summed across the three priority levels. It returns 0 when nothing is queued and reading it allocates nothing, so it can be polled to run a credit window instead of a stop and wait exchange.
 [+] : New exports on the library, sgcWSClient_Connection_PendingCount, sgcWSServer_Connection_PendingCount, sgcWSClient_OnQueueDrained and sgcWSServer_OnQueueDrained, which carry the new PendingCount property and OnQueueDrained event across to the .NET wrapper and to any other host that consumes sgcWebSockets.dll. They are appended, so the existing export order is unchanged.
 [+] : New Revocation options on the SChannel settings of the servers, SSLOptions.SChannel_Options.Revocation, so a server that asks its clients for a certificate can also check whether that certificate has been revoked. The client side already had them. Check selects how much of the client chain is looked up (off by default), Timeout bounds the whole CRL and OCSP lookup so an unreachable responder cannot hold up the handshake (5 seconds by default), CacheOnly uses only what Windows has already cached and never goes to the network (off by default), and IgnoreRevocationOffline and IgnoreNoRevocationCheck decide whether a client is still let in when the responder cannot be reached or when its certificate publishes no revocation information (both on by default). A certificate confirmed revoked is always refused. Setting Preset to tlspSecureDefaults now turns the check on for the server too, as it already did for the client.

 [*] : Fixed access violations on the WebSocket server when Server.WriteData or Broadcast, including a Broadcast to a channel, used a connection while it was being freed on another thread.
 [*] : Fixed access violations when a WebSocket component or one of its API components was freed while still connected, or while the WatchDog, HeartBeat, reconnect replay or Throttle threads were running. Those threads are now stopped, and the API detached from its client, before any destructor releases what they read. Two heartbeat timer threads also leaked for every component destroyed.
 [*] : Fixed HTTP requests bigger than about 1 MB being dropped with no reply at all when the client did not send an Expect: 100-continue header. The request body was pulled into the header buffer, which then passed its size limit and the connection was closed.
 [*] : Fixed server connections never being released on the EPOLL engine once the client closed, on both plain and SSL connections. The connection stayed in the server list, OnDisconnect never fired and every Broadcast kept writing to it.
 [*] : Fixed the EPOLL engine closing a connection whenever a single socket read filled the receive buffer, so any HTTP request or WebSocket message larger than about 32 KB lost its data and was dropped with no reply. The socket is now drained into a buffer that grows as it needs to.
 [*] : Fixed the EPOLL and IOCP engines dropping any request that did not arrive in a single socket read, and closing SSL connections when a TLS record arrived split across two TCP segments. Both are what happens at any MTU boundary, over a VPN, or whenever a client flushes the headers and the body separately. The engines now wait for the rest instead of giving up.
 [*] : Fixed SSL responses being silently truncated on the EPOLL and IOCP engines when the client was slow to read, because the count of bytes the send call actually took was ignored. Two error checks on that path also used the numeric Windows socket error values, so on Linux neither a full send buffer nor a connection reset by the peer was recognised.
 [*] : Fixed an access violation on the EPOLL and IOCP engines when a connection's HeartBeat timeout was detected while a WorkOpThreads worker was still handling that connection.
 [*] : Fixed the sgc protocol server keeping a QoS level 2 message after the connection which published it had gone, so any other client could release it by naming its id and replay the publish under the original client's identity. Pending level 2 messages are now discarded when that connection closes. The QoS retry timer on the server and the client also walked the pending list with no lock while connection threads changed it.
 [*] : Fixed the Presence server registering a member under the id sent by the client instead of the session id, so an entry under any other id was never removed when the connection closed and the next broadcast wrote through the freed connection. It also destroyed a roster owned member when the application refused a join through OnBeforeNewChannelMember, leaving a dangling pointer.
 [*] : Fixed the Kafka decoder bounds check being defeated by an integer overflow, so a length near 2 GB passed the guard and the read went outside the frame buffer, and Skip was unchecked and could drive the offset negative. The arithmetic is now done in Int64, a negative offset is rejected and Skip is bounds checked.
 [*] : Fixed the AMQP 1.0 decoder casting a wire selected class to a described list without checking it. Six descriptor codes, among them data, amqp-value and application-properties, resolve to sibling classes rather than descendants, so a virtual method was dispatched through a slot the real class does not have. An unregistered descriptor also called Create on a nil class reference.
 [*] : Fixed the HTTP/2 path serving DocumentRoot files and forwarding requests before the Basic authentication gate had run, so a request carrying no credentials at all was answered with the protected file while the same request over HTTP/1.1 was correctly refused.
 [*] : Fixed the OnBeforeCommand event not being taken into account on HTTP/2 and HTTP/3 requests, so an endpoint you had marked as public there, a login page for example, was still refused with the browser asking for a user and a password, while the very same endpoint over HTTP/1.1 was served correctly.
 [*] : Fixed the options of the OnBeforeCommand event behaving differently on HTTP/2, where authorizing one authentication scheme also skipped the checks of the others. They now behave the same on every connection.
 [*] : Fixed HTTP/3 requests following their own separate path instead of the one HTTP/1.1 requests follow, so the OpenAPI, MCP and REST API servers, the request forwarding, and the CORS, multi tenancy and metrics options never answered over HTTP/3. They all work over it now. The connection parameter of OnBeforeCommand, OnCommandGet and OnCommandOther is empty on HTTP/3, because an HTTP/3 request has no connection behind it.
 [*] : Fixed the DLL server holding every callback result, including the authentication verdict, in a single unlocked field shared by all connections, so with two connections authenticating at the same time one verdict was read back by the other and wrong credentials were admitted. Credentials, approved upload filenames and forward settings crossed the same way. The HTTP API server and the Files protocol in the DLL are fixed too.
 [*] : Fixed NewGuid being built from CreateGuid, which on Linux, macOS and iOS is a version 1 UUID made of the network card address and a timestamp, so only the low bits of the clock varied. It backs bearer tokens, OAuth client secrets, session ids and the watchdog secret, and those were predictable to anyone who had seen a single one of them. It now draws from the platform secure random source.
 [*] : Fixed the sgcHTML designer listener binding every interface instead of loopback, so the whole network could reach the unauthenticated designer routes on a developer machine, and its export route writing files into any directory named in the query string. It now binds 127.0.0.1 only and exports to the new ExportFolder property.
 [*] : Fixed the InputGroup component writing its type, name, value and placeholder attributes without escaping them, so a value containing a quote or an angle bracket could break out of the attribute and inject markup.
 [*] : Fixed the OpenAI Realtime client sending the configured Azure API key to api.openai.com. With the Azure provider selected the default conversation method returned the OpenAI endpoint, so the key went to the wrong vendor and the Azure session could never be established. Assigning the options also dropped the provider and the Azure settings.
 [*] : Fixed the JSON parser mishandling an array beginning with a line break, a value re-added with a different type, a string that looked like an array, and number formatting depending on the system locale. A floating point value that is not a real number was written out as NAN or INF, which no JSON parser can read, and is now written as null.
 [*] : Fixed credential headers surviving a redirect to another host and an HTTPS to HTTP downgrade in the ready made API clients. The protections existed but were left off, enforced nothing on the Standard and Professional editions, and the cross origin strip cleared only the raw headers. They are now on by default.
 [*] : Fixed the HTTP client repeating a request that should not be repeated. With retries switched on, a POST that the server had already carried out, and then dropped the connection on, was sent a second time, which could place a second order. Only GET, HEAD and OPTIONS are retried now, and a new Methods property in the retry options lets you allow others.
 [*] : Fixed retries not counting towards the request limit, so a single call could send more requests than the limit allows, one more for every retry. A retry now takes a slot just like the first attempt, and when the limit is set to reject it is turned down instead of going out.
 [*] : Fixed the response size limit (MaxResponseSize) measuring the compressed size of a reply instead of its size once unpacked, so a small compressed body that expanded into a very large one was accepted. This only affected builds using the Indy that comes with the IDE, the eSeGeCe Indy already checked it.
 [*] : Fixed Abort leaving most requests running. Only three of the eight ways a request is sent registered themselves, so Abort did nothing for the other five, and with more than one request in flight it could only reach the last one that started. It now stops every request that is running.
 [*] : Fixed private subscriptions (orders, balances, fills) never being replayed after a reconnect on Bitstamp, Coinbase, Deribit, Huobi, Kraken spot and futures, Kucoin, MEXC and ThreeCommas, so the reconnect looked successful while those feeds were silently gone.
 [*] : Fixed the reconnect replay running before authentication on BitMEX, Bitfinex, Crypto.com, Deribit and Kraken futures, so subscriptions were issued on a session the exchange had not yet authenticated.
 [*] : Fixed money being rounded before it was signed across the exchange REST and WebSocket clients, which could turn a very small size such as 0.000000004 into zero, quantise a value to ten decimals, send prices in scientific notation or cap them at fifteen significant digits. Every client now shares one formatter, which emits the shortest decimal that reads back as the very same value. The formatter has also been corrected at its edges: a very small amount was returned as 0, a very large one lost its decimals, and both ends could still come out in scientific notation. An amount that is not a real number, such as the result of a division by zero in the application, was sent as the text NAN, and is now reported as an error before anything is signed.
 [*] : Fixed HTX and Huobi building their signature timestamp from the local date and the UTC time, so on a host outside UTC every private request could fail for part of the day.
 [*] : Fixed every private request on the Kraken futures REST client (send, edit, cancel order, transfer, withdrawal) being sent as a GET with the body discarded, so none of them worked, and TsgcHTTPKrakenFutures_Options.Assign calling itself and raising a stack overflow.
 [*] : Fixed the Kraken spot WebSocket client connecting to the v2 endpoint while speaking the v1 protocol, so no subscription or status event ever fired. It now connects to v1 by default.
 [*] : Fixed the Binance WebSocket client re-subscribing an already unsubscribed kline, mark price, index price or all market mark price stream on every reconnect, and not splitting a large subscribe or unsubscribe call into batches, so a call over the exchange's stream count or frame size limit could be rejected while the client still believed it had succeeded.
 [*] : Fixed OKX trading operation failures, such as a rejected order, never reaching OnOKXError.
 [*] : Fixed every MEXC protobuf decoder raising an error on the first binary frame, so the protobuf market data path could not deliver a single message.
 [*] : Fixed the Cryptohopper webhook accepting any payload as authentic when no ClientSecret was configured, which is the default, and its signature check failing on a host whose code page is not UTF-8.
 [*] : Fixed a range of further signing, timestamp and request defects across Binance, Bitfinex, Bitstamp, Bitget, BitMEX, Coinbase, Cryptorobotics, Deribit, GateIO, Huobi, Kucoin, MEXC and OKX, among them BitMEX AmendOrder sent with no authentication headers at all, five Binance REST methods that could not work, and six Kucoin request construction defects.
 [*] : Fixed JWT Server: the exp, nbf and iat claims were never validated, only the signature was, so a correctly signed token whose expiration had passed was accepted indefinitely and the Validations.Expiration option had no effect. Setting it to False still disables the check.
 [*] : Fixed OpenAPI Server: a request body whose media type was not declared in the specification was validated as JSON anyway and one with no Content-Type at all was assumed to be JSON, both now answer 415, and a property declared readOnly is no longer accepted in a request body.
 [*] : Fixed OpenAPI Server: a deeply nested JSON body could exhaust the stack of the connection thread and crash the server, because the check that runs before the parser had no depth limit.
 [*] : Fixed OpenAPI Server: a regular expression that could not be compiled was ignored and the value treated as valid, and it was rebuilt on every request. Expressions are now cached, a value longer than 4096 characters is reported instead of being matched, and an invalid expression is reported as an error in the specification. On Delphi 7 to 2010 the pattern keyword cannot be enforced at all, which is now reported when the specification is loaded.
 [*] : Fixed OpenAPI Client: the generated clients did not verify the certificate of the server while sending tokens and api keys, a value passed to a header parameter was written unchecked so a carriage return or line feed could add headers of its own, and an encoded slash in a path parameter was turned back into a real one, so a value such as ../../admin was sent as a path traversal.
 [*] : Fixed OpenAPI Client: a multipart/form-data request was sent without the boundary in the header and carried only its first part, a PATCH carried no body at all, and a generated method for an OPTIONS, HEAD or TRACE operation sent nothing and returned an empty string with no error.
 [*] : Fixed OpenAPI Client: an optional parameter could not send limit=0, an empty string or a boolean set to False, an optional floating point parameter was always sent as 0, a base URL that already contained a query string produced a second question mark, and the OAuth2 token was refreshed while still valid and never once it had expired.
 [*] : Fixed OpenAPI Client: a response released a stream supplied by the caller, the routine that releases the objects of a class destroyed any object typed property and could free the same object twice, and an array of strings was written by reading object pointers as strings.
 [*] : Fixed the HTTP/3 server refusing to start when the private key was protected by a password, reported as "HTTP/3 Server: encrypted private keys are not supported". The HTTP/3 listener now reads SSLOptions.Password just like the HTTPS one, so a single key file serves both. An encrypted key with no password set used to leave the server waiting forever on a prompt nobody could see, and now fails with a clear message instead.
 [*] : Fixed ConnectTimeout being ignored on the QUIC and HTTP/3 clients. An unreachable server always took about 30 seconds whatever the property said, because the handshake was left to the SSL library and to its own budget. The configured value is now honoured, and it is 10 seconds by default.
 [*] : Fixed the QUIC client never returning from WriteData and from Disconnect. Every write waited for an answer the peer was under no obligation to send, and the disconnect went through that same wait, so a program that connected and then closed never came back. A second write from another thread queued behind the first. Disconnect also reported failure even when it had worked.
 [*] : Fixed the HTTP/3 client accepting any certificate while VerifyCertificate was True. The result of the check was worked out correctly and then discarded, so a certificate from an authority that is not trusted, or one issued to another host, was let through. The QUIC client was not affected.
 [*] : Fixed the WebSocket client never raising OnDisconnect when the server closed one connection with Connection.Disconnect over TLS. The TLS handler is already closed by then, and the layer underneath only raises its disconnect notifications while it is still open, so nothing was reported and the read thread had already been stopped. The client was left reporting Active, holding a connection that no longer existed, and a later shutdown of the whole server could not recover it. The WatchDog never reconnected either, because it starts from that notification.
 [*] : Fixed the connection teardown being skipped whenever the connection was already flagged as disconnected. Any code that correctly reported the peer as gone, including a write that failed with socket error 10052 to 10054, thereby cancelled the cleanup that closes the socket and raises OnDisconnect.
 [*] : Fixed writes continuing to be attempted on a connection that had already been torn down, which reported one error per write for as long as the application kept writing.
 [*] : Fixed OnError and OnException skipping the connection teardown when the application event handler raised an exception of its own.
 [*] : Fixed TsgcWebSocketServer_HTTPAPI silently discarding queued messages. The component accepted a QueueOptions level and copied it to every connection, but nothing on the http.sys engine ever drained the queue, so a message written to a connection was never sent and no error was reported. The engine is driven by IOCP completions and has no per connection loop to drain from, the same reason iohIOCP and iohEPOLL cannot. The queue is now switched off as the server starts, the three levels are reset to qmNone and the OnError event reports it, so messages are written inline instead of being lost. A level assigned after the server is already listening is reset the same way on every new connection.
 [*] : Fixed the MQTT client sending a publish without its properties, or with the properties of another message, when two or more threads published at the same time. The subscriber saw ResponseTopic and CorrelationData arrive empty, or belonging to a different message. Subscribe and UnSubscribe had the same problem with their own properties. A lock of your own around Publish is no longer needed.

 [/] : Removed support for the AppRTC protocol and the RTCMultiConnection API. The TsgcWSPServer_AppRTC and TsgcWSAPIServer_RTCMultiConnection components, their units and their demos have been deleted. Use TsgcRTCPeerConnection or the WebRTC protocol server instead.
 [/] : Removed support for the Flash fallback, which reached end of life in 2020. The FallBack.Flash options and published property, the Flash policy handler, the trpFlash transport and the WebSocketMain.swf and sgcWebSocketsFlash.js resources have all been deleted. Remove the FallBack.Flash lines from any .dfm that carries them, otherwise the form raises a property does not exist error, and the ordinal of every TwsTransport member after trpFlash has shifted by one.
 [/] : WorkOpThreads on the EPOLL and IOCP IOHandler options no longer keeps a connection on the same thread, because a connection waiting for the rest of a request held up every other connection on that thread. Anything kept per thread, such as a database connection or a thread local cache, can no longer be assumed to follow a connection. WorkOpThreads now sets the smallest number of workers kept ready and the pool grows from there. The WorkOpRoundRobin property is gone, remove it from your code and from any .dfm that carries it.
 [/] : TLSOptions.VerifyCertificate now binds the certificate to the host being connected to on the OpenSSL backend, as it already did on SChannel and Apple, so a chain valid certificate issued for a different host is rejected. A deployment which connected to a name its certificate does not carry will start failing. Connecting to a bare IP address still binds nothing, set OpenSSL_Options.X509Checks.Mode to include oslx509chIPAddress for that case.
 [/] : The HTTP/3 listener now refuses a request it cannot authenticate instead of serving it. A server configured with OAuth2, JWT or WebAuthn answers 401 on HTTP/3, because those schemes need TCP connection state an HTTP/3 request does not have. Basic authentication is unaffected and is still enforced.
 [/] : WriteTimeout on the client components now defaults to 60 seconds instead of no limit at all, and it is applied on Linux, macOS, iOS and Android as well, where before it only ever took effect on Windows. A form saved before this change streams in a zero, which is read as unset and also gets the 60 second default. Set the property to a negative value to never time out.
 [/] : On the Standard and Professional editions, setting MaxChunkSize, UseExpect100Continue or UseChunkedTransferEncoding to a non-default value now raises an exception. These three cannot be implemented on the Indy that ships with Delphi, and until now they did nothing without saying so. At their default values they still do nothing.
 [/] : StripAuthOnCrossHostRedirect and NoInsecureRedirect now default to True on the ready made API clients.
 [/] : The Cryptohopper webhook now rejects a payload when no ClientSecret is configured. Set AllowUnsignedWebhooks to True for the previous behaviour.
 [/] : The Kraken spot WebSocket client now connects to v1 by default instead of v2. See the corresponding fix above.
 [/] : The MEXC futures PlaceOrder and SetPositionLeverage methods changed their parameters to match the contract API which MEXC publishes, so code which calls them needs updating. PlaceOrder takes openType where it took positionSide, and SetPositionLeverage takes positionId, openType and positionType where it took marginMode. The TestNet property is gone as well, MEXC has retired its futures testnet, the spot TestNet is unaffected.
 [/] : Binance PlaceLimitMakerOrder now takes a price, which is required because the order is rejected without it, and the fromId, orderListId and fromAllocationId parameters are now Int64 instead of Integer.
 [/] : Type changes on the exchange clients: the Kucoin VisibleSize property and the Kraken WebSocket order price and volume properties are now strings, and the Cex order amount and price parameters are now Double.
 [/] : OpenAPI Client: the generated clients now verify the certificate of the server, set TLSOptions.VerifyCertificate to False for a self signed endpoint. The request body is now UTF-8 and an empty string serializes as "field": "", set JSONIgnoreEmptyStrings to True for the previous output. A response no longer frees a ResponseStream supplied by the caller, set OwnsResponseStream to True, and freeing the client from inside its own OnResponse, OnError or OnCancel handler now raises instead of hanging.
 [/] : OpenAPI Server: the request validation now also checks the header and the cookie parameters, so a specification declaring a required header that used to pass will now answer 400, and an undeclared media type now answers 415. TsgcOpenAPIValidation_Options has new published properties, so a form saved with this version will not load in an older one, and TsgcOpenAPIJSONValidator.Validate takes two more parameters.
 [/] : The HTTP/3 client now really verifies the server certificate. TLSOptions.VerifyCertificate is True by default on TsgcHTTP3Client, but the result of the check was worked out and then thrown away, so every HTTP/3 client accepted any certificate, from any authority and issued to any host. The check is applied now. An HTTP/3 client that talks to a server with a self signed certificate, with a private authority that is not in the machine store, or with a certificate that does not name the host, stops connecting until the trust store or the certificate is put right. On TsgcQUICClient verification stays off by default, so nothing changes there unless you turn it on.
 [/] : VerifyCertificate on the QUIC and HTTP/3 clients now also binds the certificate to the host being connected to, as it already did on the TLS transports, so a certificate that is chain valid but issued for another name is rejected. A bare IP address is matched against the IP entries of the certificate, which most certificates do not carry.
 [/] : Removed IdleTimeout from the QUIC server options. No part of the server ever read it, so it never did anything. Remove it from any .dfm that carries it, otherwise the form raises a property does not exist error.
 [/] : DTLSOptions.VerifyCertificate now enforces the result of the certificate check. Until now the result was worked out and then thrown away, so with verification switched on a certificate from any authority, or one issued to another host, was accepted. Verification is off by default, and WebRTC is unaffected because it authenticates the other end by the fingerprint carried in the SDP.
 [/] : DTLSOptions.RootCertFile is now the trust store used to verify the other end, which is what the same property already means on the TLS and QUIC transports. Before, it was loaded as this endpoint's own certificate. Put your own certificate in CertFile, which now reads a file holding the certificate together with its intermediates. A configuration that named a certificate in RootCertFile and a key in KeyFile while leaving CertFile empty is reported as an error when the component starts, so it cannot silently fall back to a generated certificate.
 [/] : With retries switched on, only GET, HEAD and OPTIONS are retried by default. If you were relying on a POST being retried, add it to RetryOptions.Methods. The ready made AI clients set this themselves, so their requests keep retrying as before.
 [/] : A request stopped with Abort now raises EsgcHTTPAbort instead of an ordinary connection error, so you can tell your own abort apart from a connection that failed on its own.





## 2026.8.0: 2026 August

 [+] : The setup now installs a CycloneDX software bill of materials, sbom.cdx.json, listing the components the library is built from with their versions and licences. Enterprise and All-Access state the versions of the customised Indy and its zlib, Core, Standard and Professional record that Indy is the one supplied with Delphi or C++ Builder.
 [+] : Updated zlib from 1.2.12 to 1.3.1, with the linked objects rebuilt for Delphi 7 to Delphi 13, 32 and 64 bit. 1.3.1 corrects CVE-2022-37434, a heap over-read in inflate.
 [+] : New QUIC client and server components, TsgcQUICClient and TsgcQUICServer. Requires Package sgcQUIC + sgcWebSockets Enterprise.
 [+] : New HTTP/3 client and server components, TsgcHTTP3Client and TsgcHTTP3Server. Requires Package sgcQUIC + sgcWebSockets Enterprise.
 [+] : OpenSSL can now be linked inside the executable, so a TLS application no longer deploys the libcrypto and libssl DLLs. Add the sgcIdSSLOpenSSL_Static unit to the uses clause, remove it and the DLLs are loaded again as before. Clients and servers, 32 and 64 bit, Delphi XE2 or newer, OpenSSL 3.5.7.
 [+] : New WebBroker dispatcher component that serves sgcHTML pages from any WebBroker application (standalone, ISAPI...). Plain WebBroker cannot keep a WebSocket open, so host the same web module on the WebBrokerBridge server if you need live push.
 [+] : New sgcHTML input controls: searchable multiple-choice select, two-list transfer picker, time, date-and-time and date-range pickers, single and range sliders, colour picker, progress bar, context menu, badges and chips, and a resizable split panel.
 [+] : New sgcHTML QR code, barcode, signature pad and PDF viewer components, all drawn on the server with no browser library needed.
 [+] : New sgcHTML charts drawn entirely on the server: sparkline, heat map, tree map and candlestick.
 [+] : New sgcHTML pivot table and tree grid. The Grid can now export to Excel, show tree rows, reveal a detail panel under each row, and remember the user's column and sort choices.
 [+] : New sgcHTML real-time components that update over the WebSocket connection with no page refresh: presence list, activity feed, audit trail, job progress monitor and live log viewer. The Notification bell also updates its unread count live.
 [+] : New sgcHTML administration components: user-management table, impersonation banner and roles-and-permissions matrix. They draw the screen only, your own server still decides what each user may do.
 [+] : The sgcHTML Gantt chart can now be filled from a dataset, with bars dragged and resized and dependency lines between tasks. AutoComplete gained a server-driven mode that fetches suggestions as the user types.
 [+] : sgcHTML pages now adapt to the screen size. On a phone the side menu folds away behind a menu button and the content uses the full width, on a desktop the page is unchanged. Set the new Responsive property to False for the previous fixed layout.
 [+] : A graceful STOMP Disconnect now waits until the broker confirms it with a receipt, so nothing is lost when closing. The new DisconnectTimeout option controls how long to wait (10 seconds by default, 0 returns immediately as before).
 [+] : New STOMP ACKEx and NACKEx methods to pass the subscription id yourself, and a new NegotiatedVersion property telling you which STOMP version the server chose.
 [+] : New MaxRequestSize option on the HTTP/2 server to limit how large a single request body can be (no limit by default).
 [+] : The WebSocket server now limits how many control frames a client may send each second (100 by default), so it cannot be flooded with pings. Set MaxControlFramesPerSecond to 0 to remove the limit.
 [+] : The WebSocket server now accepts up to 10,000 simultaneous connections by default instead of an unlimited number. Change MaxConnections to raise or lower it, or set 0 for no limit.
 [+] : New DatagramsSupported property on a WebTransport session, telling you whether datagrams can really be sent.
 [+] : New SetReceiveTimeout method on the socket binding of a connection, the counterpart of SetSendTimeout, so a connection that goes silent fails cleanly instead of freezing the thread that was reading.
 [+] : New TCPKeepAlive and KeepAliveTimeout options for the IOCP and EPOLL servers (both off by default). They drop connections whose peer has gone away and connections left idle too long, so half-open sockets no longer pile up.
 [+] : New WorkOpRoundRobin option for the IOCP and EPOLL servers (off by default). With WorkOpThreads above zero, new connections could all land on one worker thread while the rest stayed idle, they are now spread evenly.
 [+] : MCP server tools can now expose a complete JSON Schema for their input, declaring arrays with items, enums, integer and nullable types, nested objects and additionalProperties, which some MCP clients require and would otherwise reject.
 [+] : The MCP server now exposes more tool and server metadata for the 2025-11-25 protocol: the readOnlyHint annotation and annotation title, tool icons, server title, website and icons, and the tools/list execution.taskSupport declaration with the server tasks capability.
 [+] : New AllowedOrigins list on the MCP server's HTTP Streamable transport. When it holds entries, only pages served from those addresses can call the server from a browser. Wildcards are accepted, for example https://*.example.com. Leave it empty to keep the previous behaviour.
 [+] : New MaxConnections, HandshakeTimeout and IdleTimeout options on the DTLS component (1000 connections, 30 seconds, 10 minutes), so a flood of single packets from made up addresses no longer fills the server's memory. Set any of them to 0 to remove that limit.
 [+] : A request that fails with an HTTP error status now reports the headers the server answered with, so Retry-After on an HTTP 429, or the rate limit counters exchanges return, can be read. The ready made API clients now raise EsgcHTTPAPIProtocolException, carrying the full response header list, GetHeader and RetryAfterMs (-1 when absent). It descends from the exception raised before, so existing handlers keep working, and the ResponseHeaders parameter of Post and Query is now filled on failure too.
 [+] : New SubscribeStreams and UnsubscribeStreams methods on the Binance WebSocket API, subscribing several streams with a single frame instead of one frame per stream. Binance closes a connection that sends it more than 5 messages per second, so subscribing a watchlist in a loop was enough to lose it.
 [+] : New Throttle option on the WebSocket API clients, a limiter on the messages the client sends, with MaxMessages (4 by default) and IntervalMs (1000 by default). It is off by default, set Throttle.Enabled to True. The OKX client uses 3, the limit that exchange documents.
 [+] : OKX order prices and sizes can now be set as text, with the new PxAsString and SzAsString properties of TsgcWSOKX_Order and string overloads of PlaceLimitOrder, PlaceMarketOrder and AmendOrder. Useful on instruments whose tick or lot size has many decimals.
 [+] : New Binance.FuturesStreamEndpoint property for USD-M Futures, because Binance now serves its market data from two addresses. bfsePublic (the default) delivers the book ticker and depth streams, bfseMarket the aggregate trades, mark price, kline, mini ticker, ticker and liquidation streams. Subscribing to a stream the chosen endpoint does not deliver now raises an error naming the property. Binance also decommissioned the old USD-M addresses, so those connections were moved to the new ones. COIN-M Futures and the Futures TestNet are unchanged.
 [+] : New Revocation option on the SChannel client TLS options, TLSOptions.SChannel_Options.Revocation, checking whether the server certificate has been revoked. Check sets how much of the chain is checked (scrcDisabled by default, scrcEndCertificate, scrcChainExcludeRoot, scrcChain), Timeout bounds CRL and OCSP retrieval so an unreachable responder cannot stall the handshake (5000 ms), and CacheOnly uses only what Windows has cached. IgnoreRevocationOffline and IgnoreNoRevocationCheck are True by default, so turning the check on cannot break a connection that used to work. A revoked certificate is always rejected. TLSOptions.Preset tlspSecureDefaults enables it as scrcChainExcludeRoot.
 [+] : New VersionMin option on the SChannel TLS options, TLSOptions.SChannel_Options.VersionMin, on clients and servers. Version is the highest TLS version to use, and the exact one when no minimum is set, VersionMin the lowest accepted: Version tls1_3 with VersionMin tls1_2 accepts either and refuses anything older. Leaving both undefined, the default, now means the versions Windows enables by default instead of the fixed list used before.
 [+] : New UseStrongCrypto option on the SChannel TLS options, TLSOptions.SChannel_Options.UseStrongCrypto, off by default, asking Windows to disable the weak algorithms, cipher suites and protocol versions that remain enabled for compatibility. TLSOptions.Preset tlspSecureDefaults turns it on and raises VersionMin to tls1_2.
 [+] : The SChannel server can now check the certificate of the clients that connect to it. Set SSLOptions.VerifyCertificate to True and the client certificate goes through the same checks a client applies to a server certificate, the chain, the dates and the OnSChannelVerifyPeer event, without the host name check. SSLOptions.VerifyCertificate_Options.FailIfNoCertificate decides what happens when a client sends none, rejecting the connection when True and letting it in when False (False by default). Until now the server never asked the client for a certificate.

 [*] : Fixed the SChannel client accepting a revoked server certificate even with TLSOptions.VerifyCertificate set to True, because the chain was built without asking for any revocation status. Turn the check on with the new Revocation option above. A revoked certificate is now rejected with CRYPT_E_REVOKED and reported to OnSChannelVerifyPeer as ecCryptRevoked, and the outcome is read from the chain itself, so a chain that is both revoked and rooted in an untrusted certificate can no longer be let through by a handler meant only to accept the unknown root.
 [*] : Fixed TLSOptions.Version being ignored by the SChannel IO handler. On Windows 11 and Windows Server 2022 it was not read at all, on Windows 10 asking for tls1_3 silently gave TLS 1.2, and leaving it undefined switched SSL 3.0, TLS 1.0 and TLS 1.1 back on. Version is now honoured on both paths, the negotiated version is checked when the handshake completes and the connection fails if it falls outside what was asked for, SSL 3.0 is never requested, and asking for tls1_3 where the platform cannot provide it fails with a message saying why.
 [*] : Fixed the SChannel IOHandler losing every TLS setting on the connections Indy opens on the side, an HTTP redirect to another host or an FTP data channel, and on the client IOHandler a SChannel server builds for the connections it opens itself. The clones came back empty, so they ran with VerifyCertificate off and no revocation checking, cipher list, TLS version, version floor or ALPN list, and nothing reported it. They now carry the full configuration. Assigning ALPNProtocols before the property has been read also works, which silently discarded the list until now.
 [*] : Fixed the SChannel connections after a TLS renegotiation: a new certificate was accepted with no check of the chain or the host name, and the record sizes of the original cipher were kept, so everything sent and received was laid out with the wrong sizes. The full check now runs again whenever the certificate is not the one already accepted, the connection is dropped when it does not pass, and the sizes are read again on every handshake.
 [*] : Fixed the zlib objects not being linked on Delphi 10 Seattle 64 bit, which selected the 32 bit objects for a 64 bit build and failed to compile.
 [*] : Fixed every exchange WebSocket API resending its whole subscription list in one burst after reconnecting, on a connection a few milliseconds old, so an exchange that limits messages per second closed it straight away and the cycle repeated. The replay is now paced, and on Binance sent as combined frames. It affects Binance, Bitfinex, Bitget, Bitmex, Bitstamp, Bybit, Cex, CexPlus, Coinbase, CryptoCom, Deribit, GateIO, Huobi, Kraken, Kucoin, MEXC and OKX. Set Throttle.PaceResubscribe to False for the previous behaviour.
 [*] : Fixed the OKX reconnect replay sending one frame per subscription, which spent one of the 480 subscribe, unsubscribe and login operations per hour OKX allows on a connection for every channel, so a large watchlist exhausted the budget after a few reconnections and the exchange started refusing subscriptions. The replay is now sent as combined frames, one operation for the whole set.
 [*] : Fixed cookies set by a DataSnap or WebBroker application hosted on the bridge server. Cookies without an expiry date were serialized as a date in 1899, so browsers dropped them as already expired, and the HTTP.sys bridge reduced several cookies to one. They are now sent as session cookies, with all their attributes.
 [*] : Fixed memory leaks and random crashes when stopping the IOCP/EPOLL server engine while it was busy, and a buffer lost on every message processed with worker threads, a leak that grew with traffic. Thanks to Andrea for contributing the patch these fixes are based on.
 [*] : Fixed the IOCP and EPOLL servers leaking connections and handles, and crashing, on several cleanup paths: a client dropping the line right after being accepted (a port scan or aborted TLS handshake), a client aborting while a read was pending, a connection released twice when the server was stopped mid-cleanup, an aborted connection consuming an accept slot that was never returned, and a use-after-free with worker threads enabled.
 [*] : Fixed an "invalid pointer operation" crash in clients using ConnectTimeout, when the connection attempt finished as its helper thread was being disposed of.
 [*] : Fixed a memory leak in the Linux (EPOLL) server where every HTTP request leaked pieces of the parsed request, growing with request size until the server ran out of memory. The classic thread engine was not affected.
 [*] : Fixed the EPOLL server (Linux) sharing one connection queue across all EPOLLThreads workers, where one or two threads did almost all the work while the rest stayed idle. Each worker now has its own queue.
 [*] : Fixed HTTP keep-alive not working on the IOCP and EPOLL servers. The connection was closed after each request, so the server filled with sockets in TIME_WAIT. Connections now stay open between requests, as with the classic thread engine.
 [*] : Fixed sgcHTML number fields, chart data and Grid CSV export breaking where the regional settings use a comma as decimal mark. Numbers are now always written with a dot, and CSV fields are quoted following the standard.
 [*] : Fixed sgcHTML pages being very hard to use on a phone. The side menu now folds away behind a button on small screens, and the Scheduler, Calendar, Grid, heat map, stepper, QR code, sparkline, chart and Notification list scroll or shrink inside their own box. Pages also state the viewport by default.
 [*] : A link placed in an sgcHTML Notification, and a field label built from an unusual name in an sgcHTML form, are now cleaned before reaching the page, closing a way crafted text could run script in the browser.
 [*] : The WebSocket server now validates the opening handshake as the standard requires. A missing or non-13 version is refused, a handshake that does not finish within ten seconds is closed, and the number and length of headers are limited. A configured allowed-origins list is now also applied when a client sends no origin at all.
 [*] : The WebSocket connection now rejects invalid frames instead of accepting them: data frames masked by a server, frames setting reserved bits no active extension defines, and close messages whose reason text carried an invalid close code.
 [*] : The WebSocket client now builds its handshake key with a secure random generator, and the server's user name and password check now takes the same time whether or not the password is close to correct, so the response time no longer leaks a hint.
 [*] : When a client closes a WebSocket connection, the server now sends its own close message back before disconnecting, completing the closing handshake instead of just dropping the connection. This is now the default.
 [*] : Fixed the MQTT client building invalid packets that brokers rejected: a CONNECT with a user name but no password (or the reverse), and any MQTT 5 packet carrying a larger block of properties. Also fixed it getting stuck after a broken packet on plain TCP, and two threads publishing at once picking the same packet identifier.
 [*] : Fixed the MQTT 5 client misreading broker replies and reading past the end of a packet. A CONNACK Maximum QoS was read from the wrong byte, SUBSCRIBE and UNSUBSCRIBE replies with a long reason text reported the wrong QoS levels, and a truncated packet made it hand whatever followed in memory to the application as property values. Lengths and properties are now checked against the packet before being read.
 [*] : The MQTT 5 client now honours what the broker tells it: it uses the Keep Alive returned in the CONNACK including for its first ping, passes the real reason code and server reference to OnMQTTDisconnect, raises OnMQTTAuth on an authentication challenge, and delivers a message arriving with only a Topic Alias under its real topic.
 [*] : Fixed several problems with MQTT QoS 2 publishing. The client now sends the correct follow-up confirmation instead of re-sending the original message, discards a message the broker rejected instead of retrying forever, flags re-sent messages as duplicates, and retries on a sensible schedule instead of on every timer tick.
 [*] : STOMP messages are now delivered exactly as the broker sent them. Multi-line bodies lost their line breaks and an invisible end-of-frame character was left at the end. The client now uses content-length to read the body, so it can contain any character including line breaks and binary zeros, and header values with special characters are escaped following the STOMP 1.1 and 1.2 rules.
 [*] : Fixed STOMP frames being lost. Several frames packed into one WebSocket message are all processed now, a frame split across two messages is reassembled, and frames received as binary WebSocket messages are no longer ignored. A malformed frame now fires OnSTOMPError and closes the connection, as the specification requires.
 [*] : STOMP ACK and NACK now send the headers required by the negotiated version: id for 1.2, message-id plus subscription for 1.1, message-id for 1.0. NACK is no longer sent on STOMP 1.0. Heart-beats now start only after the server confirms the connection and use the agreed intervals, closing the connection if the server goes silent so the WatchDog can reconnect.
 [*] : STOMP fixes for ActiveMQ: the message priority header was sent without its colon separator so priority was ignored, and unsubscribing did not detect whether the subscription was durable. Delphi 7 applications also sent the wrong line endings inside frames.
 [*] : Fixed the STOMP client reading far outside a frame when a broker sent a very large content-length, because the check was done with 32 bit maths and overflowed. A body larger than the maximum frame size is now refused, and a frame is limited to 1024 headers.
 [*] : The AMQP 1.0 client is now protected against a bad broker: reading past the end of its buffer when a frame arrives in small pieces, a frame declaring an invalid header size, messages nested too deeply, a small message crafted to expand into a huge amount of memory, arrays whose items are not text symbols, and a text or symbol field declaring four gigabytes out of a small frame.
 [*] : The default maximum frame size for AMQP 0.9.1 and 1.0 is now 1 MB instead of practically unlimited, so a broker cannot make the client hold an enormous frame in memory. You can still raise it. The AMQP 0.9.1 client now also closes the connection with "not implemented" on an unrecognized command, as the specification requires.
 [*] : HTTP/2 header compression is now protected against crafted headers: a small block expanding into a huge amount of memory, a length wrapping around to a negative value, and a read one byte past the end of a block. A malformed compressed header now closes the connection cleanly with the correct error, and continuation frames must belong to the stream they started on.
 [*] : The HTTP/2 connection now rejects abuse that could crash it or exhaust memory and CPU: a DATA frame for a stream never opened, a flood of PRIORITY frames building unlimited hidden streams, reuse of a stream number, a flood of empty continuation frames, confusion after a stream reset, and an error code that could read outside a fixed internal table. The HTTP/2 server also rejects header names and values containing line breaks or nulls, which prevents forged headers and request smuggling, and paths with spaces, control characters or no leading slash.
 [*] : Fixed HTTP/2 memory growth where reset streams were never cleaned up, and the server closing a connection with "CONCURRENT STREAM limit has been exceeded" after about 100 requests because finished streams were still counted as active. The client now also checks that a response's declared length matches what arrived, and rejects conflicting duplicate content-length headers. Redirects and error responses from the built-in authentication were written to the wrong stream.
 [*] : Fixed a misleading error when a TLS connection failed, for example "error:00000006:lib(0):func(0):EVP lib". The real reason reported by OpenSSL was discarded before the exception was raised, it is now shown.
 [*] : Improved the errors reported when loading certificates and using newer algorithms. ML-KEM-768 explains that it needs OpenSSL 3.5 or later and shows the version found, a failed legacy provider reports which provider could not be loaded and where it was searched, and a PKCS#12 file using an old algorithm such as RC2 40-bit explains how to enable the legacy provider.
 [*] : Fixed a pending OpenSSL error being left behind when the certificate file contained the certificate and private key together, which could affect a later call, and real errors while reading the certificate chain being ignored. The OpenSSL options to disable old TLS versions, compression and renegotiation and to prefer the server cipher order were also ignored with OpenSSL 1.1 or later, and are now applied.
 [*] : Fixed the TLS IOCP and EPOLL servers writing past the end of their read buffer when a client sent several encrypted records together, which could overwrite adjacent memory and crash the server, and crashing when a connection could not be set up, for example at the connection limit or when a client dropped during the handshake. The plain TCP servers already handled this correctly.
 [*] : Fixed the DTLS connection writing past the end of its read buffer when a peer sent several records together in one datagram.
 [*] : Fixed the OAuth2 server sending the authorization code to whatever address the request asked for. The redirect address was never compared with the one registered, so a crafted link could deliver a user's authorization code to somebody else's site. It must now match exactly.
 [*] : The OAuth2 server now cleans the application name and requested scopes before showing them on the sign-in page and strips line breaks from the values used to build the redirect address, closing two ways crafted text could run script or add headers. Also fixed it using memory it had already released when the sign-in page ended up empty.
 [*] : Fixed the WebAuthn server trusting the FIDO metadata file without checking it. With no root certificate set the check was skipped entirely, so a forged file could make the server accept a fake authenticator. The file is now refused when there is nothing to check it against, and the download verifies the server certificate, using the Windows certificate store with no setup (Delphi 2010 and newer).
 [*] : Fixed the WebAuthn server reading past the end of the certificate extension it examines when a device registers. The decoder checked nothing, so a truncated or deeply nested extension could make the server read unrelated memory and hand it back, run out of stack, or stop. Every field is now checked, nesting is limited and malformed extensions are refused.
 [*] : Fixed the limit on response headers in the HTTP client never being applied, so a server could send an endless stream of headers until the client ran out of memory. Setting MaxHeaderLines to 0, meaning no limit, had the opposite effect and discarded every response header including Content-Length and Location.
 [*] : Fixed the MCP server writing its internal connection id as a message on the event stream a client opens with GET, which clients such as VS Code GitHub Copilot reported as "Failed to parse message". The session id is still returned in the mcp-session-id header. This also covers the HTTP.sys server.
 [*] : Fixed the MCP server checking where a request came from only when it carried a header browsers never send, so the check never ran for the case it was meant to stop. A web page the user visited could reach an MCP server on their own machine, list its tools, run them and read the results. The origin is now checked on every request, including the browser's preliminary check. If your MCP client runs in a browser, list its address in AllowedOrigins or set ValidateOrigin to False.
 [*] : The WinHTTP client now verifies the server certificate by default. It previously ignored an unknown authority, a wrong host name and an expired date, so a wss connection could be intercepted unnoticed. Set VerifyCertificate to False for the previous behaviour.
 [*] : Fixed the Files protocol deleting and writing files outside the folder it was given. The incoming file name was used almost as it came, and on Windows forward slashes were kept, so a peer could send a name such as ../../../file and reach anywhere on the disk. The delete side had no protection at all. Names are now reduced to a plain file name and checked, on server and client.
 [*] : Fixed the OpenAPI server letting requests through when EnforceSecurity was enabled but the event checking the credential was not assigned. Any request merely carrying an api key or Authorization header reached the operation, an undecodable Basic header was accepted, and scopes were not checked without a JWTSecret. Those requests now answer 401, so assign OnValidateAPIKey, OnValidateBasic or OnValidateBearer for the schemes your specification declares, or configure JWTSecret.
 [*] : Fixed seven STUN attributes reading past the end of the packet when a peer declared a length shorter than the field carried, which could hand unrelated memory to the application or stop the client. It affects the two ICE control attributes, the reservation token, requested address family, requested transport, even port flag, address error code and ICMP attribute.
 [*] : Fixed most TLS options being lost when copied from one component to another. Only the IO handler, ALPN protocols and OpenSSL options were copied, so the certificate files, password, root certificate, TLS version, verify depth, SChannel options and VerifyCertificate stayed empty, and a component set up this way ended up not verifying the certificate of the server it connected to.
 [*] : Fixed a client using the SChannel IO handler never noticing that the connection was gone when the other end dropped it without a TLS close notification, as happens when a proxy restarts. OnDisconnect never fired, Connected stayed True and the reconnect and WatchDog machinery never ran.
 [*] : Fixed a client using the SChannel IO handler never completing a TLS 1.3 connection. The session ticket the server sends straight after the handshake left the client waiting for data the server had already sent, so the connection never opened and neither OnConnect nor OnError ever fired.
 [*] : The TLS handshake and every read of the SChannel IO handler are now bounded. The handshake honours ConnectTimeout instead of covering only the TCP connect, so a peer that accepts the socket and then goes silent no longer blocks the thread for ever, and a peer that sends a record a few bytes at a time can no longer hold the reader past the read deadline.
 [*] : Fixed a startup race in the SChannel IO handler where two connections opened at the same time could see initialization as complete before it actually was, an intermittent access violation. A single connection's handshake error could also unload the shared SSPI library while other SChannel connections were still using it.
 [*] : A connection using the SChannel IO handler now sends the TLS close notification before closing, on clients and servers, so a normal disconnect is no longer seen by the other end as a connection cut short, which several exchanges log or rate-limit. It is sent only when it can go out immediately, so closing is never delayed.
 [*] : Connections using the Apple or Android TLS IO handlers now also send the TLS close notification before closing. With Apple Secure Transport it was written after the socket had gone, on Android none was produced, and with Apple Network.framework the connection was cancelled without telling it the stream was finished.
 [*] : Fixed several problems talking to a SOCKS5 proxy when the address is a host name. The reply was read one byte short, so the first byte reached the application as data and the port was taken from the wrong position, an IPv6 address in a UDP reply had two bytes read as the port, and a host name longer than 248 characters wrote past the end of the request buffer.
 [*] : Fixed OKX order prices and sizes being rounded to five decimals before they were sent, so an order on an instrument with a finer tick or lot size was not the order the application asked for, and a value below 0.00001 was sent as zero. Prices and sizes are now sent exactly as given, and the same applies to AmendOrder.
 [*] : Fixed the Binance Spot user data stream, which stopped working when Binance retired the listenKey endpoints it was built on. Account, order and balance updates now come from the Binance WebSocket API, over a second connection the component opens by itself and renews after a reconnection. The events arrive in the same shape, so your existing handlers keep working. The new subscription is signed, so Binance.ApiSecret must now be set as well as Binance.ApiKey. Binance.us and Futures still use a listenKey, so Binance.ListenKeyOnDisconnect now applies only to those two. When a private stream cannot be opened, the error now reports the status the server returned and the message Binance sent back, instead of only "ListenKey cannot be empty.".
 [*] : Fixed the diff depth stream on USD-M Futures when an update speed is asked for, the name of the stream was built in the wrong order so Binance never sent the depth updates. Asking for the stream without an update speed always worked and is unchanged.
 [*] : Fixed unsubscribing from a depth stream that was subscribed with an update speed. The unsubscribe left the speed out, so it named a different stream, the updates kept arriving and the stream came back after every reconnection. UnSubscribePartialBookDepth and UnSubscribeDiffDepth now take the update speed, it is empty by default so existing code keeps working.
 [*] : Fixed the OKX keepalive, it now sends the ping text message the exchange requires instead of a WebSocket ping, and reconnects when no pong comes back. OnOKXSubscribed and OnOKXUnsubscribed now fire on the subscription reply, they never did before.
 [*] : Fixed the KuCoin keepalive, it now sends the ping message the exchange requires instead of a WebSocket ping, and the pingTimeout returned when the connection opens is used to reconnect when no pong comes back.
 [*] : Fixed random crashes in the OnException event of the TCP and HTTP/2 components. The exception was destroyed by the thread that raised it before the event ran, so the handler read freed memory and reported a wrong class name. It now receives a valid copy.





## 2026.7.0: 2026 July

 [+] : You can tell Connect() to wait until the connection is fully ready before it returns, so nothing runs against a half-ready connection during quick reconnects.
 [+] : New clustering component that links several servers together so channels, pub/sub and presence work across all of them, using either a built-in mesh (no extra software) or Redis (Enterprise).
 [+] : The sgc protocol can now remember recent messages per channel, and a client that drops and reconnects automatically receives whatever it missed.
 [+] : New optional HTTP-client protections: drop the Authorization and Cookie headers if a redirect sends you to another site, and block a redirect that downgrades HTTPS to HTTP (both off by default).
 [+] : You can now limit the size of a single piece (chunk) of a chunked response, so a server can't use up your memory (no limit by default).
 [+] : Those redirect and size protections are now available directly on the ready-made API clients (AI/LLM, crypto exchanges, OAuth2, Google Cloud, WhatsApp, AWS SQS, WebPush), so you don't have to touch the low-level HTTP object.
 [+] : New option to send "Expect: 100-continue", which asks the server's permission before uploading a large body so it can refuse early (off by default).
 [+] : New option to send a request body in chunks instead of a fixed length, handy for streaming an upload whose size you don't know yet (off by default).
 [+] : You can now limit the total size of a response the client will accept, on top of the per-chunk limit (no limit by default).
 [+] : New cookie option that rejects cookies claimed for overly broad domains like "com" or "co.uk", preventing cookies that span unrelated sites (off by default).
 [+] : The same redirect and size protections are now on the HTTP/2 client.
 [+] : New OAuth2 login type (Identity Assertion Authorization Grant) for chaining identity across domains; the client runs the whole multi-step exchange for you, with new events to follow each step.
 [+] : The MCP client can now log in with OAuth2, fetching a token automatically and reusing it until it expires (it takes priority over an API key when enabled).
 [+] : Auto-reconnect can now wait progressively longer between attempts with a little randomness, so many clients don't all reconnect at the same instant (the old fixed interval stays the default).
 [+] : The HTTP client can retry a request automatically when the server is busy or a connection hiccups, waiting longer each time and honoring the server's Retry-After hint (off by default); the OpenAI, Anthropic and Gemini clients use this too.
 [+] : New await-style calls so you can wait for an HTTP request, a WebSocket connect, or an AI chat without setting up event handlers, and cancelling now really stops the request.
 [+] : You can now cap how many outgoing messages queue up per connection and choose what happens when it's full (drop oldest, drop newest, or disconnect), with a new event that alerts you before anything is dropped (unlimited by default).
 [+] : New TLS preset that switches on certificate checking, TLS 1.2 or higher, and hostname verification all at once (the default leaves your current settings unchanged).
 [+] : New LastError value, plus a Connect version that hands back the error, so you can tell why a connect or send failed even without an error handler.
 [+] : New helper functions to read a certificate's subject and issuer names in the standard RFC 2253 text format.
 [+] : Support for the new HTTP QUERY method, which sends a search in the request body like a POST but stays safe and cacheable like a GET; available on the HTTP/1.x, HTTP/2 and REST clients, and handled by the servers and the proxy.
 [+] : The WinHTTP WebSocket client now supports token/bearer and URL logins like the standard client (OAuth2, JWT and session logins still aren't available there, since it uses the Windows built-in networking and doesn't include Indy).
 [+] : The WinHTTP WebSocket client now exposes the OnHandshake event, so you can add your own headers to the connection request, just like the standard client.
 [+] : End-to-end encryption (E2EE) can now confirm who you're really talking to: each side signs its encryption key with a long-term identity key and the other side checks the signature, so a server or relay in the middle can't quietly swap keys and listen in. It's off by default and fully backward compatible, works for both one-to-one and group chats, and adds events to approve or pin a peer's identity and to warn you when a peer's identity key changes.
 [+] : Market-data feeds now re-subscribe (by default false) automatically after the connection drops and reconnects, so you keep receiving data without re-subscribing yourself. Covers Binance, Kraken, Coinbase and about fourteen other exchanges, plus XTB's session-based streaming feed.
 [+] : New optional rate limiter on the ready-made REST API clients: cap how many requests you send in a time window so a burst doesn't get you temporarily banned by an exchange (off by default).
 [+] : The HTTP servers can now compress their replies with gzip or deflate whenever the client says it accepts them, which makes pages and JSON answers much smaller. It works both for files served from DocumentRoot and for replies you build yourself, it skips small bodies and anything that wouldn't get smaller, and it is off by default (new HTTPCompression option, available on the HTTP.sys server too). Only HTTP/1.1 replies are compressed for now.
 [+] : You can now tell the HTTP server which class to use when it creates a session, so you can store your own data inside it. Set SessionClass to your own descendant of TIdHTTPSession before you start the server, and the session id, the cookie, the timeout and the cleanup keep working exactly as before. If you need full control over where sessions are kept, you can now also assign your own SessionList.
 [+] : The WinHTTP WebSocket client can now write a log file. Set LogFile.FileName and turn LogFile.Enabled on, and it records when it connects and disconnects, and every text and binary message it sends and receives. Because the Windows built-in networking hands over messages that are already decoded, this log lists messages rather than the raw frames the standard client writes.


 [*] : Fixed a crash that could occur if the same connection was reported disconnected twice, which could bring the server down under strict memory managers.
 [*] : Fixed a clean disconnect over TLS taking several seconds; it now finishes immediately and still reports the disconnect exactly once.
 [*] : Fixed a memory-exhaustion weakness when reading the trailing headers of a chunked response; the number of trailer lines is now limited and their values are read correctly.
 [*] : Improved redirect handling so relative redirect addresses become full URLs correctly, and the request method and body are kept on 307 and 308 redirects.
 [*] : Fixed the client giving up on a cookie when its expiry date couldn't be read; it's now treated as a session cookie, and Max-Age still wins over Expires.
 [*] : Fixed a possible read past the buffer in the MQTT 5 client when a broker claimed more data than it actually sent; lengths are now checked first.
 [*] : Fixed a similar read past the buffer in the AMQP 1.0 client when decoding a UUID; it now checks the length first and reports a clean error otherwise.
 [*] : Hardened the STUN/TURN parser against bad packets, fixing an infinite loop, several reads past the buffer (including IPv6 addresses), and missing length checks.
 [*] : Fixed memory-safety bugs in the UDP client and server (including DTLS) when disconnecting, so a socket is no longer freed twice or left dangling and event handlers get valid peer info.
 [*] : The HTTP client's log now hides secrets in request headers too (such as Authorization and exchange API keys), so turning on logging no longer writes keys or tokens to disk in clear text.
 [*] : Fixed a possible read past the buffer in the WebRTC data-channel (SCTP) parser; chunk lengths are now checked so a bad packet can't read stray memory or echo it back.
 [*] : Fixed a memory bug in the DLL used by the .NET and other language bindings, where returned text could point to already-freed memory; the text now stays valid after the call.
 [*] : Fixed streamed (Server-Sent Events) responses losing all but the first event when several arrived together, or losing an event split across two reads; this restores token-by-token streaming for the AI/LLM clients.
 [*] : Fixed streaming chat with OpenAI sending nothing to the stream event because the stream flag wasn't set; it now streams like the other providers.
 [*] : The HTML login components now escape the values they display (user name, email, avatar, redirect URLs), so a malicious value can't inject script into the page.
 [*] : Hardened the WebAuthn server: challenges now use a secure random generator, each challenge can be used only once, and the clone check follows the latest rules so a zero counter can't slip through.
 [*] : The OAuth2 authorization server now creates its codes and tokens with a secure random generator and compares the client secret in constant time to close a timing leak.
 [*] : JWT signatures are now checked in constant time, and a token with a valid signature but a bad claim is now rejected instead of accepted.
 [*] : Hardened the AMQP client against a bad server: frames on a channel that was never opened are rejected, and the agreed maximum frame size is enforced as soon as the header arrives.
 [*] : Added internal limits so a misbehaving peer can't grow memory without bound (the MQTT pending-message queue, the sgc protocol's per-connection subscriptions, and the WAMP server's pending calls).
 [*] : With OpenSSL StrictVerify on, the certificate is now also checked against the host name, so a valid certificate issued for a different host is rejected (IP-address connections and existing settings are unaffected).
 [*] : Fixed Kraken request IDs that could repeat within a millisecond or go backwards after a clock change, which Kraken rejected; they're now always increasing.
 [*] : Fixed the BitMEX client sending its expiry time in milliseconds when BitMEX expects seconds; it's now sent in seconds.
 [*] : Fixed the MEXC client signing the plain parameters while sending the encoded ones, which broke the signature for anything needing URL-encoding; they're now encoded before signing.
 [*] : Fixed the Cryptorobotics client sending two values swapped in some by-hash calls, which hit the wrong item; they're now sent correctly.
 [*] : Fixed the Deribit client never refreshing its login token, so private calls failed after about 15 minutes; it now refreshes in time and retries once if needed.
 [*] : Fixed the Forex client hiding an error while reading the account ID, which quietly left you subscribed to prices but not orders, positions or margin; the problem is now reported.
 [*] : Fixed the gRPC client reporting success with an empty reply when a request couldn't be sent at all; a send failure is now reported as an error and triggers the retry policy.
 [*] : Fixed a possible out-of-memory in the HTTP/2 client when a server sent a heavily compressed "zip-bomb" response; the decompressed size is now capped (64 MB by default).
 [*] : Fixed a case where the HTTP/2 response-size limit could be bypassed by the final part of a response; the limit is now always enforced.
 [*] : Fixed the HTTP/2 client waiting for the whole timeout after a failed request instead of failing straight away.
 [*] : Fixed a memory-safety bug when broadcasting to a channel while a client was disconnecting, which could read freed memory; the client list is now held while the broadcast runs.
 [*] : Hardened the raw-TCP end-of-frame scanner against a bad stream that could read past the buffer or recurse too deeply.
 [*] : The HTTP API server now compares Basic-authentication passwords in constant time.
 [*] : Added a nesting-depth limit when decoding AMQP field tables, so a deeply nested value can't overflow the stack.
 [*] : HTTP session IDs in the built-in Indy HTTP server now use a secure random generator, and a small off-by-one that stopped the character "0" from ever appearing is fixed.
 [*] : Fixed a crash and a possible memory corruption when reading OpenAI message attachments, and fixed an unrelated value being read when the reply had no "incomplete details".
 [*] : Made the OpenAPI server's spec loading thread-safe and stopped your request handlers from running while its internal lock is held (which could deadlock or make requests wait in line); the served spec is now read safely and error text is properly escaped.
 [*] : Fixed the server leaking a connection and its socket every time a login failed while authentication was enabled.
 [*] : Fixed the OpenAI client crashing on replies that don't include a "message", such as streaming pieces or OpenAI-compatible servers like Ollama and LM Studio.
 [*] : Fixed a rare crash in the fire-and-forget async helper where a task could free its own thread while it was still running.
 [*] : Fixed the AMQP client accepting a frame that claimed a negative or impossibly large size.
 [*] : Fixed the gRPC client so several calls made at the same time can no longer receive each other's replies, and a reply that arrives split across several network packets, or as several messages, is now reassembled correctly.
 [*] : Fixed the WinHTTP WebSocket client's WriteAndWaitData always coming back empty. It sent the message and waited for the answer, but then threw the answer away, so the caller always got an empty string (or nothing at all for the stream version). The answer is now returned.
 [*] : Fixed the Lazarus package not compiling on Linux ("No matching implementation for interface method" errors in the JSON unit). The internal interfaces were declared with the Windows calling convention, which Free Pascal only uses on Windows; the right one is now chosen for each platform.
 [*] : Fixed the Forex client not compiling under Lazarus because it read the number format with a function that only exists in Delphi; it now uses the Free Pascal equivalent.
 [*] : Fixed the post-quantum key exchange unit not compiling under Lazarus because the "size_t" type isn't available there; it now uses a portable type that works on every compiler.





## 2026.6.0: 2026 June

 [+] : New OpenAPI Server component: server-side OpenAPI 3.x request router for TsgcWebSocketHTTPServer. Loads an OpenAPI spec, validates incoming HTTP requests (path/query/header/body) against the spec, dispatches to user-supplied operation handlers and returns RFC 7807 problem+json on validation errors.
 [+] : New Demos in the folder "Demos/23.OpenAPI" showing the main features of the OpenAPI Server.
 [+] : New TsgcGRPCClient component: gRPC client over HTTP/2 (TsgcHTTP2Client) supporting the four RPC patterns (unary, server streaming, client streaming and bidirectional streaming), with channel options (compression and content-type), default and per-call metadata, deadlines, automatic retries with exponential backoff, client-side load balancing (Pick First and Round Robin), gRPC Health Checking (Check and Watch), Server Reflection, interceptors (logging, timeout, metadata) and OpenTelemetry metrics.
 [+] : New gRPC interfaces for Google Cloud services, built on TsgcGRPCClient with typed protobuf request and response classes and service-account JWT authentication: Pub/Sub, Speech-to-Text, Translation, Vision, Natural Language, Cloud Storage, BigQuery Storage and Vertex AI.
 [+] : New Demos in the folder "Demos/21.GRPC" showing the gRPC client (a generic client) and the Google Cloud service interfaces (Pub/Sub, Speech-to-Text, Translation, Vision, Natural Language, Cloud Storage, BigQuery and Vertex AI).
 [+] : New Kafka client component (TsgcWSPClient_Kafka): native Apache Kafka client that speaks the binary Kafka wire protocol over raw TCP. 
 [+] : New Demo in the folder "Demos/02.WebSocket_Protocols/13.Kafka" showing the main features of the Kafka client: connect, produce, subscribe and poll, topic administration and offset management.
 [+] : New native Android TLS backend (iohAndroidTLS): runs TLS through the platform javax.net.ssl.SSLEngine via JNI, so Android apps deploy no OpenSSL libraries (no libssl.so / libcrypto.so). Validates against the Android system trust store with hostname verification, negotiates TLS 1.3 and supports ALPN on Android 10 (API 29) and later. Selected per platform through TLSOptions.IOHandler and uses the same TLSOptions API (VerifyCertificate, RootCertFile, CertFile, Password, ALPNProtocols). Requires Rad Studio XE8+.
 [+] : New native Apple TLS backend (iohAppleTLS) for iOS and macOS: runs TLS through the operating system, so apps deploy no OpenSSL .dylib. Auto-selects Network.framework (TLS 1.3) on macOS 10.14+ and iOS 12+ and falls back to Secure Transport (TLS 1.2) on older systems. Uses the system trust store with SNI and hostname verification, exposes the OnAppleTLSVerifyPeer event for custom validation, and supports a custom CA (RootCertFile), client certificate / mutual TLS (CertFile + Password) and ALPN. Requires Rad Studio XE6+.
 [+] : New Setup option "Include Resources": uncheck during installation to undefine SGC_RESOURCES in sgcVer.inc before package compilation, so the embedded JS resource is excluded, reducing the size of the apps.
 [+] : New sgcKEM_MLKEM768_Encapsulate and sgcKEM_MLKEM768_Decapsulate: ML-KEM-768 post-quantum encapsulation/decapsulation primitives (OpenSSL 3.5+).
 [+] : New sgcKEM_ECDH_P256_Encapsulate and sgcKEM_ECDH_P256_Decapsulate: ECDH-as-KEM over P-256 (NID_X9_62_prime256v1). Accepts a 65-byte uncompressed public key (Encapsulate) or 32-byte raw private scalar (Decapsulate), returns a 65-byte ephemeral-public-key ciphertext and 32-byte shared secret. Same TBytes API shape as the ML-KEM-768 pair so apps can switch between classical and post-quantum KEMs without code changes.
 [+] : New unit sgcSSL_AEAD with generic AEAD primitives sgcAEAD_Encrypt and sgcAEAD_Decrypt. Supports AES-128-GCM, AES-256-GCM and ChaCha20-Poly1305 via the TsgcAEAD_Cipher enum, accepts caller-supplied 12-byte nonce and arbitrary AAD, with 16-byte authentication tag appended to the ciphertext. Designed for use after KEM Decapsulate + HKDF in hybrid post-quantum / classical handshakes where the existing AES-256-GCM helpers in sgcSSL_E2EE are insufficient (no AAD, random IV).
 [+] : New sgcAEAD_EncryptPrefixed and sgcAEAD_DecryptPrefixed: convenience wrappers that produce/consume the self-contained "nonce(12) || ciphertext || tag(16)" blob layout used by Bouncy Castle GCM, JOSE A256GCM, libsodium crypto_aead_* and most HPKE-style wire protocols. EncryptPrefixed generates a fresh random 12-byte nonce via RAND_bytes; DecryptPrefixed slices the leading 12 bytes off the blob as the nonce.
 [+] : New TsgcWebSocketFirewall BotDetection: IP-based bot classification (verified search-engine crawlers, datacenter/hosting ranges, blocklisted IPs) using known-bot CIDR ranges, datacenter ASN ranges, forward-confirmed reverse DNS (FCrDNS) and DNSBL lookups. Classify-only: results are exposed through the new OnBotDetected event and GetBotClassification method without blocking connections.
 [+] : Improved Firewall demo (Demos\04.WebSocket_Other_Samples\13.Firewall): new "Bot Detection" tab to configure known-bot ranges, datacenter detection, reverse DNS verification and DNSBL zones, with a live "Classify IP" tester.
 [+] : New TsgcWebSocketFirewall IPv6 support: blacklist and whitelist CIDR matching now works for IPv6 addresses and ranges up to /128, GeoIP loads the GeoLite2 IPv6 country blocks, the bot-range database accepts IPv6 CIDR ranges, and bot detection resolves IPv6 reverse DNS and DNSBL (ip6.arpa) lookups. Addresses are normalized (IPv4-mapped, compressed and zone forms) so a client is tracked consistently across spellings. IPv4 behaviour is unchanged.
 [+] : New STDIO transport for the MCP server and client. The MCP server can now run over standard input/output through the new TsgcAI_MCP_Server_Stdio host, so it can be spawned as a local subprocess by MCP clients.
 [+] : New MaxMessageSize property in the WebSocket servers (default 64 MB, 0 = unlimited) to limit the maximum message size.
 [+] : New SecurityOptions.EnforceWebSocketVersion (reply 426 when Sec-WebSocket-Version is not 13) and SecurityOptions.ValidateWebSocketKey (reject an invalid Sec-WebSocket-Key), both enabled by default.
 [+] : New MaxRequestBodySize property in TsgcWebSocketHTTPServer (default 64 MB, 0 = unlimited): rejects oversized HTTP request bodies to prevent memory exhaustion.
 [+] : New StrictRequestParsing property in TsgcWebSocketHTTPServer (default True): rejects an HTTP request that includes both Content-Length and Transfer-Encoding headers (request smuggling).
 [+] : New HTTP/2 Rapid Reset (CVE-2023-44487) protection: per-connection limits on RST_STREAM and control frames and a default maximum of 100 concurrent streams; abusive connections are closed with GOAWAY. 

 [*] : Fixed IPv6 CIDR matching in the TsgcWebSocketFirewall blacklist and whitelist: an IPv6 CIDR (for example 2001:db8::/32) was evaluated with IPv4 32-bit math and collapsed to zero, so it matched every IPv6 client. A whitelist entry then admitted all IPv6 connections and a blacklist entry blocked all of them. CIDR matching is now version-aware.
 [*] : Fixed path traversal in TsgcWebSocketHTTPServer static file serving (HTTP/1.x and HTTP/2): a URL containing "../" could read files outside DocumentRoot. The resolved path is now canonicalized and rejected when it escapes the document root.
 [*] : Fixed possible HTTP response header injection (CRLF) in TsgcWebSocketServer_HTTPAPI: CR and LF characters are now stripped from response header values such as Location, ETag and Server.
 [*] : Fixed cross-thread use-after-free in TsgcIdSSLIOHandlerSocketSChannel (SChannel SSL): Readable and RecvEnc now access SSL.Handle inside the SSL critical section (DoEnterCS/DoLeaveCS), matching SendEnc/Connected/CloseSSL and preventing a race when another thread closes the connection mid-read.
 [*] : Fixed memory leak in TsgcWebSocketServer_HTTPAPI (HTTP.sys server): client disconnections that arrived as failed IOCP completions were silently discarded, so connection objects accumulated and were only released when the server component was destroyed.
 [*] : Fixed WebSocket frame parsing when a frame header arrives split across TCP segments under high throughput. The fixed-size header fields (16-bit/64-bit extended payload length and the 4-byte mask key) are now read in full before being parsed, instead of indexing a read buffer that held fewer bytes than requested. With range checking disabled this could yield a corrupt payload length and drop or garble the message. (Thanks to Jacques for the fix).
 [*] : Fixed possible Denial of Service in TsgcWebSocketServer, TsgcWebSocketHTTPServer and TsgcWebSocketServer_HTTPAPI (http.sys): a client could exhaust server memory with oversized messages, endless message fragmentation or a permessage-deflate "zip-bomb". Messages are now bounded by a maximum size and rejected (close 1009) when exceeded.
 [*] : Fixed 64-bit WebSocket frame length parsing: a length with the high bit set is now rejected instead of being truncated.
 [*] : Fixed TsgcWebSocketServer_HTTPAPI (http.sys) not enforcing client frame masking: per RFC 6455 the server now closes a connection (close 1002) when a client sends an unmasked data frame, matching the other WebSocket servers.
 [*] : Fixed Bug TIdSSLIOHandlerSocketOpenSSL: the peer-verification callback could fail open and accept an untrusted certificate even when verification was requested. Enable the new TIdSSLOptions.StrictVerify option to enforce the OpenSSL verification result.
 [*] : Fixed Bug TIdCustomHTTPServer: the chunked transfer-encoding trailer-header loop was unbounded, allowing a memory and CPU exhaustion DoS. It is now bounded by MaximumHeaderLineCount.
 [*] : Fixed excessive memory usage serving static files from DocumentRoot in TsgcWebSocketHTTPServer (HTTP/1.x and HTTP/2). Each request loaded the whole file into memory with a TMemoryStream per connection, so large files or many concurrent downloads could exhaust RAM (for example 100 connections serving a 1 GB file used about 100 GB), and slow-reading clients kept those copies resident. Files are now streamed from disk with a read-only shared TFileStream, so server memory stays flat regardless of file size and connection count.
 [*] : Fixed Options.WriteTimeOut having no effect on Linux and other POSIX platforms. The send timeout (SO_SNDTIMEO) was applied only on Windows, and POSIX expects a timeval rather than a millisecond integer. It is now set correctly on POSIX, so a client that reads its response very slowly no longer blocks a server thread indefinitely.
 [*] : Fixed wrong MQTT 5.0 property identifiers in TsgcWSPClient_MQTT: the Subscription Identifier property in PUBLISH packets was written as 0x11 (Session Expiry Interval) instead of 0x0B, and the Server Reference property in DISCONNECT packets was written as 0x22 (Topic Alias Maximum) instead of 0x1C, so strict MQTT 5.0 peers could misparse or reject the packets.
 [*] : Fixed Bug TsgcWSPClient_STOMP (and the STOMP broker clients): with the default HeartBeat settings (Enabled = True, Outgoing = 0) the client flooded the server with heart-beat frames, because on connect the WebSocket client heartbeat interval was set to 0 seconds and the timer fired continuously.
 [*] : Fixed TsgcWSPClient_AMQP1 not sending messages larger than the negotiated max-frame-size; the outgoing transfer is now split across multiple frames, so large AMQP 1.0 messages are delivered.
 [*] : Fixed WAMP v1 PUBLISH writing the exclude and eligible lists in the wrong order and the server ignoring them, so the publisher could receive its own event and the exclude/eligible filtering had no effect.
 [*] : Fixed TsgcWSPClient_Files routing file-sent-error notifications to the component instead of the target connection, so the client was never told a transfer failed.
 [*] : Fixed TsgcWSPServer_Presence not freeing empty channels (DeleteChannel was a no-op), so channels accumulated for the lifetime of the server.
 [*] : Fixed E2EE EC public keys being emitted with explicit curve parameters instead of the named-curve form, which strict importers rejected; OpenSSL reads both forms.
 [*] : Fixed the Server-Sent Events fallback sending the retry value multiplied by 1000 (about 50 minutes for the 3000 default); the configured value in milliseconds is now sent unchanged.
 [*] : Fixed TsgcSTUNClient building the transaction id from a low-entropy ASCII range; it now uses a full 96-bit cryptographically-random transaction id.
 [*] : Fixed TsgcTURNClient ChannelData length field including the padding bytes, which broke interop with standard TURN servers; the length now excludes padding per RFC 5766.
 [*] : Fixed TsgcWSAPI_Bybit option market using swapped production and testnet stream hosts.
 [*] : Fixed TsgcWSAPI_Kraken spot subscriptions producing malformed JSON when a reqId was set; the reqId is now appended instead of overwriting the message head.
 [*] : Fixed TsgcWSAPI_MEXC mini-tickers stream never being created due to an inverted check, so mini-ticker subscriptions returned no data.


 [/] : Removed TsgcWSAPI_FXCM component and the sgcWebSocket_API_FXCM unit (FXCM ForexConnect/REST/streaming API client). FXCM has retired its public trading API.






## 2026.5.0: 2026 May

 [+] : New TsgcWSRateLimiter component: drop-in rate limiter for WebSocket/HTTP servers. Supports Token Bucket, Sliding Window and Fixed Window strategies, with PerIP / PerAPIKey / PerUser / PerEndpoint rules, daily/monthly quotas, and burst protection.
 [+] : New TsgcWSCircuitBreaker component: client-side circuit breaker that protects outbound HTTP calls made through any TsgcHTTPAPI_client subclass. When a target host (e.g., api.openai.com) starts failing, the breaker opens and subsequent calls fail fast in microseconds instead of hanging on timeouts.
 [+] : New TsgcWSAPIKeyManager component: full lifecycle manager for API keys - IssueKey, ValidateKey, RevokeKey, RotateKey (with grace period).
 [+] : New Demos for the 3 new infrastructure components, located in Demos\04.WebSocket_Other_Samples - 14.RateLimiter, 15.CircuitBreaker and 16.APIKeyManager. Each demo embeds a TsgcWebSocketHTTPServer plus a TsgcWebSocketClient, wires the new component to the server property, and demonstrates automatic connection / message rejection under flood, failure or unauthorized scenarios, with a live stats timer and event log.
 [+] : New TsgcWSAPI_Forex component: supports unified REST + streaming for Forex.com.
 [+] : New Demo for Forex.com: GUI demo in "Demos\05.Crypto\22.Forex" covering login, connectivity ping, live market watch, positions, active orders, trade history, stop/limit history and simulate trade, with credentials persisted to sgcForexDemo.ini.
 [+] : New TsgcWSPClient_Lightstreamer component: generic Lightstreamer TLCP 2.5 client, reusable for any Lightstreamer server (Forex.com, IG Markets, etc.). Implements create_session, bind_session, control (subscribe / unsubscribe) and the LOOP auto-rebind + subscription replay after reconnect.
 [+] : Improved HTTP.sys Server: new FineTune property implementing OperatingMode property with opt-in ompHighPerf mode implementing N workers x M pre-posted async receives (MSDN High Performance pattern). Default ompClassic preserves existing behavior.
 [+] : Improved HTTP.sys Server: THttpServerRequest and THttpServerResponse have been udpated to include more fields. 
 [+] : Improved EPOLL IOHandler (Linux): new properties AcceptBatchSize, WaitTimeoutMS and HandshakeTimeoutMS.
 [+] : Improved EPOLL IOHandler (Linux): EPOLLOUT-driven write backpressure. When send() returns EAGAIN on a partial write, the remaining bytes are captured in a per-connection pending buffer and the socket is re-armed with EPOLLIN|EPOLLOUT; the reactor flushes the tail on the next EPOLLOUT event.
 [+] : Improved IOCP IOHandler (Windows): new ThreadAffinity property (default False) on TsgcIndy_IO_Engine. When enabled, engine threads are pinned round-robin to logical cores via SetThreadAffinityMask, reducing cross-core cache traffic on high-core-count systems.
 [+] : Improved IOCP IOHandler (Windows): new TsgcIndy_IO_EngineMetrics record and readonly Metrics property exposing AcceptsPosted, AcceptsCompleted, ReadsPosted, ReadsCompleted, ActiveConnections, BytesRead and BytesWritten counters. Metrics are maintained by the engine with critical-section-protected increments.
 [+] : Improved IOCP IOHandler (Windows): new SendBufferSize, ReceiveBufferSize and TCPNoDelay properties on TsgcIndy_IOHandler_IO_IOCP. Applied in AfterAccept via setsockopt (SO_SNDBUF, SO_RCVBUF, TCP_NODELAY) so per-connection tuning no longer requires a custom OnConnect handler.
 [+] : Improved IOCP IOHandler (Windows): TsgcPerIoDataPool capacity raised from 256 to 2048, avoiding the GetMem/FreeMem heap fallback under high connection concurrency. Measured +15-18% WebSocket throughput on loopback benchmarks.
 [+] : Improved MCP Server: built-in OAuth 2.1 flow for browser-based connectors (claude.ai). Auto-serves /.well-known/oauth-authorization-server (RFC 8414), /.well-known/oauth-protected-resource (RFC 9728), /oauth/register (RFC 7591 DCR), /oauth/authorize (HTML consent form) and /oauth/token (PKCE S256 + refresh tokens).
 [+] : Improved MCP Server: CORS support with origin reflection and HSTS (Strict-Transport-Security: max-age=31536000) on all responses; OPTIONS preflight returns 204 with full Access-Control-* headers.
 [+] : New sgcKEM_CreateMLKEM768Keys: generates an ML-KEM-768 post-quantum keypair (PEM and raw bytes). 

 [*] : Fixed MCP Server: missing/invalid credentials now return 401 Unauthorized with a WWW-Authenticate: Bearer header pointing at the protected resource metadata, instead of 500 Internal Server Error. Required for OAuth discovery by browser-based MCP clients.
 [*] : Fixed MCP Server: OPTIONS requests no longer hit the JSON-RPC parser (was returning 500 "Invalid jsonrpc Value"). CORS preflight is now handled before authentication and before the MCP body parser.
 [*] : Fixed HTTP.sys Server: context leak on ERROR_MORE_DATA in TsgcHTTPServerAPI.DoExecute. The accept loop now grows the buffer and retries HttpReceiveHttpRequest on the same request id, and releases orphaned contexts on all error paths.
 [*] : Fixed HTTP.sys Server: TsgcWSConnectionServer_HTTPAPI.DoSendHTTP_Response no longer sets HTTP_SEND_RESPONSE_FLAG_MORE_DATA on the final response.
 [*] : Fixed IOCP IOHandler (Windows): TsgcIndy_IO_Engine_IOCP_Base.DoStopThreads was calling WaitForMultipleObjects on an array of DWORD thread IDs (FThreadsId) instead of thread HANDLES.
 [*] : Fixed IOCP IOHandler (Windows): pending I/O operations on sockets are now cancelled on shutdown and on per-socket close.
 [*] : Fixed IOCP IOHandler (Windows): replaced the fragile Overlapped.Internal = STATUS_PENDING probe in DoFreePerIoData with an explicit Completed: Boolean flag on TsgcPerIoData.
 [*] : Fixed IOCP/EPOLL IOHandler worker pool: TsgcIndy_IO_WorkOpThread.Run issued sleep(1) on every iteration, including after a task was processed, capping each worker at ~1000 ops/s even when the queue had backlog.
 [*] : Fixed MCP Server: tool descriptions, prompt messages and resource contents containing non-ASCII characters broke MCP client connections because the JSON body was not ASCII-safe while the HTTP header declared charset=utf-8.
 [*] : Fixed HTTP API request body decoding: TsgcWSComponent_Server.DoHTTPRequestAPI was reading the inbound HTTP body via ReadStringFromStream without specifying an encoding, defaulting to ASCII. Any non-ASCII byte was substituted with '?' before reaching event handlers.
 [*] : Fixed MCP Server: tool, prompt, resource, root, template, completion-ref and completion-argument 'name' fields containing non-ASCII characters were emitted/read as raw UTF-16 code points rather than JSON \uXXXX escapes.
 [*] : Fixed HTTP/2 WebBrokerBridge: "Invalid pointer operation" on sgcFree(oResponse) in TsgcWSHTTPServer.OnHTTP2RequestEvent when DataSnap REST handled an HTTP/2 HEADERS-only frame.





## 2026.4.0: 2026 April

 [+] : Added Support for Rad Studio 13.1: the new platform WinARM64EC is supported.
 [+] : New TsgcWSFirewall component: full-featured firewall for WebSocket servers with IP blacklist/whitelist (CIDR support), brute force protection with auto-ban, SQL injection detection, XSS detection, rate limiting, and flood protection.
 [+] : New Demo for Server Firewall: shows the main features of the new Firewall and is located in the folder: "Demos\04.WebSocket_Other_Samples\13.Firewall".
 [+] : New Demo for HTTP/2 Large File Transfer: server + client demo for testing 1GB+ file downloads via HTTP/2, located in "Demos\20.HTTP_Protocol\13.HTTP2_LargeFile_Transfer".
 [+] : New HTTP/2 debug logging: frame send/receive, WINDOW_UPDATE increments, and streaming chunk reads are logged via LoggerPro when {$DEFINE SGC_DEBUG} is enabled in sgcVer.inc. 
 [+] : Improved MQTT Client: new property RcvMsg to get access to the latest MQTT message received from the server.
 [+] : New TsgcTCPClient component: full-featured TCP client based on the WebSocket client infrastructure, supporting TLS/SSL, proxy, watchdog and protocol integration. Protocols (MQTT, AMQP, STOMP, WAMP, etc.) can now use either TsgcTCPClient or TsgcWebSocketClient via their Client property. 
 [+] : New OAuth2 Client Token Revocation support (RFC 7009): Revoke() method with OnBeforeRevokeToken, OnAfterRevokeToken, and OnRevokeTokenError events.
 [+] : New OAuth2 Client Token Introspection support (RFC 7662): Introspect() method with OnBeforeIntrospectToken, OnAfterIntrospectToken, and OnIntrospectTokenError events.
 [+] : New OAuth2 Client Device Authorization Grant (RFC 8628): auth2DeviceCode grant type with automatic polling, OnDeviceCode and OnDeviceCodeExpired events.
 [+] : New OAuth2 Server Token Revocation endpoint (RFC 7009): /sgc/oauth2/revoke with OnOAuth2AfterRevokeToken event.
 [+] : New OAuth2 Server Token Introspection endpoint (RFC 7662): /sgc/oauth2/introspect with OnOAuth2AfterIntrospectToken event.
 [+] : New OAuth2 Server Device Authorization endpoint (RFC 8628): /sgc/oauth2/device and /sgc/oauth2/device/verify with OnOAuth2DeviceAuthorization and OnOAuth2DeviceCodeVerification events.
 [+] : New OAuth2 Server Resource Owner Password Credentials grant handling (password grant_type).
 [+] : New OAuth2 Server Device Code token exchange (urn:ietf:params:oauth:grant-type:device_code grant_type).
 [+] : New OAuth2 Client DPoP support (RFC 9449): sender-constrained tokens via DPoPOptions with ES256/RS256 signing, automatic DPoP proof JWT generation, JWK thumbprint calculation (RFC 7638), and DPoP-Nonce retry handling.
 [+] : New OAuth2 Client DPoP methods: GetDPoPProof() for resource requests, GetDPoPJWKThumbprint() for token binding verification.
 [+] : New OAuth2 Server DPoP support (RFC 9449): DPoP proof validation, JWK thumbprint token binding, token_type DPoP issuance, and OnOAuth2ValidateDPoP event.
 [+] : Improved Deflate extension: the speed has been improved specially for small messages. (Thanks to Michael for the fix).
 [+] : New TsgcWebView2 component: visual VCL wrapper for Microsoft Edge WebView2 with navigation, JavaScript (async/sync/init scripts), cookie management, download control, profile management, print, audio/mute, certificate handling, context menus, favicon, virtual host mapping, screenshot capture, and 20+ events. Supports Delphi 7 through Delphi 13.
 [+] : New Demo for WebView2 Browser: shows navigation, JavaScript execution, cookies, print, mute, clear data, virtual host mapping and event logging. Located in "Demos\50.Other\WebView2_Browser".
 [+] : New Gemini API: Google Gemini integration with Content Generation (with streaming), Vision, Structured JSON Output, Tool Use (function calling), Token Counting, Embeddings, and Model listing.
 [+] : New DeepSeek API: DeepSeek integration with Chat Completions (with streaming), Vision, Tool Use (function calling), and Model listing.
 [+] : New Ollama API: Ollama local LLM integration with Chat Completions (with streaming), Model Management (show, pull, delete, list tags), and Embeddings.
 [+] : New Grok API: xAI Grok integration with Chat Completions (with streaming), Vision, Tool Use (function calling), and Model listing.
 [+] : New Mistral API: Mistral AI integration with Chat Completions (with streaming), Vision, Structured JSON Output, Tool Use (function calling), Embeddings, and Model listing.

 [*] : Fixed HTTP/2 server-side streaming for large responses: Eliminates out-of-memory crashes when serving large files and reduces peak server memory.
 [*] : Fixed HTTP/2 client-side memory reallocation when receiving large responses: payload buffer now uses a capacity growth strategy with platform-specific caps (128 MB on Win32, 1 GB on Win64) instead of reallocating on every DATA frame.
 [*] : Fixed HTTP/2 SSL write deadlock on large file transfers: WINDOW_UPDATEs are now queued and flushed between read iterations instead of being written inline during frame processing, preventing both client and server from blocking simultaneously on SSL_write.
 [*] : Fixed HTTP/2 Integer overflow for files larger than 2 GB: changed FrameLength, Offset, WindowSize, PayLoadCapacity, ReadWindowSize, and flow control accumulators from Integer to Int64.
 [*] : Fixed HTTP/2 stream state: RST_STREAM frames received on idle streams (after stream cleanup) now gracefully transition to closed instead of raising a PROTOCOL_ERROR.
 [*] : Fixed HPACK encoder: GetBestMatchingIndex now correctly returns static table name-only matches, preventing compression errors on HTTP/2 connections.
 [*] : Fixed HPACK encoder: Huffman bit mask uses correct shift-left operation.
 [*] : Fixed HPACK decoder: byte count and available bytes calculations now correctly account for the buffer offset.
 [*] : Fixed SetBytesFromInteger: intermediate byte extractions now masked with $FF to prevent range check errors on values like WINDOW_UPDATE increments.
 [*] : Fixed typed pointer incompatibilities when compiling with the option active "Typed @ operator".
 [*] : Fixed JWT RSA signing: vLength parameter in DoSignRSA was declared as Integer instead of TIdNativeUInt, causing potential stack corruption on 64-bit platforms. (Thanks to Gabriel for the fix).
 [*] : Fixed Win64 pointer truncation in sgcHTTP_API_OpenAI: mciSendCommand calls used Cardinal() cast on pointers, replaced with NativeUInt().
 [*] : Fixed OAuth2 Server: SetOAuth2Options memory leak fixed.
 [*] : Fixed AWS Signature V4: fixed query string parameter sorting in canonical request. 
 [*] : Fixed Bitfinex access violation when unsubscribe from a channel.
 [*] : Fixed memory leaks in Indy Servers caused by thread-unsafe lazy initialization of FSpecifications and FConnections fields. Concurrent Indy worker threads could race on creation, orphaning instances. 

 [/] : The OnMQTTPublishEx event has changed the signature adding a new parameter aMessage of type TsgcWSMQTTMessage.




## 2026.3.0: 2026 March

 [+] : New MQTT OnMQTTPublishEx event: provides the published message payload as a TsgcWSMQTTPublishData object with Value (string), Bytes (TBytes) and Stream (TMemoryStream) properties.
 [+] : Indy Servers now support SChannel, so OpenSSL libraries are no longer needed on Windows for TLS.
 [+] : New OpenAI: Added Responses API, Fine-Tuning Jobs, Audio Speech, Batch and Uploads APIs, modernized Chat Completions, and new demo tabs for all features.
 [+] : New Anthropic Claude API: Added Messages (with streaming), Vision, Tool Use, Extended Thinking, Documents/PDF, Citations, Prompt Caching, Structured JSON Output, Web Search, MCP Server integration, Code Execution, Files, and Message Batches APIs, and new demo tabs for all features.
 [+] : New AMQP 0.9.1 Features: Basic.Nack, Exchange-to-Exchange bindings, Publisher Confirms, Connection.Blocked/Unblocked, OAuth/JWT token refresh, and incoming Basic.Ack handling.
 [+] : The Crypto API Demo has been split into multiple demos, one for each API provider.
 [+] : New Bitget REST & WebSocket API.
 [+] : New Gate.io REST & WebSocket API.
 [+] : New Deribit REST & WebSocket API.
 [+] : New Crypto.com REST & WebSocket API.
 [+] : New HTX REST API (Huobi rebrand).
 [+] : Updated Huobi WebSocket API URLs from huobi.pro to htx.com. 
 [+] : Updated Binance REST & WebSocket API.
 [+] : Updated Bitstamp REST API.
 [+] : Updated Huobi WebSocket API.
 [+] : Updated CEX Plus WebSocket API.
 [+] : Updated BitMEX REST & WebSocket API.
 [+] : Updated OKX WebSocket API.
 [+] : Updated Bybit REST & WebSocket API.
 [+] : Updated Kraken REST API.
 [+] : Updated Coinbase REST API.
 [+] : Updated 3Commas REST API.
 [+] : Updated KuCoin REST & WebSocket API.
 [+] : Updated MEXC REST & WebSocket API.
 [+] : Updated Discord API from version 6 to version 10.
 [+] : Updated component icons.

 [*] : Fixed Setup Error: Installing sgcWebSockets for Delphi 7 with sgcIndy raised an error about IdFIPS.pas.
 [*] : Fixed AMQP 0.9.1: Parameter ordering, field-table encoding, spec-incorrect data types, missing channel IDs, read-loop data loss, and a thread-safety race condition.
 [*] : Fixed AMQP 1.0: Serialization errors, missing frame fields, multiple memory leaks, connection state handling, heartbeat activation, and thread safety.
 [*] : Fixed some minor memory leaks.




## 2026.2.0: 2026 February

 [+] : Improved OpenAPI Parser: Now allows converting OpenAPI files to Pascal using the command line.
 [+] : Improved OpenAPI Parser: The executable is now compiled for Win32 and Win64. A new folder, "bin64", has been added for the 64-bit version.
 [+] : New OpenAPI Library: sgcOpenAPI.dll allows you to call the OpenAPI parser from a DLL.
 [+] : New OpenAPI API: When creating the Pascal interface file, you can now modify its content using a custom sgcOpenAPI_API.dll.
 [+] : New Demo for OpenAPI API: The folder "Demos\sgcOpenAPI_api" includes a Delphi demo of the sgcOpenAPI API.
 [+] : Improved E2EE Components: Added support for group messages using group sender keys.
 [+] : Updated E2EE Demo: Added new options such as creating groups, joining, leaving, deleting, and sending group messages.
 [+] : Improved OpenAI RealTime Client: The new method AppendInputAudioBuffer allows sending audio streams manually without using an Audio Recorder component.
 [+] : Added sgcWebSocket.module.js as an ES module version (thanks to Francesco for the file).

 [*] : Fixed Indy Server bug: Authentication was not working even though it was enabled.
 [*] : Fixed Indy Client bug: The ReadTimeOut property was not set properly when using TLS 1.3+ (thanks to Francesco for reporting it).
 [*] : Fixed some minor setup bugs.
 [*] : Fixed HTTP/2 Client demo: Now waits until the client has disconnected before processing a new request.





## 2026.1.0: 2026 January

 [+] : New Protocol E2EE (End-to-End Encryption) where messages are encrypted end-to-end and only the communicating clients can read them. Available only for All-Access subscribers.
 [+] : New Demo E2EE: in the folder "Demos\02.WebSocket_Protocols\12.E2EE" there is a demo showing how the Server/Client E2EE work.
 [+] : Added support for Lazarus 4.4
 [+] : Improved AMQP1 Client: added support for AMQP 1.0 over WebSockets.
 [+] : Improved AMQP1 Client: added support for CBS Authentication (SAS Tokens and JWT).
 [+] : Updated the AMQP1 Demo to show how to connect to Azure Service Bus using AMQP1 over WebSockets and using CBS Authentication.
 [+] : Improved Setup: now compiles and installs the sgcWebSockets package in Lazarus (before only extracts the files).

 [*] : Fixed Bug MCP: when compiling the unit sgcMCP_Classes.pas under Lazarus an error was raised.
 [*] : Fixed Bug Indy Server: access violation when running on Linux64.
 [*] : Fixed Bug SignalR: when using Cookie authentication, the websocket connection was not using the cookie value.
 [*] : Fixed Bug Setup: when installing sgcWebSockets with sgcIndy already installed under Delphi 7, the sgcIndy path was not found.
 [*] : Fixed Bug Lazarus: when compiling the package there was an error in the sgcProtoBuf unit name.
 [*] : Fixed Bug sgcSSL_WinSSPI: some definitions may cause an ambiguous error when compiling on cbuilder.





## 2025.10.0: 2025 November

 [+] : New Component TsgcWSAPIClient_MCP implements the MCP Cilent specification.
 [+] : New Demo MCP Client showing the main features of the MCP Client, can be found in the folder "Demos\15.AI\03.MCP\02.MCP_Client". 
 [+] : Improved MCP Server: now supports Streamable HTTP.
 [+] : Improved MCP Server: now supports Authentication using Custom Headers or API Key.
 [+] : New Client Component TsgcWSAPI_MEXC: Implements the WebSocket & HTTP API Spot API from MEXC (centralized cryptocurrency exchange).
 [+] : New Client Component TsgcWSAPI_MEXC_Futures: Implements the WebSocket & HTTP API Futures API from MEXC (centralized cryptocurrency exchange).
 [+] : Updated CryptoAPI demo showing the main features of the MEXC API. It's in the folder "05.Crypto\01.CryptoAPI".
 [+] : Improved Setup: now the uninstaller is digitally signed.
 [+] : Improved HTTP Server: new event OnHTTPUploadBeforeCreatePostStream which is fired before the stream is created.
 [+] : Improved HTTP Client: new property keep-alive to maintain the connection alive between requests.
 [+] : Improved Google Cloud Clients: new property TLSOptions to customize the secure connection options. Apply to Google Cloud FCM, Calendar and PubSub Clients.

 [*] : Fixed Bug MCP component: when returning a json-rpc error, the node error was not set properly.
 [*] : Fixed Bug MultipartFormData: when HTTPUploadFiles.RemoveBoundaries was true and the file size was zero, the file was created with the boundaries included. 
 [*] : Fixed Memory Leak in the STOMP ActiveMQ Client Component.
 [*] : Fixed Memory Leak in the STOMP RabbitMQ Client Component.
 [*] : Fixed Bug Server: when KeepAlive property was active, the built-in javascript libraries return an error 404.
 [*] : Fixed Bug Server: when Authentication was not enabled, if the client send a request with an Authorization header, by default the connection was closed.
 [*] : Fixed Bug ServerSentEvents: when sending multiple messages the headers were included in the message.
 [*] : Fixed Bug ServerSentEvents: the initial message was sent twice.







## 2025.9.0: 2025 October

 [+] : New Component TsgcWSAPIServer_MCP implements the MCP Server specification, currently supports: Tools, Prompts and Resources requests.
 [+] : New Demo MCP Server showing the main features of the MCP Server, can be found in the folder "Demos\15.AI\03.MCP\01.MCP_Server".
 [+] : Updated the Telegram libraries to the version 1.8.54. (Windows, Android, iOS, Linux64 and OSX).
 [+] : Updated sgcIndy to the latest version.
 [+] : Improved setup: added a remainder to configure the platform in the IDE if unavailable. (Thanks to Peter for the suggestion).
 [+] : Improved sgcIndy Setup: added the parameter "/debug" to get a warning message if there is any error while compiling the Embarcadero package.

 [*] : Fixed Bug Telegram: the android64 library requires to be built with a 16KB page size from November 2025.
 [*] : Fixed Bug sgcIndy: the cipherlist is now set before loading the certificates to allow to set for example the security level. (Thanks to Preben for the fix)
 [*] : Fixed Bug sgcIndy: Cannot assign a TIdSSLX509Checks to a TIdSSLOptions_Internal. 
 [*] : Fixed Bug sgcIDE Expert: the form was not displayed with the correct size.
 [*] : Fixed Bug OnHandshake event: UTF-8 characters were not encoded properly when adding new headers.
 [*] : Fixed Bug AMQP: the internal function sgcWriteAMQPFieldTable was passing all the values as a string.
 [*] : Fixed Bug TsgcOpenAIClass.DoReadDouble: when the decimal separator wasn't set to '.' the returned value was invalid. (Thanks to Pierre for the fix)
 [*] : Fixed Bug OpenAPI Parser: optional Boolean parameters can't send a False parameter in the querystring, now the boolean has been replaced by TsgcOpenAPIBoolean.
 [*] : Fixed Bug DataSnap HTTP/2 Server: OPTION requests where not processed and the connection was not closed.
 [*] : Fixed Bug Indy Server: if Authentication.Basic was enabled, the server didn't return the Basic Realm when the Authentication header was wrong.

 [/] : OpenAPI: Optional Boolean Parameters have been replace by the enum TsgcOpenAPIBoolean = (oapiBoolNull, oapiBoolFalse, oapiBoolTrue).




## 2025.8.0: 2025 September

 [+] : Added Support for Rad Studio 13 Florence.
 [+] : The WebAuthn Server Component passed the full FIDO Conformance Test using the Conformance Self-Validation Testing tool. 
 [+] : Improved Servers: Added a new Authorization protocol in the property Authentication.WebAuthn.
 [+] : Improved WebAuthn: new event "OnWebAuthnUnauthorized" which is called when a request is not authorized and will be disconnected here you can configure which endpoints require WebAuthn Authentication and which not.
 [+] : Improved sgcIndy Setup: the Embarcadero IP Abstraction units are now compiled with the sgcIndy version installed. 
 [+] : Improved sgcIndy Setup, Added support for CBuilder 64-bits IDE.
 [+] : Improved sgcIndy Setup: Added the Platform "Windows 64-bit Modern" for CBuilder.
 [+] : Improved IOCP Server when using TCP Connections. If in the event OnTCPConnection, the property Connection.Transport is set to trpTCP, the event OnConnect will be fired instead of waiting till receive the first message.

 [*] : Fixed Bug Setup, when installing the enterprise edition without the custom indy version returned the error E2003: Undeclared identifier: 'DoProcessHTTP'.
 [*] : Fixed Bug sgcIndy: when installing community edition and then the registered version, the original indy package was not restored when sgcIndy was uninstalled.
 [*] : Fixed Bug sgcIndy: the setup wasn't disabling the package msedge when setting compatibility mode to true.
 [*] : Fixed Bug sgcIndy: after uninstalling sgcIndy an rtl.bpl error was raised after closing the IDE.
 [*] : Fixed Bug sgcIndy: when multiple editions were installed a Runtime error maybe raised when opening the IDE. 
 [*] : Fixed Bug sgcIndy: when compiling IdSSLOpenSSLHeaders_static for iOS, error E2009: Incompatible types: "Calling conventions differ".

 [/] : Renamed CERT_NAME_BLOB to CERTIFICATE_NAME_BLOB in the unit sgcSSL_WinSSPI to avoid name conflict with other libraries.
 [/] : Renamed the property HeartBeat.HearBeatType to HeartBeat.HeartBeatType.





## 2025.7.0: 2025 August

 [+] : Improved WebAuthn: added support for PS256, PS384 and PS512 algorithms.
 [+] : Improved WebAuthn: new property WebAuthnOptions.MDS to configure the Fido Metadata Service.
 [+] : Improved HTTP.SYS: added support for the WebAuthn protocol.
 [+] : Updated the OpenSSL libraries to the version 3.5.1
 [+] : Improved STOMP Protocol: added a new event OnSTOMPPing to handle the pings sent/received.
 [+] : Improved Clients using OpenSSL: new property TLSOptions.OpenSSL_Options.X509Checks to enable validate HostName and IPAddress in X509 Certificates.
 [+] : Improved sgcIndy: new property TIdSSLIOHandlerSocketOpenSSL.SSLOptions.X509Checks to enable validate HostName and IPAddress in X509 Certificates.

 [*] : Fixed Bug WhatsApp: when sending an url or path, the message was not decoded properly.
 [*] : Fixed Bug sgcVer.inc: rearrange some compiler directives to avoid incompatiblities between editions.
 [*] : Fixed Memory Leak WebSocket WinHTTP Client.
 [*] : Fixed Memory Leak Google Calendar Client.
 [*] : Fixed Memory Leak UDP Server and Client.
 [*] : Fixed Memory Leak ByBit Client.
 [*] : Fixed Memory Leak HTTP.SYS Server.
 [*] : Fixed Memory Leak when using the SGC_HTTPAPI_STATIC compiler directive.
 [*] : Fixed Memory Leak MQTT Client.
 [*] : Fixed Memory Leak WebAuthn Server Component.
 [*] : Fixed Bug setup, when installing for CBuilder 12 the setup failed to install the components for the IDE 64bits.
 [*] : Fixed some minor bugs.




## 2025.6.0: 2025 June

 [+] : Improved OpenAI Assistant: new event OnFunctionCall which allows to interface OpenAI models with your code, database, applications...
 [+] : Updated the OpenAI Assistant Demo with a new Assistant "Delphi Weather Bot" showing how it works.
 [+] : Improved Whatsapp API: updated api to v20.
 [+] : Improved Whatsapp API: new method SendMessageReaction.
 [+] : Improved Whatsapp API: the SendMessage methods now include a new optional parameter called options where you can reply to a message passing the message-id.
 [+] : Improved Telegram API: added more than 100 new methods to the api.
 [+] : Improved Google PubSub Client: updated to the latest version the methods for projects subscriptions and topics.
 [+] : Improved RSA unit: the function sgcRSA_GetPRSAFromCOSE only works for openssl 1.1+.
 [+] : Improved WebAuthn: added support for the algorithm EDDSA.
 [+] : Improved WebAuthn: new Event OnWebAuthnRegistrationValidateCertificate, allows to verify the certificate with your own methods or assign a root certificate if not provided.
 [+] : Improved WebAuthn: new Event OnWebAuthnMetadata, allows to provide a custom metadata if the authenticator is not found in the Fido MDS file.
 [+] : Improved WebAuthn: new property WebAuthnOptions.DefaultOptions to provide the default values of the Registration and Authentication Options Request.
 [+] : Improved WebAuthn: included more validations for the certificate fields.
 [+] : Improved WebAuthn: now validates the type of the request json fields.
 [+] : Improved OpenAPI Parser: added support for OneOf elements.
 [+] : Improved sgcIndy: new function sgcIdSSLOpenSSL.GetOpenSSLErrors to obtain the list of the latest errors.
 [+] : Improved setup: now supports Rad Studio 64bits for sgcWebSockets Basic editions.
 [*] : Improved SignalRCore: added the SignalRCore.SkipNegotiation property to skip connection negotiation and establish a WebSocket connection directly.


 [*] : Fixed Bug CBuilder: calling the method SendMessage on some components returned an error.
 [*] : Fixed Bug SignalR: the initial http request was creating a log file by default.
 [*] : Fixed Bug using the method RegisterProtocol(aProtocol: string) if this was called before assigning the events, the events were not called.
 [*] : Fixed Bug internal method was calling OnMessage event instead of OnError.
 [*] : Fixed Bug sgcIndy: function RSA_set0_key, only is required for openssl 1.1+.
 [*] : Fixed Bug sgcIndy: decoding UTC DataTime.
 [*] : Fixed Bug sgcIndy: if EVP_PKEY_base_id function is not available use the EVP_PKEY_is_a function instead.
 [*] : Fixed Bug Binance: the websocket messages were not processed. (Thanks to Alex for the fix).
 [*] : Fixed Bug Indy Server: if Authentication was enabled, if the HTTP Request hasn't any authentication, the connection was accepted although Authentication.AllowNonAuth was set to false.
 [*] : Fixed Bug JWT: some internal openssl objects were not properly destroyed after signing or validating.
 [*] : Fixed Bug JWT: error evaluating if the algorithms TIdHashSHA384 or TIdHashSHA512 were available.
 [*] : Fixed Bug AI Components: removed some memory leaks while destroying the internal objects.
 [*] : Fixed Bug TsgcHTTP1Client: when calling an Async method, the default request was not assigned internally.




## 2025.5.0: 2025 May

 [+] : Improved WebAuthn Server: new events to handle better the Options request/response for the Registration and Authentication flows. 
       - OnWebAuthnRegistrationOptionsRequest: allows to cancel an undesired registration request.
       - OnWebAuthnRegistrationOptionsResponse: allows to customize the registration options response.
       - OnWebAuthnAuthenticationOptionsRequest: the parameter CredentialRecord has been changed to a list of CredentialRecords.
       - OnWebAuthnAuthenticationOptionsResponse: allows to customize the authentication options response.
 [+] : Improved the WebAuthn demo to show how to store multiple credential records.
 [+] : New Component TsgcWSAPI_OpenAI, implements OpenAI Realtime API Beta using the websocket protocol as transport.
 [+] : New Demo showing the main features of the TsgcWSAPI_OpenAI client component. It's located in the folder "Demos\15.AI\01.QuickStart\06.RealTime".
 [+] : New Component TsgcAudioRecorderWave, allowing to record microphone audio as PCM16 and store into a wave file.
 [+] : Improved Setup: added a new About button when the setup has finished with the credits.	   
 [+] : Improved TsgcHTTPRequest Class: added the property Headers which contains all the HTTP Headers of the request.

 [*] : Fixed in Server APIs: when http/2 was enabled, the response was empty.
 [*] : Fixed in Server APIs: when using more than one Server API only the last assigned API was working.
 [*] : Fixed Bug MQTT: When reading the MQTT 5 properties, if the size of the packet was 2 bytes or more, the message was not parsed successfully.
 [*] : Fixed Bug MQTT: When reading the Remaining Length of the packet, if was greater than 128, the message was not parsed successfully.
 [*] : Fixed Bug Setup, the third-party libraries were not extracted in the correct folder.

 [/] : Deleted the BlockChain API Component.
 [/] : The event OnWebAuthnAuthenticationRequest has been renamed to OnWebAuthnAuthenticationOptionsRequest.






## 2025.4.0: 2025 April

 [+] : New WebAuthn Server Component: Implements the WebAuthn Server Specification, a web standard for secure, passwordless authentication. Currently in BETA.
 [+] : New WebAuthn Demo: Demonstrates how to register and authenticate using the TsgcWSAPIServer_WebAuthn component. Available in the folder "Demos\20.HTTP_Protocol\12.WebAuthn".
 [+] : WebAuthn Attestation Formats Supported: None, Packed, TPM, AndroidKey, Apple, and FidoU2F.
 [+] : WebAuthn Algorithms Supported: ES256 and RS256.
 [+] : Improved the SGC Protocol Demo "Demos\02.WebSocket_Protocols\01.SGC_Generic_PubSub_Protocol" now includes SSL support and allows configuration of the QoSLevel on both server and client components.

 [*] : Fixed bug in OAuth2 Client: When changing the local server port, the old port was not removed from the bindings list.
 [*] : Fixed bug in WebBroker HTTP/2 Server: The DoBeforeOnCommand function was not properly defined.
 [*] : Fixed bug in AMQP1 Client: When reading a timestamp value, the decoded result was incorrect in some cases.
 [*] : Fixed bug in AMQP1 Client: Reading an empty map resulted in an integer overflow exception.
 [*] : Fixed bug in AMQP1 Client: Binary data was not decoded properly.
 [*] : Fixed bug in AMQP1 Client: When reading a UUID, the internal offset value was not updated correctly.
 [*] : Fixed bug in OpenAI Azure Client: The endpoint used for transcription requests was incorrect.
 [*] : Fixed bug in OpenAI Demo: Located in Demos\15.AI\01.QuickStart\04.ChatGPT. When sending the context of previous requests, failures could occur due to improperly encoded JSON strings.
 [*] : Fixed bug in MultipartFormData: When extracting files, the internal stream was not using UTF-8 encoding.
 [*] : Fixed bug in Setup: When using the /extract command, if the Delphi version was not installed, the extraction process failed.
 [*] : Fixed bug in MQTT Client: memory leak if the component was destroyed before the event OnDisconnect was called.






## 2025.3.0: 2025 March

 [+] : Added Support for Rad Studio 12.3
 [+] : Improved Setup, a new option "Build Rad Studio IDE Win64" allows to install the package for the 64-bit IDE, by default is disabled.
 [+] : Improved TsgcWebSocketClient, when using SChannel there is a new event "OnSChannelVerifyPeer" to validate manually the certificate.
 [+] : Improved HTTPClient, when using SChannel there is a new event "OnSChannelVerifyPeer" to validate manually the certificate. 
 [+] : Improved TCPClient, when using SChannel there is a new event "OnSChannelVerifyPeer" to validate manually the certificate. 
 [+] : Improved OpenAPI Google Demos, when using service account to authenticate if the subject and scope are not defined, a default value is set.
 [+] : Improved TsgcWebSocketClient_WinHTTP, the OnHandshake event is now called before connecting, allowing customization of the WebSocket HTTP headers.
 [+] : Improved HTTP.SYS Server, the reason response code table has been updated to include all possible values.
 [+] : Improved sgcIndy, added two functions: IdOpenSSLSetLoadFuncsCallback and IdOpenSSLSetUnLoadFuncsCallback to load additional openssl functions using the dll already loaded.
 [+] : Improved sgcIndy, new demo LoadCustomFunctions which shows how to use the new callback for loading additional openssl functions.
 [+] : Improved TsgcHTTP1Client, new methods for async requests: GetAsync, PostAsync, PutAsync... the response is received asynchronously in the event OnAsyncResult of the component.

 [*] : Fixed Bug WebPush was not working whe compiling for Win64.
 [*] : Fixed Bug sgcIdSSLOpenSSLHeaders, the method X509_STORE_CTX_free was not properly defined.
 [*] : Fixed Bug sgcIdSSLOpenSSLHeader, the method ECDH_compute_key was not properly defined.
 [*] : Fixed Bug CBuilder error "reference to HRESULT is ambiguous". 
 [*] : Fixed Bug CBuilder error "expected unqualified-id" in the SChannel units.
 [*] : Fixed Bug HTTP.SYS Server, all HTTP responses were sent with a fixed response code 200.
 [*] : Fixed Bug HTTP/2 Demo, the server was only accepting tls1_3 while the client was using tls1_2.




## 2025.2.0: 2025 February

 [+] : Improved Socket.IO Client, new property HandShakeAuthToken to set the authentication token when required.
 [+] : Improved Socket.IO sample, the previous online server has been closed and now has been replaced by a new one.
 [+] : Improved Setup, now if detects the IDE is running aborts the installation until it's closed.
 [+] : Improved HTTP.SYS Server to handle Partial Requests. Added the following properties:
       - THttpServerRequest: Range.
	   - THttpServerResponse: AcceptRanges, ContentRangeStart, ContentRangeEnd and ContentRangeInstanceLength.
 [+] : Improved TsgcWebSocketHTTPServer, new event OnBeforeCommand which allows to customize the response, authorize or not a request... before is done internally.

 [*] : Fixed Bug MQTT Client when using mqtt5 the payload had some invalid characters.
 [*] : Fixed Bug MQTT Client when the connection is over TCP a message received in multiple packets was not decoded properly.
 [*] : Fixed Bug TLS and Android, when using ALPN, the accepted value returned was not properly decoded.
 [*] : Fixed Bug Pusher Client, error processing subscription event without data.
 [*] : Fixed Bug Telegram Client reading the Sender User Id in a group. (Thanks to Michael for the fix).
 [*] : Fixed Bug DataSnap+HTTP.SYS Server the value of the funciton TsgcWebRequestHTTPAPI.GetHeaderValue was returning always empty string.
 [*] : Fixed Bug AMQP1_Client reading an internal TThreadList.
 [*] : Fixed Bug HTTP2 Server, Authentication Basic was not working although it was enabled.






## 2025.1.0: 2025 January

 [+] : Improved OpenAPI Parser, added support for multipart/form-data requests.
 [+] : Improved OpenAI Assistant Demo, now can load the existing assistants created using other tools like openAI Playground.
 [+] : Improved OpenAI Assistant, now supports Streaming the responses using Server-Sent events streams.
 [+] : Improved OpenAI Assistant Demo, there is a new checkbox called Streaming to indicate if the response is using streaming or not.
 [+] : Improved TsgcHTTP1Client, added the following events: OnSSLGetHandler and OnSSLAfterCreateHandler.
 [+] : Improved OpenAPI Client, added the following events: OnSSLVerifyPeer, OnSSLGetHandler and OnSSLAfterCreateHandler.
 [+] : Improved Coinbase Client, updated to support the Advanced Trade WebSocket & REST API.
 [+] : Improved Crypto Demo Sample, to show the main features onf the Coinbase Client.
 [+] : Improved the performance of the WebSocket Extension PerMessage-Deflate. (Thanks to Michael for the patch).

 [*] : Fixed Bug MQTT Client in some cases the MQTT ACK it may not be sent.
 [*] : Fixed Bug TsgcWebSocketClient when using Connect, if the ConnectTimeout was greater than zero, it may appear a conflict.
 [*] : Fixed Bug OpenAPI Parser when the content of the body is "application/x-www-form-urlencoded" it was sending as json by default.
 [*] : Fixed Bug OpenAPI Parser when generating the content as "application/x-www-form-urlencoded" for Dynamic Arrays.
 [*] : Fixed Bug OpenAPI Parser reading class properties where the name contains characters like "[]".
 [*] : Fixed Bug TsgcWSHTTP2WebBrokerBridgeServer component, when using the default content-type, the charset was removed automatically when setting the content-type.
 [*] : Fixed Bug sgcWebSockets Packages from XE5 to D12 the ObjOutput and HppOutput was set to the directory ..\libDXE4 (Thanks to Robert for letting me know).
 [*] : Fixed Bug HTTP/2 Client connecting using openssl 3.0 and tls 1.3.
 [*] : Fixed Bug OpenSSL when setting Version TLS 1.3 and VersionMin TLS 1.2, only TLS 1.2 was available.





## 2024.10.0: 2024 November

 [+] : Improved OpenAI Assistant, now allows to upload files and ask questions about the content of these files.
 [+] : Improved OpenAI Assistant Demo, a new option has been added to upload files. The demo shows how to upload the sgcWebSockets.pdf manual and ask questions about it.
 [+] : Improved sgcIndy Setup, new Option "Avoid Storing New Properties", if set to true, the new properties like APIVersion, LegacyProvider... won't be stored in the dfm files.
 [+] : New property OpenSSL_Options.VersionMin to set which is the minimum version accepted.
 [+] : Added support for Intraweb XVI.
 [+] : Improved Amazon AWS S3 SDK, new method GetObjectAsStream to download the object as a binary stream.

 [*] : Fixed Bug sgcWebSockets setup, when selecting Lazarus install some files where not exported.
 [*] : Fixed Bug OpenAPI Parser when the result is a number.
 [*] : Fixed Bug OpenAPI Client encoding the body as utf-8.
 [*] : Fixed Bug memory leak when receiving fragmented messages, the internal queue object was not destroyed (Thanks to Jasja for letting me know).
 [*] : Fixed Bug sgcIndy setting the minimum accepted tls protocol.
 [*] : Fixed Bug HTTP/2 client when using the HTTP Proxy the SNI host was not set properly and the connection was closed.
 [*] : Fixed Bug OpenAI Client parsing UTF-8 characters.
 [*] : Fixed Bug MQTT Client memory leak when destroying the TsgcWSMQTTUNSUBACK class (Thanks to Robin for letting me know).
 [*] : Fixed Bug WebSocket client would enter a loop if it encountered a 10054 error while connecting.
 [*] : Fixed Bug AMQP1 Client the Hostname was not set properly.
 [*] : Fixed Bug HTTP.SYS Server decoding WebSocket HTTP Headers when the connection comes from a reverse proxy. (Thanks to Corbinian for letting me know).

 [/] : When selecting the openSSL Version tls1_3, now by default only the tls1_3 version will be accepted (before 2024.10.0 release, the tls1_2 was also accepted). 
       There is a new property to set the minimum tls version accepted, OpenSSL_Options.VersionMin.






## 2024.9.0: 2024 October

 [+] : New Component TsgcHTTPGoogleCloud_FCM_Client, Firebase Cloud Messaging (FCM) is a cross-platform messaging solution that lets you reliably send messages at no cost.
 [+] : New Demo "20.HTTP_Protocol\03.Google\03.Google_FCM" which shows how connect to send messages using the Firebase Cloud Messaging Client.
 [+] : Improved OpenAPI Parser, the parser options are included in the output file as comments.
 [+] : Improved OpenAPI Parser, if the openapi file is splitted in multiple schemas the parser can resolve those external schemas and bundle into a single specification file.
 [+] : Improved OpenAPI Parser setup, now supports offline installation.
 [+] : Improved OpenAPI Client, new event OnBeforeRequest which allows to customize the HTTP Request sent.  
 [+] : Improved OpenAPI Client, new property ProxyOptions to configure HTTP Requests through proxies.
 [+] : Impoved TsgcWebSocketClient, new property LogOptions.Raw, if enabled it will save the messages (send/received) in hex format. 

 [*] : Fixed Bug OpenAPI Parser, when the parameter contained an external reference, the parameter was not found when encoding the url.
 [*] : Fixed Bug Indy Server when assigning a OpenSSL IOHandler that inherits from TIdServerIOHandlerSSLBase, the SSLOptions property was not found. (Thanks to Robert for letting me know).
 [*] : Fixed Bug Indy function TIdServerInterceptLogFileConnection.GetConnectionID when connection is not assigned.
 [*] : Fixed Bug sgcIndy when getting the Certificate Signature and openSSL was greater than 1.1.1. 
 [*] : Fixed Bug sgcIndy when using openSSL API 3.0.0 (libraries < 3.2) and trying to load the private key with a password.
 [*] : Fixed Bug AMQP1 Client the LocalMaxFrameSize value was the same than the RemoteMaxFrameSize.
 [*] : Fixed Bug AMQP1 Client when receiving messages greater than the window size the message was not stored properly.




## 2024.8.0: 2024 September

 [+] : Improved OAuth2 Server component, new event OnOAuth2ResponseError which allows to customize the HTTP response error.
 [+] : Improved JWT Server component, new event OnJWTResponseError which allows to customize the HTTP response error.
 [+] : Improved SignalR Client Component, added cookie authentication.
 [+] : Improved OpenSSL support. New property SSL_Options.Legacy to enable legacy provider for OpenSSL 3.+ version.
 [+] : Improved sgcIndy OpenSSL, new property LegacyProvider to load the legacy provider for backward compatibility.
 [+] : Improved sgcIndy OpenSSL, new method IdOpenSSLSetOSSLPath to set the path of the OSSL provider.
 [+] : Improved OpenAPI Parser handling classes with multiple inheritance.

 [*] : Fixed Bug sgcIDE Expert, the browser wasn't loaded automatically from the registry.
 [*] : Fixed Bug sgcIndy ALPN protocol on Server Components when running in Android.
 [*] : Fixed Bug setup when installing in a drive different from "C:\", file not found. 
 [*] : Fixed Bug Setup the package version was not showed. 
 [*] : Fixed Bug TsgcHTTPAWS_SQS_Client "SignatureDoesNotMatch error".
 [*] : Fixed Bug Internal Compiler Directive replaced {IFDEF WINDOWS} by {IFDEF MSWINDOWS}.
 [*] : Fixed Bug OpenAPI Client when a parameter in the path contained "/" character. 
 [*] : Fixed Bug OpenAPI Amazon S3 when uploading files using PutObject method. Added new method PutObjectAsStream to pass a stream as a parameter instead of a string.
 [*] : Fixed Bug OpenAPI Parser when the function returned a boolean, the internal function was defined as returning a string. 
 [*] : Fixed Bug OpenAPI Parser when the function didn't return any value.
 [*] : Fixed Bug OpenAPI Parser when implementing an Array Class of strings, there was an error in the DoRead method.
 [*] : Fixed Bug OpenAPI Parser in some cases the Array Class was not implemented properly.
 [*] : Fixed Bug Indy Server, when the property Specifications.RFC6455 was disabled, the TCP Connections where not accepted.
 [*] : Fixed Memory Leak using SChannel as IOHandler. (Thanks to Kenza for letting me know).
 [*] : Fixed Memory Leaks on Indy Server Component.





## 2024.7.0: 2024 August

 [+] : Improved OAuth2 Client, new grant type: auth2ResourceOwnerPassword which supports the Resource Owner Password Flow.
 [+] : Improved OpenAPI Parser, when using the Endpoint to take the method name, now adds the type of the method request (UsingGET, UsingPOST...) at the end of the name.
 [+] : Improved OpenAPI Client, added the property Count to the TsgcOpenAPIArray Class.
 [+] : Improved SChannel IOHandler, new property "UseLegacyCredentials" to force the use of the SCHANNEL_CRED.
 [+] : Improved Presence Protocol, when receiving a new Invitation, the client can set an error code and error text.
 [+] : Improved Presence Protocol, the client who sends the invitation now can know if the invitation has been accepted or not using the event OnChannelInvitationResponse.
 [+] : Improved MQTT Client on Delphi 7 and 2007, improved the speed reading big messages.
 [+] : Improved OpenSSL, the openSSL libraries for openSSL 3.3 have been compiled and are now available.
 [+] : Improved TsgcSocketConnection class, new property CreatedAt which stores the datetime when the connection is created.

 [*] : Fixed Bug OpenAI Assistant Demo, if the assistant was not created, an access violation was raised when sending a message (Thanks to Ad for letting me know).
 [*] : Fixed Bug OpenAPI Parser handling Boolean and Integer responses.
 [*] : Fixed Bug setup, if win32 was not selected, the design-time package was not compiled.
 [*] : Fixed Bug OpenAI Client, when calling the transcription method, an error was returned.
 [*] : Fixed Bug sgcIndy in the method X509_get_version when using openSSL 1.1.1 or 3.0.0.
 [*] : Fixed Bug sgcIndy "Error getting SSL method." 
 [*] : Fixed Bug SChannel, Range Check Error may be raised in the method TSSLInfo.Read.
 [*] : Fixed Bug SChannel, if the connection wasn't closed gracefully, the event OnDisconnect was not called.
 [*] : Fixed Bug HeartBeat, when the type was hbtOnlyIfNoMsgRcvInterval, the event OnBeforeHeartBeat was called even if the ping was not sent.
 [*] : Fixed Bug WebBrokerBridge for HTTP/2 and HTTPAPI, when the request was not found, the server didn't return a 404 error. (Thanks to Francesco for letting me know).
 [*] : Fixed Bug Compiling sgcWebSockets package with Lazarus on MacOS.
 [*] : Fixed some warnings while compiling.

 [/] : The event TsgcWSPClient_Presence.OnChannelInvitation has 2 new parameters aErrorCode and aErrorText. 



## 2024.6.0: 2024 June

 [+] : Improved OpenAI API, added support for Assistants (currently in Beta state).
 [+] : Improved OpenAI API, new demo showing how the new Assistants API work, it's located in the folder "Demos\15.AI\02.Applications\05.Assistant".
 [+] : Improved Setup, the parameters /username and /password have been added to set the user/password of the subscription.
 [+] : Improved OpenAPI Parser, the method name now can be taken from the Endpoint.
 [+] : Improved OpenAPI Parser, now can handle multiple responses when the successful response is not a class.
 [+] : Improved OpenAPI Parser handling Object Arrays.
 [+] : Improved WebPush Subscription object, new property RawText which contains the JSON string with subscription/unsubscription request.
 [+] : Improved TsgcHTTP1Client, new event OnSSLVerifyPeer to validate the SSL Certificates.
 [+] : Improved sgcIndy, added the latests X509 SSL Errors.

 [*] : Fixed Bug WriteAndWaitData method didn't exit if the connection was already disconnected and it was waiting till the end of the timeout.
 [*] : Fixed Bug AzureIoT Client, json encode error while sending the completion file upload in some cases.
 [*] : Fixed Bug GoogleCalendar Client, when creating a new event and the timeseparator was not ':', an error was returned.
 [*] : Fixed Bug AWS IoT client, the signatureV4 was not properly calculated when the local date was different from the UTC date.
 [*] : Fixed Bug sgcIndy when reading the properties notBefore and notAfter from the TIdX509 class.
 [*] : Fixed Bug Indy IOCP Server, when using plain TCP connection, the event OnTCPConnect was not called until some data was received.
 [*] : Fixed Bug TsgcHTTP1Client, the VerifyDepth was not set properly.
 [*] : Fixed Bug OpenAPI Client when using OAuth2 client component after calling a OpenAPI request.
 [*] : Fixed Bug OpenAPI Parser, error converting yaml file to json.
 [*] : Fixed Bug OpenAPI Microsoft, the OAuth2 url was not built properly in some cases. 
 [*] : Fixed Bug OpenAPI Amazon, when passing a TStream instead of a String as a body, there was an error calculating the signature.
 [*] : Fixed Bug using OpenSSL 3.0.0 on iOS.





## 2024.5.0: 2024 May

 [+] : Improved Binance API Client, new place order functions: PlaceMarketQuoteOrder, PlaceStopTrailingOrder, PlaceTakeProfitOrder, PlaceTakeProfitTrailingOrder and PlaceLimitMakerOrder.
 [+] : Improved Binance API Client, new method: GetPriceTickers to request multiple symbol prices in a single request.
 [+] : Improved Binance API REST Client, new property REST_API.BinanceOptions.RecvWindow, specify the number of milliseconds where the request must be processed or be rejected by the server (defaults to 5000).
 [+] : Improved OAuth2 Server, new property OAuth2Options.PKCE (Proof Key for Code Exchange) which is an extension of the OAuth 2.0 protocol that helps prevent code interception attacks.
 [+] : Improved OAuth2 Client, new value "oauth2CodePKCE" in the property OAuth2Options.GrantType, which enables PKCE on client side. This option is usually used in native and mobile applications.
 [+] : Improved OAuth2 Client, when using "oauth2CodePKCE", set the LocalServerOptions.Port = 0 to use a random port when starting the local server. 
 [+] : Improved OAuth2 Client Demo, the Dropbox OAuth2 Login now supports refresh tokens.
 [+] : Improved OAuth2 Client Demo, when using D11+ and the check TWebBrowser is checked, the demo uses the TEdgeBrowser instead of the TWebBrowser.
 [+] : Improved OpenAPI Client, 2 new events: OnUpload and OnDownload. These events allow to know the progress state of the current Upload or Download.
 [+] : Improved HeartBeat, new property HeartBeatType with 2 values: hbtAlways (works as before, the default) and hbtOnlyIfNoMsgRcvInterval (sends a ping only if no message has been received in the latest x seconds defined in the interval).
 [+] : Improved WebSocket Components, new Method WriteAndWaitData in TsgcWSConnection, sends a binary message and waits the response from the other peer.

 [*] : Fixed Bug Amazon AWS SDK Dynamodb, HTTP 404 not found.
 [*] : Fixed Bug Indy IOCP when trying to send a message and the connection was already closed.
 [*] : Fixed Bug Indy IOCP a potential deadlock while using the broadcast method.
 [*] : Fixed Bug Indy IOCP, socket error 10035 was not handled.





## 2024.4.0: 2024 April

 [+] : Improved Binance API Client, the convert endpoints have been added to the REST_API class.
 [+] : Added the property Options.Software to customize the Server HTTP Header value.
 [+] : New Demo showing how to use OpenAI to convert code from different languages, the demo is located in the folder "15.AI\02.Applications\04.CodeConverter".
 [+] : Improved TsgcOpenAIChatBot, new property HttpOptions.ReadTimeout to abort request if exceeds the timeout.
 [+] : Improved TsgcOpenAIChatBot, the methods ChatAsUser and ChatAsSystem have a new parameter to pass the previous history messages (Thanks to Andrea for the improvement). 
 [+] : Improved TsgcHTTPGoogleCloud_Calendar_Client, new method Clear, to switch between accounts.
 [+] : Improved HTTP.SYS Server, the ResponseInfo.ContentStream now can handle streams different from TStringStream (Thanks to Corbinian for the improvement).
 [+] : Improved OpenAPI Client, now supports sending a stream when calling POST or PUT requests.
 [+] : Improved OpenAPI Google SDK, there is a new demo showing how to upload/download a file to google drive, it's in the folder "Demos/01.google_drive". 
 [+] : Improved Amazon AWS IoT client, the Device MQTT Provisioning API methods have been implemented: CreateCertificateFromCsr, CreateKeysAndCertificate and RegisterThing.
 [+] : Improved Amazon AWS IoT Demo, the provisioning API methods now can be tested using the demo (Demos\10.IoT_Clients).
 [+] : Improved OAuth2 Client Demo, the Dropbox OAuth2 Login has been added (Demos\20.HTTP_Protocol\02.OAuth2_Authentication).

 [*] : Fixed Bug SignalRCore Client when decoding the MessagePack message.
 [*] : Fixed Bug TsgcHTTPOpenAIAzure_Options class, the properties were not published.
 [*] : Fixed Bug HTTP/2 Client when closing connection, a thread exception may be raised.
 [*] : Fixed Bug HTTP/2 Client, CustomHeaders property was using NameSeparator "=" instead of ":".
 [*] : Fixed Bug HTTP/2 decoding the StreamIdentifier.
 [*] : Fixed Bug UDP Client when reading the handshake. 
 [*] : Fixed Bug TsgcOpenAIChatBot, access violation while destroying component in the middle of a request (Thanks to Andrea for the fix).
 [*] : Fixed Bug MQTT Client, when receiving disconnect message (mqtt5 only), the OnMQTTDisconnect event was called twice.
 [*] : Fixed Bug Compiling for Lazarus in Linux environment, sgcWebSocket.dcr not found.
 [*] : Fixed Bug casting some internal variables with the wrong type.
 [*] : Fixed Bug Indy Server, the function to obtain the websocket sub-protocols supported hasn't a default value.

 [/] : Intraweb package that comes with old Delphi versions have been removed. Only Intraweb 15 is currently supported.





## 2024.3.0: 2024 March

 [+] : Updated the OpenSSL 1.1.1 libraries to the version 1.1.1w. This is the latest release for the Api 1.1.1.
 [+] : Updated the OpenSSL 3.0.0 libraries to the version 3.0.13.
 [+] : Updated the OpenSSL 3.1.0 libraries to the version 3.1.5. (These are currently the recommended openSSL libraries).
 [+] : Updated the OpenSSL 3.2.0 libraries to the version 3.2.1.
 [+] : Updated the Telegram libraries to the version 1.8.25. (Windows, Android, iOS, Linux64 and OSX).
 [+] : Improved the SignalRCore API Client, the protocol MessagePack is supported using an external library parser.
 [+] : Improved TsgcWebSocketLoadBalancerServer with the following new features:
 [+] :    - Support for the HTTP Protocol.
 [+] :    - New Events: OnLoadBalancerHTTPRequest and OnLoadBalancerHTTPResponse to fine-tune the HTTP requests.
 [+] : Improved the setup for trials and basic versions, now the Rad Studio Community Edition register automatically the pre-compiled packages.
 [+] : Improved the setup: there is a new option to enable Debug Mode, which stores in a text file the internal debug messages. Only use for Debug not for production.
 [+] : Improved the Telegram API Client, new method "EditTextMessage": Edits the text of a message.
 [+] : Improved Indy Server, new event "OnSSLVerifyPeer" to verify the client certificate is correct.

 [*] : Fixed Bug IOCP Indy Server, if there was an error while waiting for more data, the connection was not disconnected.
 [*] : Fixed Bug IOCP Indy Server, if the HeartBeat Timeout was exceeded, the connection was not disconnected.
 [*] : Fixed Bug IOCP Indy Server, if the message received was greater than the internal buffer, the connection was closed.
 [*] : Fixed Bug WebBrokerBridge indy file, it was using the indy unit instead of the custom indy.
 [*] : Fixed Bug WebBrokerBridge when compiling Rad Studio Versions older than 10.1.
 [*] : Fixed Bug sgcIndy Library, the event OnVerifyPeer was not called on Server components.
 [*] : Fixed Bug sgcIndy Library, when OnStatus events are handled, a potential access violation can be raised.
 [*] : Fixed Bug Disconnect exceptions were raised when writing binary data, but the RaiseDisconnectExceptions property was disabled.





## 2024.2.0: 2024 February

 [+] : New Component TsgcWSPClient_AMQP1, implements AMQP 1.0.0 protocol.
 [+] :    - Authentication: anonymous or SASLPlain
 [+] :    - Plain TCP / TLS.
 [+] :    - Create / Close Sessions.
 [+] :    - Create / Close Sender Links. 3 Send modes: settled, unsettled or mixed.
 [+] :    - Create / Close Receiver Links. 2 Read modes: automatic or manual.
 [+] :    - Await methods: CreateSession, CloseSession, CreateSenderLink, CreateReceiverLink, CloseLink, Close and SendMessage.
 [+] :    - Send Messages.
 [+] :    - Implemented Delivery States when receiving a message.
 [+] :    - HeartBeat.
 [+] :    - Idle TimeOut of connection.
 [+] :    - Connection & Session States.
 [+] :    - Close Connection method.
 [+] : New Demo AMQP1 which shows how works AMQP1 client, it's located in "02.WebSocket_Protocols\11.AMQP1_Client" folder.
 [+] : Improved Binance API, added 1 second interval to KLine intervals.
 [+] : Improved openSSL error message, now if there is any error loading the openSSL library, the API version is shown.
 [+] : Improved TsgcWebSocketHttpServer, new property HttpOptions.PoolOfThreads, allows to handle the HTTP Requests in a pool of threads.
 [+] : Improved TsgcWebsocketHttpServer, new event OnHTTP2BeforeAsyncRequest to fine-tune which requests are processed in the pool of threads or not.
 [+] : Improved the Installer, new Options: 
 [+] :    - sgcIndy Installed: (false by default) check this option when sgcIndy package is installed.
 [+] :    - sgcIndy Compatibility Mode: (false by default) check this option when sgcIndy package is compiled in Compatibility Mode (Package without Version Name, Copy DCPs to Lib folder...)
 [+] :    - Force the use of an OpenSSL API Version: Always use OpenSSL 1.1.1 or OpenSSL 3.0.0
 [+] :    - The /EXTRACT parameter now allows to customize the path where the files are extracted.

 [*] : Fixed Bug OpenAPI Client, when using OAuth2 and openSSL 3.0.0, the OAuth2 request was using openSSL 1.0.2. Now the API can be configured in the property Authentication.OAuth2.HttpClientOptions.
 [*] : Fixed Bug Disconnect exceptions were raised when writing the socket, but the RaiseDisconnectExceptions property was disabled.
 [*] : Fixed Bug when WatchDog.Monitor was enabled, the internal connection may not be destroyed properly.
 [*] : Fixed Bug OpenAPI Client, the OAuth2 internal component was not destroyed.
 [*] : Fixed Bug OpenAPI Client, the LogOptions property was not assigned properly.
 [*] : Fixed Bug when using sgcIndy and sgcWebSockets package.
 [*] : Fixed Bug removed the Critical Sections when reading SChannel Data because are not needed and slow down the write methods.
 [*] : Fixed Bug sgcWebSockets.js conflict with jquery with the event function. The Event function has been renamed to sgcCustomEvent.
 [*] : Fixed Bug Bybit V5 API, AsJSON function was not returning the JSON string, Signature was not properly encoded... (Thanks to Henk for the patch).




## 2024.1.0: 2024 January

 [+] : Added support for Lazarus 3.0
 [+] : Improved Bybit API Client, the client has been upgraded to V5 API.
 [+] : Improved Demo "05.Crypto\01.CryptoAPI", it has been updated to show how the new Bybit endpoints work.
 [+] : Improved Bitmex REST API Client, the method "GetInstrumentsActive" has been implemented.
 [+] : Improved OpenAPI Client, new property "EncodeBodyAsUTF8", if enabled, the JSON body is encoded as UTF8 (by default false).

 [*] : Fixed Bug when Compression and Fragmented messages were activated, the fragmented message was not compressed.
 [*] : Fixed Bug THttpServerRequest.ConnectionId was defined as Int64 instead of HTTP_CONNECTION_ID (this raised a Range Check Error on Win64).
 [*] : Fixed Bug HTTP/2 Indy Server, validating the stream identifiers must only be done in the headers or push-promise frames.
 [*] : Fixed Bug HTTP/2 Indy Server, more data frames were sent than the receive windows frames allowed.
 [*] : Fixed Bug Installing the Lazarus Package on Linux.
 [*] : Fixed Bug AMQP Client, when closing the connection, the internal channel thread was not destroyed.
 [*] : Fixed Bug Huobi Client, when notifyEvents = neNoSync, an exception EDecompressionError with message Zlib Error = -3 was raised.
 [*] : Fixed Bug Memory Leak when the Indy Server was using IOCP as IOHandler.
 [*] : Fixed Bug "F2084 Internal Error: C4963" compiling the package for CBuilder 2007.
 [*] : Fixed Bug Lazarus, the icons components where not displayed in the IDE.

 [/] : Removed the Bittrex client component.





## 2023.8.0: 2023 November

 [+] : Added support for Rad Studio 12 Athens.
 [+] : Updated the Indy version to the latest.
 [+] : New Client API: CEX PLUS: cryptocurrency exchange and trading platform. Implement WebSocket protocol for private and public channels.
 [+] : Improved Demo "05.Crypto\01.CryptoAPI" which shows how CEX Plus client API works.
 [+] : Improved Indy Servers, there is a new property "OpenSSL_Options.CurveList", which allows to set the curve list names for the openSSL library.
 [+] : Improved Azure IoT Client, now supports upload files using SAS and X509 Authentication.
 [+] : Improved Azure IoT Client, now supports Provisioning Device Client Register method.
 [+] : Improved the IoT Demo, now the Azure IoT Demo shows how to upload files to the Azure Servers.
 [+] : Improved Kucoin API Client, added the InnerTransfer function.
 [+] : Improved OpenAPI Amazon Glacier SDK, the header x-amz-sha256-tree-hash is calculated automatically if no value is set as a parameter.
 [+] : Improved OpenAPI Response, new property ResponseHeaders which contains the headers of the response.
 [+] : Improved HTTP Forwarding to handle the 302 response code.
 [+] : Improved HTTP Forwarding, new properties to customize the forward request: QueryParams, Host, Origin, LogFilename, NoCache and CustomHeaders.
 [+] : Improved Setup, now supports new command-line parameters: /extract /versions /platforms /ide.
 [+] : Improved IoT Clients, added new properties BoundIP, BoundPort, BoundPortMax and BoundPortMin to set the local address of the client.

 [*] : Fixed Bug SignalRCore Client, when sending a line break to the server the connection was closed.
 [*] : Fixed Bug SignalRCore Client, error sending an empty string argument.
 [*] : Fixed Bug OpenAPI Amazon AWS, fields defines as AllOf where defined as string by default.
 [*] : Fixed Bug OpenAPI Amazon AWS, an invalid signature was raised when calling some methods.
 [*] : Fixed Bug OAuth2 Server, when client-secret is not valid, the server returned the correct value in the error message (Thanks to Jan to let me know).
 [*] : Fixed Bug when using OnBeforeForwardHTTP event, the forward value was not cleared for every new request.
 [*] : Fixed Bug OpenAPI AWS SDK, the glacier interface doesn't include a required parameter. (Thanks to Chang to let me know).
 [*] : Fixed Bug Indy Server, when stopping the server an access violation may raise if the internal Scheduler is not assigned. (Thanks to Francesco to let me know).
 [*] : Fixed Bug Indy Server, when stopping the server, the internal SSL Handler was not destroyed.
 [*] : Fixed Bug Indy Server, authentication basic was failing to catch the authorization header. (Thanks to Francesco to let me know).
 [*] : Fixed Bug Server HTTP/2 protocol, ContentText was not preserving the correct charset. (Thanks to Francesco to let me know).
 [*] : Fixed Bug HTTP.SYS Server, when WriteTimeout was enabled, the internal queue may delete the wrong item in some cases.
 [*] : Fixed Bug SGC Server Protocol, the WriteData method was not working when using web-browser as a client.
 [*] : Fixed Bug Indy library, when using openSSL 1.1 SSL Status events where not fired.
 [*] : Fixed Bug Server Components when Extensions.PerMessage_Deflate was enabled and Options.FragmentedMessages = frgAll, the message was uncompressed 2 times.






## 2023.7.0: 2023 September

 [+] : Improved the Presence Server Protocol, new "Broadcast" method which allows to send a message to all connected clients using this protocol or to clients subscribed to a specific channel.
 [+] : Improved the Kraken API Client, added the Private User Funding methods of the REST API.
 [+] : Improved the Bitstamp API Client, added the WebSocket Private Methods.
 [+] : Improved the Bitstamp API Client, added the REST Public Methods.
 [+] : Improved the Bitstamp API Client, added the REST Private Methods: account balance, orders and Withdrawal.
 [+] : Updated the CryptoAPI Demo to show the new Bitstamp features.
 [+] : Improved the Kucoin API Client, added the Withdraw methods.
 [+] : Improved the OpenAI Client, now supports Microsoft Azure OpenAI Services (Completion and Chat Completion).
 [+] : Updated the OpenAI Demo showing how to use Azure OpenAI Services. It's located in the folder "15.AI\01.QuickStart\01.OpenAI".
 [+] : Improved the OpenAPI AWS Client, there is a new property AmazonOptions.SessionToken to set the token for temporary security credentials.  
 [+] : Improved the Huobi API Client, the private websocket methods are updated to version 2: SubscribeOrderUpdates, SubscribeTradeClearing and SubscribeAccountChange.
 [+] : Improved the Huobi API Client, there are 2 new methods: SubscribeBBO and SubscribeMarketByPrice.
 [+] : Improved the HTTP2 Client, there is a new property "HTTP2Options" which allows to configure how handle the fragmented data received.

 [*] : Fixed Bug HTTP/2 Server, Range Check Error.
 [*] : Fixed Bug HTTP/2 protocol, error decoding empty string.
 [*] : Fixed Bug HTTP/2 Client Demo, deleted all the golang test because the server is not active anymore.  
 [*] : Fixed Bug OpenAPI Amazon AWS, when the content-type was not "application/x-www-form-urlencoded; charset=utf-8", the message was not encoded properly.
 [*] : Fixed Bug OpenAPI Amazon AWS, the default url base was "http://" instead of "https://".
 [*] : Fixed Bug Identifier not found "Register" compiling Lazarus on Linux.
 [*] : Fixed Bug SChannel error "invalid pointer" when using Start/Stop threaded methods.
 [*] : Fixed Bug HTTP.SYS Server, protect the internal method to send the HTTP response when it's accessed from different threads for the same connection id.
 [*] : Fixed Bug HTTP.SYS Server, the property Options.WriteTimeout was not working, now it's implemented only when Asynchronous = False (the default option).
 [*] : Fixed Bug Kraken API Client, access violation when calling a method with and array of const as parameter from CBuilder.
 [*] : Fixed Bug SignalRCore Client, access violation when calling a method with and array of const as parameter from CBuilder.
 [*] : Fixed Bug OpenAPI, when enabling the compiler directive SGC_OPENAPI_JSON, the json object names were not preserving the case (Requires Rad Studio 10.4+).
 [+] : Fixed Bug Bybit API Client, the argument Quantity was defined as Integer instead of Extended (Thanks to Henk to let me know).

 [/] : Removed the Huobi API Private V1 Methods: GetAccounts, GetOrders, GetAccountsList, GetOrdersList and GetOrdersDetail.






## 2023.6.0: 2023 August

 [+] : New Pinecone API Client, it's a vector database which provides long-term memory for AI using embeddings from AI models.
 [+] : New Demo showing the main features of Pinecone API, it's located in the folder "15.AI\10.Vector_Database\01.Pinecone". 
 [+] : New TsgcAIDatabaseVectorFile, handles the OpenAI Embedding vectors using 2 files: one for vectors and another for the prompts. This component is for testing purposes, not for production. For production use any Vector Database like Pinecone.
 [+] : New TsgcAIDatabaseVectorPinecone, store and query the OpenAI Embedding vectors using the Pinecone API. 
 [+] : New Demo showing how to build a Questions & Answers application using custom knowledge data (stored in a pinecone database or in a text file) and OpenAI Chat API, it's located in the folder "15.AI\02.Applications\03.QA".
 [+] : Improved SignalR Component, now allows to send/receive binary data.
 [+] : New Demo showing how to login using a Google or Microsoft account in Mobile devices, the demo is located in the folder "Demos\20.HTTP_Protocol\09.OAuth2_Social\sgcOAuth2_Social_FMX".
 [+] : Fixed Demo OAuth2 Client using TWebBrowser on Windows 11, javascript not supported when trying to login using a google account.
 [+] : Improved ChatGPT Demo located in the folder "Demos\15.AI\01.QuickStart\04.ChatGPT". (Thanks to Dobrin for the improvements).

 [*] : Fixed Bug OpenAI Client, an exception was raised trying to read the vector embeddings response.
 [*] : Fixed Bug OpenAI Client, invalid JSON request "utf-8", the text was not encoded properly.
 [*] : Fixed Bug OAuth2 Server, the url parameters were not decoded.
 [*] : Fixed Bug FPC compiling SpeechToText components.
 [*] : Fixed Bug Telegram Client under Android, library cannot be loaded.
 [*] : Fixed Bug Telegram Client under Android 32, the following error was raised while compiling "component is not declared".
 [*] : Fixed Bug WebPush Demo, openSSL 3.0 was not set by default (Thanks to Ad to let me know).
 [*] : Fixed Bug sgcIdSSLOpenSSLHeaders_static compiling error on iOS when setting an openSSL API Version.
 [*] : Fixed Bug sgcIdSSLOpenSSLHeaders_static access violation error on iOS.




## 2023.5.0: 2023 June

 [+] : New TsgcAIOpenAIChatBot, is an OpenAI ChatBot Component, allowing to build a Voice Command ChatBot for Windows using OpenAI APIs and Text-To-Speech Providers like Google or Amazon.
 [+] : New TsgcAIOpenAITranslator, is an OpenAI Translator Component, allowing to build a Voice Command Translator Application for Windows using OpenAI APIs and Text-To-Speech Providers like Google or Amazon.
 [+] : New Component TsgcAudioRecorderMCI, allowing to record microphone audio and store into a wave file.
 [+] : New Component TsgcAudioPlayerMCI, allowing to play mp3 files.
 [+] : New Component TsgcTextToSpeechSystem, (for windows only) converts text to speech without the need of using an external mp3 file.
 [+] : New Component TsgcTextToSpeechGoogle: converts text to speech using any of the Google Cloud voices available.
 [+] : New Component TsgcTextToSpeechAmazon: converts text to speech using any of the Amazon AWS voices available.
 [+] : New Demos are located in the folder "15.AI\02.Applications".
 [+] : Improved SignalRCore Client, now supports Basic Authentication.

 [*] : Fixed Bug OpenAI Client, utf-8 characters were not encoded properly.
 [*] : Fixed Bug Indy EPOLL Server, Deadlock while stopping the server on Linux64.
 [*] : Fixed Bug Amazon AWS Client, signature error sending a POST request were the payload had UTF-8 chars.
 [*] : Fixed Bug OpenAPI Client, the TsgcOpenAPI_AdditionalProperties class was not destroyed automatically. (Thanks to Waldemar for the fix).
 [*] : Fixed Bug HTTP API Client, response to the POST requests were not UTF-8 encoded.
 [*] : Fixed Bug SignalRCore Client when authentication is enabled and try to reconnect an stackoverflow error is raised.
 [*] : Fixed Bug SignalRCore Demo, the client cannot connect to the default server.
 [*] : Fixed Bug EPOLL Server, the OnDisconnect event was not called in some cases (Thanks to Andrea for the fix).
 [*] : Fixed Bug IOCP Server, the OnDisconnect event was not called in some cases (Thanks to Andrea for the fix).
 [*] : Fixed Bug IOCP Server, using SSL connections, some internal events were not linked properly.
 [*] : Fixed Bug AMQP Client sending a message with a frame size greater than allowed.
 [*] : Fixed Bug AMQP Client receiving a message splitted in multiple frames, the message was received as multiple different messages, now is delivered as a single message.




## 2023.4.0: 2023 May

 [+] : New Server API Component TsgcWSAPIServer_WebPush, implements WebPush Protocol on Server Side, allowing to ask permission to the users, register the subscriptions, send notifications and more.
 [+] : New Client API Component TsgcWebPush_Client, implements WebPush Protocol on Client Side, allowing to send notifications to users via desktop and mobile web.
 [+] : New Demo showing the main features of WebPush Protocol, the sample can be found in the folder "20.HTTP_Protocol\11.WebPush_Notifications".
 [+] : Improved SignalRCore Client, new property SignalRCore.Authentication.TokenParam which allows to configure where pass the access_token, as a query parameter or as a header.
 [+] : Improved OpenAPI Parser, added support for AdditionalProperties.
 [+] : Improved OAuth2 Server, there is a new event "OnOAuth2Unauthorized" which is called when a request is not authorized and will be disconnected here you can configure which endpoints require OAuth2 Authentication and which not.
 [+] : Improved JWT Server, there is a new event "OnJWTUnauthorized" which is called when a request is not authorized and will be disconnected, here you can configure which endpoints require JWT Authentication and which not.

 [*] : Fixed Bug TsgcWebSocketServer, if a connection is closed with an error 10053 while is writing data, the thread freezes trying to closing the socket again.
 [*] : Fixed Bug TsgcWebSocketServer, if server receives an OPTIONS request while the Basic Authentication is enabled, the Server must not return a realm. Now the request is handled in the OnCommandOther event.
 [*] : Fixed Bug AMQP Protocol, if there was an exception inside the event OnAMQPBasicDeliver, the connection was closed.
 [*] : Fixed Bug OpenAPI Parser, deleted private/public sections not required.
 [*] : Fixed Bug RTCPeerConnection, EIntOverflow when converting an array of bytes to UInt64.
 [*] : Fixed Bug OpenAPI Parser fails to register the license if the installer were not used previously.
 [*] : Fixed Bug OpenAPI Client, the Objects and Property arrays were not destroyed. (Thanks to Waldemar for the fix).





## 2023.3.0: 2023 April

 [+] : Added Support for OpenAI API, which allows to interact with models like gpt-3.5-turbo, speech to text, translations, Image AI generation and much more.
 [+] : New Demos which show how to use the OpenAI API in the folder "15.AI".
 [+] : Improved TsgcWebSocketClient_WinHTTP, there is a new property "VerifyCertificate" to enable the Server Certificate Validation.
 [+] : Improved Amazon AWS SDK, the JSON classes now are created by default, to enable it, enable the compiler directive SGC_OPENAPI_JSON (Requires Rad Studio XE7+).
 [+] : New Demo showing how to stream video using the function IndyStreamFileVideo. The demo is located in the folder "04.WebSocket_Other_Samples\10.StreamVideo".
 [+] : Improved TsgcWebSocketClient, added new properties BoundIP, BoundPort, BoundPortMax and BoundPortMin to set the local address of the client.
 [+] : Improved OAuth2 Server Component, now supports Client Credentials authorization Grant Type.
 [+] : Improved OAuth2 Server Component, function AddToken now has a new parameter: Scope. 
 [+] : Improved OAuth2 Server Component, function AddToken now if the Token has expired but the RefreshToken exists, the token is added to the internal list and it's not discarded.
 [*] : Improved SignalR Client, new property SignalR.Authorization to allow Bearer Token Authentication.
 [*] : Improved WebSocket Server, Basic Authentication now allows to add Custom Headers.

 [*] : Fixed Bug TsgcWebSocketServer/TsgcWebSocketHTTPServer, some SSL Options were not properly initialised if SSL was enabled before the SSL options were set.
 [*] : Fixed Bug Datasnap Indy server, OnExceptionEvent was not found.
 [*] : Fixed Bug OpenAPI, path parameters may be wrong encoded in some cases.
 [*] : Fixed Bug OpenAPI Parser when the endpoint has more than 255 characters.
 [*] : Fixed Bug SChannel, the SSL Parameter parameter from CredentialsCallBack was not called properly. (Thanks to Stefan to let me know).
 [*] : Fixed Bug IOCP IOHandler, invalid pointer when destroying the internal connection.
 [*] : Fixed Bug Amazon AWS SDK, some POST methods were using a wrong ContentType.
 [*] : Fixed Bug Bybit API, the expire time was not set properly.
 [*] : Fixed Bug Range Check Error using SChannel as TLS Provider. 
 [*] : Fixed Bug OAuth2 Server processing the Token request, the server returns in some cases invalid_request.
 [*] : Fixed Bug Google Calendar Client, setting a timezone has no effect on the start/end event.
 [*] : Fixed Bug SignalRCore API, when calling the invoke method and passing an argument as an object, the json message was incorrect.

 [/] : TsgcWSAPI_FTX client API has been deleted.






## 2023.2.0: 2023 February

 [+] : Added Support for Rad Studio 11.3.
 [+] : New OpenAPI Pascal Parser, imports any openAPI 3.0, Swagger 1.0 or 2.0 specification and creates a pascal interface file.
 [+] : Improved HTTP.SYS Server, new event OnTCPConnect, is called AFTER the TCP connection and BEFORE Websocket handshake or HTTP read request.
 [+] : Improved WebSocket Servers (Indy and HTTP.SYS), New Property "Groups" which provides methods for broadcasting messages to specified subsets of connected clients.
 [+] : New Demo "01.WebSocket_Quick_Start\12.Groups" showing how to use the Groups to broadcast messages to specific client connections. 
 [+] : New Demo "01.WebSocket_Quick_Start\14.Groups_Users" showing how to use the Groups combined with Custom Data Objects for identifying connection clients.
 [+] : Improved TsgcHTTP1Client, new method "GetSSE" to handle SSE requests, the messages are dispatched in the event "OnSSEMessages".
 [+] : New Demo "20.HTTP_Protocol\10.SSE_Client" showing how the SSE client works: connects to the HTTP server and receives the SSE event messages.

 [*] : Fixed Bug MQTT Demo, publish method took the channel name from the subscribing channel textbox instead of the publishing channel textbox. 
 [*] : Fixed Bug compiling sgcWebSockets package for RAD Studio 2007: "HRESULT is not a member of sgcwebsocket_httpapi".
 [*] : Fixed Bug when connection was closed pending asynchronous messages were not removed from internal queue. (Thanks to Martijn to let me know).
 [*] : Fixed Bug Binance, added millisecond resolution to the timestamp signature field. (Thanks to Gorazd to let me know).
 [*] : Fixed Bug Kraken handling prices with more than 4 decimals.
 [*] : Fixed Bug Binance Futures connecting to user data stream.
 [*] : Fixed Bug OpenAPI Parser, the object arrays were not handled when reading a response with arrays.
 [*] : Fixed Bug OpenAPI Parser, in some cases, the objects were defined as strings instead of classes.
 [*] : Fixed Bug OpenAPI SDK, parameters were not properly encoded.
 [*] : Fixed Bug OpenAPI Parser, now integers are parsed as Int64.





## 2023.1.0: 2023 January

 [+] : Updated Telegram libraries to version 1.8.9.
 [+] : Improved Telegram Client, when there is an error while loading the library on MacOS, now the error message with the reason is caught.
 [+] : Improved Indy Server, new property SSLOptions.OpenSSL_Options.CipherList to customize the Cipher List.

 [*] : Fixed Bug IOCP IOHandler and SSL, if there was an error while writing data, the connection was not closed.
 [*] : Fixed Bug compiling sgcWebSockets 2022.10.0 for Lazarus on Linux.
 [*] : Fixed Bug Indy server, error: list index out of bounds while handling heartbeat timeout.
 [*] : Fixed Bug Installing Lazarus Trial package.
 [*] : Fixed Bug Telegram Client, error loading library on OSX64.
 [*] : Fixed Bug WebSocket Server when Basic Authorization was enabled, when a request has not authorization or it was wrong, the server disconnected the connection without asking the realm.
 [*] : Fixed Bug compiling sgcWebSockets package for CBuilder 2007.
 [*] : Fixed Bug compiling IOS64, 2 functions were not properly defined and the build failed. (Thanks to Kick to let me know).
 [*] : Fixed Bug compiler directives SGC_OPENSSL_API_1_1 and SGC_OPENSSL_API_3_0, the TLSOptions and SSLOptions of Components changed the API Version when these compiler directives were defined.




## 2022.10.0: 2022 December

 [+] : New Client API: Bybit: cryptocurrency exchange and trading platform. Implement WebSocket protocol for: Spot, Inverse Perpetual, USDT Perpetual and Inverse Futures.
 [+] : Improved Demo "05.Crypto\01.CryptoAPI" which shows how Bybit client API works.
 [+] : Improved WhatsApp API to version 15.0.
 [+] : Improved WhatsApp API, new method "UploadMedia" to upload images, documents... to whatsapp servers.
 [+] : Improved WhatsApp API, template parameters like image, document... now have a new property "id" where you can set the id of the previously uploaded media file (instead of using a link).
 [+] : Improved OAuth2 Client on Linux, now supports opening urls in web-browser when requires client interaction for authentication.
 [+] : Improved sgcWebSockets setup, a new option to install Rad Studio package (Delphi and CBuilder).
 [+] : Improved RTCMultiConnection API, updated to the latest socket.io version.
 [+] : Improved WebRTC Server API, new property "CloseSessionOnHangup", if disabled, when a peer close a session, the other peer is not disconnected (by default is true).

 [*] : Fixed Bug compiling sgcWebSockets 2022.9.0 for Lazarus.
 [*] : Fixed Bug SChannel Win64, access violation while starting ssl connection. (Thanks to Anders to let me know).
 [*] : Fixed Bug HTTP.SYS Server when Asynchronous mode is enabled, the event OnDisconnect was fired twice.
 [*] : Fixed Bug CBuilder Setup, when uninstalling the CBuilder paths were not removed.
 [*] : Fixed Bug RTCMultiConnection Screen Sharing Demo, the connection may fail in some cases.
 [*] : Fixed Bug IOCP IOHandler, on heartbeat timeout exceeded, the connection was not closed.




## 2022.9.0: 2022 November

 [+] : Added support for EPOLL on Linux Indy Servers (Websocket and HTTPs Servers). The property IOHandlerOptions.IOHandlerType has a new value called iohEPOLL. 
 [+] : New Property "IOHandlerOptions.EPOLL" on Indy Servers, to configure the EPOLL IOHandler Server properties.
 [+] : New Demo which shows how the Indy EPOLL Server works in the folder "03.WebSocket_High_Performance_Server\03.Indy_EPOLL_Server".
 [+] : Improved IOCP on Windows Indy Servers (WebSocket and HTTPs Servers). The IOHandler has been rewritten from scratch and performance has been optimized.
 [+] : Improved Google OpenAPI Client:
       - New Property ServiceAccountOptions allowing to use some APIs like Calendar API with Domain-Wide Delegation.
       - New method ClearOAuth2Token to force re-authentication against Google Servers when using OAuth2 as Authentication.
       - If the server returns 401 error, now the internal OAuth2 tokens are cleared, so next time the client will request a new authentication.
 [+] : Improved TsgcHTTPGoogleCloud_Calendar_Client now supports Authentication using Service Accounts with Domain-Wide Delegation.	   
 [+] : Improved SChannel IOHandler, now implements SCH_CREDENTIALS instead of the deprecated SCHANNEL_CRED.


 [*] : Fixed Bug Google Calendar Client, when the Token was refreshed, the requests sent the old and the new token.
 [*] : Fixed TsgcWSPServer_sgc, an access violation may be raised when accessing an internal queue in some cases.
 [*] : Fixed Bug JWT, access violation on ES Algorithm when using openSSL 1.1 or 3.0.
 [*] : Fixed Bug compiling iOS64, sgcIdSSLOpenSSLHeaders_static.pas(1284): E2035 Not enough actual parameters.
 [*] : Fixed Bug sgcWebSockets configuration package for Linux on Delphi 10.3 and 11.0.




## 2022.8.0: 2022 October

 [+] : Added support for new iOS Simulator for ARM64 (Rad Studio 11.2).
 [+] : Added support for DTLS over UDP (Server and Client components).
 [+] : New Component TsgcRTCPeerConnection, allows to connect and exchange data between 2 remote peers (P2P if available). 
 [+] : New Demo "35.P2P\05.RTCPeerConnection" that shows how connect 2 remote peers.
 [+] : Improved Coinbase Pro API, the following Withdraw methods have been updated to latest: WithdrawalCoinbase, WithdrawalCrypto and GetWithdrawalFeeEstimate.
 [+] : Improved Server, there is a new property SSLOptions.VerifyCertificate_Options with 2 new options: FailIfNoCertificate (if the client doesn't provide a certificate the connection is closed) and VerifyClientOnce.

 [*] : Fixed Bug TURN Server, STUN binding requests were not relayed to the correct ip address.
 [*] : Fixed Bug OpenAPI Parser, when a class inherited the fields from another, the fields were created on both (master and child class).
 [*] : Fixed Bug TsgcWebSocketClient, when watchdog use Start method to reconnect it may occur in the middle of another reconnection, creating more than 1 thread trying to reconnect.
 [*] : Fixed Bug using HTTPUploadFiles, when receiving a filename with extended UTF8 characters, the filename was not decoded properly.
 [*] : Fixed Bug OpenAPI Amazon AWS error "SignatureDoesNotMatch" when the signature was not ordering the headers properly.
 [*] : Fixed Bug HTTP.SYS Server, the ContentText Response was not encoded to UTF-8 when the ContentType charset was set to utf-8.
 [*] : Fixed Bug Component Palette, in some cases the components couldn't be selected from multiple personalities. (Thanks to Laurent to let me know). 



## 2022.7.0: 2022 September

 [+] : New Client Component TsgcWSAPI_XTB. FX and CFD trading, providing access to over +2000 financial markets.
 [+] : New XTB demo showing the main features of crypto api. It's in the folder "05.Crypto\01.CryptoAPI" 
 [+] : Improved Binance Client, now supports Wallet API: Withdraw requests, universal transfers, deposit history and more.
 [+] : Updated Binance demo to show the use of the Wallet API. It's in the folder "05.Crypto\01.CryptoAPI" 
 [+] : Improved AMQP Client, now the following methods: DeclareExchange, DeclareQueue, BindQueue, UnBindQueue and Consume have a new parameter to pass custom arguments.
 [+] : Improved WhatsApp API, added new methods to Send Local Files as a Message: SendFileDocument, SendFileImage, SendFileVideo...
 [+] : Improved WhatsApp API, new event OnBeforeSendMessage, this event is called before the message is sent to WhatsApp and allows to read/update the message in JSON format.
 [+] : Improved WhatsApp API, new method DownloadMedia to download media given an object id.
 [+] : Improved OpenAPI client, now supports setting a bearer token directly in the request.
 [+] : Improved TURN Server, new events: OnTURNBeforeRelayIndication and OnTURNBeforeRelayChannelData allowing to capture the audio/video data when using a relayed address.

 [*] : Fixed Setup error, when building CBuilder Package for Android the following error can stop the building process "F1026 File not found: 'ldandroid.exe'". 
 [*] : Fixed Bug FXCM, the FXCM Server was updated and the client can not authorize against the server.
 [*] : Fixed Bug Setup installing CBuilder 11.4+ and Win64 (Fatal: Error detected (WRI237).
 [*] : Fixed Setup Error, msbuild fail when dcc command line compiler greater than 32000 Characters.
 [*] : Fixed Bug HTTP.SYS Server, when Basic Authentication was wrong, access violation was raised after sending the REALM.
 [*] : Fixed Bug HTTP.SYS Server, the property THttpServerRequest.Headers doesn't include all headers.
 [*] : Fixed Bug List Index out of Bounds accessing to count property of internal queue.
 [*] : Fixed Bug deleting websocket ping from internal queue after receiving a pong.
 [*] : Fixed Bug calling RegisterProtocol as string several times with the same protocol name, the events are duplicated.





## 2022.6.0: 2022 July

 [+] : New Client Component TsgcWSAPI_OKX. OKX, formerly known as OKEx, is one of the largest crypto spot and derivatives trading exchanges.
 [+] : New OKX demo showing the main features of crypto api. It's in the folder "05.Crypto\01.CryptoAPI"
 [+] : New Client Component TsgcICEClient, implements ICE RFC 8445 protocol.
 [+] : New ICE demo showing how ICE client works (requires websocket server for signaling and STUN/TURN server).
 [+] : Improved WhatsApp API, added the Location to the message received.

 [*] : Fixed Bug sending Big Files through HTTP Protocol, out of memory error.
 [*] : Fixed Bug WhatsApp API, sending the location has a bug in the address name node. (Thanks to Dirk to let me know).
 [*] : Fixed Bug Amazon SQS Component, DeleteMessage was not working.
 [*] : Fixed Bug MQTT Client, Range Check Error while reading a published message.
 [*] : Fixed Bug Installer sometimes return the error "The remote server is not available, please check your internet connection" when there was a valid connection.
 [*] : Fixed Bug when HTTPUploadFiles was enabled, the file received has 2 extra bytes. (Thanks to Allen to let me know).
 [*] : Fixed MemoryLeak when HTTPUploadFiles was enabled.
 [*] : Fixed Bug Socket.IO, the path was set after the /socket.io

 [/] : The Demo "01.WebSocket_Quick_Start\02.WebSocket_Clients_APIs" has been splitted in 2: WebSocket and Crypto APIs, now the Crypto APIs are in the folder "05.Crypto\01.CryptoAPI"




## 2022.5.0: 2022 June

 [+] : New WhatsApp Client, allows to send and receive messages, documents, images... using Whatsapp Cloud API.
 [+] : New WhatsApp Demo, shows how works the WhatsApp Cloud API: send messages, receive notifications...
 [+] : New OpenAPI Client Amazon AWS SDK. Allows to make HTTP Requests to Amazon AWS SDK Services.
 [+] : New OpenAPI Client Google Cloud APIs. Allows to make HTTP Requests to Google Cloud REST Services. 
 [+] : New OpenAPI Client Microsoft/Azure APIs. Allows to make HTTP Requests to Microsoft And Azure REST Services.
 [+] : New OAuth2 Authentication Client for Google, allows users login with Google Credentials and retrieve the profile info.
 [+] : New OAuth2 Authentication Client for Microsoft Azure, allows users login with Microsoft Credentials and retrieve the profile info.
 [+] : New Demo showing the OAuth2 Authentication for Google and Microsoft in the folder "20.HTTP_Protocol\09.OAuth2_Social"
 [+] : Improved RTCMultiConnection Demo, Added Video-Conferencing sample.

 [*] : Fixed Bug HTTP/2 Client, memory leak when the client was destroyed just after receive an HTTP Request.
 [*] : Fixed Bug Numeric Overflow connecting to a MQTT 5.0 server.
 [*] : Fixed Bug RangeCheck error.
 [*] : Fixed Memory Leak TsgcUDPCLient and TsgcUDPServer, the property TLSOptions was not destroyed.
 [*] : Fixed Memory Leak TsgcSTUNClient, internal TCP client was not destroyed.
 [*] : Fixed Bug Amazon IoT MQTT Client, error connecting when using SignatureV4. (Thanks to Jurgen to let me know).
 [*] : Fixed Bug connecting to Socket.IO 4 Server.




## 2022.4.0: 2022 April

 [+] : ZLib has been updated to 1.2.12, includes the latest security fix (*only Enterprise Edition).
 [+] : ZLib now can use a dll instead of using static linking using the conditional define "SGC_DYNAMICLOAD_ZLIB" (*only Enterprise Edition with source code).
 [+] : New Event on Server components "OnHTTPUploadReadInput" to read the Input Values when a file is received.
 [+] : Improved STOMP RabbitMQT Client, the Publish methods now have a new parameter "Headers", where optional custom headers can be sent to the RabbitMQ server. 
 [+] : Improved OAuth2 Client Demo, now shows how use a TWebBrowser instead of WebBrowser for Azure AD.
 [+] : Improved Pusher Client, now supports Cache Channels.
 [+] : Updated Lazarus to 2.2.0

 [*] : Fixed Bug installer, if the username/password contains some special characters, an empty error was returned and the install cannot continue.
 [*] : Fixed Bug installer (for registered users), when trying to install in a network drive raises the error "path does not exists". 
 [*] : Fixed Bug Enterprise Basic Edition, compiling datasnap server raise the error: sgcIndy.inc file not found.
 [*] : Fixed Bug WebBroker Enterprise HTTPAPI, compiling error: Undeclared identifier CustomHeader.
 [*] : Fixed Bug Trial after installing the library, unknown proc error was returned.
 [*] : Fixed Bug DataSnap and HTTP.SYS when processing a response, an invalid pointer was raised while trying to free an already destroyed stream.
 [*] : Removed some unused references from Delphi 7 package.
 [*] : Fixed Bug STOMP Client, an internal object was not freed when the client was destroyed. (Thanks to Preben to let me know).
 [*] : Fixed Bug Binance Client, the method "UnSubscribeKLine" didn't stop receiving KLine updates.
 [*] : Fixed Bug DataSnap HTTP/2 Server, "There is no overloaded version of 'DoHTTP2Response' that can be called with these arguments".
 [*] : Fixed Bug DataSnap HTTP/2 Server, if the server received an HTTP/1 requests (instead of HTTP/2) the datasnap method was not processed properly.
 [*] : Fixed Bug OAuth2 Client, after receiving a successful Access Token, sometimes a favicon request was processed as invalid.
 [*] : Fixed Bug using openSSL 3.0, access violation calling a deprecated method when an internal error occurs.



## 2022.3.0: 2022 March

 [+] : New sgcWebSockets Package Installer, install and register sgcWebSockets Library.
 [+] : New IDE AddOn, allows to automatically login from Rad Studio IDE and access to private downloads, support, forum... and more.
 [+] : New Component OAuth2 Server Provider, allows to integrate external OAuth2 Providers like Azure AD, Google, Facebook... so the user can login using Azure Credentials to your Server.
 [+] : New Component TsgcWSAPI_Kucoin, Kucoin client component to Trade and Get updates of Stock markets. Supports: 
       - WebSocket Public and Private Channels.
	   - REST Public and Private Endpoints.
 [+] : New Component TsgcWSAPI_Kucoin_Futures, Kucoin client component to Trade and Get updates of Futures markets. Supports: 
       - WebSocket Public and Private Channels.
	   - REST Public and Private Endpoints.	   
 [+] : Improved Telegram API, updated to 1.8.1 version.
 [+] : Improved Telegram API, added support for Sponsored Messages. New method "getChatSponsoredMessage" to retrieve sponsored messages, the messages will be notified "OnMessageSponsored" event.
 [+] : Improved Telegram API, from 1.7.0 the sender_user_id is zero, there are 2 new objects to read the sender of the message: SenderChat and SenderUser. 
 [+] : Improved Telegram API, new method SendInvoiceMessage allows bots to send invoice messages.
 [+] : Improved IoT Clients (Amazon and Azure), new method Disconnect to close and wait till the connection is closed.
 [+] : Improved FTX Client, now supports FTX.us broker.

 [*] : Fixed Bug HTTP/2 Client, running on Linux64 the error "ALPN h2 is not supported" was raised.
 [*] : Fixed Compiling runtime packages for Linux64. (Thanks to Kick to let me know).
 [*] : Fixed Azure IoT Client, range check error when decoding Secret Key.
 [*] : Fixed Bug IoT Client, if the client is destroyed while there is a connection active, it may lock the thread till the connection is closed automatically.
 [*] : Fixed Bug WebSocketClient, when DEBUG was enabled, the thread which started the connection was renamed instead of the internal thread. (Thanks to Ulrik to let me know).
 [*] : Fixed Bug WAMP Client, if several messages were received/sent the message may become corrupted in some cases.
 [*] : Fixed Bug Sending HTTP/2 Response from server, the content was empty.




## 2022.2.0: 2022 February

 [+] : Improved Amazon AWS IoT Client, SignatureV4 has a new property "OpenSSL_Options" which allows to configure the openSSL library options.
 [+] : Improved HTTP.SYS server, now THttpServerResponse has a new propery "FileName" where you can set the full path of the file to be sent as a response.
 [+] : Improved FXCM API Client, there is a new property "Demo" which allows to use a Demo account to test the FXCM Broker.
 [+] : Improved TsgcWSWConnection.Close method, now if the Code is below zero, the close packet doesn't include the reason for closing.

 [*] : Fixed Bug compiling Lazarus under Linux.
 [*] : Fixed Bug GetDateTimeUnix on Lazarus, the DateTime was always processed as Local Time. (Thanks to Henk to let me know).
 [*] : Fixed Bug Binance Client, if BinanceUS was selected, the REST API object was calling to Binance.com server.
 [*] : Fixed Bug Binance, Bitmex, Bittrex, Cex and Bitstamp clients, the function to obtain a valid Timestamp, was pointing to an old function.
 [*] : Fixed Bug FTX Client, the Boolean values were passed as quoted strings.
 [*] : Fixed Bug FXCM API, the client cannot connect to FXCM Servers.
 [*] : Fixed Bug SignalR Client, the value of Url returned in the negotiation it wasn't save properly.
 [*] : Fixed Bug Reading HTTP/2 StreamDependency as 31 bit value.
 [*] : Fixed Bug Handling HTTP/2 Protocol under Linux64 (Delphi).
 [*] : Fixed Bug Handling HTTP/2 Protocol under Linux (Lazarus).
 [*] : Fixed Bug some compiler defines for OpenSSL 1.1 and 3.0 were not defined properly.
 [*] : Fixed Bug HTTP/2 and Firefox, an internal error closed the connection.
 [*] : Fixed Bug TsgcWebSocketClient, after calling TsgcWSConnection.Close, the OnDisconnect event was not fired.

 [/] : Deleted FXCM properties: Host, Port and TLS.



## 2022.1.0: 2022 January

 [+] : New Component TsgcWSPClient_AMQP, implements AMQP 0.9.1 protocol.
 [+] : New Demo AMQP which shows how works AMQP client, it's located in "02.WebSocket_Protocols\10.AMQP_Client" folder.
 [+] : Improved BITMEX API Client, REST API is now supported: place orders, Cancel orders, Amend Orders, Close Position... and more.
 [+] : Improved BITMEX API Client, WebSocket API now can connect to TestNet.
 [+] : Improved BITMEX Demo, has been updated to reflex the new features: REST API, TestNet... is in the folder "01.WebSocket_Quick_Start\02.WebSocket_Clients_APIs".
 [+] : Improved WebRTC Protocol, new property "WebRTC.IceServers" which allows to configure custom ICE Servers.
 [+] : Improved Pusher Client, new OnPusherAuthentication event to allow implement custom authentication on private and presence channels.
 [+] : Improved Telegram Client, Sending a message has a new parameter to send buttons requesting the phone number, location... (for bots only).
 [+] : Updated Telegram Libraries to 1.7.9 version to fix the error UPDATE_APP_TO_LOGIN when the user login using a phone.
 [+] : Improved Binance Client, now supports Binance.US API (WebSocket and REST APIs).
 [+] : Improved Binance Client, new property "Binance.ListenKeyOnDisconnect" allows to define if the ListenKey is deleted when client disconnects or not.
 [+] : Improved Binance Client, new property "Binance.UseCombinedStreams" if enabled, events are wrapped as follows: {"stream":"<streamName>","data":<rawPayload>}.
 [+] : Improved SChannel, now works on Delphi 7, 2007 and 2009 (*Enterprise edition only).
 [+] : Improved PDF Documentation: support for syntax highlighting, image compression, automatic hyphenation, embeded fonts and more.
 [+] : Improved HTML Help Documentation, now supports syntax highlighting.

 [*] : Fixed Bug compiling CBuilder 2010, PVOID symbol definition conflict.
 [*] : Fixed Bug using JWT CLient and openSSL 1.1 libraries.
 [*] : Fixed Bug APIs (like Binance, FTX...) always make use of openSSL 1.0.2 instead of taking the configuration of TsgcWebSocketClient.
 [*] : Fixed Bug WebRTC Protocol, when a user disconnect from a channel other channels may be disconnected too.
 [*] : Fixed Bug MQTT Client when writing/reading had a high load of messages, the message may become corrupted in some cases.
 [*] : Fixed Bug SignalR Client, there was an error reconnecting when watchdog was enabled and the client cannot recover the connection automatically.
 [*] : Fixed Bug Binance and Kraken Clients, if the event OnHTTPException wasn't handled, the exceptions weren't shown to the user.
 [*] : Fixed Bug SChannel wasn't working under Lazarus.
 [*] : Fixed Bug WebSocket Server sending fragmented messages when compression was enabled.
 [*] : Fixed Bug when PerMessage_Deflate was enabled, while reading a compressed message, Z_BUF_ERROR may close the connection.
 [*] : Fixed Bug TsgcWebSocketClient, OnDisconnect event may not be called in some special cases.
 [*] : Fixed Bug WebSocket Server, if the property Active was set to True, when the server was already started, an access violation was raised.





## 4.5.4: 2021 November

 [+] : Improved TLSOptions.Version property, now if the value is tlsUndefined (the default), the client will try to negotiate all possible TLS versions (from TLS 1.3 to TLS 1.0), before this change the TLS 1.0 was selected.
 [+] : Improved Amazon AWS IoT Client, new property SignatureV4.SessionToken which must be filled when using temporarity security credentials.
 [+] : Improved HTTPUploadFiles, now there are 2 new events: OnHTTPUploadBeforeSaveFile and OnHTTPUploadAfterSaveFile, allowing to know/modify the name of the file received.
 [+] : Improved openSSL configuration, if openSSL_Options.LibPath = oslpCustomPath then will set the openSSL libraries location to the value of OpenSSL_Options.LibPathCustom (Thanks to Matteo for the suggestion).
 [+] : Improved openSSL configuration, new property UnixSymLinks allows to disable the loading of SymLinks under Unix. Fixes the error "Clients should not load the unversioned libcrypto dylib as it does not have a stable ABI." under MacOS Monterey.
 [+] : Improved openSSL error message "cannot load opensssl", now shows the path, methods not available and version. It's available only on Enterprise Edition.
 [+] : Improved Socket.IO API, added support for latest API 4.
 [+] : Added Support for Cryptorobotics Send Signal method.

 [*] : Fixed Bug Indy Servers, in some cases half-disconnected http connections may make use of the full cpu. (Thanks to Moacir to let me know).
 [*] : Fixed Bug when PerMessage_Deflate, handling a Z_BUF_ERROR message.
 [*] : Fixed Bug when PerMessage_Deflate, if an empty string or memory stream was sent, an error was raised.
 [*] : Fixed Bug when PerMessage_Deflate, if there was an internal error while inflating or deflating, the error message was not passed to the exception.
 [*] : Fixed Bug when PerMessage_Deflate, when inflating a stream, if the buffer wasn't big enough, the stream wasn't fully compressed.
 [*] : Fixed Bug TsgcWebSocketClient using plain TCP Protocol and TLS 1.3, the connection locks the thread during some seconds.
 [*] : Fixed Bug when the property HTTPUploadFiles.RemoveBoundaries was enabled, the filename were not extracted on older Delphi versions.
 [*] : Fixed Bug when the property HTTPUploadFiles.RemoveBoundaries was enabled, if the filename had spaces, the filename was not extracted completely.
 [*] : Fixed Bug when compiling TsgcWebSocketClient_WinHTTP under CBuilder, Ambiguity error with Wininet unit (HINTERNET, INTERNET_PORT).
 [*] : Fixed Bug MQTT Client read/write VarInteger values.
 [*] : Fixed Bug MQTT Client when publishing a message with PublishProperties, always sent the property TopicAlias = 1.

 [/] : The property TsgcWebSocketClient.Active now returns if the internal connection is Assigned or not. Before that, it called the Connected function of TCP Client.




## 4.5.3: 2021 October

 [+] : Added support for OpenSSL 3.0.0
 [+] : New Component TsgcWSAPIServer_RTCMultiConnection, server implementation of RTCMultiConnection project based on WebRTC which allows: MultiVideoConferences, Screen Sharing and Video Broadcasting.
 [+] : New Demo RTCMultiConnection in "30.WebRTC_Protocol\04.RTCMultiConnection" which shows how to use the TsgcWSAPIServer_RTCMultiConnection component.
 [+] : Improved Pusher Client, the REST methods: Trigger Events, Get Channels and Get Users have been implemented.
 [+] : Improved FTX Client, new methods for placing trigger orders: PlaceTriggerStopOrder, PlaceTriggerTrailingStopOrder and PlaceTriggerTakeProfitOrder.
 [+] : Improved Binance Client, new property UserStream, allows to disable the subscription to the websocket user stream.
 [+] : Improved Binance Client, if there is any error while doing an HTTP Request to the UserStream, the exception message now includes the Payload message.
 [+] : Improved TIdCookie, new property SameSite to prevent the cookie being blocked. The default value is "Lax".

 [*] : Fixed Bug Binance Futures API, when calling ChangeMarginType returns the error "mandatory parameter timestamp was not sent".
 [*] : Fixed Bug Binance Client when TsgcWebSocketClient.IOHandler = iohSChannel the HTTP ListenKey Requests were using openSSL libraries instead of SChannel.
 [*] : Fixed Bug TURN Server, when server receive a new ICE binding request, the packet wasn't processed properly.
 [*] : Fixed Warnings compiling for Delphi 7 (Thanks to Marc to let me know).
 [*] : Fixed Bug Loading OpenSSL 1.0.2 libraries on Old Delphi versions, the Windows libraries have been updated.
 [*] : Removed websocket.org from demos, service is no longer available.
 [*] : Fixed Bug OAuth2 Client, the Scope parameters was double encoding when using Indy version included with Rad Studio 10.3 or previous versions.
 [*] : Fixed Bug SChannel, memory was modified after the object was destroyed. (Thanks to Anders to let me know).
 [*] : Fixed some SChannel Memory Leaks when destroying TsgcWebSocketClient.
 [*] : Fixed Bug installing sgcWebSockets package in Rad Studio (Delphi and CBuilder), components were only visible in Delphi Personality.
 [*] : Fixed Bug SocketIO Client, if TsgcWebSocketClient was configured with a proxy, the HTTP request to get the session was executed without using the proxy.
 [*] : Fixed Bug TsgcWebSocketClient, Thread-lock when openSSL = TLS1.3 and immediately after setting Active := True, the property Active was evaluated.



## 4.5.2: 2021 September

 [+] : Added support for Rad Studio 11 Alexandria.
 [+] : New Component TsgcTURNServer, implements the STUN/TURN Server Protocol.
 [+] : New Component TsgcTURNClient, implements the STUN/TURN Client Protocol.
 [+] : New Demo which shows how use TURN Server and Client, is located in folder "35.P2P\03.TURN".
 [+] : New Component TsgcWSAPI_ThreeCommas, it's a crypto trading bot.
 [+] : Improved TsgcHTTP_Cryptohopper:
       - New methods: SendSignal, SendTestSignal and GetSignalStats.
       - The class TsgcHTTPCTHopper has a new field "Strategy" which allows to set a strategy for the hopper.
 [+] : New Property "ConnectHeaders" in STOMP Broker Clients, allows to send custom Headers when client connects to server.
 [+] : New Demo which shows how use DevExtreme DataGrid and sgcWebSockets library, the demo is located in folder "04.WebSocket_Other_Samples\07.DevExtreme_Grid"

 [*] : Fixed Bug TsgcWebSocketClient when running in a secondary thread and using openSSL libraries.
 [*] : Fixed Memory Leak on TsgcWebSocketHTTPServer when sending the HTTP response as a Binary object.
 [*] : Fixed Memory Leak using IOCP on Indy WebSocket Server. (Thanks to Anders to let me know).
 [*] : Fixed Bug MQTT Protocol, from Delphi 7 to 2009, the messages were not sent UTF8 encoded.
 [*] : Fixed Bug UDP Client, when reading a new message, the PeerIP and PeerPort was not set.
 [*] : Fixed Bug Binance API Client, error EConvertError when calling NewOCO method.
 [*] : Fixed Bug Binance API Client, the method CancelAllOpenOrders was calling the wrong method (Thanks to Stefano to let me know).
 [*] : Fixed Bug SQS Component encoding/decoding special characters (Thanks to Erik to let me know).
 [*] : Fixed Bug compiling under Linux64.

 [/] : Method sgcWebSocket_Helpers.sgcContainsText moved to sgcBase_Helpers.sgcContainstText.
 [/] : STUN Server Event OnSTUNRequestSuccess has been modified.
 [/] : STUN Server Event OnSTUNRequestError has been modified.
 [/] : STUN Client Event OnSTUNResponseSuccess has been modified.
 [/] : STUN Client Event OnSTUNResponseError has been modified. 
 [/] : Telegram, RCON and Cryptohopper clients have been moved from unit sgcWebSocket_APIs to sgcLibs.




## 4.5.1: 2021 July

 [+] : New Component TsgcLib_RCON, is a TCP/IP-based communication protocol which allows console commands to be issued to the server.
 [+] : New Demo which shows how to use the RCON Client, is located in the folder "50.Other\02.RCON".
 [+] : New Component TsgcHTTP_Cryptohopper, it's a crypto trading bot and portfolio manager. 
 [+] : New Demo which shows how to use the CryptoHopper Client, is located in the folder "50.Other\03.Cryptohopper". 
 [+] : Improved Binance Futures API, new method "PlaceTrailingStopOrder", places a new Trailing Stop Order to Binance Future Server.
 [+] : Improved SChannel, new property "CipherList" in TLSOptions.SChannel_Options, which allows to set the cipher list used to connect to a secure server. Example: CALG_AES_256:CALG_AES_128
 [+] : Improved SChannel, new method "GetInfo" allows to get the connection info properties like Transport, Cipher, Exchange...
 [+] : Improved TsgcWebSocketClient, WebSocket redirections are now supported by websocket client.

 [*] : Fixed Bug compiling CBuilder package, "CryptStringToBinaryW" not found.
 [*] : Fixed Bug MQTT Protocol and WatchDog.Attempts > 0, after a reconnection, the internal Attempts count value was not cleared.
 [*] : Fixed Bug MQTT Protocol, when QoS = mtqsExactlyOnce, after receiving a PubRel message, the PubComp reply was not sent.
 [*] : Fixed Bug MQTT Protocol, when QoS = mtqsExactlyOnce, the stored message was not deleted when PUBCOMP message was received. 
 [*] : Fixed Bug OnException event when notifyEvents = neAsynchronous, in some cases the Exception parameter was already destroyed.
 [*] : Fixed Bug Binance Futures API, when calling ChangeInitialLeverage returns the error "mandatory parameter timestamp was not sent".
 [*] : Fixed Bug WebRTC wasn't working using HTTP/2 as protocol.
 [*] : Fixed Bug connecting to Apple APNs using SChannel.
 [*] : Fixed Bug WatchDog, if the client was disconnected and set Active = False, the watchdog never stops if WatchDog.Attempts = 0.
 [*] : Fixed Bug Clearing internal Ping List, an access violation can happen in some cases.
 [*] : Fixed Bug STUN Server, the magic cookie was not included in the response message.
 [*] : Fixed Bug Bug Binance API, StartTime and EndTime parameters have been updated from Integer to Int64.
 [*] : Fixed Bug HTTP.SYS Server, when Asynchronous = True and the message sent size was more than 500KB an internal error was raised and the connection was closed.
 [*] : Fixed Bug SignalR Client, when the SignalR Server is listening in a URL with parameters the client cannot connect to server.




## 4.5.0: 2021 June

 [+] : New Component TsgcSTUNServer, implements the STUN Server Protocol providing a service to discover the mapped IP Address and port number.
 [+] : New Component TsgcSTUNClient, implements the STUN Client Protocol.
 [+] : New Demo which shows how use STUN Server and Client, is located in folder "35.P2P\02.STUN".
 [+] : New Component TsgcWSAPI_FTX, client component with support for FTX Broker Crypto trading. Supports: 
       - WebSocket Public and Private Channels.
	   - REST Public and Private Endpoints. 
 [+] : New property "BoundPortMin" and "BoundPortMax" in TsgcWebSocketClient, allows to set the min and max local port used by websocket client.
 [+] : New property "LingerState" in TsgcWebSocketClient, allows to reset a socket connection where LingerState = 0. By default the value is -1, which means the connection will be closed gracefully.
 [+] : Modified Publish method of Google PubSub, now has a new parameter called "aOrderingKey" where you can set the name of the attributes which is the key. 
 [+] : Improved HTTP.SYS Server, if Watchdog.Monitor is enabled server is SSL, the client monitor uses SChannel instead of OpenSSL.
 [+] : Improved Binance API, new property "TestNet", if enabled will connect to the Binance Demo Account.
 [+] : Improved Binance Spot API client component, new methods: CancelAllOpenOrders, PlaceMarketOrder, PlaceLimitOrder and PlaceStopOrder.
 [+] : Improved Binance Futures API client component, new methods: PlaceMarketOrder, PlaceLimitOrder and PlaceStopOrder.
 [+] : Improved WinHTTP WebSocket Client, implemented Connect and Disconnect methods to wait till client is connected/disconnected from server.
 [+] : Improved WinHTTP WebSocket Client, implemented Start and Stop methods which connect/disconnect from server using a secondary thread avoiding freezing the main thread.
 [+] : Improved Telegram API, method GetSupergroupMembers now can be filtered by Administrator, Bots, Contacts...
 [+] : Improved OAuth2 Server, new method "AddToken" allows to recover issued tokens when the OAuth2 server is restarted.

 [*] : Fixed Bug Google PubSub, if the published messages have attributes, the attributes weren't double quoted.
 [*] : Fixed Bug HTTP.SYS Server, the CustomHeaders set in the HTTP Response were not included in the HTTP Response Headers.
 [*] : Fixed Bug HTTP.SYS Server, the ContentStream was not included in the HTTP Response Body.
 [*] : Fixed Bug when Options.RaiseDisconnectException was true, the event was raised in the context of the connection thread even if notifyEvents <> neNoSync.
 [*] : Fixed Bug compiling under FPC and ARM, there was a thread-lock using the latest indy version.
 [*] : Fixed Bug HTTP.SYS Server, the LogFile.FileName was not editable at design-time.
 [*] : Fixed Bug HTTP.SYS Server, memory leak when the connection was disconnected.
 [*] : Fixed Bug WinHTTP WebSocket Client (asynchronous = true) the buffersize was fixed instead of using ReceiveBufferSize property.
 [*] : Fixed Bug WinHTTP WebSocket Client (asynchronous = true) if there was an error during websocket handshake an unhandled exception was raised.
 [*] : Fixed Bug when TsgcWebSocketClient has attached some API, if the OnDisconnect internal event had an exception while processing, the event was not called.
 [*] : Fixed Bug Telegram API when Document.FileName has utf-8 characters.

 [/] : Renamed Property TsgcWebResponseHTTPAPI.CustomHeader to TsgcWebResponseHTTPAPI.CustomHeaders.
 [/] : Modified function PlaceStopOrder of Coinbase API Client.
 [/] : Modified Book Depth value "bde15" to "bde20".
 [/] : Renamed OAuth2 Server function "GetApp" to "GetAppByClientId".



## 4.4.9: 2021 May

 [+] : New property "HttpUploadFiles" in HTTP Servers (TsgcWebSocketHTTPServer and TsgcWebSocketServer_HTTPAPI). Allows to save the POST streams received as FileStreams so server can receive big files without getting out of memory exception.
 [+] : New Demo that shows how POST big Files and store in a file instead of memory using WebSocket HTTP Server.
 [+] : New Demo Apple Push Notifications, shows how send push notifications to apple devices using HTTP/2 and Certificates or JWT as authentication.
 [+] : New Component TsgcUDPClient, UDP client based on Indy library for UDP connections.
 [+] : New Component TsgcUDPServer, UDP server based on Indy library for UDP connections.
 [+] : New Demo which shows how use UDP Server and Client, located in folder "Demos\01.WebSocket_Quick_Start\11.UDP_Server_Client".
 [+] : Improved OAuth2 Client, now supports OAuth2 Client Credentials (for applications like daemons or service accounts). There is a new property called GrantType with the following values (auth2Code, auth2ClientCredentials).
 [+] : Improved OAuth2 Client Demo, new Configuration "Azure AD As Service" showing the use of new Client Credentials grant type.
 [+] : Improved OpenSSL_Options property, new property "LibPath", if has the value "oslpDefaultFolder" automatically calls IdOpenSSLSetLibPath and sets the default lib folder.
 [+] : Updated Indy for Lazarus to latest version.
 [+] : Update OpenSSL libraries 1.1.1 to latest version.

 [*] : Fixed Bug HTTP/2 Server sending Windows Update Frame.
 [*] : Fixed Bug OAuth2 Client error opening WebBrowser under MacOSX.
 [*] : Fixed Bug compiling sgcWebSockets under ios, error linking JWT openSSL methods. By default JWT is disabled under iOS, enable SGC_JWT_IOS in sgcVer.inc.
 [*] : Fixed Bug HTTP client was not setting the correct openSSL API value.
 [*] : Fixed Bug Loading openSSL 1.1 under OSX64.
 [*] : Fixed Bug HTTP.SYS Range Check Error when RangeChecking is enabled. 
 [*] : Fixed Bug SChannel if no certificate was found by issuer, the connection was closed.
 [*] : Fixed Bug TsgcWebSocketServer and TsgcWebSocketHTTPServer, if authentication was enabled an access violation was raised processing any request.
 [*] : Fixed Bug Binance Futures API calling method "GetPositionInformation", binance server was returning 404 error.
 [*] : Fixed Bug Google PubSub client, JSON message creading calling Publish Method with arguments was incorrect. (Thanks to Erik to let me know):

 [/] : Updated Binance Futures REST API, the method "GetAllLiquidationOrders" has been deleted because is not supported any more by Binance API.



## 4.4.8: 2021 April

 [+] : New Component TsgcHTTP_JWT_Client, allows to encode and sign JWT Tokens as Authentication Bearers in HTTP/1, HTTP/2 and WebSocket Client Components.
 [+] : New Component TsgcHTTP_JWT_Server, allows to decode and validate JWT Tokens as Authentication Bearers in HTTP/1, HTTP/2 and WebSocket Server Components.
 [+] : New Component TsgcWSAPI_Kraken_Futures, Kraken client component to get futures market data. Supports: 
       - WebSocket Public and Private Channels.
	   - REST Public and Private Endpoints.
 [+] : Improved Coinbase Pro API, now Rest API is fully supported, so you can trade: place market orders, limit orders, cancel orders, list orders...
 [+] : Improved Coinbase Pro API, WebSocket API now supports user channel.
 [+] : Improved Coinbase Pro API, New Property "SandBox" which allows to test trading account without real funds.
 [+] : Improved LogFile in WebSocket Server and Client components, now websocket messages are logged unmasked.
 [+] : Improved Telegram API, new Methods: GetBasicGroupFullInfo, GetSupergroupMembers and GetChatMember, allow to get members information of Basic and Super groups.
 [+] : Improved TsgcWebSocketHTTPServer, new property "Charset" where you can set the default Charset of DocumentRoot files served.
 [+] : Improved OpenSSL 1.1.1, reading certificates with password, now doesn't require enable the compiler define "SGC_OPENSSL_API_1_1" in IdCompilerDefines.inc
 [+] : Improved SSLOptions.OpenSSL_Options.ECDHE property of WebSocket Server, now if enabled adds a secure cipherlist for TLS 1.2.
 [+] : Improved Binance Client, if a message is received from Binance informing that ListenKey has expired, automatically requests a new ListenKey.

 [*] : Fixed Bug WebSocket protocol reading UTF8 message using Delphi 7 to 2009 and with latest indy version.
 [*] : Fixed Bug Google PubSub Client, messages were encoded as ASCII instead of UTF-8.
 [*] : Fixed Bug Binance API converting LocalTime to UNIX UTC Time.
 [*] : Fixed Bug HTTP/2 Client, Headers argument of OnHTTP2BeforeRequest event wasn't initialized.
 [*] : Fixed Bug HTTP/2 Server, detecting HTTP/2 protocol fails if buffer contains more than 1 frame.
 [*] : Fixed Bug OAuth2 Client, passing username/password returns an Access Violation assigning values to HTTP client. (Thanks to Peter to let me know).
 [*] : Fixed Bug Range Check Error (when RangeChecking is enabled in Compiler options) in HTTP/2 protocol.
 [*] : Fixed Bug converting Integer to array of bytes in HTTP/2 protocol.
 [*] : Fixed Bug HTTP/2 Client, openSSL libraries 1.0.2 were loaded instead of 1.1.1 when APIVersion = oslAPI_1_1.
 [*] : Fixed Bug HTTP/2 Client, event OnHTTP2GoAway, the parameter GoAway wasn't assigned when notifyEvents = neAsynchronous.
 [*] : Fixed Bug HTTP/2 Client, event OnHTTP2RSTStream, the parameter RSTStream wasn't assigned when notifyEvents = neAsynchronous.
 [*] : Fixed Bug TLS 1.3 and OpenSSL 1.1.1, by default set the minimum protocol to TLS 1.0 instead of TLS 1.2 

 [/] : Changed PSSL_CTX to Pointer, to allow both APIs: openSSL 1.0.2 (PSSL_CTX_1_0) and openSSL 1.1.1 (PSSL_CTX_1_01) 



## 4.4.7: 2021 February

 [+] : New Client Component TsgcWSAPI_Coinbase, Coinbase pro is an US-based crypto exchange. Trade Bitcoin (BTC), Ethereum (ETH), and more for USD, EUR, and GBP. Support for WebSocket API and REST API.
 [+] : Improved Demo 01.WebSocket_Quick_Start\02.WebSocket_Clients_APIs, a new Tab has been added to show how works Coinbase API.
 [+] : Improved Binance Futures API, new property FutureContracts which allows to trade with USDT or COIN futures.
 [+] : Improved Demo 01.WebSocket_Quick_Start\02.WebSocket_Clients_APIs, now Binance Futures allows to select USDT or COIN futures.
 [+] : New Demo 02.WebSocket_Protocols\09.Binance_Trade_Futures, shows how to place an order using Binance Futures API. 
 [+] : Improved WebSocket Client, new event "OnBeforeConnect" this method is called before the client tries to connect to server.
 [+] : Improved WebSocket Client, new event "OnBeforeWatchDog" allows to customize the Client before the client tries to reconnect to server.
 [+] : Improved TsgcWebSocketHTTPServer, new property HTTP2Options.AltSvc, if enabled informs to client that HTTP/2 is supported by server.
 [+] : Improved OAuth2 Client, LocalServer supports SSL/TLS connections (only professional and enterprise editions).
 [+] : Improved Telegram client, new method SendRichTextMessage with support for bold, italic, underline, strike and code formats.
 [+] : Improved Telegram client, new method GetChat which allows to get the data of a single chat (supported by user and bots).
 [+] : Improved Socket.IO API Client, added support for Socket.IO 3.* API.
 [+] : Improved HTTP/2 Client, when doing a Synchronous Request, the property Response saves the Headers and Content of the HTTP/2 Response.
 [+] : Improved HTTP/2 Client, SChannel is now supported.
 [+] : Improved SChannel, now supports the use of Certificates: using a Certificate in PFX format or a Certificate Hash thumbprint.
 [+] : New Client Component TsgcHTTP1Client (non-visual) which inherits from TIdHTTP Indy client HTTP and adds features like: TLSOptions (OpenSSL and SChannel), Log to file and Authentication.

 [*] : Fixed Bug compiling on CBuilder, error in sgcWebSocket_WinAPI unit ERROR_HTTP_INVALID_SERVER_RESPONSE.
 [*] : Fixed Bug compiling on CBuilder, ambiguity between _ULARGE_INTEGER and WebView2 _ULARGE_INTEGER, same for wrSignaled. (Thanks to Franz to let me know).
 [*] : Fixed Bug using SChannel as IOHandler and connecting through a Proxy Server. (Thanks to Anders to let me know).
 [*] : Fixed Bug "EVP_MD_CTX_Create is not a declared identifier" compiling with "SGC_OPENSSL_API_1_1" compiler directive enabled. (Thanks to Michael to let me know).
 [*] : Fixed Bug TsgcWebSocketClient getting the Active property value was sometimes slow or locked.
 [*] : Fixed Bug TsgcWebSocketClient ProxySocks connect directly to server instead of use Proxy Server.
 [*] : Fixed Bug Binance Rest API format of currency values wasn't properly set.
 [*] : Fixed Bug Binance error "TLSv1 alert protocol version" when sending a KeepAlive Request for UserStream. (Thanks to Wouter to let me know).
 [*] : Fixed Bug Binance Order type has been updated from Int32 to Int64.
 [*] : Fixed Bug Kraken Rest API format of currency values wasn't properly set.
 [*] : Fixed Bug TsgcWebSocketHTTPServer, DocumentRoot wasn't working when using HTTP/2 protocol.
 [*] : Fixed Bug HTTP/2 Client, when client cannot connect to server during a Synchronous request, the event OnHTTP2Exception was not called.
 [*] : Fixed Bug HTTP/2 Client error "Range out of Bounds" running under windows64.
 [*] : Fixed Bug HTTP/2 Client doing a Synchronous request insed a TTask method. (Thanks to Ralph to let me know).
 [*] : Fixed Bug HTTP/2 Server, connection was closed incorrectly trying to detect an invalid WindowUpdate value.
 [*] : Fixed Bug HTTP/2 reading single Frame in different tcp packets.
 [*] : Fixed Bug HTTP/2 Client memory leaks doing Synchronous requests.
 [*] : Fixed some compiler warnings.

 [/] : ProxyType property [pxSOCKS] has been deleted and splitted in 3 values [pxySocks4, pxySocks4A, pxySocks5]



## 4.4.6: 2021 January

 [+] : New Event OnBeforeForwardHTTP on Server Components, allows to forward an HTTP request to another server. (Thanks to Olaf for his suggestion).
 [+] : New Event OnAfterForwardHTTP on Server Components, allows to know the response from HTTP Forwarded Request.
 [+] : Improved TsgcWebSocketHTTPServer, now has support for HTTP/2 Server Push using PushPromiseAddPreLoadLinks method to configure the push promise files.
 [+] : Improved TsgcWebSocketHTTPServer, added support for HTTP/2 cookies.
 [+] : Improved TsgcWebSocketHTTPServer, new Property HTTP2Options.Events, configures if Connect/Disconnect events are called under HTTP/2 protocol (by default are disabled).  
 [+] : New Property ReadBufferSize in HTTP.SYS Server, allows to set the size of the read buffer, by default is 16384.
 [+] : Improved Telegram API, send bot messages with buttons (Callback and Url) is now supported.
 [+] : Improved Telegram API, a new event "OnNewCallbackQuery" has been added, allows to process which buttons have selected the users.
 [+] : Improved Google PubSub API, now supports service accounts using JWT as Authentication.
 [+] : Improved MQTT client, HeartBeat now supports Timeout, if after x time the client doesn't receive a response to the ping previously sent, it closes the connection automatically.

 [*] : Fixed Bug writing ALPN protocol when FastMM4 is enabled.
 [*] : Fixed Bug Out of Memory when HTTP/2 and FastMM4 are enabled reading internal Frames.
 [*] : Fixed Bug in Indy Servers, the ReadTimeOut value was not used after read socket data to check if there was more data to process.
 [*] : Fixed Bug TsgcHTTP2Client when received a RSTStream, the event wasn't assigned and an access violation was raised.
 [*] : Fixed Bug Azure IoT MQTT Client when passing a property with the "/" character, it wasn't encoded properly.
 [*] : Fixed Bug Access Violation when closing HTTP.SYS server (if SSL was enabled) under x64 and FastMM5 was enabled.
 [*] : Fixed Bug when assigning a thread-name under DEBUG, in some cases, the thread name was assigned to incorrect thread.
 [*] : Fixed Bug Basic Authorization was not read under HTTP/2 protocol if Authentication was not enabled.
 [*] : Fixed Bug Server HTTP/2 Protocol reading a Window_Update while Header Frame was not already processed.
 [*] : Fixed Bug HTTP/2 Protocol, connection window update was not updated and an error was raised closing connection.
 [*] : Fixed Bug HTTP/2 Protocol decoding latest header of Static table.
 [*] : Fixed Bug HTTP/2 Protocol receiving unexpected stream identifier in client component.
 [*] : Fixed Bug Google Calendar Client access violation when reading default reminders.
 [*] : Fixed Bug TsgcWebSocketClient if Options.CleanDisconnect = True and there was an error sending the close message, the disconnect event wasn't called.
 [*] : Fixed Bug TsgcWebSocketClient, avoid potential thread-lock when reconnecting to server if notifyEvents = neNoSync. (Thanks to Stefan to let me know).
 [*] : Fixed Bug TsgcWebSocketClient, avoid potential call to OnDisconnect event twice.
 [*] : Fixed Bug Memory Leak on Telegram Client.
 [*] : Fixed Bug SignalR client, invalid variant error if connects to a non SignalR server.
 [*] : Fixed Bug SignalR client, potential invalid variant error decoding ConnectionTimeout.
 [*] : Fixed Bug LogFile of TsgcWebSocketClient wasn't thread safe. (Thanks to Eddy to let me know).
 [*] : Fixed Bug TsgcWebSocketClient using TLS 1.3 sometimes an error was raised when connecting to server.

 [/] : TsgcWebSocketClient.FWSConnection is now cleared BEFORE OnDisconnect event is called.


## 4.4.5: 2020 December

 [+] : New Component TsgcHTTP_OAuth2_Server, server implementation of OAuth2 protocol, allows to Authorize and Issue Access Tokens to OAuth2 clients.
 [+] : New Demo which shows how enable OAuth2 on Server Components (is located in folder Demos\20.HTTP_Protocol\02.OAuth2_Authentication).
 [+] : Improved Azure IoT MQTT Client, now DeviceToCloud allows to send Properties in the Message (are key-value pairs).
 [+] : New Property HTTPClientOptions in TsgcHTTP_OAuth2_Client, allows to customize the HTTP Client when requests a new token.
 [+] : New Property BindingOptions in HTTP.SYS Server, allows to customize if server Configures the SSL Certificate when starts (requires admin rights) or not. By default is enabled.
 [+] : New Event "OnBeforeBinding" in HTTP.SYS Server, allows to customize the URLs will be reserved by Server.
 [+] : Improved TsgcWebSocketClient_WinHTTP, new property Options.FragmentedMessages which works like TsgcWebSocketClient.
 [+] : Improved TsgcWebSocketClient_WinHTTP, new event OnFragmented.
 [+] : New Property ConnectHeaders in TsgcWSPClient_STOMP, allows to send custom headers on connect method.

 [*] : Fixed Bug Invalid Pointer when NotifyEvents = neAsynchronous and CheckSynchronize was called while the event was processing. (Thanks to Dirk to let me know)
 [*] : Fixed Bug Processing Fragmented Messages, first fragmented was overwrited when second fragment arrived. (Thanks to Patrik to let me know)
 [*] : Fixed Bug TsgcWebSocketClient when there was a disconnection, internal threads were stopped, but this method was called several times in some cases.
 [*] : FIxed Bug potential Thread-Lock when NotifyEvents = neAsynchronous, connection was disconnected and there were messages pending to be processed.
 [*] : Fixed Bug Access Violation error executing method "Start" when Client/Server was already destroyed.
 [*] : Fixed Bug TsgHTTP_OAuth2, after receiving authorization code, state value was not compared against value send, now if is not equal returns an error.
 [*] : Fixed Bug Telegram Client, the read thread didn't start after connect to telegram servers.
 [*] : Fixed Bug Telegram Client, the Title of the chat message wasn't properly decoded. (Thanks to Hyeonwoo to let me know).
 [*] : Fixed Warnings compiling from Rad Studio XE8 to 10.1 Berlin
 [*] : Fixed Bug Indy Servers, if connection was already closed but Buffer had still data to process, the thread never ends and make use of full cpu.
 [*] : Fixed Bug HTTP.SYS Server, if OnHTTPRequest event wasn't set, there wasn't any response from server, now returns a 404 error.
 [*] : Fixed Bug HTTP.SYS Server decoding HTTP methods, only GET and POST were supported.
 [*] : Fixed Bug HTTP.SYS Server, memory leak when destroying a connection in TsgcWSMSG object.
 [*] : Fixed Bug HTTP.SYS Server, invalid pointer exception trying to free an object while disconnecting.
 [*] : Fixed Bug HTTP.SYS Server, when there was an error starting the server, the real error message wasn't raised to user.
 [*] : Fixed Bug in TsgcWSAPI_SocketIO component when initializing connection and ioAPI0 is selected as API (Thanks to Jean to let me know).
 [*] : Fixed Bug connecting when WriteTimeOut > 0 on none Windows OS, now this property only applies to Windows.

 [/] : TsgHTTP_OAuth2 component renamed to TsgcHTTP_OAuth2_Client.
 [/] : Unit sgcHTTP_OAuth.pas renamed to sgcHTTP_OAuth_Client.pas
 [/] : Unit sgcHTTP_OAuth2.pas renamed to sgcHTTP_OAuth2_Client.pas


## 4.4.4: 2020 November

 [+] : New Component TsgcHTTPGoogleCloud_Calendar_Client, allows to use Google Calendar API V3: get Calendars, events, synchronize with your own calendar...
 [+] : New Demo GoogleCalendar which shows the main features of Google Calendar Client.
 [+] : New method "PublishAndWait" in MQTT Client, this method allow to publish a message using mtqsAtLeastOnce or mtqsExactlyOnce and wait till message is processed by server.
 [+] : New method "SendAndWait_DeviceToCloud" in Azure IoT MQTT Client, sends a message from device to cloud and wait till server processes the request.
 [+] : New Property Authentication in TsgcHTTP2Client, allows to send HTTP/2 Requests using OAuth2 protocol as authentication.
 [+] : Improved HTTP/2 Server, ping and heartbeat are now supported.
 [+] : Improved Google PubSub client, new Events "OnAuthToken" and "OnAuthTokenError" allows to handle the OAuth2 event flow.
 [+] : Improved Google PubSub client, new Method "RefreshToken" allows to reconnect to an OAuth2 session.
 [+] : Improved Telegram Client, added support for proxies: HTTP, MTProto and Socks5. New methods to Add Proxies, Remove, Enable, Disable...
 [+] : New method "Restart" in Server Components, restart the server in a secondary thread.
 [+] : Improved WatchDog on Server components, a new property called Monitor, if enabled, a client will try to connect to server, if fails after the TimeOut set, the server is restarted automatically.

 [*] : Fixed Bug TsgcWebSocketClient and TLSOptions.IOHandler = iohSChannel, when closing connection an exception 10004 was shown. 
 [*] : Fixed Bug TsgcWebSocketClient and TLSOptions.IOHandler = iohSChannel, when destroying TsgcWebSocketClient if connection was active, a thread-lock occurs.
 [*] : Fixed Bug Azure IoT MQTT Client, OnMQTTPubAck wasn't be called when client receives an acknowledgement from server.
 [*] : Fixed Bug Server connections wasn't closed if OriginsAllowed not match the websocket origin client.
 [*] : Fixed Bug ServerSentEvent javascript code, contains invalid text.
 [*] : Fixed Bug compiling Custom Indy version, sgcIdStackVCLPosix was using IdCTypes instead of sgcIdCTypes.
 [*] : Fixed Bug HeartBeat, if there was an exception sending a ping, exception was not captured and was shown to user.
 [*] : Fixed Bug MQTT Client, if there was an exception while resending a message with Qos <> mtqsAtLeastOnce, exception was not captured and was shown to user.
 [*] : Fixed Bug MQTT Client, when publishing a Stream with Qos <> mtqsAtLeastOnce and not received an acknowledgment from server before timeout, when resend the message, payload was empty.
 [*] : Fixed Memory Leaks on Server Component when HTTP/2 is enabled.
 [*] : Fixed Bug HTTP/2 when the other peer send a InitialWindowSize settings update.
 [*] : Fixed Bug HTTP/2 Client, if during a Synchronous HTTP Request, there was a disconnection, client didn't stop wait a result.
 [*] : Fixed Bug HTTP/2 Server, if SETTINGS_INITIAL_WINDOW_SIZE was changed after HEADERS, the WindowSize was not adjusted properly.
 [*] : Fixed Bug Binance Spot User Stream API, if there was an error deleting internal ListenKey after a disconnection, the field was not cleared and can't reconnect.
 [*] : Fixed Bug WatchDog on Server Components, if the server was stopped manually, the WatchDog try to start server again instead of stop.
 [*] : Fixed Bug compiling sgcJSON_XSuperObject and sgcJSON_System with Delphi 10.4
 [*] : Fixed Bug WebSocket Indy Servers, if Options.ReadTimeOut = 0 the server make use of full cpu. Now the minimum value for ReadTimeOut = 1
 [*] : Fixed Bug Websocket Indy Servers, if server send a close packet and it's not received/processed by other peer, the connection make use of full cpu.

 [/] : TsgcHTTP2Client HTTP/2 Asynchronous methods, now are renamed to GetAsync, PostAsync, PutAsync...
 [/] : Demos now are grouped by categories.



## 4.4.3: 2020 October

 [+] : Initial support for HTTP/2 in TsgcWebSocketHTTPServer
       - New property HTTP2Options: allows to enable HTTP/2 protocol and configure initial settings.
 [+] : Improved Bittrex API component, now supports latest V3 API.
       - New Methods: Subscriptions to Balance, Orders, Candles, Trades...
	   - New Events: OnAuthenticated, OnHeartBeat, OnUnSubscribed...
 [+] : New Event OnBeforeHeartBeat on Client and Server components, allows to customize HeartBeat behaviour.
 [+] : New Non-Visual component TsgcWebBrokerBridgeRequestHandlerHTTP2, it's a server replacement for DataSnap WebBrokerBridge with support for HTTP/2 Connections.
 [+] : New Property SignatureV4 on Amazon IoT MQTT Client, allows to connect using port 443 and don't make use of certificates.
 [+] : New Property CustomAuthentication on Amazon IoT MQTT Client, allows to connect using port 443 (over TCP or WebSockets) and authenticate using URL Parameters or Header Fields.
 [+] : New Properties on Amazon and Azure IoT MQTT Clients.
       - MQTTHeartBeat: allows to send a ping automatically every X seconds.
       - WatchDog: allows to reconnect automatically after an undesired disconnection.
       - LogFile: allows to log protocol messages in a file for debug purposes. 
 [+] : New Property MQTTAuthentication on Amazon IoT MQTT client, allows to set the username and password when connects to server.
 [+] : New Property SAS.Expiry on Azure IoT MQTT Client, allows to set the time in minutes before the SAS Token expires.
 [+] : Improved HTTP/2 demo, a new server has been added for performance testing.
 [+] : Improved Server Chat Demo to show how enable HTTP/2 connections.

 [*] : Fixed Access Violation TsgcWebSocketClient when TLS is enabled reading bytes from socket.
 [*] : Fixed Access Violation when WebSocket server uses SSL and is disconnecting.
 [*] : Fixed Bug Socket.IO, connection was closed by a HeartBeat timeout.
 [*] : Fixed Bug Reading Compressed Frame when Compression was enabled.
 [*] : Improved Memory Usage when Compression is enabled.
 [*] : Fixed Bug TsgcHTTP2Client high use of cpu while idle.
 [*] : Fixed Bug TsgcHTTP2Client when switching to another server and request was asynchronous, the connection was frozen.
 [*] : Fixed Bug Azure IoT MQTT Client, when reconnect using watchdog, the SAS token was not set properly.
 [*] : Fixed Bug Dataset Protocol when formatsettings were different between peers.
 [*] : Fixed Bug SignalRCore Client, high consume cpu while waiting a response from server.
 [*] : Fixed Bug TsgcWebSocketServer/TsgcWebSocketHTTPServer, high consume cpu when IOCP was enabled.
 [*] : Fixed Bug TsgcWSServer_HTTPAPI_WebBrokerBridge when assigning a Stream response.

 [/] : Bittrex API Client Component has changed several methods and events due to update to latest API V3.



## 4.4.2: 2020 September

 [+] : New Component TsgcHTTP2Client, fully featured HTTP/2 client (*Requires custom Indy version). Main features supported:
       - Supports All Rad Studio Personalities (windows, MacOSX, Android, iOS and Linux)
	   - Can work in fully Asynchronous mode or blocking mode.
	   - Supports Multiplexed streams.
       - Server Push.
	   - Partial Responses.
	   - HeartBeat, Automatic Reconnection ... and more.
 [+] : Improved Telegram API Component, added support for iOS64.
 [+] : New Component TsgcWSAPI_Binance_Futures, Binance client component to get futures market data. Supports: 
       - WebSocket Market Streams
	   - Account / Trade Endpoints
	   - User Data Streams
 [+] : Improved Performance when queues are enabled, now if there is no items in the queue thread isn't unlocked/locked. (Thanks to Michael for suggestion).

 [*] : Fixed Bug Telegram Component was not installed under Lazarus + Linux.
 [*] : Fixed Bug MQTT Protocol can't connect to MQTT Broker (only affects to Delphi 2009).
 [*] : Fixed Bug TsgcWebSocketClient_WinHTTP, when Async = True, trying to send a message just after client connects always fails.
 [*] : Fixed MemoryLeak using ALPN protocol.
 [*] : Fixed Bug in Static OpenSSL unit, some methods were incorrectly defined. (Thanks to Sï¿½bastien for his patch). 
 [*] : Fixed Bug Discord API, sending HTTP Post without UTF8 Encoding, returns a HTTP error. (Thanks to Adriaan for his patch).



## 4.4.1: 2020 July

 [+] : Improved Telegram API Component, added support for Android64.
 [+] : New property "DatabaseDirectory" in Telegram Client. Allows to set the directory where is the TDLib database.
 [+] : Improved Telegram Demo to ask user for a password if telegram component requires it.
 [+] : Improved speed reading websocket data (requires Delphi 2010+) applies to server and client components.
 [+] : Threads now are identified by classname or classname + Connection.Guid while Debug is active.
 [+] : New Property TimeOut in Indy IOCP Server, allows to set the max timeout closing server threads.
 [+] : Updated OpenSSL Custom Indy, added X509_verify_cert_error_string to be able to retrieve cert error. (Thanks to Sï¿½bastien for his patch).
 [+] : Improved Dataset Protocol, there is a new property "FormatSettings" to set the format settings of float and datetime fields (avoiding different format settings between peers).
 [+] : Added support for ALPN (Application-Layer Protocol Negotiation) when SChannel is set in TsgcWebSocketClient.
 [+] : New property "Path" in Socket.IO API. Allows to set custom path before connecting to socket.io Server. 


 [*] : Fixed Bugs Compiling CBuilder 2010.
 [*] : Fixed Bug Rad Studio 10.4 destroying objects in nextgen compilers.
 [*] : Fixed Bug compiler config file wasn't including telegram component.
 [*] : Fixed Bug MQTT 5.0 API reading PubACK, PubREC, PubREL, PubCOMP Properties.
 [*] : Fixed Bug MQTT 5.0 Calling publish method and passing properties as parameter.
 [*] : Fixed Bug Indy Server + IOCP, access violation closing connection.
 [*] : Fixed Bug Indy Server + IOCP, exception "connection closed gracefully" was showed to end-user.
 [*] : Fixed Bug Indy Server + IOCP, memory leaks have been removed.
 [*] : Fixed Bug TsgcWebSocketClient.Connect, if remote peer was not available, an exception was raised.
 [*] : Fixed Bug MQTT Client Protocol, when watchdog is enabled and Attempts value is greater than zero, client was trying to reconnect more times than the attempts value.
 [*] : Fixed Bug OpenSSL Custom Indy, for openssl 1.1.1 use EVP_MD_CTX_new and EVP_MD_CTX_free. (Thanks to Sï¿½bastien for his patch).
 [*] : Fixed Bug OpenSSL Custom Indy, changed wrong name for sk_pop_free and added some functions available for static linking. (Thanks to Sï¿½bastien for his patch).
 [*] : Fixed Bug Compiling sgcWebSockets + Custom Indy under Linux. (Thanks to Hans for his patch).
 [*] : Fixed Bug TsgcWebSocketClient when Server sends a Sub-protocol which client has not requested.
 [*] : Fixed Bug TsgcWebSocketClient_WinHTTP, when Async = True and TLS is enabled, client cannot connect to server.
 [*] : Fixed Bug Presence Protocol, if while disconnecting, a member was not found and exception was raised. (Thanks to Michael to let me know).
 [*] : Fixed Bug Intraweb Client sending a message with Intraweb XV.
 [*] : Fixed Bug Thread Lock while Client Disconnecting when TLS is enabled with latest Indy version.
 [*] : Fixed Bug TsgcWebSocketClient_WinHTTP, binary messages were not read properly in the latest versions of Delphi / CBuilder.
 [*] : Fixed Bug Azure IoT Client, it couldn't connect depending of Timezone configuration.
 [*] : Fixed Bug Telegram component, SetTDJsonPath was not set as public method.
 [*] : Fixed Bug Presence Protocol Javascript sending characters like double quote in json messages.
 [*] : Fixed Demo Socket.IO, it wasn't working because server url was changed.

 [/] : Deleted Deprecated TsgcWebSocketClient_SocketIO. Now socket.io is only available as an API.
 [/] : Changed Binance HTTP Enumerations to avoid conflict with WebSocket Enumerations.
 [/] : Changed Kraken HTTP Enumerations to avoid conflict with WebSocket Enumerations.


## 4.4.0: 2020 June

 [+] : Added support for Rad Studio 10.4 Sydney.
 [+] : Improved Telegram API Component, added support for OSX64.
 [+] : Improved Telegram API Component, added support for Linux64.
 [+] : Improved Telegram API Component, use SetTDJsonPath to set the path of tdjson library.
 [+] : New Telegram Demo built with Firemonkey.
 [+] : Improved Dataset Protocol, added a new value to UpdateMode, "upRefreshAll", if selected, every time there is a dataset change, instead of edit dataset, it updates (useful when server and clients share the same database).
 [+] : New Property TLSOptions.VerifyDepth for Server and Client components, is the maximum number of intermediate certificate issuers (default value is zero).
 [+] : New Coturn server is now provided as a compiled console application for windows. Coturn is a STUN/TURN server for WebRTC protocol.
 [+] : Improved WAMP 1.0 Protocol, now implements progress calls. A client request a server method, and server returns response in several results. WAMP Demo has been updated to show how works.
 [+] : Improved Ping method, if ping is called manually, now you can pass the string of the ping message.
 [+] : Improved Server Plain TCP Connections, if HeartBeat is enabled, it will send a message to maintain connection.
 [+] : New Demo IOCP, which shows how Indy IOCP Simple Server works.
 [+] : New Event OnTCPConnect in Indy Server, this event is called after a TCP Connection and before WebSocket HandShake.

 [*] : Critical Bug, 4.3.7 version introduced a bug when NotifyEvents is neAsynchronous or neSynchronous, when several messages were received at the same time, the events were not dispatched correctly and the messages become corrupted.
 [*] : Fixed Bug Telegram Client, error parsing telegram message, MessageId was defined as Integer instead of Int64.
 [*] : Fixed Bug Custom Indy + OpenSSL 1.1, if certificate has a password, it can't be loaded. Fix requires enable in IdCompilerDefines.inc, compiler directive SGC_OPENSSL_API_1_1.
 [*] : Fixed Bug Custom Indy, error compiling when OPENSSL_NO_MD4 or OPENSSL_NO_MD5 compiler defines were enabled. (Thanks to Sï¿½bastien to let me know).
 [*] : Fixed Bug TsgcWebSocketServer_HTTPAPI, Built-in html files were not server if SSL was enabled.
 [*] : Fixed Bug TsgcWebSocketServer_HTTPAPI, if Authentication was enabled, sometimes request was not processed correctly.
 [*] : Fixed Bug TsgcWebSocketServer_HTTPAPI, an internal buffer wasn't correctly initialized. (Thanks to David to let me know).
 [*] : Fixed Bug TsgcWebSocketClient_WinHTTP, when winhttp.dll was dynamically loaded, after call WriteData method, an error 87 (Invalid Parameter) was returned.
 [*] : Fixed Bug TsgcWebSocketClient_WinHTTP, internal Handle was not cleared. (Thanks to David to let me know).
 [*] : Fixed Bug TsgcWebSocketClient_WinHTTP, if Asynchronous was enabled, connection was not initialized properly.
 [*] : Fixed Bug TsgcWebSocketClient_WinHTTP, exception closing connection.
 [*] : Fixed Bug Installing sgcWebSockets for Lazarus on Linux, some units had invalid name (linux is case sensitive).
 [*] : Fixed Bug Installing sgcWebSockets for Lazarus on Linux, folder with Indy units had invalid name (linux is case sensitive).


## 4.3.7: 2020 May

 [+] : New Component TsgcTDLib_Telegram, Allows to build Telegram Clients using TDLib JSON library.
 [+] : New Demo "Telegram" which shows how connect to telegram API, send a Text message, receive text messages, available chats...
 [+] : Improved Kraken API Component, now WebSocket API supports private channels. Requires an API Key and API Secret from Kraken Account.
 [+] : Improved Kraken API Component, now REST API is supported (allows to create orders, cancel orders, get account information using HTTPs as protocol).
 [+] : Improved Kraken API Component, now HTTP requests can be stored in a log file.
 [+] : Updated Client Demo to show Kraken improvements.
 [+] : New Property "Intents" in Discord API Components, allow to filter which events are received (by default all).
 [+] : New Property TCPKeepAlive in TsgcWebSocketClient and TsgcWebSocketServer, allows to enable keep-alive on TCP socket level, to try to detect dropped connections (like cable unplugged).
 [+] : Improved events dispatch when notifyEvents = neAsynchronous to prevent errors (Requires Rad Studio 2010+).
 [+] : Improved Google Pub/Sub component, there are 3 new properties to customize local listening server (LocalIP, LocalPort, RedirectURL).

 [*] : Fixed Bug in TsgcWSAPI_Pusher, private and presence channel didn't work if OnPusherConnect event was not set. (Thanks to Ozzie to let me know).
 [*] : Fixed Bug compiling in Lazarus for Ubuntu, there was an error in Interfaced Component in JSON unit. (Thanks to Moctezuma to let me know).
 [*] : Fixed Bug Discord API, reconnecting after a disconnection from server, was not handled properly.
 [*] : Fixed Bug reading ALPNProtocol OnDisconnect event.
 [*] : Fixed Bug Access Violation on TsgcWebSocketClient calling method Connect and the server doesn't accept connection.
 [*] : Fixed Bug TsgcWebSocketClient sometimes return Active property True while it was already disconnected from server.
 [*] : Fixed Bug installing sgcWebSockets package on CBuilder 2010.
 [*] : Fixed Bug Protocol Clients, access violation when disconnecting in some cases.
 [*] : Fixed Bug Protocol Clients, trying to reconnect it may raise an access violation.
 [*] : Fixed Bug WebSocket Server + IOCP and destroying server, an exception was shown to user if there were active connections.
 [*] : Fixed Bug WebSocket Server + IOCP sometimes an exception "List index out of bounds" when disconnecting all active connections. (Thanks to Orhan to let me know).
 [*] : Fixed Bug TsgcWebSocketClient if watchdog executes in a secondary thread while client is destroying, an access violation appears. (Thanks to Dirk to let me know)
 [*] : Fixed Bug WAMP Server List Index out of bounds in some cases processing a Call Request.
 [*] : Fixed Bug WAMP Server Access Violation accessing an internal shared object.
 [*] : Fixed Bug Client Protocol Subscription events, don't use notifyEvents property of component and always dispatch events asynchronous.
 [*] : Fixed Bug Trials for CBuilder 10.2 and 10.3 a path was missing and package wasn't built.
 [*] : Fixed Bug HeartBeat.Timeout, depending on the Interval and Timeout values, connection was wrong closed.


## 4.3.6: 2020 April

 [+] : New Component TsgcHTTPGoogleCloud_PubSub_Client, Google Cloud Pub/Sub API provides messaging between applications and is designed to provide reliable, many-to-many, asynchronous messaging between applications.
 [+] : New Demo "Google/PubSub" which shows how connect to Google Cloud Pub/Sub API and create topics, subscriptions, publish messages, pull from queue...
 [+] : Improved Binance API Component, now allows to subscribe / unsubscribe channels when a connection is active.
 [+] : Improved Binance API Component, now user data stream is supported, requires an API Key to get: account, balance and orders updates.
 [+] : Improved Binance API Component, now REST API is supported (allows to create orders, cancel orders, get account information using HTTPs as protocol).
 [+] : Improved Binance API Component, now HTTP requests can be stored in a log file.
 [+] : Binance Demo has been updated to show changes.
 [+] : New Event Discord API component, OnDiscordResumed, is called after a session has been resumed.
 [+] : New Property WriteTimeOut in Server and Client Components.
 [+] : New Property LocalServerOptions.RedirectURL in OAuth2, allows to set a redirect url (example: http://localhost/oauth/)

 [*] : Fixed Bug MQTT 5.0 when ConnectProperties was enabled, connection was closed after connect.
 [*] : Fixed Bug SGC Client Protocol, potential thread-lock reading/writing socket data.
 [*] : Fixed Bug Dataset Client Protocol, potential thread-lock reading/writing socket data.
 [*] : Fixed Bug TsgcWebSocketClient when WatchDog try to reconnect, if there is an exception now is captured and raised OnException event.
 [*] : Fixed Bug HeartBeat Timeout, after first validation, thread was terminated and not works until reconnect.
 [*] : Fixed Bug OnUnknownAuthentication event was not published for TsgcWebSocketServer component.
 [*] : Fixed Bug TsgcWebSocketHTTPServer when IOCP is enabled, when server is stopped, if there are connections alive, an unhandled exception message was shown to user.
 [*] : Fixed Bug TsgcWebSocketServer / TsgcWebSocketHTTPServer, after calling TsgcWSConnection.Close method, thread connection enter in non-stop bucle.
 [*] : Fixed Bug SignalR API Component, if cannot connect to server, exception was not catched.

 [/] : Renamed methods from Binance API component: AddAggregateTrades --> SubscribeAggregateTrades, RemoveAggregateTrades --> UnSubscribeAggregateTrades...
 [/] : Renamed Property LocalServerOptions.Host property in OAuth2 component, now is LocalServerOptions.IP.



## 4.3.5: 2020 March

 [+] : New Component TsgcHTTPAWS_SQS_Client, Amazon SQS is a fully managed message queues for microservices, distributed systems, and serverless applications.
 [+] : New Component TsgcWSAPI_Discord, Discord is one of the most popular communication tools for online gaming and streaming. (Thanks to Adriaan for his help).
 [+] : New Demo "Amazon/SQS" which shows how connect to Amazon SQS service and create queues, send and receive messages, get queues...
 [+] : Updated Client Demo to show how Discord Gateway API works.
 [+] : New Property in Socket.IO API "EncodeParameters", if enabled, encode url parameters of http get session.
 [+] : New event in WAMP 2.0 Protocol, OnWAMPChallenge: when server requires authentication, in this event "secret key" can be set.
 [+] : Updated URL property of TsgcWebSocketClient, now accepts "tcp" connections, so you can pass a url like this: "tcp://127.0.0.1", so will use TCP instead of websocket as protocol.
 [+] : New FMXMQTT demo which shows how MQTT client works in FMX (windows, mac os, linux64...)
 [+] : New SignalR demo showing how connect to c# signalr server.
 [+] : Improved internal HTTPs calls for APIs and Protocols clients, now https requests take the same properties than TLSOptions of TsgcWebSocketClient.

 [*] : Fixed Bug Snapshots demo, there was a memory leak creating image in web browser client side.
 [*] : Fixed Bug Published field 'CertStatus' not a class or interface type. (Thanks to Mark to let me know).
 [*] : Fixed Bug in OpenSSL 1.1.1 and iOS, cannot load library.
 [*] : Fixed Bug WAMP 2.0 Protocol, Subscribe method always send option parameter with default value, now Subscribe method has a new parameter called "Options".
 [*] : Fixed Bug compiling Indy Beta for Android 64.
 [*] : Fixed Bug WatchDog was not working for SignalR and SignalRCore APIs.
 [*] : Fixed Bug MQTT and plain TCP protocol, error parsing multiple messages (using websocket as protocol, worked well).
 [*] : Fixed Bug WebSocketServer with IOCP, if client disconnects with Options.CleanDisconnect = False, server doesn't fire OnDisconnect event.



## 4.3.4: 2020 February

 [+] : New Component TsgHTTP_OAuth2, this protocol allows third-party applications to grant limited access to an HTTP service, either on behalf of a resource owner or by allowing the third-party application to obtain access on its own behalf.
 [+] : New Property in TsgcWebSocketClient component, "Authentication.Token.OAuth" allows to link to a TsgcHTTP_OAuth2 and obtain an access token before websocket client connects to server.
 [+] : New Demo "OAuth2" which shows how connect to get OAuth2 credentials from Google API.
 [+] : New Event "OnSSLVerifyPeer" in TsgcWebSocketClient, allows to verify with more detail certificates.

 [*] : Fixed Bug in DoUnRegisterProtocol method, an Access Violation was raised calling it. (Thanks to Alessandro to let me know).
 [*] : Fixed Bug in OpenSSL 1.1.1 when VerifyCertificate was enabled. (Thanks to Mathieu to let me know).



## 4.3.3: 2020 January

 [+] : Added support for IOCP Indy Server (Websocket and HTTP Servers). There is a new property called IOHandlerOptions where you can select which IOHandler user (indy default or IOCP for Windows). *Requires custom Indy version (Beta).
 [+] : Updated Trial for Lazarus to version Lazarus 2.0.6.

 [*] : Fixed Bug Client Component, when receives a Close Frame, sometimes memory becomes corrupted (Thanks to Michael to let me know).



## 4.3.2: 2019 December

 [+] : Added support for Android 64bits in Rad Studio 10.3.3 Rio.
 [+] : Added support for OpenSSL 1.1.1 for Indy based components. *Requires custom Indy version (Beta)
 [+] : New Event OnSSLALPNSelect in TsgcWebSocketServer and TsgcWebSocketServerHTTP. *Requires custom Indy version (Beta)
 [+] : Added Support for ALPN (Application-Layer Protocol Negotiation) for Server and Client components based on Indy. *Requires custom Indy version (Beta)
 [+] : New Property "Port" in TsgcIoTAmazon_MQTT_Client, by default uses port 8883. If port is 443, uses ALPN automatically to connect. *Requires custom Indy version (Beta)
 [+] : New Property "ECDHE" in OpenSSL_Options of Server component, allows to fix chrome warning when using RSA with TLS 1.2
 [+] : Updated Demo Chat to show the use of OpenSSL API 1.0 and 1.1.

 [*] : Fixed Bug compiling XE8 package for OSX.
 [*] : Fixed Bug SGC Protocol, when server publish a message in a channel with qosLevel1 or qosLevel2, message never was sent to client.



## 4.3.1: 2019 October

 [+] : Added support for MQTT 5.0.
 [+] : Added support for HTTP Server API in CBuilder.
 [+] : Added support for TsgcWebSocketClient_WinHTTP in CBuilder.
 [+] : Added support for SChannel in CBuilder.
 [+] : New property Authorization Token for TsgcWebSocketClient, Bearer Tokens are now supported by websocket client.
 [+] : By default, when component request HMACSHA256 uses openssl libraries. Now, for Delphi 10 or greater, if there is no openssl library, uses System.Hash unit to calculate hash. (Thanks to Dirk to let me know)

 [*] : Fixed Bug MQTT Protocol, when a binary packet contains more than one mqtt message, only first message was processed.
 [*] : Fixed Bug MQTT Protocol sending UTF8 characters of length > 1.
 [*] : Fixed Bug MQTT Protocol, when using plain TCP connections, sometimes packets were not read properly.
 [*] : Fixed Bug when installing library in Rad Studio (Delphi and CBuilder), CBuilder projects raise linking errors.
 [*] : Fixed Bug in TsgcWebSocketClient if SChannel selected. When client disconnects, exception object was corrupted if Asynchronous property was selected.
 [*] : Fixed Bug in TsgcWebsocketServer_HTTPAPI, access violation trying to access to IP property value.
 [*] : Fixed Bug in TsgcWebsocketServer_HTTPAPI, OnShutdown event was not called after calling Active := False.
 [*] : Fixed Bug in Server Broker Component, when it was attached to a server but connection uses other subprotocol, all messages were encapsulated in broker protocol.
 [*] : Fixed Bug in SignalR API, when trying to negotiate connection, if ConnectionTimeout property wasn't returned by server, client raises an error and doesn't continue negotiation.

 [/] : Now HTTP Server API is compiled using dynamic linking, compile using "SGC_HTTPAPI_STATIC" if you need static linking (CBuilder only supports dynamic linking).
 [/] : Now TsgcWebSocketClient_WinHTTP is compiled using dynamic linking, compile using "SGC_WINHTTP_STATIC" if you need static linking (CBuilder only supports dynamic linking).
 [/] : Now SChannel is compiled using dynamic linking, compile using "SGC_SCHANNEL_STATIC" if you need static linking (CBuilder only supports dynamic linking).
 [/] : MQTT OnConnect event, ReturnCode now is an Integer. Has 2 new parameters: ReturnReason and ConnectProperties.
 [/] : MQTT OnSubscribe event, TsgcWSSUBACK from aCodes parameter, QoS --> ReturnCode, Result --> ReturnReason. Has a new parameter: SubscribeProperties.
 [/] : MQTT OnUnsubscribe event, has 2 new parameters: Codes and UnsubscribeProperties.
 [/] : MQTT OnPublish event, has 1 new parameter: PublishProperties.
 [/] : MQTT OnPubACK event, has 3 new parameters: ReasonCode, ReasonName and PubAckProperties.
 [/] : MQTT OnPubRec event, has 3 new parameters: ReasonCode, ReasonName and PubRecProperties.
 [/] : MQTT OnPubComp event, has 3 new parameters: ReasonCode, ReasonName and PubCompProperties.
 [/] : MQTT OnDisconnect event, has 3 new parameters: ReasonCode, ReasonName and DisconnectProperties.



## 4.3.0: 2019 September

 [+] : Added support for OSX64 in Delphi 10.3.2
 [+] : New Client API TsgcWSAPI_KRAKEN, is a US-based cryptocurrency exchange.
 [+] : Added Support for Authentication using Tokens in SignalRCore API. Client demo has been updated to show how works.
 [+] : New Event OnUnknownAuthorization in TsgcWebSocketServer and TsgcWebSocketServerHTTP. Allows to handle authorization requests like bearer tokens.
 [+] : Added support for TLS 1.3 when SChannel is selected.
 [+] : New event, OnHTTPRequest in TsgcWSAPI_SocketIO, allows to add custom headers to HTTP request to get session id.
 [+] : New Property Parameters in TsgcWSAPI_SocketIO, allows to set connection parameters.
 [+] : Improved TsgcWSAPI_SocketIO, if server sets pingInterval greater than zero and HeartBeat is not enabled, now HeatBeat is enabled automatically using server parameters.
 [+] : New Property "IOHandler" in TsgcIoTAmazon_MQTT_Client and TsgcIoTAzure_MQTT_Client, allows to select OpenSSL or SChannel.
 [+] : ThreadPoolSize of TsgcWebsocketServer_HTTPAPI now can be greater than 64.
 [+] : Improved speed detecting if protocol is registered when broker component is attached.
 [+] : Improved speed reading JSON Message in Server Protocols, some unneeded locks have been removed.
 [+] : New field QueryParams in THttpServerRequest of HTTP API Server.
 [+] : New field Cookies in THttpServerRequest of HTTP API Server.
 [+] : New Event OnCommandRequest on TsgcWSServer_HTTPAPI_WebBrokerBridge component, when server gets a new http request, this event is called and here you can customize http response.

 [*] : Fixed Bug allocating an unnecessary array when creating a new TsgcWSConnection.
 [*] : Fixed Bug in TsgcWebsocketServer_HTTPAPI, there was a memory leak destroying HTTP connection.
 [*] : Fixed Bug TsgcWebSocketHTTPServer if client connection uses HTTP 0.9/1.0, connection thread never ends and increase cpu load (Thanks to Boris to let me know).
 [*] : Fixed Bug SGC Server Protocol, if PubRel message does not exists, discard message and inform to client.
 [*] : Fixed Bug, if SetAuthenticationCloseCode was called, close code was not sent if Options.CleanDisconnect = False;
 [*] : Fixed Bug compiling Lazarus for Linux, sgcWebSockets_Resources.ppu file not compatible.
 [*] : Fixed Bug sgcWebSocket_Server_WebBrokerBridge unit reference to a incorrect indy unit.
 [*] : Fixed Bug SignalRCore API, ConnectionId was not assigned properly and left empty.
 [*] : Fixed Bug SignalRCore API, if TLS was selected, TLSVersion from websocket client was not used for HTTPs connections and always use default version.
 [*] : Fixed Bug SocketIO API, if no active internet connection, exception was not catched.
 [*] : Fixed Bug Server Protocol Components, when server has high load, sometimes parameters as reference become corrupted.
 [*] : Fixed Bug Client Protocols when calling from different threads, json messages were corrupted.
 [*] : Fixed Bug Client SGC Protocol, acknowledgment with qosLevel2 were not processed.
 [*] : Fixed Bug Dataset Protocol, synchronize method was not processed if ApplyUpdates = False.
 [*] : Fixed Bug TsgcWSServer_HTTPAPI_WebBrokerBridge, if url has parameters, webpage was redirected to default page.
 [*] : Fixed Bug TsgcWebsocketServer_HTTPAPI, request didn't set any value in Headers parameter.
 [*] : Fixed Bug Reading Bytes with Indy components, reading large amount of bytes, sometimes socket hangs.
 [*] : Fixed Bug reading fragmented messages.

 [/] : TsgcNotifyObject renamed to TsgcWSNotifyObject
 [/] : TsgcObjectList renamed to TsgcWSObjectList
 [/] : Request object of TsgcWebsocketServer_HTTPAPI, now has QueryParams, Document now doesn't includes query parameters.


## 4.2.6: 2019 June

 [+] : Added SChannel support for WebSocket Client.
 [+] : New Property CertStoreName in TsgcWebsocketServer_HTTPAPI, allows to set the name of certificate store where is certificate.
 [+] : New properties in SSLOptions in TsgcWebSocketServer, allows to set TLS Version and VerifyCertificate.
 [+] : MQTT Client now accepts Client Identifiers with more than 23 characters.
 [+] : Update Client Demo to show how connect to AWS AppSync.
 [+] : New Property UserAgent in SocketIO API.

 [*] : Improved speed TsgcWebsocketServer_HTTPAPI, when connection doesn't requiere authorization.
 [*] : Fixed Bug Server SGC Protocol, error reading broker message, when TsgcWebSocketServer_HTTPAPI is attached.
 [*] : Fixed Bug Server File Protocol, error reading broker message, when TsgcWebSocketServer_HTTPAPI is attached.
 [*] : Fixed Bug Server Presence Protocol, error reading broker message, when TsgcWebSocketServer_HTTPAPI is attached.
 [*] : Fixed Memory Leak Presence Protocol (Server and Client), TsgcWSAckMessages were created and not destroyed.
 [*] : Fixed Bug compiling Lazarus for Linux, sgcWebSockets_Resources file is not found.
 [*] : Fixed Bug compiling Lazarus for Linux, sgcResources.res file is not found.
 [*] : Fixed Bug compiling Lazarus for Linux, Abstract methods cannot be called directly in sgcWebSocket_Server_Base.LockList method
 [*] : Fixed Bug connecting to a server behind CloudFlare proxy.


## 4.2.5: 2019 May

 [+] : New Event AfterConnect in TsgcWSAPI_SocketIO, this event is called after socket.io connection is successful and client can send messages to server.
 [+] : New Property Socket.IO Polling in TsgcWSAPI_SocketIO, disabling this property, client will connect directly to server using websocket as transport.
 [+] : Updated Bitstamp API to version 2.
 [+] : New Event OnCommandRequest on TsgcWSHTTPWebBrokerBridgeServer component, when server gets a new http request, this event is called and here you can customize http response.
 [+] : New Property ClearReceivedStreamsOnDisconnect on Files Protocol, if disabled, when reconnects, try to resume file download for qosLevel2.
 [+] : New Property ClearSentStreamsOnDisconnect on Files Protocol, if disabled, when reconnects, try to resume file upload for qosLevel2.
 [+] : New Property TCPEndOfFrameScanBuffer in TsgcWSConnection class, allows to define which method use to find end of message.
	eofScanNone: every time a new packet arrive, OnBinary event is called.
	eofScanLatestBytes: if latest bytes are equal to bytes added with AddTCPEndOfFrame method, OnBinary message is called, otherwise this packet is buffered
	eofScanAllBytes: search in all packet if find bytes equal to bytes added with AddTCPEndOfFrame method. If true, OnBinary message is called, otherwise this packet is buffered
 [+] : New Method AddTCPEndOfFrame in TsgcWSConnection class, if connection is plain TCP, allows to set which byte/s define the end of message. Message is buffered till is received completely.
 [+] : Updated File Protocol, now SendFile/BroadcastFile accepts FileId as parameter, if FileId is blank, will work as before, value will be assigned automatically.

 [*] : Fixed Bug Server Protocol searching channel subscriptions when channel is empty.
 [*] : Fixed Bug WriteAndWaitData method, doesn't wait in Android and iOS.
 [*] : Fixed Bug Ping with Timeout, doesn't wait in Android and iOS.
 [*] : Fixed Bug Connect method for client component, doesn't wait in Android and iOS.
 [*] : Fixed Bug Disconnect method for client component, doesn't wait in Android and iOS.
 [*] : Fixed Bug Internal Timer for QoS Level2, doesn't work after a reconnect.
 [*] : Fixed Bug Socket.IO client, if Heartbeat enabled and timeout > 0, connection always disconnect after timeout.
 [*] : Fixed Bug Server File Protocol, property files doesn't read assigned values and always use default.
 [*] : Fixed Bug File Protocol, if sending a file using qosLevel2, there was a disconnection, after reconnect, process won't continue.
 [*] : Fixed Bug MQTT Protocol decoding QoS for Publish messages.
 [*] : Fixed Bug MQTT Protocol reading Packet Identifier for Publish messages.
 [*] : Fixed Bug MQTT Protocol writing Packet Identifier when was greater than 255.
 [*] : Fixed Bug TsgcWebSocketServer_HTTPAPI, when a client send a POST method, content property was empty.
 [*] : Fixed Bug Detecting HTTP POST Header when version is 1.0.
 [*] : Fixed Bug Detecting WebSocket Header when client sends a POST with websocket headers.
 [*] : Fixed Bug during HTTP negotiation for BITTREX Component, now requires TLS 1.2 to connect to server.
 [*] : Fixed Bug SignalR API component, now HTTP negotiation takes TLS version from TLSOptions of TsgcWebSocketClient component.
 [*] : Fixed Bug CBuilder reading CleanDisconnect property, now this property is public instead of published for CBuilder.
 [*] : Fixed Bug File Server Protocol calling BroadcastFile method (abstract error) when HTTP API Server is attached.
 [*] : Fixed Bug File Server Protocol, list index out of bounds processing acknowledgment.



## 4.2.4: 2019 April

 [+] : New Component "TsgcIoTAzure_MQTT_Client", MQTT client to connect to Azure IoT Server Broker.
 [+] : New Client API TsgcWSAPI_FXCM, is a retail broker for trading on the foreign exchange market.
 [+] : New property TLSOptions in TsgcWebSocketClient, allows to set Certificates filenames, certificate password and TLS Version.
 [+] : Updated WebBrokerBridge demo to enable SSL connections.

 [*] : Fixed Bug TsgcWebSocketServer_HTTPAPI, Disconnect event was called for HTTP requests.
 [*] : Fixed Bug TsgcWebSocketServer_HTTPAPI, Disconnect event was not called for connections being abruptly closed.
 [*] : Fixed Bug TsgcWS_API_SocketIO, namespace was not registered when client connect to socket.io server.


## 4.2.3: 2019 March

 [+] : New Component "TsgcIoTAmazon_MQTT_Client", MQTT client to connect to Amazon AWS IoT Server Broker.
 [+] : New Method "Connect" TsgcWebSocketClient, try to connect to the server and wait till the connection is successful.
 [+] : New Method "Disconnect" TsgcWebSocketClient, try to disconnect from the server and wait till disconnection is successful.
 [+] : New method "Invite" Client Presence protocol, allows sending an invitation to another member to subscribe to a channel.
 [+] : If TsgcWebSocketClient.Options.CleanDisconnect = True, when set Active := False, client sends a message to the server to close connection.
 [+] : New Property in HTTP API Server, Asynchronous, if enabled, messages are sent asynchronously, by default is disabled so waits till a message is sent to client.
 [+] : New Event in HTTP API Server, OnAsynchronous, this event is called after an asynchronous completion call.

 [*] : Fixed Bug TsgcWebsocketServer_HTTPAPI, if there was an error sending heartbeat to a client, the process not continue with the next client.
 [*] : Fixed Bug TsgcWebSocketServer_HTTPAPI, SSLHash was not set in NewBinding method.
 [*] : Fixed Bug TsgcWebsocketServer_HTTPAPI, GetURL was not implemented.
 [*] : Fixed Bug TsgcWebsocketServer_HTTPAPI, if connections are free delayed, when a protocols was attached, connection was not added to queue.
 [*] : Fixed Memory Leak in TsgcWebSocketServer_HTTPAPI server component.
 [*] : Fixed Bug STOMP Protocol when NotifyEvents = neNosync, events where not called.


## 4.2.2: 2019 February

 [+] : Added support for SignalRCore, new client component TsgcWSAPI_SignalRCore, is an open-source library that simplifies adding real-time web functionality to apps.
 [+] : Updated Client demo for SignalRCore.
 [+] : Updated HTTPAPI Server demo.
 [+] : Improved Help manual, shows how install sgcWebSockets package step by step and most common errors.

 [*] : Fixed Bug TsgcWebSocketServer if Basic Authorization was enabled, connection thread never ends and increase cpu load.
 [*] : Fixed Bug TsgcWebSocketServer when custom headers are sent on handshake, in some cases may close connection.


## 4.2.1: 2019 January

 [+] : Subscribe/Unsubscribe methods from Protocol Components, now accepts multiple channels. Just send channels separated by commas, to subscribe/unsubscribe from multiple channels.

 [*] : Improved speed calling method WriteQueueData.
 [*] : Improved speed calling to save session id when using authentication.
 [*] : Improved speed saving MethodId in SGC Server Protocol.
 [*] : Improved speed writing data in SGC Server Protocol.
 [*] : Improved speed writing data in Files Server Protocol.
 [*] : Improved speed writing data in Dataset Server Protocol.
 [*] : Improved speed server detecting authentication type.
 [*] : Improved speed decoding websocket headers.
 [*] : Improved speed subscribe/unsubscribe to channels.
 [*] : Improved speed extension permessage-deflate.
 [*] : Fixed Bug TsgcWebSocketServer using plain TCP connections, OnBinary event was not called.
 [*] : Fixed Bug using plain TCP connections, OnConnect event was not called.
 [*] : Fixed Bug when notifyEvents = neAsynchronous, in some circumstances, index out of list processing asynchronous events.
 [*] : Fixed Bug LoadBalancer Client can't connect to LoadBalancer server if TLS is enabled.
 [*] : Fixed Bug SGC Protocol, when no channel is passed in publish method, exclude/include parameters may fail.
 [*] : Fixed Bug TsgcWebSocketServer when heartbeat is enabled, if new connection is created after last broadcasted ping and before heartbeat timeout, connection was closed by error.
 [*] : Fixed Bug MQTT Range Check Error.
 [*] : Fixed Bug Broker Component, if OnError event is fired with "connection has been gracefully closed", OnDisconnect event is not called and watchdog doesn't works properly.
 [*] : Fixed Bug Server Authentication, Authenticated variable was not initialized before OnAuthentication event.
 [*] : Fixed Bug TsgcWSConnection.Close method, doesn't works properly.
 [*] : Fixed Bug Validating UTF8 strings.
 [*] : Fixed Bug reading extension permessage-deflate.
 [*] : Fixed Bug websocket client, dead-lock accessing internal read thread.

 [/] : TsgcThreadList class moved to sgcWebSocket_Classes_SyncObjs
 [/] : TsgcCriticalSection class moved to sgcWebSocket_Classes_SyncObjs


## 4.2.0: 2018 December

 [+] : Added support for Rad Studio 10.3 Rio.
 [+] : New Protocol Presence (Server and Client), allows to know who is subscribed to a channel, example: chat rooms, collaborators on a document, people viewing the same web page, competitors in a game...
 [+] : New Client Component TsgcWSAPI_Bitmex, is a cryptocurrency exchange and derivative trading platform.
 [+] : New Server Event, OnUnknownProtocol, if protocol is not detected, here you can set which protocol use (example: allows to set plain TCP protocol).
 [+] : New Presence Demo which shows how Presence protocol works.
 [+] : New AppRTCEmbed demo, uses CEF4Delphi library to embed Chromium-based browsers in a client application to use AppRTC online demo without any webbrowser installed. More infor about CEF4Delphi: https://github.com/salvadordf/CEF4Delphi



## 4.1.11: 2018 November

 [+] : MQTT Protocol now support publishing binary data.
 [+] : New demo called "Mobile" replace "iOS" demo and shows how connect to a secure WebSocket server in Android 7.0+.
 [+] : New Property in HTTP API Server, Timeouts, allows to override default timeouts of HTTP API Server.
 [+] : New Property in HTTP API Server, ThreadPoolSize, by default 32 (maximum allowed is 64), allows to set number of threads of HTTP API Server.
 [+] : New Property in HTTP API Server, MaxBandwidth, maximum allowed bandwidth rate in bytes per second (zero means unlimited, value by default).
 [+] : New Property in HTTP API Server, MaxConnections, maximum number of connections (zero means unlimited, value by default).

 [*] : Fixed Bug AppRTC Protocol, when close call and try to rejoin shows an error.
 [*] : Fixed Memory Leak in MQTT Protocol component when destroying object.
 [*] : Fixed Bug MQTT Protocol, Packet Identifier was not read properly and if QoS = "At least once" or "Exactly once" messages could be sent duplicated.
 [*] : Fixed Bug MQTT client, after reconnect queued messages where not published.
 [*] : Fixed Memory Leak in STOMP Protocol component when destroying object.
 [*] : Fixed Error compiling in Lazarus for Linux with unit sgcWebSocket_Resources, unit name was incorrect.
 [*] : Fixed Bug HTTP API Server, when adding new binding with a parameter, this was not read properly in some cases.
 [*] : Fixed Bug HTTP API Server, size of payload message was not calculated properly.
 [*] : Fixed Bug HTTP API Server, only one thread was created to handle client connections.
 [*] : Fixed Bug HTTP API Server, disconnect event was not called in some cases.
 [*] : Fixed Memory Leak in HTTP API Server, internal heartbeat timers were not destroyed.
 [*] : Fixed some minor Bugs HTTP API Server.
 [*] : Fixed Bug in QueueLevel properties, if there is a disconnection before all queues are processed a memory leak can occur.
 [*] : Fixed Bug using Queues, in some cases stream was not saved properly.
 [*] : Fixed Bug LoadBalancer calculating server client connections count.
 [*] : Fixed Bug error "invalid pointer", notifying subscription/unsubscription when notifyEvents = neAsynchronous.



## 4.1.10: 2018 October

 [+] : New Client Component TsgcWSAPI_Cex,  is a cryptocurrency exchange and former Bitcoin cloud mining provider.
 [+] : New WebSocket Server Protocol: AppRTC, is a WebRTC server using AppRTC Demo code.
 [+] : New Demo for AppRTC protocol.

 [*] : Fixed Bug when calling disconnect, some methods where called more than once.
 [*] : Fixed Bug TThread calling terminate before Execute method has been called.
 [*] : Fixed Bug OnException event, sometimes Exception parameter was corrupted.
 [*] : Fixed Bug WebRTC protocol, remote video was not working.
 [*] : Fixed some stability issues in websocket client component in high load connections.
 [*] : Fixed Bug File Protocol when call WriteData method. 
 [*] : Fixed Bug File Protocol when Files.BufferSize = 0 and Files.QoS.Level = qosLevel1 or qosLevel2, when a file was sent never end.
 [*] : Fixed Bug List Index Out of Bounds in some cases when trying to access to Channels Subscribed.

 [/] : Properties RecBytes and SendBytes of TsgcWSConnection now are Int64.
 [/] : WebRTC protocol, now remote video is assigned in sgcaddstream event.



## 4.1.9: 2018 September

 [+] : New Server TsgcWSHTTPWebBrokerBridgeServer, which allows combine HTTP, DataSnap and WebSocket requests using the same server and port.
 [+] : New Client Component TsgcWSAPI_Huobi, is an international multi-language cryptocurrency exchange
 [+] : New Demo WebBrokerBridge, shows a simple datasnap and websocket server.
 [+] : New Demo AndroidService, shows how a websocket client can run as Android service and show a notification every time receives a message.
 [+] : Added Pusher Tab in Client Demo.
 [+] : New Method WriteAndWaitData in TsgcWSConnection, sends a message and waits response from other peer.
 [+] : OnException event now provides original exception if exists.
 [+] : Added support for authentication methods TsgcWebSocketServer_HTTPAPI Server.
 [+] : New Event OnHTTPRequest in TsgcWebSocketServer_HTTPAPI server component, now server can handle websocket and HTTP connections.
 [+] : New Property Port in TsgcWebSocketServer_HTTPAPI server component, allows to set default listening port.


 [*] : Fixed Bug OnWatchdog event, when client starts in a thread method, reconnection now uses thread method too.
 [*] : Fixed Bug SGC Protocol error "list index out of bounds" calling publish method in some scenarios.
 [*] : Fixed Bug in client demo, STOMP was not well linked to MQTT when server was changed.
 [*] : Fixed Bug HTTP API Server, binary messages were not received properly.
 [*] : Fixed Bug HTTP API Server, authentication methods (URL and Basic) didn't work
 [*] : Fixed Bug Client when disconnecting from a thread.
 [*] : Fixed Bug STOMP protocol, content-length header was incorrect if message contains special characters.
 [*] : Fixed Bug WatchDog was not working when Authentication Basic was used behind a Broker Protocol.
 [*] : Fixed Bug Client WebSocket Component, TsgcWSConnection.Free could be called more than once.
 [*] : Fixed Line Break Bug in Compiled HTML Help file.
 [*] : Fixed Bug Broadcasting streams when permessage-deflate compression is enabled.

 [/] : Property RegisteredURLs in TsgcWebSocketServer_HTTPAPI now is Bindings.


## 4.1.8: 2018 June

 [+] : New Client Component TsgcWSAPI_Binance, is an international multi-language cryptocurrency exchange
 [+] : New Client Component TsgcWSAPI_SocketIO, replaces TsgcWebSocketClient_SocketIO (will be deprecated on future versions).
 [+] : New Client Component TsgcWSAPI_Bitstamp, Bitstamp is one of the world's longest standing crypto exchange, supporting the blockchain ecosystem since 2011.
 [+] : If there is an error connecting to a WebSocket server, now HTTP error code is showed in OnError event.

 [*] : Fixed Bug CBuilder 10.2.3 in static link library for Indy "inline __fastcall TIdEncoderMIME(System::Classes::TComponent* AOwner)..."
 [*] : Fixed Bug Pusher Protocol error "invalid path error" when connect to server.



## 4.1.7: 2018 May

 [+] : New Client Component TsgcWSAPI_SignalR, is a library for ASP.NET developers that makes developing real-time web functionality using websockets as transport.
 [+] : New Client Component TsgcWSAPI_Bittrex, is a US-based cryptocurrency exchange.
 [+] : New Property "CloseReason" in TsgcWSConnection, is reason why connection has been closed by other peer.
 [+] : Poloniex Demo improved, added api2.poloniex.com server.

 [*] : Fixed Bug when disconnect has a Close Reason, error code wasn't readed properly.
 [*] : Fixed Bugs compiling Delphi7 with latest Indy version.
 [*] : Fixed Bug in sgcWebSocket_HTTPAPI, ULONGLONG was redeclared.
 [*] : Fixed Bug in design package dclsgcWebSocketsD*.* only win32 personality is needed.
 [*] : Fixed Bug Dataset Protocol if UpdateMode = upWhereChanged, only key fields were updated.
 [*] : Fixed Bug Deleting TsgcPing elements from server/client components.
 [*] : Fixed Bug compiling for Delphi2006 with latest Indy version.
 [*] : Fixed WebRTC warnings.



## 4.1.6: 2018 March

 [+] : New Component TsgcWSPClient_STOMP, generic STOMP Protocol client, allows to connect to any STOMP Server
 [+] : New Component TsgcWSPClient_STOMP_RabbitMQ, STOMP client for RabbitMQ Broker.
 [+] : New Component TsgcWSPClient_STOMP_ActiveMQ, STOMP client for ActiveMQ Broker.
 [+] : New Demo "Client" which shows how connect to: WebSocket Server, MQTT Server and STOMP Server.
 [+] : SGC Protocol Server, Publish method now is overloaded, new method now accepts QueueLevel (store last message or store all messages).
 [+] : SGC Protocol Server, Subscribe/UnSubscribe methods now supports wildcard characters, so you can subscribe to a hierarchy of channels. Example: if you want subscribe to all channels which start with 'news', then call Subscribe('news*').
 [+] : SGC Protocol Server, Publish method now supports wildcard characters, so you can publish to a hierarchy of channels. Example: if you want send a message to all subscribers to channels which start with 'news', then call Publish('news*').

 [*] : Fixed Bug Broker component processing messages when more than one protocol is attached.
 [*] : Fixed Bug BCBuilder compiling error in sgcWebSocket_WinAPI.
 [*] : Fixed Bug MQTT Client reading remaining length.
 [*] : Fixed Bug MQTT Client Heartbeat doesn't start after a disconnection.
 [*] : Fixed Bug Client when disconnecting from a thread.
 [*] : Fixed Bug TsgcPing in client component was not destroyed properly.
 [*] : Fixed Bug SGC Protocol method UnSubscribeAll was not destroying all subscriptions.
 [*] : Fixed Bug SGC Protocol if a message was published with queueLevel1, message was not retained in server.

 [/] : Property rename in TsgcWebSocketServer, Connections[Guid] now is ConnectionsByGuid[Guid]



## 4.1.5: 2018 February

 [+] : New Component TsgcWSAPI_Bitfinex, Bitfinex is one of the world's largest and most advanced cryptocurrency trading platform. Users can exchange Bitcoin, Ethereum, Ripple, EOS, Bitcoin Cash, Iota, NEO, Litecoin, Ethereum Classic...
 [+] : New Component TsgcWSAPI_Blockchain, Blockchain WebSocket API allows developers to receive Real-Time notifications about new transactions and blocks.
 [+] : New Component TsgcWSAPI_Pusher, Pusher is an easy and realiable platform with flexible pub/sub messaging, live user lists, authentication...
 [+] : New property "URL" in client components, read url and automatically set host, port, tls, parameters...
 [+] : New property "Parameters" in TsgcIWWebSocketClient, allows to set a parameter in url.

 [*] : Fixed Bug in Internet Explorer 8 using Flash as Fallback, error: "this.transport.indexOf" not supported.
 [*] : Fixed Bug WriteData as Text when RFC6455 Specification is False.
 [*] : Fixed Bug in ProtocolRegistered function when more than one protocol is supported by a single protocol.
 [*] : Fixed Bug "Constant expression violates subrange bounds" in sgcWebSocket_HTTPAPI_Server unit compiling for 64bits.
 [*] : Fixed Bug in sgcWebSockets.dll, error event was not raised if there was any error before a succesful connection.
 [*] : Fixed Bug ClientTest demo trying to connect to echo.websocket.org TLS
 [*] : Fixed Bug using sgcWebSocketLib.pas with Delphi 7.
 [*] : Fixed Bug RegisterProtocol with Broker component.
 [*] : Fixed Bug in TsgcWebSocketClient when WatchDog enabled and notifyEvents = neNoSync.


## 4.1.4: 2018 January

 [+] : Overloaded method to register subprotocols at runtime by name. Events are raised on Server/Client context in this case.
 [+] : Added New Methods in sgcWebSockets library to send binary messages using TBytes as parameter.
 [+] : Added support for Socket.IO API 2.*
 [+] : Updated Socket.IO to latest online demo.
 [+] : Added RegisteredURLs to TsgcWebSocketServer_HTTPAPI, allows to register which URLs will be handled by sgcWebSockets.

 [*] : Fixed Warnings compiling sgcWebSockets library with latest compiler.
 [*] : Fixed Bug compiling CBuilder with method SetPort.
 [*] : Fixed several bugs for TsgcWebSocketServer_HTTPAPI.



## 4.1.3: 2017 December

 [+] : New Component TsgcWebSocketServer_HTTPAPI (still Beta, not for production): Server based on Microsofot HTTP API 2.0 for windows and IOCP.
 [+] : Added New Property "UseNagle" for client and server websocket components (by default is enabled).
 [+] : Added 2 new units: sgcWebSocket_Protocol_Example_Server.pas and sgcWebSocket_Protocol_Example_Client.pas, to show how create custom subprotocols.
 [+] : Added 2 new methods: RegisterProtocol and UnRegisterProtocol, these methods allow attach protocols in run-time.

 [*] : Fixed Bug Uncaught ReferenceError: sgcWebSocket is not defined loading javascript file.
 [*] : Fixed Bug Dataset Protocol, decimals were truncated to 4, now there is no truncation.



## 4.1.2: 2017 October

 [+] : New Method WAMP 2.0 Protocol, InvocationError: when the callee is unable to process or finish the execution of the call.

 [*] : Fixed Bug WAMP 2.0 Protocol, yield method was not implemented.
 [*] : Fixed Bug WebRTC Demo, connection was not closed properly.
 [*] : Fixed Bug Protocol Base Message, in some cases could raise a Thread Lock.
 [*] : Fixed Bug Protocol Files, client didn't sent acknowledgment of file received.
 [*] : Fixed Bug Protocol Files, broadcast file using qosLevel1 was not working.



## 4.1.1: 2017 July

 [+] : New Protocol Component TsgcWSPClient_WAMP2, implements WAMP 2.0 protocol.
 [+] : Added support for Server Proxy Sub-Protocols.

 [*] : When connection is IPv6, built-in sgcWebSockets.html was not showed properly.
 [*] : Fixed Bug in TsgcWebSocketServerHTTP on Linux64, files inside DocumentRoot where not found.
 [*] : Fixed Bug in Delphi7, error compiling MQTT Client.
 [*] : Fixed Bug MQTT client, heartbeat only work if client enables it.
 [*] : Fixed Bug MQTT client, ClientIdentifier was ignored if CleanSession was true.
 [*] : Small fixes to allow Delphi7 compile latest Indy version.
 [*] : Fixed Bug MQTT client, dirty messages when subscribing with mtqsAtLeastOnce.
 [*] : Fixed Library Free version.
 [*] : Fixed Bug Dataset Protocol, LargeInteger was not properly decoded when Base64 was enabled.
 [*] : Fixed Bug if handshake message was fragmented, connection was closed.



## 4.1.0: 2017 April

 [+] : Added support for Rad Studio 10.2 Tokyo.
 [+] : Added support for Linux compiler.
 [+] : MQTT client, added subscribe method.
 [+] : MQTT client, added unsubscribe method.
 [+] : MQTT client, added publish method.
 [+] : MQTT client, added Authentication property, allows to set user and password to authenticate against MQTT Server.
 [+] : MQTT client, added HeartBeat property, keeps alive connection.
 [+] : MQTT client, added LastWillTestament property, when client disconnects, sends a message to other connected clients.
 [+] : New Property "NotifyDeletes" in Dataset Server Protocol, if enabled (by default) broadcast deleted record to all clients.
 [+] : New Method "BroadcastRecord" in Dataset Server Protocol, sends dataset record values to all clients.
 [+] : New Method "MetaData" in Dataset Server Protocol, sends metadata info to a single client.
 [+] : New Method "Synchronize" in Dataset Server Protocol, sends dataset record values to a single client.

 [*] : Fixed Bug ReadTimeout and ConnectionTimeout in client component.
 [*] : Added Guid property to Client File Protocol.
 [*] : Fixed Bug Invalid Character when trying to access to built-in javascript libraries.
 [*] : Fixed Bug File Protocol when BufferSize was set to zero, file was not saved properly.
 [*] : Fixed Memory Leaks on NextGen compiler.
 [*] : Fixed WebRTC Chrome console errors.



## 4.0.2: 2017 March

 [+] : New Component TsgcWSPClient_MQTT, implements MQTT protocol, it's still beta and next versions will support more methods.
 [+] : MQTT client, added connect method.
 [+] : MQTT client, added connack method.
 [+] : MQTT client, added pingreq method.
 [+] : MQTT client, added pingresp method.
 [+] : MQTT client, added disconnect method.

 [*] : Fixed Bug Javascript SGC Protocol, when calling rpc method with non numeric parameters.
 [*] : Fixed Access Violation on client components when hard socket disconnect.
 [*] : Fixed Bug Dataset Protocol, synchronization didn't search if record exists.
 [*] : Fixed Bug when client disconnects, sometimes OnDisconnect event was not raised.
 [*] : Fixed Bug Dataset Protocol, parsing error in float fields.


## 4.0.1: 2017 February

 [+] : WinHTTP client, added proxy support.
 [+] : WinHTTP client, added asynchronous request support.
 [+] : WinHTTP client, implemented query close status.

 [*] : Fixed Bug using OnBinary event in C#, added a new event to handle binary data using array of bytes.
 [*] : Fixed messages when compiling: unit '%s' implicitly imported into package '%s'
 [*] : Fixed Memory Leaks websocket server.
 [*] : Fixed Memory Leak TsgcWSClient.
 [*] : Fixed Bug, disconnect event was not raised in iOS / Android.
 [*] : Fixed Bug in WriteData method from protocol components.
 [*] : Fixed Bug, added QueueOptions to published properties of client.
 [*] : Fixed Bug, Access violation when Server.Active := False and SSL enabled.
 [*] : Fixed Bug, Access violation when Client.Active := False and SSL enabled.
 [*] : Fixed Bug, when RaiseDisconnectExceptions is not enabled, some exceptions were not catched.



## 4.0: 2017 January

 [+] : New Component TsgcWebSocketClient_WinHTTP based on WinHTTP API (requires Windows 8.1+)
 [+] : New Property "IpVersion" on Indy Client components: allows to set IPv4/IPv6 version.
 [+] : New Compiler Directive "SGC_WRITECONST": if enabled, allows to modify some of the constants like: authentication url, built-in libraries names, protocols...
 [+] : Added Delphi 2006 Package.

 [*] : Fixed Bug compiling iOS projects, access violations where raised and application hangs, when NotifyEvents where set to neAsynchronous.
 [*] : Fixed Bug WAMP Protocol parsing message type.
 [*] : Improved WAMP Protocol reading/writing messages.
 [*] : Fixed Bug WEBRTC Protocol calling "createOffer" method.
 [*] : Fixed BUG Socket.IO Client, using API 1.*, heartbeat was not handled.
 [*] : Fixed BUG CBuilder Multiple declaration for 'TsgcWSServer_Base::Connections'.
 [*] : Fixed BUG Socket.io client when TLS is enabled.
 [*] : Fixed Bug Client Component when WatchDog enabled and attempts > 0.
 [*] : Fixed Bug connection list was locked under certain circumstances.
 [*] : Fixed Bug HeartBeat was not working properly when Timeout > Interval.
 [*] : Fixed Bug ListIndex out of bounds on server protocol.
 [*] : Fixed Bug when server disconnects all connections.
 [*] : Fixed Bug Demo Tickets, dataset updates where not broadcasted.
 [*] : Fixed Bug Error decoding message, using Broker and GUID in protocols.
 [*] : Improved Reliability and Stability of Server.

 [/] : sgcJSON as Interface is only supported from Delphi 2010 to latest.
 [/] : Options.QueueText moved to QueueOptions.Text
 [/] : Options.QueueBinary moved to QueueOptions.Binary



## 3.5: 2016 May

 [+] : Added support for Rad Studio 10.1 Berlin.
 [+] : New Component LoadBalancerServer: allows to distribute client requests along several servers connected to a Load Balancer Server.
 [+] : New Event OnSSLGetHandler on Server / Client components: allows to create a custom SSL Handler based on IOHandlerSSLBase.
 [+] : New Event OnSSLAfterCreateHandler on Server / Client components: allows to customize default OpenSSL Handler.
 [+] : New Property "QueueText" on Server / Client components: if enabled (by default), text messages are added to a queue and are sent inside thread context.
 [+] : New Property "QueueBinary" on Server / Client components: if enabled, binary messages are added to a queue and are sent inside thread context.
 [+] : New Method "Start" on Server / Client components: starts in a secondary thread.
 [+] : New Method "Stop" on Server / Client components: stops in a secondary thread.
 [+] : New Method "Close": when called try to cleanly close a client connection from server side.
 [+] : New Method "CloseAll": closes cleanly all client connections.
 [+] : New Property "EncodeBase64" on Server / Client Dataset Protocol: if enabled, text fields are encoded/decoded automatically.
 [+] : New Property "IO_Namespace" on socket.io client component: if specified, sets namespace when connects to a Socket.IO server (+1.*)
 [+] : New Property "SOCKS" inside "Proxy" property: allows to use SOCKS proxies.
 [+] : Server Property "Connections" now accepts Guid as parameter.
 [+] : Added support for ftBlob fields in Dataset Protocol.

 [*] : Fixed Bug WAMP Protocol parsing custom JSON messages using Broadcast/writedata.
 [*] : Fixed Bug ListIndexError on Protocol Components.
 [*] : Fixed Bug Compiling Packages for RadStudio C++ XE8 and 10
 [*] : Fixed Bug Broker Components reading/writing messages
 [*] : Fixed Bug DeadLock in Server when a client losses connection.
 [*] : Fixed Bug ServerSentEvents sending Unicode Characters.
 [*] : Fixed Bug Disconnect event was not raised sometimes on client side.
 [*] : Fixed Bug JSON Parser.
 [*] : Fixed Bug SGC Protocol using notify method in javascript clients.
 [*] : Fixed Bug WebRTC Protocol.
 [*] : Fixed Bug WebRTC Protocol returns undefined onsgcmediaerror event.
 [*] : Fixed Bug FreePascal 3 opening handshake.
 [*] : Fixed Bug WebRTC Protocol using firefox.
 [*] : Fixed Bug Clearing Client Buffer OnException event.
 [*] : Fixed Bug IWClient, TLS forced 443 port.


## 3.4: 2015 September

 [+] : New Property "AutoEscapeText" on DataSet Protocol: disabled by default. Automatically escape/unescape characters inside field values like "{", "["...
 [+] : WriteData Method has a new parameter "size" which is the maximum size of every text packet. 
 [+] : New Property "ReadStartSSL" on HTTP Server component, max number of times an HTTPS connection tries to start.
 [+] : New Property "DisconnectAll" on Server components, disconnects all active connections.

 [*] : Fixed Bug Dataset Protocol sending/receiving messages.
 [*] : Fixed Bug re-sending messages using qosLevel2 through a broker.
 [*] : Fixed Bug when call to disconnect using ssl client connection.
 [*] : Fixed Bug when a client try to connect without handshake headers.
 [*] : Fixed Bug Files Protocol reading Message File.
 [*] : Fixed Bug Dataset Protocol sending updates from client.
 [*] : Fixed Bug Dataset Protocol raising dataset events.
 [*] : Fixed Bug Files Protocol QoSLevel2 for fragments not received.
 [*] : Fixed Bug Reading fragmented text message.
 [*] : Fixed Bug Reading SSE message from D2009+.
 [*] : Fixed Bug Reading/Writing using Protocols.
 [*] : Fixed Bug Client Component not clearing FWSConnection field when a connection was closed by server.
 [*] : Fixed Bug Client Component destroying Critical Section.
 [*] : Fixed Bug SGC Protocol OnDisconnect Event, an access violation was raised trying to send a message inside this event.


## 3.3: 2015 May

 [+] : Added support for Rad Studio XE8.
 [+] : New Property "RaiseDisconnectExceptions": enabled by default, raises an exception every time there is a disconnection by protocol error.
 [+] : New Property "IO_HandShakeCustomURL"on Socket.io client, overrides url to get socket.io session.
 [+] : New Event, "OnBeforeSubscription" on Server Component Protocols, allows/denies a client subscribe to a channel.
 [+] : New Property "FragmentedMessages", allows to handle Fragmented Messages:
           frgOnlyBuffer: message is buffered until all data is received, it raises OnBinary or OnMessage event (option by default)
           frgOnlyFragmented: every time a new fragment is received, it raises OnFragmented Event.
           frgAll: every time a new fragment is received, it raises OnFragmented Event with All data received from first packet. 
                   When all data is received, it raises OnBinary or OnMessage event.
 [+] : WriteData Method has a new parameter "size" which is the maximum size of every binary packet. 
 [+] : Added Support on Broker Protocol Components for binary messages.
 [+] : New Methods for SGC Client Protocol to retrieve Method and Parameters sent on RPC calls: GetRPCMethodById and GetRPCParamsById.
 [+] : Ping Method has been overloaded to accept a TimeOut, first sends a pings and waits a response, if no response after a timeout, returns false.
 [+] : New Property "Subscriptions" on Server and Client Protocol Components, returns a list of active subscriptions.
 [+] : New Event, "OnStartup" on WebSocket Servers, raised when a server is started.
 [+] : New Event, "OnShutdown" on WebSocket Servers, raised when a server is stopped.
 [+] : Method "Disconnect" of TsgcWSConnection now it's overloaded to accept close code as a parameter.
 [+] : New Method, SetAuthenticationCloseCode on TsgcWSConnectionServer, allows to set close code if not authenticated.
 [+] : Added support for broker on SGC Protocol using sgcWebSockets library.
 [+] : New Method "UnSubscribeAll" for Client SGC Protocol.

 [*] : Fixed Access Violation when Client tries to reconnect to Server.
 [*] : Fixed DeadLock when Client disconnects and buffer is not empty.
 [*] : Fixed Scape Error when JSON value is an object or array.
 [*] : Fixed Bug trying to disconnect a connection several times.
 [*] : Fixed Bug building CBuilder XE6-XE7 Package on Win64.
 [*] : Fixed Bug SGC Protocol OnMessage Event.
 [*] : Fixed Bug SGC Protocol WriteData Method.
 [*] : Fixed Bug SGC Protocol Broadcast Method.
 [*] : Fixed Bug Server Broadcast method using include / exclude arguments.
 [*] : Fixed Bug SGC Protocol using QoSLevel2.
 [*] : Fixed Bug SGC Protocol OnRPCResult Event, when result parameter was an array of objects.
 [*] : Fixed Bug SGC Dataset Client when attached to a broker.
 [*] : Fixed Bugs JSON parser.
 [*] : Fixed Bug HeartBeat Timeout.
 [*] : Fixed Bug Socket.IO Client on SendEvent method.
 [*] : Fixed Bug when using TsgcWSConnection.Data property OnDestroy Event.
 [*] : Fixed Bug DataSet Protocol when a DateTime Field IsNull.

 [/] : WriteData method now "Stream" parameter is a TStream.


## 3.2: 2014 September

 [+] : Added support for Rad Studio XE7.
 [+] : Added support for AppMethod.
 [+] : Added support for Server-Sent Events API (SSE), push notifications from server to client using http connection.
 [+] : Added suport for SSE on Javascript libraries: automatic fallback to SSE+XHR if WebSocket is not implemented.
 [+] : New Component TsgcWebSocketProxyServer: server that translates WebSocket protocol to normal socket, allowing a browser to connect to any application/server. 
 [+] : New Property "WatchDog"
           Server: keeps server active automatically (disabled by default).
           Client: reconnects automatically after an unexpected disconnection (disabled by default).
 [+] : New Property "LocalIP" on TsgcWSConnection, returns IP Address of Host.
 [+] : New Property "LocalPort" on TsgcWSConnection, returns Port Address of Host.
 [+] : New Property "HeartBeat" on Server Components: sends a ping every x seconds (disabled by default).
 [+] : New Property "IO_API" on TsgcWebSocketClient_SocketIO:
           ioAPI0: supports socket.io 0.* servers (selected by default)
           ioAPI1: supports socket.io 1.* servers 

 [*] : Fixed Bug writing data on TsgcWebSocketClient_SocketIO if connection is not Active.
 [*] : Fixed Bug on search paths runtime packages from Delphi XE3-XE6.
 [*] : Fixed DeadLock writing data on Server and Client components.
 [*] : Fixed Bug reading JSON objects passed as parameters in SGC and Dataset Protocols.
 [*] : Fixed Memory Leak OnException Event.
 [*] : Fixed Bug Broadcast method using Exclude parameter.
 [*] : Fixed Bug sending double quoted string inside a JSON parameter.
 [*] : Fixed DeadLock when Keep-Alive is active on TsgcWebSocketHTTPServer.
 [*] : Fixed Bug retrieving MIME-Type from file, when TsgcWebSocketHTTPServer tries to serve a file from DocumentRoot.
 [*] : Fixed DeadLock on TsgcTimer class when compiled as a library.
 [*] : Fixed Warnings.

 [/] : Deleted property TsgcWSConnectionServer.ServerHost
 [/] : Deleted property TsgcWSConnectionServer.ServerPort



## 3.1: 2014 May

 [+] : Added support for Rad Studio XE6.
 [+] : Added support for C++Builder (2010-XE6).
 [+] : Added support for old browsers (using Adobe Flash FallBack) without WebSocket implementation like Internet Explorer 6 to 9. 
 [+] : New WebSocket Extension: PerMessage-Deflate. Deflate-frame Extension has been deprecated and replaced by PerMessage-Deflate. 
 [+] : New Property "ReadTimeOut" on Server components, timeout to check if socket has received data.
 [+] : New Property "ReadEmptySource" on HTTP Server component, max number of times an HTTP connection is read with no data.
 [+] : New Property "Transport" on TsgcWSConnection, returns which transport is used (RFC6455, Hixie76, Flash or Undefinided).
 [+] : New Property "SessionList" on TsgcWebSocketHTTPServer.
 [+] : New Property "ParseParams" on TsgcWebSocketHTTPServer.

 [*] : Fixed Bug on DCP paths design packages from Delphi XE2-XE5.
 [*] : Fixed Bug reading if TCPConnection is connected.
 [*] : Fixed Bug detecting connection state on javascript library.
 [*] : Fixed Bug detecting type of message on javascript library.
 [*] : Fixed Bug setting client log filename.
 [*] : Fixed Bug sending a compressed close connection frame.



## 3.0: 2014 March

 [+] : New Library "sgcWebSockets.dll" which allows to handle WebSocket (Server and Client) connections from Delphi or C# .Net (Demos inside Library Folder)
	WebSocket Server
	WebSocket Client
	WebSocket SocketIO Client
	WebSocket Server Protocol SGC
	WebSocket Client Protocol SGC         
 [+] : New Property "IO_HandShakeTimestamp" on Socket.io client, if enabled allows to connect to gevent-socket.io servers

 [*] : Fixed Bug calculating SendBytes with Binary Messages.
 [*] : Fixed Bug TsgcWSConnection.WriteData when NotifyEvents = neNoSync.
 [*] : Fixed Bug assigning ssl properties after set active.
 [*] : Fixed Memory Leak in built-in libraries on some webbrowsers.
 [*] : Fixed Bug OnException Event on NEXTGEN compilers.
 [*] : Fixed Bug socket.io client on SendEvent procedure.
 [*] : Fixed Bug processing http cache requests.

 [/] : If you compile sgcWebSockets inside a DLL or a console application, there is no need to call CheckSynchronize manually.



## 2.6: 2013 November

 [+] : Added support for Rad Studio XE5
 [+] : Added support for Android
 [+] : Added Basic Authentication support for VCL Websockets and HTTP Requests.
 [+] : New for Protocols "sgc" and "Dataset": Added "Queue" param to the following methods: RPC, Publish and Notify:
         Level 0: messages are not queued on Server
         Level 1: last message is queued on Server, and is sent every time a client subscribes to a new channel or connects to server.
         Level 2: all messages are queued on Server, and is sent every time a client subscribes to a new channel or connects to server.
 [+] : New "QoS" Level (Quality of Service):
         Level 2: messages are assured to arrive exactly once. If the acknowledgement message is not received after a specified period of time, the message is sent again.
 [+] : New Property "Throttle": if enabled, limits the amount of bandwith usage.
 [+] : New Demo: Server Authentication
 [+] : Improved Documentation: new topics about features and general questions.

 [*] : Fixed Bug with TsgcWebSocketServer on Windows XP.
 [*] : Fixed Bug Connecting using a sub-protocol and using Authentication.
 [*] : Fixed Bug in TsgcWebSocketServer causing clients to hang on unauthorized connection.
 [*] : Fixed Bug in TsgcWebSocketHTPServer, http sessions were not created.



## 2.5: 2013 September

 [+] : Improved Socket.IO client with new methods and events.
 [+] : New Property "RawMessages" on Socket.IO client: if true, socket.io messages are not processed (it works as before 2.5 udpate); if false, it handles socket.io messages (false by default).
 [+] : New for Protocols "sgc" and "Dataset": Added Support for transactional messages through server local transactions. 
       When a client Starts a Transaction on a channel, all messages sent to this channel are queued until client do a commit.
 [+] : New for Protocols "sgc" and "Dataset": Added "QoS" (Quality of Service) property with 2 values:
         Level 0: messages are delivered according to the best efforts of the underlying TCP/IP network (active by default).
         Level 1: messages are assured to arrive but duplicates may occur. If the acknowledgement message is not received after a specified period of time, the message is sent again.
 [+] : New for Protocols "sgc" and "Dataset": Added event "OnSession", it raises when server sends client session id. 
       By default is sent by server after a client connection.
 [+] : New for Protocols "sgc" and "Dataset": Added Method GetSession. Allows to get server session id of connection.
 [+] : New for Client Protocols "sgc" and "Dataset": Added event "OnAcknowledgment", an acknowledgment is sent by server to client when receives a message from client.
 [+] : New for Server Protocol "Dataset": Added property "UpdateMode" [upWhereAll]: updates all fields of a record, [upWhereChanged]: updates only fields that have changed.
 [+] : New for Client Protocol "Dataset": Added Event "OnMetaData" to get field structure of server dataset.
 [+] : New for All Protocols: Added Event OnRawMessage , allows to handle protocol messages.
 [+] : New Property "ConnectTimeout" on Client Components.
 [+] : New Property "ReadTimeout" on Client Components.
 [+] : New Property "Queue", when "true" queues string/binary messages and when "false" process all messages.
 [+] : New Method "QueueClear", clear all queued messages.
 [+] : New Events on TsgcWSPServer_Dataset:
         + OnBeforeNewRecord
         + OnBeforeUpdateRecord
         + OnBeforeDeleteRecord
         + OnBeforeDatasetUpdate
         + OnAfterNewRecord
         + OnAfterUpdateRecord
         + OnAfterDeleteRecord
         + OnRPCAuthentication
         + OnNotification
         + OnRPC

         + OnRPCAuthentication
 [+] : New Events on TsgcWSPClient_Dataset:
         + OnBeforeNewRecord
         + OnBeforeUpdateRecord
         + OnBeforeDeleteRecord
         + OnBeforeDatasetUpdate
         + OnBeforeSynchronize
         + OnAfterSynchronize
         + OnRPCResult

         + OnRPCError
         + OnEvent
 [+] : Property HandShake now is public on TsgcWSConnectionServer class.
 [+] : Property Connection now is public on Client Component.
 [+] : Added Interfaces directory with source code interfaces.


 [*] : Fixed Bug sending Options.Parameters on SocketIO client.
 [*] : Fixed Bug Handling Error Event.
 [*] : Fixed Bug WAMP Server Protocol using publish method (messages were broadcasted to all clients, subscribed or not).
 [*] : Fixed Bug Broker Server Component (events were forwarded to protocol components).
 [*] : Fixed Bug WriteData Method if TCPConnection has been destroyed.
 [*] : Fixed Bug UnSupported Protocol raised an access violation
 [*] : Fixed Bug WAMP Server Protocol, now CallId is unique by client connection.
 [*] : Fixed Bug getting IP from TsgcWSConnection.
 [*] : Fixed Bug calling Synchronize Method first time on Protocol Dataset Client.
 [*] : Fixed Bug Reading JSON Boolean values.
 [*] : Fixed Bug Serving DocumentRoot files.
 [*] : Fixed Memory Leak on Server Component.

 [/] : OnConnectionData event has been removed. Now Connection.Data is read/write.
 [/] : OnAfterNewRecord event Added Connection as Parameter.
 [/] : OnAfterUpdateRecord event Added Connection as Parameter.
 [/] : OnAfterDeleteRecord event Added Connection as Parameter.



## 2.4: 2013 June

 [+] : Added support for Rad Studio XE4
 [+] : Added support for NEXTGEN IOS Compiler
 [+] : New Method "Disconnect": allows to disconnect a client connection from server side.
 [+] : New Property "LogFile" (Server and Client components): save messages to a log file, useful for debugging.
 [+] : Improved "Protocol DataSet": now synchronizes in Two ways (from server to client and from client to Server).
 [+] : New Property "AutoSynchronize" (Protocol Dataset Server): synchronizes automatically all records OnConnect event.
 [+] : New Method "Synchronize" (Protocol Dataset Client): synchronizes automatically all records from Server.
 [+] : New Property "NotifyUpdates" (Protocol Dataset): allows to notify updates from server to client or client to server.
 [+] : New Property "ApplyUpdates" (Protocol Dataset): allows to apply updates from server to client or client to server.
 [+] : New Property "AllowNonAuth": allows to connect to non-authenticated users if authentication enabled.
 [+] : New Protocol Components: "Broker" allows to use more than one protocol using a single connection.

 [*] : Fixed Bug loading resources when is a library
 [*] : Fixed Bug OnException Event
 [*] : Fixed Bug when a client has more than one protocol assigned
 [*] : Fixed Bug handling multithreading messages
 [*] : Fixed Bug Firefox Close Code

 [-] : Removed all WITH statements

 [/] : Removed sgcWebSocket_CS.pas, now it's defined on sgcWebSockets_Classes.pas


## 2.3: 2013 March

 [+] : Added Support to Lazarus / FreePascal.
 [+] : Added Support to Delphi 7 (upgrading to Indy 10)
 [+] : Improved performance and reliability on websocket connections.
 [+] : New Property "DocumentRoot": if defined, automatically publish http response files.
 [+] : New Event "DataSession": allows to assign a user session object (database connection, user session data...)
 [+] : New Property "Authentication": allows to authenticate WebSocket Connections using a user/password.
 [+] : New Property "ThreadPool" on server components
 [+] : New Property "AsyncEvents": allows to define which method used to notify websocket events: none, asynchronous (is the default) and synchronous.
 [+] : New Property "HeartBeat": sends a ping every x seconds (disabled by default). 
 [+] : New Property "ValidateUTF8": validates utf8 messages (disabled by default).
 [+] : New Property "JavascriptFiles" on server components: allows requests to server built-in javascript libraries.
 [+] : New Property "HTMLFiles" on server components: allows requests to server built-in html files.

 [*] : Fixed Bug OnHandShake event not fired
 [*] : Fixed exception when socket closes connection
 [*] : Fixed Bug when receiving fragmented message with control code
 [*] : Fixed Bug when optcode is not recognized 
 [*] : Fixed Bug with RSV bits when no extension is negotiated
 [*] : Fixed Bug when payload is empty
 [*] : Fixed exception reading Guid
 [*] : Fixed Bug with binary Ping Frames
 [*] : Fixed Bug with Ping payload greater than 125 octets

 [/] : Javascript libraries: binary messages are now received using "stream" event (before, this messages were received on "message" event).
 [/] : Protocols are now based on JSON-RPC 2.0 (except WAMP protocol which uses his own protocol).


## 2.2: 2013 January

 [+] : New WebSocket Protocol: WAMP
         Open Source SubProtocol
         Provides two asynchronous  messaging patterns:
           - RPC
           - Subscription / Publish
 [+] : New WebSocket Protocol: WebRTC
         Open Project that enables web browsers with Real-Time Communications (RTC)
         Currently Only Chrome it's supported
         WebRTC is still on Beta Status
 [+] : Added support for read/write JSON lists
 [+] : Server Components: Added Arguments Exclude and Include List of guids
 [+] : Javascript source is minified to save bandwith.
 [+] : Added methods to send stream on sub-protocol base component.

 [*] : Fixed Bug on Test Pages using ssl connection
 [*] : Fixed Bug on Read UnMasked Frame
 [*] : Fixed Bug on Client Component when Error #10054 raised.




## 2.1: 2012 November

 [+] : New WebSocket Extension: Deflate-frame, allows to compress exchanged data.
 [+] : Server Components: New Event "OnBinary" fired when a clients sends a binary message.
 [+] : Server Components: Overloaded BroadCast and WriteData to allow to send streams.
 [+] : Server Components: New Property "SSL", allows to stablish SSL connections with clients.
 [+] : TsgcWebSocketClient: New Event "OnBinary" fired when client receives a binary message. 
 [+] : TsgcWebSocketClient: Overloaded WriteData to allow to send streams.
 [+] : TsgcWebSocketClient: New Event "OnException" fired when a Exception is raised outside WebSocket Connection.
 [+] : Server Components: New Property "Bindings".
 [+] : Server Components: New Property "OriginsAllowed", on new connection, checks if origin is allowed (by default accepts all origins).
 [+] : TsgcWebSocketClient: New Property "Options", allows to define which Parameters / Origin are sent on opening HandShake.
 [+] : TsgcWSConnection: New Property "Port" (connection peer port).
 [+] : TsgcWSConnection: New Property "RecBytes" (connection bytes received).
 [+] : TsgcWSConnection: New Property "SendBytes", (connection bytes sent).

 [*] : Fixed Bug re-connectiong from a SSL Client connection.
 [*] : Fixed some memory leaks.
 [*] : Fixed bug on Protocol Hixie76.
 [*] : FIxed bug UTF-8 messages.

 [/] : TsgcWebSocketClient: Property "Parameters" now is a Property of "Options"




## 2.0: 2012 October

 [+] : RAD Studio XE3 Supported.
 [+] : Added Support to Firemonkey (Win32, Win64 and MacOSX).
 [+] : Added support to create custom sub-protocols.
 [+] : TsgcWebSocketHTTPServer: New Component! WebSocket Server that includes HTTP Server to share WebSocket and HTTP connections over the same port.
 [+] : TsgcWebSocketClient_SocketIO: New Component! WebSocket Client that allows to connect to Socket.IO Servers.
 [+] : TsgcWSPServer_sgc: New Component! server that uses JSON to broadcast messages to all clients.
 [+] : TsgcWSPClient_sgc: New Component! client that uses JSON messages to communicate with server.
 [+] : TsgcWSPServer_dataset: New Component! broadcast dataset changes to all clients connected.
 [+] : TsgcWSPClient_dataset: New Component! automatically updates client dataset from server changes.
 [+] : TsgcWebSocketServer: Added javascript browser client support. 
 [+] : TsgcWebSocketServer: Added built-in html pages to test browser websocket connection.
 [+] : TsgcWebSocketServer: New Property "MaxConnections". 
 [+] : TsgcWebSocketClient: New Property "Proxy", now supports WebSocket Protocol over HTTP Proxy Connections.
 [+] : TsgcWebSocketClient: New Method "Ping".
 [+] : TsgcWebSocketClient: New Property "MaxConnections".
 [+] : TsgcWebSocketClient: New Property "Parameters", allows to pass parameters on Handshake.

 [*] : Fixed RangeCheck Error 
 [*] : Fixed Unicode Warnings
 [*] : Fixed Active Property Error
 [*] : TsgcWebSocketClient: OnConnect Event only fired if HandShake is correct

 [/] : TsgcWebScocketServer: Deleted property Protocols
 [/] : TsgcWebSocketClient: Deleted property Protocol
 [/] : Subscription / UnSubscription methods now are implemented on protocol components.



## 1.2: 2012 June

 [+] : TsgcWebSocketServer: Now Supports draft Hixie76, Safari and iOS browsers now are supported from version 4.2
 [+] : TsgcIWWebSocketClient: New Property "Mode": [Native, Emulation] Allows to emulate socket connections
         on webbrowsers that don't support websockets natively (like internet explorer).
 [+] : TsgcWebSocketServer: New Property "Specifications": [RFC6455, Hixie76] defines which specifications are supported.
 [+] : TsgcWebSocketClient: New Property "Specifications": [RFC6455, Hixie76] defines which specifications are supported.
 [+] : TsgcWebSocketServer: Method "Broadcast" now accepts "Subscription" allowing to send custom messages only to subscribed clients
 [+] : TsgcWebSocketServer: New Event "OnSubscription" fired when a client Subscribes to a channel 
 [+] : TsgcWebSocketServer: New Event "OnUnSubscription" fired when a client UnSubscribes to a channel
 [+] : TsgcWebSocketClient: New Methods: "Subscribe" and "Unsubscribe" allowing to subscribe to custom channels
 [+] : TsgcIWWebSocketClient: New Methods: "Subscribe" and "Unsubscribe" allowing to subscribe to custom channels

 [*] : TsgcWebSocketServer: Fixed bug reading get parameters
 [*] : TsgcWebSocketServer: Fixed bug OnMessage Event

## 1.1: 2012 May

 [+] : TsgcWebSocketServer: allows to Send a Message to a single Client
 [+] : TsgcWebSocketServer: New Property "Connections" to get access to all client connections
 [+] : TsgcWebSocketServer: New Event "OnHandshake" allows to modify handshake before send to client
 [+] : TsgcWebSocketClient: New Event "OnHandshake" allows to modify handshake before send to server
 [+] : TsgcWebSocketClient: New Property "TLS" allows to stablish secure connections
 [+] : TsgcIWWebSocketClient: New Property "TLS" allows to stablish secure connections
 [+] : TsgcWebSocketServer: Event "OnDisconnect" now has "Code" to get close reason if applicable

 [*] : TsgcWebSocketclient: Fixed error assigning properties at runtime
 [*] : TsgcWebSocketServer: Fixed broadcast error on Chrome (v.19) 
 [*] : TsgcIWWebSocketClient: Fixed close connection error on Chrome (v.19) 
 [*] : TsgcWebSocketClient: error reading handshake status
 [*] : TsgcWebSocketClient: in some environments, OnDisconnect event was not fired
 [*] : TsgcIWWebSocketClient: Fixed close connection error

 [/] : TsgcWebSocketServer: Event "OnDisconnect" introduced parameter "Code"
 [/] : TsgcWebSocketClient: Event "OnDisconnect" introduced parameter "Code"

## 1.0: 2012 April

 [+] : First Version








