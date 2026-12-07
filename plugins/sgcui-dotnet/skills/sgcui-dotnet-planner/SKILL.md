---
name: sgcui-dotnet-planner
description: Use for the eSeGeCe sgcPlanner controls in C# or .NET (WinForms, WPF, Avalonia): scheduler, Gantt and Kanban views over the shared TsgcPlannerData, iCalendar and MS Project import and export, and Google, Microsoft Graph and CalDAV calendar sync.
compatibility: Requires .NET 8 to 10 or .NET Framework 4.7.2 on Windows for the WinForms and WPF controls, .NET 8 to 10 with Avalonia 12 for the Avalonia controls; the models also target .NET Standard 2.0 and .NET 6. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI .NET
---

# sgcPlanner .NET

sgcPlanner is three views over one data model, on WinForms, WPF and
Avalonia. A `TsgcPlannerData` holds the items, resources, statuses,
dependencies and the working calendar, and a Scheduler, a Gantt and a Kanban
board bound to it show and edit the same items. A card dragged to Done on the
board moves in the Gantt and the Scheduler at once, because no view keeps a
copy.

## When to use this skill

- Show appointments in day, work week, week, month, agenda, timeline or year views
- Plan a project as a Gantt chart with dependencies, milestones and progress
- Run a task board with status columns, swimlanes and WIP limits
- Keep two or three of these views in step on the same items
- Bind the views to an `ObservableCollection` of your own task objects
- Remind the user some minutes before an item starts
- Sync with Google Calendar, Outlook (Microsoft Graph) or CalDAV, or read an iCalendar feed

For a plain grid of tasks load `sgcui-dotnet-grid`. Printing and PDF export
of the views rely on `sgcui-dotnet-core` and `sgcui-dotnet-pdf`.

## Install

| Package | What it brings |
| --- | --- |
| `esegece.sgcPlanner.WinForms`, `.Wpf`, `.Avalonia` | Scheduler, Gantt and Kanban for that host |
| `esegece.sgcPlanner` | The data model, iCalendar, JSON, reminders, without UI |
| `esegece.sgcPlanner.Rendering` | `TsgcPlannerRenderer`, headless PNG and SVG |
| `esegece.sgcPlanner.sgcWebSockets` | Google, Graph and CalDAV sync and `.ics` subscriptions (Registered) |

Community ids carry a `.Community` suffix, for example
`esegece.sgcPlanner.Wpf.Community`; the sgcWebSockets bridge is Registered
only. The namespace is `esegece.sgcPlanner`. XAML uses
`xmlns:sgc="https://www.esegece.com/sgcui"`.

## Before you start, ask the developer

Use a structured question tool if your host has one, for example Claude Code's
`AskUserQuestion`. Otherwise ask in chat:

1. **WinForms, WPF or Avalonia?** `TsgcWinFormsScheduler`,
   `TsgcWpfScheduler`, `TsgcAvaloniaScheduler`, and the same for Gantt and Kanban.
2. **Which views?** Scheduler, Gantt, Kanban, or several on one `Data`.
3. **Registered or Community?** Recurrence, dependencies with
   auto-scheduling, critical path, baselines, the resource timeline view,
   swimlanes, WIP limits, iCalendar and MS Project exchange and every sync
   bridge are Registered.
4. **Where are the items stored?** Your own objects in a collection
   (`ItemsSource` or `DataSource`), a `DataTable`, a JSON file, or a remote calendar.
5. **Time zones?** Items can carry their own time zone; the views show the
   display time zone of the data.

## Components in this skill

| Component | Use it for |
| --- | --- |
| `TsgcPlannerData` | The shared model: items, resources, statuses, dependencies, calendar, undo |
| `TsgcWinFormsScheduler` / `TsgcWpfScheduler` / `TsgcAvaloniaScheduler` | Calendar views of the items |
| `TsgcWinFormsGantt` / `TsgcWpfGantt` / `TsgcAvaloniaGantt` | Task tree plus bars, dependencies and baselines |
| `TsgcWinFormsKanban` / `TsgcWpfKanban` / `TsgcAvaloniaKanban` | Board with one column per status |
| `TsgcPlannerReminders` | Raises `OnReminder` when you call `Check` |
| `TsgcPlannerRenderer` | Headless PNG and SVG of a view |
| `TsgcPlannerGoogleSync`, `TsgcPlannerGraphSync`, `TsgcPlannerCalDAVSync` | Two-way calendar sync (Registered) |
| `TsgcPlannerICalSubscription` | Read-only `.ics` feed merged into the data (Registered) |

## Quickstart, WinForms: three views on one data object

