---
name: sgcui-planner
description: Use for the eSeGeCe sgcPlanner components in Delphi or C++Builder: scheduler, Gantt and Kanban views over shared planner data, dataset sources, iCalendar and MS Project import and export, and Google, Microsoft Graph, CalDAV and iCal subscription sync.
compatibility: Requires Delphi 7 to Delphi 13 (FireMonkey from Delphi XE6), or C++Builder 2007 to 13. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI
---

# sgcPlanner

sgcPlanner is three views over one data model. A `TsgcPlannerData` holds the
items, resources, statuses, dependencies and the working calendar, and a
Scheduler, a Gantt and a Kanban board bound to it show and edit the same
items. A card dragged to Done on the board moves in the Gantt and the
Scheduler at once, because no view keeps a copy.

## When to use this skill

- Show appointments in day, work week, week, month, agenda or timeline views
- Plan a project as a Gantt chart with dependencies, milestones and progress
- Run a task board with status columns, swimlanes and WIP limits
- Keep two or three of these views in step on the same items
- Remind the user some minutes before an item starts
- Sync with Google Calendar, Outlook (Microsoft Graph) or a CalDAV server,
  or subscribe to an iCalendar feed
- Load items from a `TDataSet`, import and export iCalendar or MS Project XML

For a plain grid of tasks load `sgcui-grid`. Printing and PDF export of the
views rely on `sgcui-core` and `sgcui-pdf`.

## Install and uses clause

The components are on the SGC Planner palette page:

```pascal
uses
  sgcPlanner_Data, sgcPlanner_Scheduler, sgcPlanner_Gantt_VCL,
  sgcPlanner_Kanban_VCL, sgcPlanner_Scheduler_VCL;
```

`sgcPlanner_Scheduler` gives you the Scheduler view values (`psvDay`,
`psvWorkWeek`, ...). FireMonkey uses the `_FMX` units. Reminders are in
`sgcPlanner_Reminders`. The calendar sync components are in the separate
sgcPlannerWS bridge package (units `sgcPlannerWS_Google`, `sgcPlannerWS_Graph`,
`sgcPlannerWS_CalDAV`, `sgcPlannerWS_ICal`), which needs sgcWebSockets.

## Before you start, ask the developer

If your host offers a structured question tool, for example Claude Code's
`AskUserQuestion`, use it. Otherwise ask in chat before writing code:

1. **Which views?** Scheduler, Gantt, Kanban, or several on one data object.
2. **Registered or Community?** Recurrence, dependency arrows,
   auto-scheduling, critical path, baselines, the timeline view, swimlanes,
   WIP limits, iCalendar, MS Project and every sync bridge are Registered.
3. **Where are the items stored?** A dataset (`TsgcPlannerSource_DataSet`
   with `WriteBack`), a JSON file, or a remote calendar.
4. **Which calendar service, if any?** Google needs a Google Cloud OAuth2
   client, Outlook a Microsoft token with `Calendars.ReadWrite`, CalDAV a URL
   and credentials. All of them need sgcWebSockets and OpenSSL.
5. **Time zones?** Items can carry their own `TimeZone`; the views show
   `DisplayTimeZone`.

## Components in this skill

| Component | Use it for |
| --- | --- |
| `TsgcPlannerData` | The shared model: items, resources, statuses, dependencies, calendar, undo |
| `TsgcVCLScheduler` / `TsgcFMXScheduler` | Calendar views of the items |
| `TsgcVCLGantt` / `TsgcFMXGantt` | Task tree plus bars, dependencies and baselines |
| `TsgcVCLKanban` / `TsgcFMXKanban` | Board with one column per status |
| `TsgcPlannerSource_DataSet` | Loads items, resources and dependencies from datasets, writes edits back |
| `TsgcPlannerRenderer` | Headless PNG and SVG of a view |
| `TsgcPlannerICalendar`, `TsgcPlannerMSProject` | iCalendar and MS Project XML import and export (Registered) |
| `TsgcPlannerGoogleSync`, `TsgcPlannerGraphSync`, `TsgcPlannerCalDAVSync` | Two-way calendar sync (Registered) |
| `TsgcPlannerICalSubscription` | Read-only `.ics` feed merged into the data (Registered) |

## Quickstart, three views on one data object

