# TsgcPlannerData - Example

Extracted from `uHelloScheduler.pas` in the **Planner/Delphi/00.QuickStart/01.HelloScheduler** demo: the interface `uses` clause, the `TsgcPlannerData` instance declarations and the routines that use them.

API reference: [TsgcPlannerData](../reference/api/TsgcPlannerData.md)
Source demo: `Planner/Delphi/00.QuickStart/01.HelloScheduler` (file `uHelloScheduler.pas`)

```pascal
uses
  SysUtils, DateUtils, Classes, Controls, Forms,
  // sgc
  sgcPlanner_Data, sgcPlanner_VCL, sgcPlanner_Scheduler,
  sgcPlanner_Scheduler_VCL;

    PlannerData: TsgcPlannerData;

procedure TfrmHelloScheduler.DoAddAppointment(const aTitle: string;
  aDay: Integer; aFromHour, aToHour: Double; aColor: Cardinal);
var
  vMonday: TDateTime;
  oItem: TsgcPlannerItem;
begin
  { StartOfTheWeek (unit DateUtils) returns the Monday of the current week
    at 0:00. aDay 0 is Monday, 4 is Friday. One hour is 1 / 24 of a day. }
  vMonday := StartOfTheWeek(Date);

  { AddItem creates the appointment, an empty Id would generate one }
  oItem := PlannerData.AddItem;
  oItem.Title := aTitle;
  oItem.Start := vMonday + aDay + aFromHour / 24;
  oItem.Finish := vMonday + aDay + aToHour / 24;
  { colours are $AARRGGBB values, $FF is fully opaque }
  oItem.Color := aColor;
end;

procedure TfrmHelloScheduler.FormCreate(Sender: TObject);
begin
  { BeginUpdate and EndUpdate bracket the changes, so the Scheduler repaints
    once, at EndUpdate, and not after every appointment. }
  PlannerData.BeginUpdate;
  try
    DoAddAppointment('Team meeting', 0, 9, 10, $FF2A78D6);
    DoAddAppointment('Customer call', 0, 11.5, 12.5, $FFEB6834);
    DoAddAppointment('Design review', 1, 10, 12, $FF16A34A);
    DoAddAppointment('Lunch with Anna', 2, 13, 14, $FF9333EA);
    DoAddAppointment('Sprint planning', 3, 9, 11, $FF2A78D6);
    DoAddAppointment('Dentist', 3, 16, 17, $FFDC2626);
    DoAddAppointment('Release', 4, 14, 16.5, $FF0891B2);
  finally
    PlannerData.EndUpdate;
  end;
end;

```

