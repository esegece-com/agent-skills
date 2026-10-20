# TsgcGridServerProvider_Callback - Example

From the shipped demo `Grid\ServerModeAndCardsAvalonia\ServerModeAndCards_Sources.cs`, trimmed to the parts that touch
`TsgcGridServerProvider_Callback`. Open the demo for the whole program.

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
            TOrders.SetupColumns(aColumns);
            TOrders.TuneColumns(aColumns);
            TsgcGridServerProvider_Callback oProvider = new TsgcGridServerProvider_Callback();
            oProvider.KeyField = "id";
            oProvider.PageSize = 100;
            oProvider.OnFetchRows = DoFetchRows;
            oProvider.OnGetRowCount = async (aSender, aQuery, aToken) =>
            {
                await DoLatency(aToken).ConfigureAwait(false);
                return (DoSelect(aQuery).Count, true);
            };
            oProvider.OnGetSummaries = async (aSender, aQuery, aCols, aTypes, aValues, aToken) =>
            {
                await DoLatency(aToken).ConfigureAwait(false);
                List<TOrder> vRows = DoSelect(aQuery);
                for (int i = 0; i < aCols.Length; i++)
                    aValues[i] = DoSummary(vRows, aQuery.Fields[aCols[i]], aTypes[i]);
            };
            oProvider.OnGetFilterValues = async (aSender, aQuery, aCol, aList, aToken) =>
            {
                await DoLatency(aToken).ConfigureAwait(false);
                // the values under the other filters (cascading)
                string vField = aQuery.Fields[aCol];
                List<object> vValues = DoSelect(aQuery.WithoutFilter(aCol)).Select(o => TOrders.Field(o, vField))
                    .Distinct().OrderBy(v => v).Take(oProvider.MaxFilterValues + 1).ToList();
                bool vText = aList.NeedsText();
                for (int i = 0; (i < vValues.Count) && (i < oProvider.MaxFilterValues); i++)
                    aList.Add(vValues[i], vText ? DoText(vValues[i]) : "");
                return vValues.Count > oProvider.MaxFilterValues;
            };
            oProvider.OnFetchGroups = DoFetchGroups;
            oProvider.OnWriteRow = async (aSender, aKey, aFields, aValues, aToken) =>
            {
                await DoLatency(aToken).ConfigureAwait(false);
                long vId;
                if (!long.TryParse(aKey, NumberStyles.Integer, CultureInfo.InvariantCulture, out vId))
                    return (false, "invalid key " + aKey);
                lock (FLock)
                {
                    // the ids are 1..N in list order
                    if ((vId < 1) || (vId > FOrders.Count))
                        return (false, "order " + aKey + " not found");
                    for (int i = 0; (i < aFields.Length) && (i < aValues.Length); i++)
                        TOrders.SetField(FOrders[(int)vId - 1], aFields[i], aValues[i]);
                    FVersion++;
                }
                return (true, "");
            };
            oProvider.Grid = aGrid;
            oProvider.Active = true;
            return oProvider;
        }
```
