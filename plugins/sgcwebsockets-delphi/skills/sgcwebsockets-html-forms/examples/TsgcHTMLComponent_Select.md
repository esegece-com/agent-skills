# TsgcHTMLComponent_Select - Example

Extracted from `uComponents.pas` in the **60.HTML/00.QuickStart/02.Components** demo: the interface `uses` clause, the `TsgcHTMLComponent_Select` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_Select](../reference/api/TsgcHTMLComponent_Select.md)
Source demo: `60.HTML/00.QuickStart/02.Components` (file `uComponents.pas`)

```pascal
uses
  Windows, Classes, Controls, Forms, StdCtrls, ShellAPI,
  // sgc
  sgcHTTP_Server, sgcHTMLDesign_Server_Indy, sgcHTMLDesign_Surface,
  sgcHTML_Component_NavBar, sgcHTML_Component_StatCard,
  sgcHTML_Component_Chart, sgcHTML_Component_Panel,
  sgcHTML_Component_ProgressBar, sgcHTML_Component_Edit,
  sgcHTML_Component_Select, sgcHTML_Component_Tabs;

    SelectRegion: TsgcHTMLComponent_Select;

```

