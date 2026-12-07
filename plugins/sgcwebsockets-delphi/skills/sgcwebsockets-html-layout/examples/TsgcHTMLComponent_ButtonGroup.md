# TsgcHTMLComponent_ButtonGroup - Example

Extracted from `uEvents.pas` in the **60.HTML/00.QuickStart/03.Events** demo: the interface `uses` clause, the `TsgcHTMLComponent_ButtonGroup` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_ButtonGroup](../reference/api/TsgcHTMLComponent_ButtonGroup.md)
Source demo: `60.HTML/00.QuickStart/03.Events` (file `uEvents.pas`)

```pascal
uses
  Windows, SysUtils, Classes, Controls, Forms, StdCtrls, ShellAPI,
  // sgc
  sgcHTTP_Server, sgcHTMLDesign_Server_Indy, sgcHTMLDesign_Surface,
  sgcHTMLDesign_Actions, sgcHTML_Component_NavBar,
  sgcHTML_Component_ButtonGroup, sgcHTML_Component_Panel,
  sgcHTML_Component_StatCard;

    HelloButton: TsgcHTMLComponent_ButtonGroup;
    AddButton: TsgcHTMLComponent_ButtonGroup;

```

