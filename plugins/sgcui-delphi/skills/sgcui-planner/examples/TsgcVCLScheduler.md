# TsgcVCLScheduler - Example

Extracted from `uHelloScheduler.pas` in the **Planner/Delphi/00.QuickStart/01.HelloScheduler** demo: the interface `uses` clause, the `TsgcVCLScheduler` instance declarations and the routines that use them.

API reference: [TsgcVCLScheduler](../reference/api/TsgcVCLScheduler.md)
Source demo: `Planner/Delphi/00.QuickStart/01.HelloScheduler` (file `uHelloScheduler.pas`)

```pascal
uses
  SysUtils, DateUtils, Classes, Controls, Forms,
  // sgc
  sgcPlanner_Data, sgcPlanner_VCL, sgcPlanner_Scheduler,
  sgcPlanner_Scheduler_VCL;

    Scheduler: TsgcVCLScheduler;

```