```csharp
using System;
using System.Windows.Forms;
using esegece.sgcPlanner;

namespace Sample
{
    public class PlannerForm : Form
    {
        private readonly TsgcPlannerData FData = new TsgcPlannerData();

        public PlannerForm()
        {
            Width = 1200;
            Height = 800;
            DateTime vMonday = new DateTime(2026, 10, 5);

            FData.BeginUpdate();
            try
            {
                FData.Statuses.AddStatus("todo", "To do", 0xFF94A3B8);
                FData.Statuses.AddStatus("doing", "In progress", 0xFF3B82F6);
                FData.Statuses.AddStatus("done", "Done", 0xFF22C55E);
                FData.Resources.AddResource("ann", "Ann Lee").Color = 0xFF0EA5E9;

                TsgcPlannerItem oItem = FData.AddItem("t1");
                oItem.Title = "Wireframes";
                oItem.Start = vMonday.AddHours(9);
                oItem.Finish = vMonday.AddDays(1).AddHours(17);
                oItem.Status = "doing";
                oItem.Progress = 40;
                oItem.Resources = "ann";

                oItem = FData.AddItem("t2");
                oItem.Title = "Visual design";
                oItem.Start = vMonday.AddDays(2).AddHours(9);
                oItem.Finish = vMonday.AddDays(3).AddHours(17);
                oItem.Status = "todo";
                FData.Dependencies.AddDependency("t1", "t2"); // drawn in Registered only
            }
            finally
            {
                FData.EndUpdate();
            }

            // every view gets the same Data
            TsgcWinFormsGantt oGantt = new TsgcWinFormsGantt { Dock = DockStyle.Top, Height = 260, Data = FData };
            TsgcWinFormsKanban oKanban = new TsgcWinFormsKanban { Dock = DockStyle.Right, Width = 520, Data = FData };
            TsgcWinFormsScheduler oScheduler = new TsgcWinFormsScheduler { Dock = DockStyle.Fill, Data = FData };
            oScheduler.View = TsgcPlannerSchedulerViewKind.psvWorkWeek;
            oScheduler.Date = vMonday;
            oScheduler.Options.DayStartHour = 7;
            oScheduler.Options.DayEndHour = 19;
            Controls.Add(oScheduler);
            Controls.Add(oKanban);
            Controls.Add(oGantt);
        }
    }
}
```

## Quickstart, WPF bound to your own objects

`ItemsSource` takes any `IEnumerable`, `ICollectionView` or
`CollectionViewSource`. `ItemFields` maps your member names; the defaults are
`Id`, `Title`, `Start`, `Finish`, `Status`, `Progress`, `Resources` and so on,
so a class with those names needs no mapping:

```xml
<Window x:Class="Sample.PlannerWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        Title="Tasks" Width="1100" Height="700">
    <DockPanel>
        <sgc:TsgcWpfKanban x:Name="Board" DockPanel.Dock="Right" Width="480" />
        <sgc:TsgcWpfScheduler x:Name="Calendar" View="psvWorkWeek" ItemsSource="{Binding Tasks}">
            <sgc:TsgcWpfScheduler.ItemFields>
                <sgc:TsgcWpfPlannerItemFields TitleField="Name" StartField="Begin" FinishField="End" />
            </sgc:TsgcWpfScheduler.ItemFields>
        </sgc:TsgcWpfScheduler>
    </DockPanel>
</Window>
```

```csharp
using System;
using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Windows;
using esegece.sgcPlanner;

namespace Sample
{
    public class TTask : INotifyPropertyChanged
    {
        private string FStatus = "todo";
        public string Id { get; set; }
        public string Name { get; set; }
        public DateTime Begin { get; set; }
        public DateTime End { get; set; }
        public string Status
        {
            get { return FStatus; }
            set { FStatus = value; PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(Status))); }
        }
        public event PropertyChangedEventHandler PropertyChanged;
    }

    public partial class PlannerWindow : Window
    {
        public ObservableCollection<TTask> Tasks { get; } = new ObservableCollection<TTask>();

        public PlannerWindow()
        {
            InitializeComponent();
            DateTime vMonday = new DateTime(2026, 10, 5);
            Tasks.Add(new TTask { Id = "t1", Name = "Wireframes", Begin = vMonday.AddHours(9), End = vMonday.AddHours(17) });
            Calendar.Date = vMonday;
            // one data object for both views: the binding of the calendar loads into it,
            // the board shows the same items
            TsgcPlannerData oData = new TsgcPlannerData();
            oData.Statuses.AddStatus("todo", "To do", 0xFF94A3B8);
            oData.Statuses.AddStatus("done", "Done", 0xFF22C55E);
            Calendar.Data = oData;
            Board.Data = oData;
            DataContext = this;
        }
    }
}
```

