---
name: sgcui-dotnet-editors
description: Use for the eSeGeCe sgcEditors input controls in C# or .NET (WinForms, WPF, Avalonia): date, time and month calendar pickers, range slider, rating, check and radio groups, spin, color, token, button, search, mask, currency, lookup and memo editors.
compatibility: Requires .NET 8 to 10 or .NET Framework 4.7.2 on Windows for the WinForms and WPF controls, .NET 8 to 10 with Avalonia 12 for the Avalonia controls; the models also target .NET Standard 2.0 and .NET 6. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI .NET
---

# sgcEditors .NET

sgcEditors is the set of input controls for a form: month calendar, date,
time and date and time pickers, spin edit, range slider, rating, colour
picker, token edit, check and radio groups, button, search, masked, currency
and lookup edits and a memo. Each of the seventeen controls exists for
WinForms (`TsgcWinForms*`), WPF (`TsgcWpf*`) and Avalonia (`TsgcAvalonia*`)
with the same members, and their value properties bind with the data binding
of each framework.

## When to use this skill

- Build a data entry form with modern pickers instead of `DateTimePicker`,
  `NumericUpDown`, `MaskedTextBox` or a plain text box
- Bind the editors two way to a view model (WPF, Avalonia) or with
  `DataBindings` (WinForms)
- Follow the current row of a `BindingSource` or `DataTable` (WinForms,
  Registered)
- Pick dates, times, ranges, colours, ratings or tags
- Enter currency with grouping while typing, or masked values such as phones
- Offer a multi column lookup that filters as you type, filled from
  `ItemsSource`

The validator lives in `sgcui-dotnet-core`; the editors only add their own
checks to it. For the grid that uses these controls as cell editors load
`sgcui-dotnet-grid`.

## Install

```
dotnet add package esegece.sgcEditors.WinForms
dotnet add package esegece.sgcEditors.Wpf
dotnet add package esegece.sgcEditors.Avalonia
```

Community: the same ids with `.Community`. In C#: `using esegece.sgcEditors;`
and `using esegece.sgcUICore;` for `TsgcUITheme`. In XAML:
`xmlns:sgc="https://www.esegece.com/sgcui"` (the older
`clr-namespace:esegece.sgcEditors;assembly=esegece.sgcEditors.Wpf` and
`using:esegece.sgcEditors` mappings still work). Avalonia needs
`Avalonia.Themes.Fluent`: the inner text box takes its look from it.

## Before you start, ask the developer

1. **WinForms, WPF or Avalonia?**
2. **Bound to a view model, a `DataTable`, or set in code?** Value binding
   works in every edition. The WinForms `DataSource`, `DataMember` and
   `DataField` properties (the .NET form of the Delphi DB controls) are
   Registered only.
3. **Can the value be empty?** The pickers, the spin edit and the currency
   edit show an empty value only with `AllowEmpty = true`; check `IsEmpty`
   before reading `Date` or `Value`.
4. **Which Community limits matter?** No HSV square or alpha bar in the
   colour picker, no token auto-complete list, one thumb on the range slider.

## Components in this skill

| Control (WinForms name; `TsgcWpf*` and `TsgcAvalonia*` alike) | Value properties |
| --- | --- |
| `TsgcWinFormsMonthCalendar` | `Date`, `RangeStart`, `RangeEnd` |
| `TsgcWinFormsDatePicker`, `TsgcWinFormsTimePicker`, `TsgcWinFormsDateTimePicker` | `Date`, `Time`, `DateTime` (one OLE Automation date), `IsEmpty` |
| `TsgcWinFormsSpinEdit` | `Value`, `IsEmpty`, with `MinValue`, `MaxValue`, `Units` |
| `TsgcWinFormsRangeSlider` | `Value`, `EndValue` |
| `TsgcWinFormsRating` | `Value` |
| `TsgcWinFormsColorPicker` | `SelectedColor` (`uint` ARGB) |
| `TsgcWinFormsTokenEdit` | `Tokens` |
| `TsgcWinFormsCheckGroup`, `TsgcWinFormsRadioGroup` | `Value`, `ItemIndex` |
| `TsgcWinFormsButtonEdit`, `TsgcWinFormsSearchEdit`, `TsgcWinFormsMaskEdit`, `TsgcWinFormsMemo` | `Text` |
| `TsgcWinFormsCurrencyEdit` | `Value` (`decimal`), `IsEmpty` |
| `TsgcWinFormsLookupEdit` | `KeyValue`, `SelectedValue`, `SelectedItem`, `Text` |

