---
name: sgcui-dotnet-wizard
description: Use for the eSeGeCe sgcWizard controls in C# or .NET (WinForms, WPF, Avalonia): multi page wizard and stepper controls.
compatibility: Requires .NET 8 to 10 or .NET Framework 4.7.2 on Windows for the WinForms and WPF controls, .NET 8 to 10 with Avalonia 12 for the Avalonia controls; the models also target .NET Standard 2.0 and .NET 6. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI .NET
---

# sgcWizard .NET

sgcWizard is a multi page wizard for WinForms, WPF and Avalonia, with a
stepper band and a Back, Next, Finish and Cancel bar. Every page is a step of
the band. The stepper also works on its own as a step indicator, for example
for a checkout. Every edition has every feature.

## When to use this skill

- Guide the user through setup, onboarding or an import in several steps
- Validate a page before the user may move on
- Skip optional pages based on earlier answers
- Show progress through a process with a standalone stepper
- Mark a step as failed or skipped in the band

For tabs the user moves through freely, load `sgcui-dotnet-navigation`.
Themes are covered by `sgcui-dotnet-core`.

## Install

| Package | What it brings |
| --- | --- |
| `esegece.sgcWizard.WinForms`, `.Wpf`, `.Avalonia` | Wizard, pages, button bar and stepper for that host |

The Community ids are `esegece.sgcWizard.WinForms.Community` and so on, with
the same features. The namespace is `esegece.sgcWizard`; themes come from
`esegece.sgcUICore`. XAML uses `xmlns:sgc="https://www.esegece.com/sgcui"`.

## Before you start, ask the developer

Use a structured question tool if your host has one, for example Claude Code's
`AskUserQuestion`. Otherwise ask in chat:

1. **WinForms, WPF or Avalonia?** `TsgcWinFormsWizard`, `TsgcWpfWizard` or
   `TsgcAvaloniaWizard`, with pages and stepper of the same host.
2. **Which pages, and which are optional?** Optional pages are set with
   `Skip`; they stay in the wizard and the band draws them dashed.
3. **Validate per page or only at Finish?** Both go through
   `OnBeforePageChange`.
4. **A modal dialog or embedded in a window?** The wizard never closes
   anything by itself; your `OnFinish` and `OnCancel` do.
5. **Only a step indicator?** Then use the stepper alone, without pages.

## Components in this skill

| Component | Use it for |
| --- | --- |
| `TsgcWinFormsWizard` / `TsgcWpfWizard` / `TsgcAvaloniaWizard` | Pages, stepper band and button bar |
| `TsgcWinFormsWizardPage` / `TsgcWpfWizardPage` / `TsgcAvaloniaWizardPage` | One page, holds your controls |
| `TsgcWinFormsStepper` / `TsgcWpfStepper` / `TsgcAvaloniaStepper` | Standalone step indicator, horizontal or vertical |

## Quickstart, WinForms: a wizard with an optional page

```csharp
using System.Windows.Forms;
using esegece.sgcUICore;
using esegece.sgcWizard;

namespace Sample
{
    public class WizardForm : Form
    {
        private readonly TsgcWinFormsWizard FWizard;
        private readonly TsgcWinFormsWizardPage FAccount;
        private readonly TsgcWinFormsWizardPage FOptions;
        private readonly TextBox FName;
        private readonly CheckBox FDefaults;

        public WizardForm()
        {
            Width = 820;
            Height = 520;
            FWizard = new TsgcWinFormsWizard { Dock = DockStyle.Fill };
            Controls.Add(FWizard);

            TsgcWinFormsWizardPage oWelcome = FWizard.AddPage("Welcome");
            oWelcome.Description = "Get started";
            FAccount = FWizard.AddPage("Account");
            FAccount.Description = "Name and options";
            FOptions = FWizard.AddPage("Options");
            FOptions.Description = "Plan and alerts";
            TsgcWinFormsWizardPage oSummary = FWizard.AddPage("Summary");

            FName = new TextBox { Left = 24, Top = 24, Width = 300 };
            FDefaults = new CheckBox { Left = 24, Top = 60, Width = 400, Text = "Use the default options" };
            FDefaults.CheckedChanged += (s, e) => FOptions.Skip = FDefaults.Checked;
            FAccount.Controls.Add(FName);
            FAccount.Controls.Add(FDefaults);
            oSummary.Controls.Add(new Label { Left = 24, Top = 24, AutoSize = true, Text = "Click Finish." });

            FWizard.OnBeforePageChange = DoBeforePageChange;
            FWizard.OnFinish = (s) => Close();
            FWizard.OnCancel = (s) => Close();
            FWizard.Theme = TsgcUITheme.utLight;
        }

        // aToIndex > aFromIndex is Next (or Finish); set aAllow to false to stay on the page
        private void DoBeforePageChange(object Sender, int aFromIndex, int aToIndex, ref bool aAllow)
        {
            if ((FWizard.Pages[aFromIndex] == FAccount) && (aToIndex > aFromIndex) && (FName.Text.Trim() == ""))
            {
                aAllow = false;
                MessageBox.Show("Enter your name.");
            }
        }
    }
}
```

## Quickstart, WPF

Pages are declared inside the wizard; each page holds one content element:

```xml
<Window x:Class="Sample.WizardWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        Title="New account" Width="820" Height="520">
    <sgc:TsgcWpfWizard x:Name="Wizard" StepperPosition="wspTop">
        <sgc:TsgcWpfWizardPage Caption="Welcome" Description="Get started">
            <TextBlock Margin="24" Text="This wizard creates your account." />
        </sgc:TsgcWpfWizardPage>
        <sgc:TsgcWpfWizardPage x:Name="pgAccount" Caption="Account" Description="Name">
            <StackPanel Margin="24">
                <TextBox x:Name="edtName" Width="300" HorizontalAlignment="Left" />
                <CheckBox x:Name="chkDefaults" Margin="0,8" Content="Use the default options" />
            </StackPanel>
        </sgc:TsgcWpfWizardPage>
        <sgc:TsgcWpfWizardPage x:Name="pgOptions" Caption="Options" Description="Plan and alerts">
            <CheckBox Margin="24" Content="Send me the newsletter" />
        </sgc:TsgcWpfWizardPage>
    </sgc:TsgcWpfWizard>
</Window>
```

```csharp
using System.Windows;
using esegece.sgcWizard;

namespace Sample
{
    public partial class WizardWindow : Window
    {
        public WizardWindow()
        {
            InitializeComponent();
            chkDefaults.Checked += (s, e) => pgOptions.Skip = true;
            chkDefaults.Unchecked += (s, e) => pgOptions.Skip = false;
            Wizard.OnBeforePageChange = DoBeforePageChange;
            Wizard.OnFinish = (s) => Close();
            Wizard.OnCancel = (s) => Close();
        }

        private void DoBeforePageChange(object Sender, int aFromIndex, int aToIndex, ref bool aAllow)
        {
            if ((Wizard.ActivePage == pgAccount) && (aToIndex > aFromIndex))
                aAllow = edtName.Text.Trim() != "";
        }
    }
}
```

## Quickstart, Avalonia

```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        x:Class="Sample.WizardAvaloniaWindow"
        Title="New account" Width="820" Height="520">
    <sgc:TsgcAvaloniaWizard x:Name="Wizard">
        <sgc:TsgcAvaloniaWizardPage Caption="Welcome" Description="Get started">
            <TextBlock Margin="24" Text="This wizard creates your account." />
        </sgc:TsgcAvaloniaWizardPage>
        <sgc:TsgcAvaloniaWizardPage x:Name="pgAccount" Caption="Account" Description="Name">
            <TextBox x:Name="edtName" Margin="24" Width="300" HorizontalAlignment="Left" />
        </sgc:TsgcAvaloniaWizardPage>
    </sgc:TsgcAvaloniaWizard>
</Window>
```

```csharp
using Avalonia.Controls;
using esegece.sgcWizard;

namespace Sample
{
    public partial class WizardAvaloniaWindow : Window
    {
        public WizardAvaloniaWindow()
        {
            InitializeComponent();
            Wizard.OnBeforePageChange = (object Sender, int aFromIndex, int aToIndex, ref bool aAllow) =>
            {
                if ((Wizard.ActivePage == pgAccount) && (aToIndex > aFromIndex))
                    aAllow = !string.IsNullOrWhiteSpace(edtName.Text);
            };
            Wizard.OnFinish = (s) => Close();
            Wizard.OnCancel = (s) => Close();
        }
    }
}
```

## A standalone stepper

```csharp
using System.Windows.Forms;
using esegece.sgcWizard;

namespace Sample
{
    public static class CheckoutStepper
    {
        public static TsgcWinFormsStepper Create(Control aParent)
        {
            TsgcWinFormsStepper oStepper = new TsgcWinFormsStepper { Dock = DockStyle.Top, Height = 80 };
            oStepper.Steps.AddStep("Cart", "Review the items");
            oStepper.Steps.AddStep("Address", "Where to ship");
            oStepper.Steps.AddStep("Payment", "Card or transfer");
            oStepper.Steps.AddStep("Confirm", "Place the order");
            oStepper.ActiveIndex = 1;
            aParent.Controls.Add(oStepper);
            return oStepper;
        }
    }
}
```

`ActiveIndex` moves the band; with `AutoStates` the earlier steps show as
completed. A step's `State` takes `wssPending`, `wssActive`, `wssCompleted`,
`wssError` or `wssSkipped`, for example
`oStepper.Steps[2].State = TsgcWizardStepState.wssError;`. `Orientation =
TsgcWizardOrientation.woVertical` draws it top to bottom.

## Things that catch people out

- Next does nothing when `OnBeforePageChange` vetoed it, or when every
  following page is skipped, in which case Next calls Finish.
- Setting `ActivePageIndex` in code switches the page without any event, so
  no validation runs. `Next()`, `Back()` and `GoToPage(i)` raise the events.
- Finish and Cancel do not close the window. Close it, or set `DialogResult`,
  in `OnFinish` and `OnCancel`.
- Only completed steps, and error steps before the active one, can be
  clicked in the band, and only while `Clickable` is true.
- `StepperPosition` takes `wspTop`, `wspLeft` or `wspNone`.
- Windows asks for administrator rights for an executable named like
  `SetupWizard.exe` or `InstallWizard.exe`. Pick another name for test
  programs, or add an `asInvoker` manifest.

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