`ItemsWriteBack` (true by default) writes drags, resizes, progress, title,
new and deleted items back to your objects; `SelectedItem` is the bound
object of the selected item. On WinForms the same binding is `DataSource`
(plus `DataMember`), with `ItemFields` set in code. Each view has its own
binding (`ItemsBinding`), so bind the collection to one view and give the
other views the same `Data`, as above.

## Quickstart, Avalonia

```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        x:Class="Sample.PlannerAvaloniaWindow"
        Title="Tasks" Width="1100" Height="700">
    <DockPanel>
        <sgc:TsgcAvaloniaGantt x:Name="Gantt" DockPanel.Dock="Top" Height="300" />
        <sgc:TsgcAvaloniaScheduler x:Name="Calendar" View="psvWeek" />
    </DockPanel>
</Window>
```

```csharp
using System;
using Avalonia.Controls;
using esegece.sgcPlanner;

namespace Sample
{
    public partial class PlannerAvaloniaWindow : Window
    {
        public PlannerAvaloniaWindow()
        {
            InitializeComponent();
            TsgcPlannerData oData = new TsgcPlannerData();
            TsgcPlannerItem oItem = oData.AddItem("t1");
            oItem.Title = "Kick-off";
            oItem.Start = new DateTime(2026, 10, 5, 9, 0, 0);
            oItem.Finish = new DateTime(2026, 10, 5, 11, 0, 0);
            Calendar.Data = oData;
            Gantt.Data = oData; // the Gantt shows the same items
            Calendar.Date = new DateTime(2026, 10, 5);
        }
    }
}
```

## Reminders

`ReminderMinutes` is a property of the item (-1 means none).
`TsgcPlannerReminders` is a plain object, not a timer: call `Check` from your
own timer with the current time.

```csharp
using System;
using System.Windows.Forms;
using esegece.sgcPlanner;

namespace Sample
{
    public class PlannerReminderHost
    {
        private readonly TsgcPlannerReminders FReminders;
        private readonly Timer FTimer = new Timer();

        public PlannerReminderHost(TsgcPlannerData aData)
        {
            aData.FindItem("t1").ReminderMinutes = 15;
            FReminders = new TsgcPlannerReminders(aData);
            FReminders.OnReminder = DoReminder;
            FTimer.Interval = 30000;
            FTimer.Tick += (s, e) => FReminders.Check(DateTime.Now);
            FTimer.Start();
        }

        private void DoReminder(object Sender, TsgcPlannerItem aItem, DateTime aStart, ref bool aDismiss,
            ref int aSnoozeMinutes)
        {
            // aDismiss is true on entry; aSnoozeMinutes = 5 raises it again in 5 minutes
            MessageBox.Show(aItem.Title + " starts at " + aStart.ToString("ddd d MMM HH:mm"));
        }
    }
}
```

The calendar syncs share one shape: `Data`, a state file for the sync state,
an automatic interval, `Sync` or `SyncAsync`, and conflict, filter, done and
error events. They change `Data` on the UI thread inside one update.

## Things that catch people out

- `Finish` is exclusive. An all-day item on 1 October runs to 2 October 00:00.
- A view with no `Data` uses an internal data object of its own. Give every
  view that must stay in step the same `Data`.
- A bound collection must change on the UI thread (WinForms `BeginInvoke`,
  WPF `Dispatcher.BeginInvoke`, Avalonia `Dispatcher.UIThread.Post`).
- In the Community build a recurring item appears once, no dependency arrows
  are drawn, the auto-scheduling and baselines are missing, and the
  iCalendar and MS Project classes and the sync bridges are not there.
- Keep the sync state file together with the items it describes. A synced
  item missing from `Data` counts as deleted locally, and the next sync
  deletes the remote event.
- Wrap bulk changes of `Data` in `BeginUpdate`/`EndUpdate`, or every view
  repaints after each change.

## Routing

- **API detail**: `reference/api/<Component>.md` has the properties, events and methods, each with its C# signature and, where the help documents it, a description. A documented component also has an `## Overview` section and a `## Method details` section with each method's parameters, return value, remarks and C# example.
- **Option / enum / delegate types**: property and event types link to `reference/types/<TypeName>.md`.
- **Examples**: `examples/<Component>.md` is a trimmed snippet from the shipped demo; `examples/index.md` maps every component to its demo.
- **Getting started**: `concepts/overview.md` covers the packages, the namespaces, the host naming rule and XAML.

## What is documented

Public instance properties, events and methods declared anywhere in the
library's own class chain. Members inherited from the .NET base classes are
left out, as are internals, so a page shows the surface a caller writes
against and nothing else.

If a component you need is not here, read `concepts/coverage.md` in the
`sgcui-dotnet` skill before assuming a different name for it.
The .NET assemblies carry fewer components than the Delphi library, and saying
so is more useful than guessing an API that does not exist.
