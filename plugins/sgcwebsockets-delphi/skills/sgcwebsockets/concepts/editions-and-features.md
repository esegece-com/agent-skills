# Editions and Features

Components grouped by the minimum sgcWebSockets edition that includes them. Each edition is a superset of the ones above it: Standard < Professional < Enterprise < All-Access. A component listed under an edition is available in that edition and every higher one (All-Access components are the exception: they ship only in All-Access). Editions are derived from the library's `sgcVer.inc`.

## Indy dependency

sgcWebSockets is built on Indy, and which Indy it uses depends on the edition:

- **Standard** and **Professional** editions use the **standard Indy version that ships with Delphi**. Indy is included with Delphi and must be available in your IDE as usual.
- **Enterprise** and **All-Access** editions include and use **eSeGeCe's own custom Indy version**, bundled with the library and selected by the `SGC_CUSTOM_INDY` define. No separate Indy installation is needed for these editions.

This matters when resolving the `Id*` / `sgcId*` units in your `uses` clause and when troubleshooting Indy-related build issues: confirm which Indy your edition links against before changing Indy settings.

## Standard

Available in Standard and higher.

| Component | unit |
| --- | --- |
| `TsgcAIChat` | sgcAI |
| `TsgcAIOpenAIChatBot` | sgcAI |
| `TsgcAIOpenAITranslator` | sgcAI |
| `TsgcAIOpenAIAssistant` | sgcAI |
| `TsgcAudioRecorderMCI` | sgcAI |
| `TsgcAudioPlayerMCI` | sgcAI |
| `TsgcAudioRecorderWave` | sgcAI |
| `TsgcTextToSpeechSystem` | sgcAI |
| `TsgcTextToSpeechGoogle` | sgcAI |
| `TsgcTextToSpeechAmazon` | sgcAI |
| `TsgcAIOpenAIEmbeddings` | sgcAI |
| `TsgcAIDatabaseVectorFile` | sgcAI |
| `TsgcAIDatabaseVectorPinecone` | sgcAI |
| `TsgcWSAPIServer_MCP` | sgcAI |
| `TsgcWSAPIClient_MCP` | sgcAI |
| `TsgcWSAPI_Discord` | sgcWebSocket_APIs |
| `TsgcLib_RCON` | sgcLibs |
| `TsgcHTTPAWS_SQS_Client` | sgcHTTP |
| `TsgcHTTPGoogleCloud_PubSub_Client` | sgcHTTP |
| `TsgcHTTPGoogleCloud_Calendar_Client` | sgcHTTP |
| `TsgcHTTPGoogleCloud_FCM_Client` | sgcHTTP |
| `TsgcHTTP_OAuth2_Client` | sgcHTTP |
| `TsgcHTTP_OAuth2_Server` | sgcHTTP |
| `TsgcHTTP_OAuth2_Server_Provider` | sgcHTTP |
| `TsgcHTTP_JWT_Client` | sgcHTTP |
| `TsgcHTTP_JWT_Server` | sgcHTTP |
| `TsgcWSAPIServer_WebAuthn` | sgcWebSocket_Server_APIs |
| `TsgcWebView2` | sgcWebView2 |
| `TsgcHTTPServer` | sgcHTTP_Server |
| `TsgcWSAPI_Bitfinex` | sgcWebSocket_APIs |
| `TsgcWSAPI_Binance` | sgcWebSocket_APIs |
| `TsgcWSAPI_Binance_Futures` | sgcWebSocket_APIs |
| `TsgcWSAPI_Bitstamp` | sgcWebSocket_APIs |
| `TsgcWSAPI_Huobi` | sgcWebSocket_APIs |
| `TsgcWSAPI_Cex` | sgcWebSocket_APIs |
| `TsgcWSAPI_CexPlus` | sgcWebSocket_APIs |
| `TsgcWSAPI_Bitmex` | sgcWebSocket_APIs |
| `TsgcWSAPI_Kraken` | sgcWebSocket_APIs |
| `TsgcWSAPI_Kraken_V2` | sgcWebSocket_APIs |
| `TsgcWSAPI_Kraken_Futures` | sgcWebSocket_APIs |
| `TsgcWSAPI_Coinbase` | sgcWebSocket_APIs |
| `TsgcWSAPI_ThreeCommas` | sgcWebSocket_APIs |
| `TsgcWSAPI_Kucoin` | sgcWebSocket_APIs |
| `TsgcWSAPI_Kucoin_Futures` | sgcWebSocket_APIs |
| `TsgcWSAPI_OKX` | sgcWebSocket_APIs |
| `TsgcWSAPI_XTB` | sgcWebSocket_APIs |
| `TsgcWSAPI_Bybit` | sgcWebSocket_APIs |
| `TsgcWSAPI_MEXC` | sgcWebSocket_APIs |
| `TsgcWSAPI_MEXC_Futures` | sgcWebSocket_APIs |
| `TsgcWSAPI_Bitget` | sgcWebSocket_APIs |
| `TsgcWSAPI_GateIO` | sgcWebSocket_APIs |
| `TsgcWSAPI_Deribit` | sgcWebSocket_APIs |
| `TsgcWSAPI_CryptoCom` | sgcWebSocket_APIs |
| `TsgcWSAPI_HTX` | sgcWebSocket_APIs |
| `TsgcWSAPI_Forex` | sgcWebSocket_APIs |
| `TsgcHTTP2Client` | sgcHTTP |
| `TsgcGRPCClient` | sgcHTTP |
| `TsgcHTTPRESTServer` | sgcHTTP_REST_Server |
| `TsgcHTTPServer_Users` | sgcHTTP_REST_Server_Users |
| `TsgcHTTPServer_Tenancy` | sgcHTTP_REST_Server_Tenancy |
| `TsgcHTTPServerStats` | sgcHTTP_REST_Server_Stats |
| `TsgcIoTAmazon_MQTT_Client` | sgcIoT |
| `TsgcIoTAzure_MQTT_Client` | sgcIoT |
| `TsgcWSPClient_MQTT` | sgcWebSocket_Protocols |
| `TsgcWSPClient_STOMP` | sgcWebSocket_Protocols |
| `TsgcWSPClient_STOMP_RabbitMQ` | sgcWebSocket_Protocols |
| `TsgcWSPClient_STOMP_ActiveMQ` | sgcWebSocket_Protocols |
| `TsgcWSPClient_WAMP2` | sgcWebSocket_Protocols |
| `TsgcWSPClient_AMQP` | sgcWebSocket_Protocols |
| `TsgcWSPClient_AMQP1` | sgcWebSocket_Protocols |
| `TsgcWSPClient_Kafka` | sgcWebSocket_Protocols |
| `TsgcTCPClient` | sgcTCP_Client_WS |
| `TsgcUDPCLient` | sgcP2P |
| `TsgcWSAPIServer_OpenAPI` | sgcWebSocket_Server_API_OpenAPI |
| `TsgcSTUNClient` | sgcP2P |
| `TsgcTDLib_Telegram` | sgcLibs |
| `TsgcWhatsApp_Client` | sgcLibs |
| `TsgcWSAPI_Pusher` | sgcWebSocket_APIs |
| `TsgcWSAPI_SignalR` | sgcWebSocket_APIs |
| `TsgcWSAPI_SignalRCore` | sgcWebSocket_APIs |
| `TsgcWSAPI_SocketIO` | sgcWebSocket_APIs |
| `TsgcWSAPI_OpenAI` | sgcWebSocket_APIs |
| `TsgcWSPClient_Lightstreamer` | sgcWebSocket_Protocols |
| `TsgcWebSocketClient` | sgcWebSocket |
| `TsgcWebSocketClient_WinHTTP` | sgcWebSocket |