```pascal
function AddTask(aData: TsgcPlannerData; const aId, aTitle: string;
  aStart, aFinish: TDateTime; const aStatus, aOwner: string): TsgcPlannerItem;
begin
  Result := aData.AddItem(aId);
  Result.Title := aTitle;
  Result.Start := aStart;
  Result.Finish := aFinish; // exclusive
  Result.Status := aStatus;
  Result.Resources := aOwner;
end;

procedure LoadProject(aData: TsgcPlannerData);
var
  vMonday: TDateTime;
begin
  vMonday := EncodeDate(2026, 10, 5);
  aData.BeginUpdate; // one notification for the whole load
  try
    aData.Statuses.AddStatus('todo', 'To do');
    aData.Statuses.AddStatus('doing', 'In progress');
    aData.Statuses.AddStatus('done', 'Done');
    aData.Resources.AddResource('ana', 'Ana Lopez');
    aData.Resources.AddResource('ben', 'Ben Carter');
    AddTask(aData, 'design', 'Design', vMonday + EncodeTime(8, 0, 0, 0),
      vMonday + 2 + EncodeTime(17, 0, 0, 0), 'doing', 'ana').Progress := 50;
    AddTask(aData, 'build', 'Build', vMonday + 3 + EncodeTime(8, 0, 0, 0),
      vMonday + 7 + EncodeTime(17, 0, 0, 0), 'todo', 'ben');
    // Build starts when Design finishes
    aData.Dependencies.AddDependency('design', 'build');
  finally
    aData.EndUpdate;
  end;
end;

procedure CreatePlanner(aForm: TForm);
var
  oData: TsgcPlannerData;
  oGantt: TsgcVCLGantt;
  oKanban: TsgcVCLKanban;
  oScheduler: TsgcVCLScheduler;
begin
  oData := TsgcPlannerData.Create(aForm);
  LoadProject(oData);

  // three views, one data object
  oGantt := TsgcVCLGantt.Create(aForm);
  oGantt.Parent := aForm;
  oGantt.Align := alTop;
  oGantt.Height := 300;
  oGantt.Data := oData;

  oKanban := TsgcVCLKanban.Create(aForm);
  oKanban.Parent := aForm;
  oKanban.Align := alRight;
  oKanban.Width := 560;
  oKanban.Data := oData;

  oScheduler := TsgcVCLScheduler.Create(aForm);
  oScheduler.Parent := aForm;
  oScheduler.Align := alClient;
  oScheduler.View := psvWorkWeek;
  oScheduler.Date := EncodeDate(2026, 10, 5);
  oScheduler.Data := oData;
end;
```

On FireMonkey the same code uses `TsgcFMXGantt`, `TsgcFMXKanban` and
`TsgcFMXScheduler` with `TAlignLayout`. Save and load the whole model with
`aData.SaveToFile('plan.json');` and `aData.LoadFromFile('plan.json');`.

## Reminders

`ReminderMinutes` is a property of the item (-1 means none).
`TsgcPlannerReminders` is a plain object, not a timer: call `Check` from your
own timer.

```pascal
uses
  SysUtils, Classes, Forms, Dialogs, ExtCtrls,
  sgcPlanner_DateUtils, sgcPlanner_Data, sgcPlanner_Reminders;

procedure TFormMain.StartReminders(aData: TsgcPlannerData);
begin
  FData := aData;
  // the item reminds 15 minutes before every occurrence
  FData.FindItem('sync').ReminderMinutes := 15;
  FReminders := TsgcPlannerReminders.Create(FData);
  FReminders.OnReminder := DoReminder;
  // a plain object, not a timer: the application decides how often
  FTimer := TTimer.Create(Self);
  FTimer.Interval := 30000;
  FTimer.OnTimer := DoTimer;
  FTimer.Enabled := True;
end;

procedure TFormMain.DoTimer(Sender: TObject);
begin
  if FInReminder then
    Exit; // the dialog is modal: no second check while it is open
  FInReminder := True;
  try
    // Check takes the current time in the display time zone
    FReminders.Check(sgcPlannerDateTimeOf(sgcPlannerConvertTimeZone(
      sgcPlannerTimeOf(Now), 'Local', FData.DisplayTimeZone)));
  finally
    FInReminder := False;
  end;
end;

procedure TFormMain.DoReminder(Sender: TObject; aItem: TsgcPlannerItem;
  const aStart: TDateTime; var aDismiss: Boolean;
  var aSnoozeMinutes: Integer);
begin
  ShowMessage(Format('%s starts at %s', [aItem.Title,
    FormatDateTime('ddd d mmm hh:nn', aStart)]));
  // aDismiss is True on entry, so this occurrence does not remind again;
  // aSnoozeMinutes := 5 would raise it again 5 minutes from now
  if Pos('urgent', aItem.Tags) > 0 then
    aSnoozeMinutes := 5;
end;
```

