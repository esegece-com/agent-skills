# TsgcGridAlarmLink

unit: sgcGrid_AlarmLink

Add `sgcGrid_AlarmLink` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Classes:** TsgcGridAlarmLink and TsgcGridAlarmColors (unit sgcGrid_AlarmLink). In .NET: TsgcGridAlarmLink and TsgcGridAlarmColors in the namespace esegece.sgcGrid, see .NET Alarm List.

A non-visual component that shows a TsgcGridAlarmModel in a grid. It writes one row per alarm, keyed by the Tag, into the data of Grid and colours the rows with format rules, so the VCL grid, the FMX grid, printing and the headless renderer show the same ISA-18.2 list. The link has no framework code. It is on the SGC Grid page of the component palette.

The link is in every edition, Community included.

### Columns and rows

- The columns created by the link have the field names Time, Tag, Message, Priority, State, AckBy, AckTime and ShelveExpiry. Their captions are translated and change with the application language.
- The rows are sorted by Priority, 1 on top, and inside each priority by Time, newest first. A click on a header still sorts.
- Only the alarms that pass the filter of the model are shown. Changing the filter rebuilds the rows.
- The State column shows the translated state text. The hidden StateCode column holds the ordinal of the state and Unack holds 1 for an unacknowledged alarm.
- An update of a shown alarm changes only the alarm fields, other columns of the row are kept.

### Colours

The link inserts nine row rules at the start of FormatRules, so rules the application adds after them win. A normal alarm (KeepNormal True) has grey text and no priority colour. Priorities 1 to 4 colour the row background, shelved and suppressed alarms have their own background and a suppressed row is italic. Unacknowledged rows are bold and, while blinking, alternate with the UnackBlink colour. The text colour of a coloured row is chosen for contrast.

A colour of Colors that is 0 is taken from the ISA-101 preset while it is active for the theme of the grid, else from these defaults:

| Entry | Default colour |
| --- | --- |
| Priority1 | Red, $FFE00000 |
| Priority2 | Orange, $FFFFB000 |
| Priority3 | Yellow, $FFFFE000 |
| Priority4 | Magenta, $FFB000B0 |
| UnackBlink | White, $FFFFFFFF |
| Shelved | Light grey, $FFD0D0D0 |
| Suppressed | Grey, $FFC0C0C0 |
| Normal | Grey text, $FF808080 |

A change of theme, of the preset or of high contrast recolours the rules.

### Blink and shelve expiry

Tick is one half period: it calls Model.CheckExpiry, so expired shelves come back, then, while the model has unacknowledged alarms, toggles BlinkPhase and fires OnBlink. With BlinkInterval above 0 an internal thread calls Tick in the main thread (TThread.Queue from Delphi 2010, TThread.Synchronize before), so a console program calls CheckSynchronize. With BlinkInterval 0, call Tick from a timer of the application, or call Model.CheckExpiry if the rows must not blink. Blink False, ReduceMotion True or high contrast keep the rows steady, and the bold text still marks the unacknowledged alarms.

### Example

```pascal
uses
  SysUtils, Classes, Forms,
  sgcGrid_Alarm, sgcGrid_AlarmLink, sgcGrid_VCL;

procedure ShowAlarms(aForm: TForm; aGrid: TsgcVCLGrid;
  aModel: TsgcGridAlarmModel);
var
  oLink: TsgcGridAlarmLink;
begin
  oLink := TsgcGridAlarmLink.Create(aForm);
  oLink.Model := aModel;
  oLink.Grid := aGrid;
  // show the acknowledge time too
  oLink.Columns := oLink.Columns + [gacAckTime];
  oLink.TimeFormat := 'hh:nn:ss';
  oLink.Active := True;
end;
```