## Professional

Available in Professional and higher.

| Component | unit |
| --- | --- |
| `TsgcHTTP_Cryptohopper` | sgcLibs |
| `TsgcUDPServer` | sgcP2P |
| `TsgcSTUNServer` | sgcP2P |
| `TsgcWSPServer_WebRTC` | sgcWebSocket_Protocols |
| `TsgcWSPServer_broker` | sgcWebSocket_Protocols |
| `TsgcWSPClient_broker` | sgcWebSocket_Protocols |
| `TsgcWSPServer_sgc` | sgcWebSocket_Protocols |
| `TsgcWSPClient_sgc` | sgcWebSocket_Protocols |
| `TsgcWSPServer_Dataset` | sgcWebSocket_Protocols |
| `TsgcWSPClient_Dataset` | sgcWebSocket_Protocols |
| `TsgcWSPServer_Files` | sgcWebSocket_Protocols |
| `TsgcWSPClient_Files` | sgcWebSocket_Protocols |
| `TsgcWSPServer_Presence` | sgcWebSocket_Protocols |
| `TsgcWSPClient_Presence` | sgcWebSocket_Protocols |
| `TsgcWSPServer_WAMP` | sgcWebSocket_Protocols |
| `TsgcWSPClient_WAMP` | sgcWebSocket_Protocols |
| `TsgcWebSocketServer` | sgcWebSocket |
| `TsgcWebSocketHTTPServer` | sgcWebSocket |
| `TsgcWebSocketProxyServer` | sgcWebSocket |
| `TsgcWebSocketLoadBalancerServer` | sgcWebSocket |
| `TsgcWebSocketFirewall` | sgcWebSocket |
| `TsgcWSRateLimiter` | sgcWebSocket_Server_RateLimiter |
| `TsgcWSCircuitBreaker` | sgcWebSocket_CircuitBreaker |
| `TsgcWSAPIKeyManager` | sgcWebSocket_Server_APIKeyManager |

