# TsgcHTMLComponent_Grid - Example

Extracted from `uDatabase.pas` in the **60.HTML/00.QuickStart/05.Database** demo: the interface `uses` clause, the `TsgcHTMLComponent_Grid` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_Grid](../reference/api/TsgcHTMLComponent_Grid.md)
Source demo: `60.HTML/00.QuickStart/05.Database` (file `uDatabase.pas`)

```pascal
uses
  Windows, SysUtils, Classes, Controls, Forms, StdCtrls, ShellAPI, DB,
  {FireDAC: the components on the form and the SQLite driver, with the
    SQLite engine linked into the exe so no sqlite3.dll is needed. A VCL
    application also needs FireDAC.Comp.UI and FireDAC.VCLUI.Wait, or
    FireDAC raises "Object factory ... TFDGUIxWaitCursor is missing".}
  FireDAC.Comp.Client, FireDAC.Stan.Def, FireDAC.Stan.Async, FireDAC.DApt,
  FireDAC.Phys.SQLite, FireDAC.Phys.SQLiteWrapper.Stat, FireDAC.Comp.UI,
  FireDAC.VCLUI.Wait,
  // sgc
  sgcHTTP_Server, sgcHTMLDesign_Server_Indy, sgcHTMLDesign_Surface,
  sgcHTMLDesign_Actions, sgcHTML_Component_Grid, sgcHTML_Component_Form,
  sgcHTML_Component_Panel;

    CustomersGrid: TsgcHTMLComponent_Grid;

```

