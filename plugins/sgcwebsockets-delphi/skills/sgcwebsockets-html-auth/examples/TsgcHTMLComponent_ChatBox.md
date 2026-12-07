# TsgcHTMLComponent_ChatBox - Example

Extracted from `sgcField_Pages.pas` in the **60.HTML/01.RunTime/17.FieldService** demo: the interface `uses` clause, the `TsgcHTMLComponent_ChatBox` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_ChatBox](../reference/api/TsgcHTMLComponent_ChatBox.md)
Source demo: `60.HTML/01.RunTime/17.FieldService` (file `sgcField_Pages.pas`)

```pascal
uses
  System.SysUtils, System.Classes, System.DateUtils, System.SyncObjs,
  System.NetEncoding, System.Math,
  // Data
  Data.DB,
  // sgcHTML - node layer
  sgcHTML_Enums, sgcHTML_Nodes, sgcHTML_Nodes_Bootstrap, sgcHTML_Nodes_Forms,
  sgcHTML_Nodes_Table, sgcHTML_Template_Bootstrap,
  // sgcHTML - components
  sgcHTML_Component, sgcHTML_Component_Accordion, sgcHTML_Component_ActivityFeed,
  sgcHTML_Component_Avatar, sgcHTML_Component_Badge,
  sgcHTML_Component_Breadcrumb, sgcHTML_Component_Calendar,
  sgcHTML_Component_CameraScanner, sgcHTML_Component_Chart,
  sgcHTML_Component_Chat, sgcHTML_Component_ChatBox,
  sgcHTML_Component_CommandPalette, sgcHTML_Component_ContextMenu,
  sgcHTML_Component_DataTable, sgcHTML_Component_DatePicker,
  sgcHTML_Component_Diagram, sgcHTML_Component_Dropdown,
  sgcHTML_Component_EmptyState, sgcHTML_Component_FileUpload,
  sgcHTML_Component_Form, sgcHTML_Component_Gantt, sgcHTML_Component_Gauge,
  sgcHTML_Component_Grid, sgcHTML_Component_Heatmap,
  sgcHTML_Component_JobProgress, sgcHTML_Component_LogViewer,
  sgcHTML_Component_Login, sgcHTML_Component_Map, sgcHTML_Component_Modal,
  sgcHTML_Component_MultiSelect, sgcHTML_Component_Notification,
  sgcHTML_Component_NotificationInbox,
  sgcHTML_Component_NotificationPreferences,
  sgcHTML_Component_Offcanvas, sgcHTML_Component_Pagination,
  sgcHTML_Component_Placeholder, sgcHTML_Component_Popover,
  sgcHTML_Component_Presence, sgcHTML_Component_ProgressBar,
  sgcHTML_Component_Rating, sgcHTML_Component_Scheduler,
  sgcHTML_Component_Select, sgcHTML_Component_SignaturePad,
  sgcHTML_Component_Slider, sgcHTML_Component_Snackbar,
  sgcHTML_Component_Sparkline, sgcHTML_Component_Splitter,
  sgcHTML_Component_StatCard, sgcHTML_Component_Stepper,
  sgcHTML_Component_Tabs, sgcHTML_Component_TimePicker,
  sgcHTML_Component_Timeline, sgcHTML_Component_Toast,
  sgcHTML_Component_TreeGrid, sgcHTML_Component_TreeMap,
  sgcHTML_Component_TreeView, sgcHTML_Component_WebAuthnLogin,
  // sgc
  sgcField_Types, sgcField_Notify;

  oBox: TsgcHTMLComponent_ChatBox;
  oBox: TsgcHTMLComponent_ChatBox;

{ ... truncated, see the full demo at 60.HTML/01.RunTime/17.FieldService/sgcField_Pages.pas }
```

