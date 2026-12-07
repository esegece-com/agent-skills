# TsgcHTMLDesignSurface - Example

Extracted from `uHelloWorld.pas` in the **60.HTML/00.QuickStart/01.HelloWorld** demo: the interface `uses` clause, the `TsgcHTMLDesignSurface` instance declarations and the routines that use them.

API reference: [TsgcHTMLDesignSurface](../reference/api/TsgcHTMLDesignSurface.md)
Source demo: `60.HTML/00.QuickStart/01.HelloWorld` (file `uHelloWorld.pas`)

```pascal
uses
  Windows, Classes, Controls, Forms, StdCtrls, ShellAPI,
  // sgc
  sgcHTTP_Server, sgcHTMLDesign_Server_Indy, sgcHTMLDesign_Surface,
  sgcHTML_Component_Panel;

    Surface: TsgcHTMLDesignSurface;

```