```cpp
#include <vcl.h>
#include "sgcGrid_Alarm.hpp"
#include "sgcGrid_AlarmLink.hpp"
#include "sgcGrid_VCL.hpp"

void ShowAlarms(TForm *aForm, TsgcVCLGrid *aGrid, TsgcGridAlarmModel *aModel)
{
  TsgcGridAlarmLink *oLink = new TsgcGridAlarmLink(aForm);
  oLink->Model = aModel;
  oLink->Grid = aGrid;
  // show the acknowledge time too
  oLink->Columns = oLink->Columns << gacAckTime;
  oLink->TimeFormat = "hh:nn:ss";
  oLink->Active = true;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `BlinkPhase: Boolean (read-only)` | `Boolean` | `__property bool BlinkPhase /* read-only */;` | True while the blink colour is shown. Public, read only. |
| `ReduceMotion: Boolean` | `Boolean` | `__property bool ReduceMotion;` | True keeps the rows steady. Initialised from the Windows animation setting. Public. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Starts showing the model. The link attaches at run time only, so a .dfm or .fmx never streams its columns, rows or rules. False removes its rules from the grid. Default False. |
| `Blink: Boolean` | `Boolean` | `__property bool Blink;` | True (the default) blinks the unacknowledged rows. |
| `BlinkInterval: Integer` | `Integer` | `__property int BlinkInterval;` | Milliseconds per half period of the blink, 500 by default. 0 starts no internal ticker, and the application calls Tick. |
| `Colors: TsgcGridAlarmColors` | [TsgcGridAlarmColors](../types/TsgcGridAlarmColors.md) | `__property TsgcGridAlarmColors * Colors;` | Priority1 to Priority4, UnackBlink, Shelved, Suppressed and Normal. 0 (the default) is automatic, see Colours below. |
| `Columns: TsgcGridAlarmColumns` | `TsgcGridAlarmColumns` | `__property TsgcGridAlarmColumns Columns;` | The visible alarm columns: gacTime, gacTag, gacMessage, gacPriority, gacState, gacAckBy, gacAckTime and gacShelveExpiry. The default leaves out gacAckTime and gacShelveExpiry, which stay in the column chooser. |
| `CreateColumns: Boolean` | `Boolean` | `__property bool CreateColumns;` | True (the default) replaces the columns of the grid with the eight alarm columns and two hidden helpers, StateCode and Unack. False keeps the columns of the application, and the link writes only the fields that exist. |
| `Grid: TComponent` | `TComponent` | `__property TComponent * Grid;` | The grid to fill: a TsgcVCLGrid, a TsgcFMXGrid or any component with grid data (IsgcGridDataHost or a Data property). The rules go into its published FormatRules. |
| `Model: TsgcGridAlarmModel` | [TsgcGridAlarmModel](../types/TsgcGridAlarmModel.md) | `__property TsgcGridAlarmModel * Model;` | The alarms to show. |
| `RowColors: Boolean` | `Boolean` | `__property bool RowColors;` | True (the default) adds the colour rules of the alarm list to the grid. |
| `TimeFormat: string` | `string` | `__property UnicodeString TimeFormat;` | The display format of the time columns. Empty uses yyyy-mm-dd hh:nn:ss. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnBlink: TsgcGridAlarmBlinkEvent` | [TsgcGridAlarmBlinkEvent](../types/TsgcGridAlarmBlinkEvent.md) | `__property TsgcGridAlarmBlinkEvent OnBlink;` | Fires on every half period while there are unacknowledged alarms, for example to blink a lamp of the form with the rows. |

## Methods

Delphi

```pascal
procedure Tick;
procedure Refresh;
function ResolveColor(aEntry: TsgcGridAlarmColorEntry): TsgcUIColor;
```

C++Builder

```cpp
void __fastcall Tick();
void __fastcall Refresh();
TsgcUIColor __fastcall ResolveColor(TsgcGridAlarmColorEntry aEntry);
```

| Methods | Description |
| --- | --- |
| `Tick` | One half period of the blink, see above. |
| `Refresh` | Rebuilds the rows, the column captions and the rules. |
| `ResolveColor` | The colour used for an entry of TsgcGridAlarmColorEntry: Colors, else the ISA-101 preset, else the default. |

## Method details

### Tick

One half period of the blink, see above.

```pascal
procedure Tick;
```

```cpp
void __fastcall Tick();
```

### Refresh

Rebuilds the rows, the column captions and the rules.

```pascal
procedure Refresh;
```

```cpp
void __fastcall Refresh();
```

### ResolveColor

The colour used for an entry of TsgcGridAlarmColorEntry: Colors, else the ISA-101 preset, else the default.

```pascal
function ResolveColor(aEntry: TsgcGridAlarmColorEntry): TsgcUIColor;
```

```cpp
TsgcUIColor __fastcall ResolveColor(TsgcGridAlarmColorEntry aEntry);
```