Every control descends from `TsgcWinFormsCustomEditor` (`TsgcWpfCustomEditor`,
`TsgcAvaloniaCustomEditor`), which carries `Theme`, `AccentColor` and
`OnChange`.

## Quickstart, a WinForms booking form

```csharp
using System;
using System.Drawing;
using System.Windows.Forms;
using esegece.sgcEditors;
using esegece.sgcUICore;

public class TBookingForm : Form
{
    public TBookingForm()
    {
        Text = "Booking";
        ClientSize = new Size(380, 220);
        // dates are OLE Automation dates in a double: DateTime.ToOADate and FromOADate
        TsgcWinFormsDatePicker dtpArrival = new TsgcWinFormsDatePicker
        {
            Location = new Point(12, 12),
            Size = new Size(200, 28)
        };
        dtpArrival.MinDate = DateTime.Today.ToOADate();
        dtpArrival.Date = DateTime.Today.AddDays(1).ToOADate();
        // the limits first, or Value is clamped to the old ones
        TsgcWinFormsSpinEdit spnGuests = new TsgcWinFormsSpinEdit
        {
            Location = new Point(12, 52),
            Size = new Size(120, 28)
        };
        spnGuests.ValueType = TsgcEditorSpinValueType.esvInteger;
        spnGuests.MinValue = 1;
        spnGuests.MaxValue = 12;
        spnGuests.Value = 2;
        spnGuests.Units = "guests";
        // a decimal value shown with the currency of an ISO code
        TsgcWinFormsCurrencyEdit curDeposit = new TsgcWinFormsCurrencyEdit
        {
            Location = new Point(12, 92),
            Size = new Size(160, 28)
        };
        curDeposit.CurrencyCode = "EUR";
        curDeposit.Value = 250m;
        // one row per line, cells split by ColumnDelimiter ('|')
        TsgcWinFormsLookupEdit lkpCountry = new TsgcWinFormsLookupEdit
        {
            Location = new Point(12, 132),
            Size = new Size(240, 28)
        };
        lkpCountry.Items.Add("DE|Germany");
        lkpCountry.Items.Add("ES|Spain");
        lkpCountry.Items.Add("IT|Italy");
        lkpCountry.KeyColumn = 0;
        lkpCountry.DisplayColumn = 1;
        lkpCountry.KeyValue = "ES";
        // events are delegate properties named as in Delphi: one handler, assigned with =
        dtpArrival.OnChange = aSender =>
            Text = "Arrival " + DateTime.FromOADate(dtpArrival.Date).ToShortDateString();
        spnGuests.OnChange = aSender => Text = spnGuests.Value + " guests";
        foreach (TsgcWinFormsCustomEditor vEditor in new TsgcWinFormsCustomEditor[]
            { dtpArrival, spnGuests, curDeposit, lkpCountry })
        {
            // utDefault (the default) follows the application theme
            vEditor.Theme = TsgcUITheme.utDefault;
            Controls.Add(vEditor);
        }
    }
}
```

`OnChange` fires for every new value, typed, picked or stepped. The range
slider also has `OnChangeComplete`, which fires once when a drag ends.

## Quickstart, WPF with MVVM

The view model, shared with the Avalonia example:

```csharp
using System;
using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Runtime.CompilerServices;

namespace EditorsMvvm
{
    public class TCountry
    {
        public string Code { get; set; } = "";
        public string Name { get; set; } = "";
    }

    public class TBookingViewModel : INotifyPropertyChanged
    {
        // the pickers work with OLE Automation dates, so a bound date is a double
        private double FArrival = DateTime.Today.AddDays(1).ToOADate();
        private double FGuests = 2;
        private decimal FDeposit = 250m;
        private double FBudgetFrom = 100;
        private double FBudgetTo = 300;
        private string FCountryCode = "ES";

        public event PropertyChangedEventHandler PropertyChanged;

        public ObservableCollection<TCountry> Countries { get; } = new ObservableCollection<TCountry>
        {
            new TCountry { Code = "DE", Name = "Germany" },
            new TCountry { Code = "ES", Name = "Spain" },
            new TCountry { Code = "IT", Name = "Italy" }
        };

        public double Arrival { get { return FArrival; } set { DoSet(ref FArrival, value); } }
        public double Guests { get { return FGuests; } set { DoSet(ref FGuests, value); } }
        public decimal Deposit { get { return FDeposit; } set { DoSet(ref FDeposit, value); } }
        public double BudgetFrom { get { return FBudgetFrom; } set { DoSet(ref FBudgetFrom, value); } }
        public double BudgetTo { get { return FBudgetTo; } set { DoSet(ref FBudgetTo, value); } }
        public string CountryCode { get { return FCountryCode; } set { DoSet(ref FCountryCode, value); } }

        private void DoSet<T>(ref T aField, T aValue, [CallerMemberName] string aName = "")
        {
            if (Equals(aField, aValue))
                return;
            aField = aValue;
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(aName));
        }
    }
}
```

