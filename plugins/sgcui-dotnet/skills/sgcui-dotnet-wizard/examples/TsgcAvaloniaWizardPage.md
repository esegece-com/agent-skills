# TsgcAvaloniaWizardPage - Example

From the shipped demo `Wizard\OnboardingAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaWizardPage`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Threading.Tasks;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Layout;
using Avalonia.Media;
using Avalonia.Themes.Fluent;
using Avalonia.Threading;
using esegece.sgcUICore;
using esegece.sgcWizard;

        private readonly TsgcAvaloniaWizardPage pgWelcome;
        private readonly TsgcAvaloniaWizardPage pgAccount;
        private readonly TsgcAvaloniaWizardPage pgOptions;
        private readonly TsgcAvaloniaWizardPage pgSummary;
```
