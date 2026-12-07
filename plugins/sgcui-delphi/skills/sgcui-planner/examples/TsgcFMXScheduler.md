# TsgcFMXScheduler - Example

Extracted from `uHelloScheduler.pas` in the **Planner/FMX/00.QuickStart/01.HelloScheduler** demo: the interface `uses` clause, the `TsgcFMXScheduler` instance declarations and the routines that use them.

API reference: [TsgcFMXScheduler](../reference/api/TsgcFMXScheduler.md)
Source demo: `Planner/FMX/00.QuickStart/01.HelloScheduler` (file `uHelloScheduler.pas`)

```pascal
uses
  System.Types, System.UITypes, System.Variants, FMX.Types, FMX.Graphics,
  FMX.Dialogs, FMX.StdCtrls, FMX.Controls.Presentation, System.SysUtils,
  System.DateUtils, System.Classes, FMX.Controls, FMX.Forms,
  // sgc
  sgcPlanner_Data, sgcPlanner_FMX, sgcPlanner_Scheduler,
  sgcPlanner_Scheduler_FMX;

    Scheduler: TsgcFMXScheduler;

```

