# TsgcGridServerProvider_AdoNet - Example

From the shipped demo `Grid\ServerModeAndCardsAvalonia\ServerModeAndCards_Sources.cs`, trimmed to the parts that touch
`TsgcGridServerProvider_AdoNet`. Open the demo for the whole program.

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Globalization;
using System.Linq;
using System.Linq.Expressions;
using System.Threading;
using System.Threading.Tasks;
using esegece.sgcGrid;
using Microsoft.Data.Sqlite;

        public override TsgcGridServerProvider CreateProvider(object aGrid, TsgcGridColumns aColumns)
        {
            TsgcGridServerProvider_AdoNet oProvider = new TsgcGridServerProvider_AdoNet();
            oProvider.ConnectionFactory = () =>
            {
                Interlocked.Increment(ref FRequests);
                return new SqliteConnection(CS_CONNECTION);
            };
            oProvider.SelectSQL = "SELECT * FROM orders";
            oProvider.Dialect = TsgcGridSQLDialect.gsdSQLite;
            oProvider.KeyField = "id";
            oProvider.PageSize = 100;
            oProvider.UpdateTableName = "orders";
            // AutoColumns creates one column per field of SELECT * FROM orders (Columns empty)
            oProvider.Grid = aGrid;
            oProvider.Active = true;
            TOrders.TuneColumns(aColumns);
            return oProvider;
        }
```