```xml
<Window x:Class="EditorsMvvm.TBookingWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        xmlns:local="clr-namespace:EditorsMvvm"
        Title="Booking" Width="360" Height="260">
    <Window.DataContext>
        <local:TBookingViewModel />
    </Window.DataContext>
    <!-- the value properties are dependency properties that bind two way by default -->
    <StackPanel Margin="12">
        <sgc:TsgcWpfDatePicker Date="{Binding Arrival}" Width="200" HorizontalAlignment="Left" />
        <sgc:TsgcWpfSpinEdit MinValue="1" MaxValue="12" Units="guests" Value="{Binding Guests}"
                             Width="120" HorizontalAlignment="Left" Margin="0,8,0,0" />
        <sgc:TsgcWpfCurrencyEdit CurrencyCode="EUR" Value="{Binding Deposit}"
                                 Width="160" HorizontalAlignment="Left" Margin="0,8,0,0" />
        <sgc:TsgcWpfLookupEdit ItemsSource="{Binding Countries}" DisplayMember="Name" ValueMember="Code"
                               SelectedValue="{Binding CountryCode}"
                               Width="240" HorizontalAlignment="Left" Margin="0,8,0,0" />
    </StackPanel>
</Window>
```

```csharp
using System.Windows;

namespace EditorsMvvm
{
    public partial class TBookingWindow : Window
    {
        public TBookingWindow()
        {
            InitializeComponent();
        }
    }
}
```

The colour picker also has `SelectedWpfColor`, the opaque
`System.Windows.Media.Color` of `SelectedColor`.

## Quickstart, Avalonia with MVVM

```xml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:sgc="https://www.esegece.com/sgcui"
             xmlns:local="using:EditorsMvvm"
             x:Class="EditorsMvvm.TBookingView"
             x:DataType="local:TBookingViewModel">
    <!-- styled properties, two way by default; Avalonia 12 compiles the bindings (x:DataType) -->
    <StackPanel Margin="12" Spacing="8">
        <sgc:TsgcAvaloniaDatePicker Date="{Binding Arrival}" Width="200" HorizontalAlignment="Left" />
        <sgc:TsgcAvaloniaSpinEdit MinValue="1" MaxValue="12" Units="guests" Value="{Binding Guests}"
                                  Width="120" HorizontalAlignment="Left" />
        <sgc:TsgcAvaloniaCurrencyEdit CurrencyCode="EUR" Value="{Binding Deposit}"
                                      Width="160" HorizontalAlignment="Left" />
        <!-- RangeMode draws the second thumb in the Registered edition only -->
        <sgc:TsgcAvaloniaRangeSlider Min="0" Max="500" Step="10" RangeMode="True"
                                     Value="{Binding BudgetFrom}" EndValue="{Binding BudgetTo}"
                                     Width="320" Height="48" HorizontalAlignment="Left" />
        <sgc:TsgcAvaloniaLookupEdit ItemsSource="{Binding Countries}" DisplayMember="Name" ValueMember="Code"
                                    SelectedValue="{Binding CountryCode}" Width="240" Height="28"
                                    HorizontalAlignment="Left" />
    </StackPanel>
</UserControl>
```

```csharp
using Avalonia.Controls;
using Avalonia.Markup.Xaml;

namespace EditorsMvvm
{
    public partial class TBookingView : UserControl
    {
        public TBookingView()
        {
            AvaloniaXamlLoader.Load(this);
        }
    }
}
```

On Avalonia the `Text` of the text editors, the currency `Value` and the
lookup `KeyValue` and `SelectedValue` take part in data validation: an
exception of the source setter or an `INotifyDataErrorInfo` error shows the
error frame of the control.

## WinForms binding and data-aware properties