## Calendar sync

The bridges change `Data` on the main thread inside one update, so the views
repaint once. A read-only feed takes four lines:

```pascal
procedure TForm2.SubscribeHolidays(aData: TsgcPlannerData);
begin
  FHolidays := TsgcPlannerICalSubscription.Create(Self);
  FHolidays.Data := aData;
  FHolidays.URL := 'https://calendar.example.com/holidays.ics';
  FHolidays.RefreshInterval := 60; // minutes, 0 downloads once
  FHolidays.Active := True;
end;
```

The two-way syncs share one shape: `Data`, `StateFileName` for the JSON sync
state, `AutoSyncInterval` in seconds, `Sync` or `SyncAsync`, and
`OnConflict`, `OnFilterItem`, `OnSyncDone`, `OnError`. `TsgcPlannerGoogleSync`
takes a `Client` (`TsgcHTTPGoogleCloud_Calendar_Client` of sgcWebSockets) and a
`CalendarId`. `TsgcPlannerGraphSync` takes `AccessToken` or renews it in
`OnGetToken`. `TsgcPlannerCalDAVSync` takes `CalendarURL` plus `UserName` and
`Password` or `BearerToken`. The later change wins a conflict unless
`OnConflict` decides otherwise.

## Things that catch people out

- `Finish` is exclusive. An all-day item on 1 October runs to 2 October 00:00.
- Keep the sync state file together with the items it describes. A synced
  item missing from `Data` counts as deleted locally, and the next sync
  deletes the remote event. If you do not save the items, leave
  `StateFileName` empty.
- Items with the `ics:` prefix (the default `IdPrefix` of a subscription) are
  never pushed by the two-way syncs. Change both prefixes together.
- In the Community build `Schedule` and `SetBaseline` of the Gantt raise
  `EsgcPlannerError`, a recurring item appears once, no dependency arrows are
  drawn, and `TsgcPlannerICalendar` and `TsgcPlannerMSProject` do not exist.
- A view with no `Data` uses an internal data object of its own. Set `Data`
  on every view you want in step.
- The Scheduler with `Date` 0 follows the clock. Set `Date` or call `GoToday`.
- An `OnChange` handler that changes the data on every notification raises
  `EsgcPlannerError` after 8 rounds. Change the data only when it differs.
- Reminder state (dismissed, snoozed) is not saved to JSON, so a reminder
  that is still due is raised again after a restart.
- A handler added with `AddListener` must be removed with `RemoveListener`
  before its owner is freed.
- `TsgcPlannerSource_DataSet` writes back only with `WriteBack` True, and
  only after the dataset leaves edit or insert state.

## Routing

- **Find a component**: `reference/components-index.md` lists every component and its `unit`, grouped by module.
- **Uses clause**: add the component's `unit:` value (shown on its API page) to your `uses` clause. Nothing compiles without it.
- **API detail**: `reference/api/<Component>.md` has the Properties, Events and Methods, each in both Delphi and C++Builder form. Where the help documents a component, the page also opens with an `Overview` section (what it is and how to set it up) and ends with `Method details` (parameters, return value, remarks and examples for each documented method).
- **Option / enum / event types**: property and event types link to `reference/types/<TypeName>.md`, which documents the sub-properties of option classes, the values of enums, and the parameter list of event handlers.
- **Examples**: `examples/index.md` is the full demo catalog; `examples/<Component>.md` is a focused, real usage snippet.
- **Concepts**: `concepts/overview.md` (getting started + uses-clause rule).
- **Version history**: `reference/history.md` lists what changed in each sgcUI release.

Only public and published members are documented. Method bodies, private fields and protected members are intentionally not included.

