# OfflineGeocoder - Example

From the shipped demo `Maps\OfflineDemo\Program.cs`, trimmed to the parts that touch
`OfflineGeocoder`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;
using esegece.sgcMaps;
using esegece.sgcMaps.Offline;
using esegece.sgcMaps.Services;
                using var geocoder = new OfflineGeocoder(db);
```