```csharp
using System.Data;
using System.Windows.Forms;
using EditorsMvvm;
using esegece.sgcEditors;

public static class TBookingBinding
{
    // every edition: a WinForms Binding on the value property; the editors raise
    // INotifyPropertyChanged, so OnPropertyChanged writes back while the user types or steps
    public static void BindToModel(TsgcWinFormsDatePicker aArrival, TsgcWinFormsSpinEdit aGuests,
        TBookingViewModel aBooking)
    {
        aArrival.DataBindings.Add("Date", aBooking, nameof(TBookingViewModel.Arrival), false,
            DataSourceUpdateMode.OnPropertyChanged);
        aGuests.DataBindings.Add("Value", aBooking, nameof(TBookingViewModel.Guests), false,
            DataSourceUpdateMode.OnPropertyChanged);
    }

    public static BindingSource BindToTable(DataTable aBookings, DataTable aRooms,
        TsgcWinFormsDatePicker aArrival, TsgcWinFormsCurrencyEdit aPrice, TsgcWinFormsLookupEdit aRoom)
    {
        BindingSource bsBookings = new BindingSource { DataSource = aBookings };
        // every edition: the list of the lookup, the edit shows Name and the key is Code
        aRoom.DisplayMember = "Name";
        aRoom.ValueMember = "Code";
        aRoom.ItemsSource = aRooms;
#if !SGC_COMMUNITY
        // Registered: each editor follows a column of the current row, like a Delphi DB control
        aArrival.DataSource = bsBookings;
        aArrival.DataField = "Arrival";
        aPrice.DataSource = bsBookings;
        aPrice.DataField = "Price";
        aRoom.DataSource = bsBookings;
        aRoom.DataField = "RoomCode";
#endif
        // bsBookings.MoveNext() and the other moves of the BindingSource move every editor
        return bsBookings;
    }
}
```

The data-aware editor writes on Enter and when it loses the focus, then ends
the row edit (`EndCurrentEdit`); Escape reverts. A read only column, a list
that does not allow edits or no current row make the editor read only.

## Registered only options

```csharp
using esegece.sgcEditors;

public static class TColourSetup
{
    public static void Setup(TsgcAvaloniaColorPicker aColor)
    {
        // $AARRGGBB; 0 means the theme colour
        aColor.SelectedColor = 0xFF1E88E5;
        aColor.Parts = TsgcEditorColorParts.ecpSwatches | TsgcEditorColorParts.ecpHex;
#if !SGC_COMMUNITY
        // the HSV square and the alpha bar are drawn in the Registered edition only
        aColor.Parts |= TsgcEditorColorParts.ecpHSV | TsgcEditorColorParts.ecpAlpha;
#endif
    }
}
```

## Things that catch people out

- Dates and times are OLE Automation dates in a `double` (the Delphi
  `TDateTime`): convert with `DateTime.ToOADate` and `DateTime.FromOADate`; a
  time is the fraction of a day (`TimeSpan.TotalDays`). Bind them to `double`
  properties.
- Events are delegate properties named as in Delphi (`OnChange`, `OnSelect`,
  `OnTokenAdded`, `OnButtonClick`): assign one handler with `=`. A Delphi var
  parameter is a `ref` parameter, and such a lambda declares every parameter
  type. The validator events are C# events (`+=`).
- Set the limits of a spin edit before its `Value`, or the value is clamped
  to the old limits. The range slider defers the clamping between
  `BeginInit` and `EndInit`.
- On WPF `Tokens` is a CLR property and does not bind; on Avalonia it is a
  direct property (bind it to a `TsgcEditorStrings`).
- The masked edit reads the .NET `MaskedTextBox` syntax by default
  (`MaskSyntax = emxDotNet`); set `emxDelphi` to reuse a Delphi mask.
- `FormatSettings` returns a copy: change it and assign it back.
- Colours are `uint` ARGB (`0xFF2A78D6`); 0 means the theme accent.
  `Theme = utDefault` follows the application theme.
- The typed text is a hosted text box of the framework, so caret, clipboard,
  undo and IME are native; the frame is drawn by the control.
- In a project that builds both editions, guard the Registered members
  (`DataSource`, `DataField`, `AutoCompleteItems`, the HSV and alpha parts)
  with your own `#if !SGC_COMMUNITY`.

## Routing

- **API detail**: `reference/api/<Component>.md` has the properties, events and methods, each with its C# signature.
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