## Enterprise

Available in Enterprise and higher.

| Component | unit |
| --- | --- |
| `TsgcWSAPIServer_WebPush` | sgcWebSocket_Server_APIs |
| `TsgcWebPush_Client` | sgcHTTP |
| `TsgcTURNClient` | sgcP2P |
| `TsgcTURNServer` | sgcP2P |
| `TsgcICEClient` | sgcP2P |
| `TsgcRTCPeerConnection` | sgcP2P |
| `TsgcWSPServer_RTCPeerConnection` | sgcWebSocket_Protocols |
| `TsgcWSPServer_E2EE` | sgcWebSocket_Protocols |
| `TsgcWSPClient_E2EE` | sgcWebSocket_Protocols |
| `TsgcWSCluster` | sgcWebSocket_Cluster |
| `TsgcWebSocketServer_HTTPAPI` | sgcWebSocket |

## All-Access

Available only in the All-Access edition.

| Component | unit |
| --- | --- |
| `TsgcHTMLDesignSurface` | sgcHTMLDesign_Surface |
| `TsgcHTMLDesignServer` | sgcHTMLDesign_Server_Indy |
| `TsgcHTMLPageBuilder` | sgcHTML_Component |
| `TsgcHTMLThemeController` | sgcHTML_Component |
| `TsgcHTMLEngine_Server` | sgcHTML_Engine_Server |
| `TsgcHTMLComponent_Login` | sgcHTML_Component_Login |
| `TsgcHTMLComponent_NavBar` | sgcHTML_Component_NavBar |
| `TsgcHTMLComponent_Form` | sgcHTML_Component_Form |
| `TsgcHTMLComponent_StatCard` | sgcHTML_Component_StatCard |
| `TsgcHTMLComponent_Spinner` | sgcHTML_Component_Spinner |
| `TsgcHTMLComponent_Sidebar` | sgcHTML_Component_Sidebar |
| `TsgcHTMLComponent_Modal` | sgcHTML_Component_Modal |
| `TsgcHTMLComponent_Toast` | sgcHTML_Component_Toast |
| `TsgcHTMLComponent_Pagination` | sgcHTML_Component_Pagination |
| `TsgcHTMLComponent_Tabs` | sgcHTML_Component_Tabs |
| `TsgcHTMLComponent_Breadcrumb` | sgcHTML_Component_Breadcrumb |
| `TsgcHTMLComponent_Accordion` | sgcHTML_Component_Accordion |
| `TsgcHTMLComponent_Offcanvas` | sgcHTML_Component_Offcanvas |
| `TsgcHTMLComponent_Chart` | sgcHTML_Component_Chart |
| `TsgcHTMLComponent_Gauge` | sgcHTML_Component_Gauge |
| `TsgcHTMLComponent_Dropdown` | sgcHTML_Component_Dropdown |
| `TsgcHTMLComponent_Timeline` | sgcHTML_Component_Timeline |
| `TsgcHTMLComponent_InputGroup` | sgcHTML_Component_InputGroup |
| `TsgcHTMLComponent_ButtonGroup` | sgcHTML_Component_ButtonGroup |
| `TsgcHTMLComponent_DataTable` | sgcHTML_Component_DataTable |
| `TsgcHTMLComponent_Stepper` | sgcHTML_Component_Stepper |
| `TsgcHTMLComponent_TreeView` | sgcHTML_Component_TreeView |
| `TsgcHTMLComponent_Avatar` | sgcHTML_Component_Avatar |
| `TsgcHTMLComponent_Rating` | sgcHTML_Component_Rating |
| `TsgcHTMLComponent_Calendar` | sgcHTML_Component_Calendar |
| `TsgcHTMLComponent_FileUpload` | sgcHTML_Component_FileUpload |
| `TsgcHTMLDashboardLayout` | sgcHTML_Component_DashboardLayout |
| `TsgcHTMLComponent_Popover` | sgcHTML_Component_Popover |
| `TsgcHTMLComponent_Placeholder` | sgcHTML_Component_Placeholder |
| `TsgcHTMLComponent_Image` | sgcHTML_Component_Image |
| `TsgcHTMLComponent_Video` | sgcHTML_Component_Video |
| `TsgcHTMLComponent_Carousel` | sgcHTML_Component_Carousel |
| `TsgcHTMLComponent_DatePicker` | sgcHTML_Component_DatePicker |
| `TsgcHTMLComponent_Select` | sgcHTML_Component_Select |
| `TsgcHTMLComponent_Toolbar` | sgcHTML_Component_Toolbar |
| `TsgcHTMLComponent_Panel` | sgcHTML_Component_Panel |
| `TsgcHTMLComponent_ListGroup` | sgcHTML_Component_ListGroup |
| `TsgcHTMLComponent_SocialLogin` | sgcHTML_Component_SocialLogin |
| `TsgcHTMLComponent_WebAuthnLogin` | sgcHTML_Component_WebAuthnLogin |
| `TsgcHTMLComponent_OAuthCallback` | sgcHTML_Component_OAuthCallback |
| `TsgcHTMLComponent_Grid` | sgcHTML_Component_Grid |
| `TsgcHTMLComponent_ChatBox` | sgcHTML_Component_ChatBox |
| `TsgcHTMLThemeBuilder` | sgcHTML_ThemeBuilder |
| `TsgcHTMLComponent_Notification` | sgcHTML_Component_Notification |
| `TsgcHTMLComponent_Map` | sgcHTML_Component_Map |
| `TsgcHTMLComponent_KanbanBoard` | sgcHTML_Component_KanbanBoard |
| `TsgcHTMLComponent_Edit` | sgcHTML_Component_Edit |
| `TsgcHTMLComponent_Memo` | sgcHTML_Component_Edit |
| `TsgcHTMLComponent_CheckBox` | sgcHTML_Component_Edit |
| `TsgcHTMLComponent_RadioGroup` | sgcHTML_Component_Edit |
| `TsgcHTMLComponent_RichEditor` | sgcHTML_Component_RichEditor |
| `TsgcHTMLComponent_AIChat` | sgcHTML_Component_AIChat |
| `TsgcHTMLComponent_Chat` | sgcHTML_Component_Chat |
| `TsgcHTMLComponent_Scheduler` | sgcHTML_Component_Scheduler |
| `TsgcHTMLComponent_Gantt` | sgcHTML_Component_Gantt |
| `TsgcHTMLComponent_Diagram` | sgcHTML_Component_Diagram |
| `TsgcHTMLComponent_AutoComplete` | sgcHTML_Component_AutoComplete |
| `TsgcHTMLComponent_Snackbar` | sgcHTML_Component_Snackbar |
| `TsgcHTMLComponent_Site` | sgcHTML_Component_Site |
| `TsgcHTMLComponent_MultiSelect` | sgcHTML_Component_MultiSelect |
| `TsgcHTMLComponent_Transfer` | sgcHTML_Component_Transfer |
| `TsgcHTMLComponent_TimePicker` | sgcHTML_Component_TimePicker |
| `TsgcHTMLComponent_DateTimePicker` | sgcHTML_Component_TimePicker |
| `TsgcHTMLComponent_DateRangePicker` | sgcHTML_Component_TimePicker |
| `TsgcHTMLComponent_Slider` | sgcHTML_Component_Slider |
| `TsgcHTMLComponent_RangeSlider` | sgcHTML_Component_Slider |
| `TsgcHTMLComponent_ColorPicker` | sgcHTML_Component_ColorPicker |
| `TsgcHTMLComponent_ProgressBar` | sgcHTML_Component_ProgressBar |
| `TsgcHTMLComponent_ContextMenu` | sgcHTML_Component_ContextMenu |
| `TsgcHTMLComponent_Badge` | sgcHTML_Component_Badge |
| `TsgcHTMLComponent_Chip` | sgcHTML_Component_Badge |
| `TsgcHTMLComponent_Splitter` | sgcHTML_Component_Splitter |
| `TsgcHTMLComponent_QRCode` | sgcHTML_Component_QRCode |
| `TsgcHTMLComponent_Barcode` | sgcHTML_Component_Barcode |
| `TsgcHTMLComponent_CameraScanner` | sgcHTML_Component_CameraScanner |
| `TsgcHTMLComponent_NumPad` | sgcHTML_Component_NumPad |
| `TsgcHTMLComponent_CommandPalette` | sgcHTML_Component_CommandPalette |
| `TsgcHTMLComponent_EmptyState` | sgcHTML_Component_EmptyState |
| `TsgcHTMLComponent_SignaturePad` | sgcHTML_Component_SignaturePad |
| `TsgcHTMLComponent_PivotTable` | sgcHTML_Component_PivotTable |
| `TsgcHTMLComponent_TreeGrid` | sgcHTML_Component_TreeGrid |
| `TsgcHTMLComponent_Presence` | sgcHTML_Component_Presence |
| `TsgcHTMLComponent_ActivityFeed` | sgcHTML_Component_ActivityFeed |
| `TsgcHTMLComponent_AuditTrail` | sgcHTML_Component_ActivityFeed |
| `TsgcHTMLComponent_JobProgress` | sgcHTML_Component_JobProgress |
| `TsgcHTMLComponent_LogViewer` | sgcHTML_Component_LogViewer |
| `TsgcHTMLComponent_PDFViewer` | sgcHTML_Component_PDFViewer |
| `TsgcHTMLComponent_Sparkline` | sgcHTML_Component_Sparkline |
| `TsgcHTMLComponent_Heatmap` | sgcHTML_Component_Heatmap |
| `TsgcHTMLComponent_TreeMap` | sgcHTML_Component_TreeMap |
| `TsgcHTMLComponent_CandlestickChart` | sgcHTML_Component_CandlestickChart |
| `TsgcHTMLComponent_UserManagement` | sgcHTML_Component_UserManagement |
| `TsgcHTMLComponent_ImpersonateBanner` | sgcHTML_Component_UserManagement |
| `TsgcHTMLComponent_RolesPermissions` | sgcHTML_Component_RolesPermissions |
| `TsgcHTMX_Engine_Server` | sgcHTMX_Engine_Server |
| `TsgcHTMX_Fragment` | sgcHTMX_Fragment |
| `TsgcHTMX_Router` | sgcHTMX_Router |
| `TsgcQUICClient` | sgcQUIC |
| `TsgcQUICServer` | sgcQUIC |
| `TsgcHTTP3Client` | sgcQUIC |
| `TsgcHTTP3Server` | sgcQUIC |

