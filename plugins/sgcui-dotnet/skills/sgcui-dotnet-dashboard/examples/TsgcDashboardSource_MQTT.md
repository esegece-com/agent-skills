# TsgcDashboardSource_MQTT - Example

From the shipped demo `Suite\Factory\FacBridge.cs`, trimmed to the parts that touch
`TsgcDashboardSource_MQTT`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Windows.Forms;
using esegece.sgcCharts;
using esegece.sgcDashboard;
using esegece.sgcGauges;
using esegece.sgcGrid;
using esegece.sgcToolbar;
using esegece.sgcWebSockets;
using sgcUIDemo;

            private readonly List<TsgcDashboardSource_MQTT> FCards = new List<TsgcDashboardSource_MQTT>();
            public void Dispose()
            {
                FTimer.Enabled = false;
                FTimer.Dispose();
                FGauges.Dispose();
                FGrid.Dispose();
                foreach (TsgcDashboardSource_MQTT oSource in FCards)
                    oSource.Dispose();
                foreach (TsgcChartDataSource_MQTT oSource in FSeries)
                    oSource.Dispose();
                FCards.Clear();
                FSeries.Clear();
            }

            public void AttachCard(object aCard, string aKPI)
            {
                if (aCard == null)
                    return;
                TsgcDashboardSource_MQTT oSource = new TsgcDashboardSource_MQTT();
                oSource.Active = false;
                oSource.Card = aCard;
                oSource.Topic = CS_ROOT + "kpi/" + aKPI.ToLowerInvariant();
                oSource.ValuePath = "value";
                oSource.ValueFormat = "0.0";
                oSource.Client = FMQTT;
                oSource.Active = FConnected;
                FCards.Add(oSource);
            }

            private void DoSetSourcesActive(bool aValue)
            {
                FGauges.Active = aValue;
                FGrid.Active = aValue && (FGrid.Grid != null);
                foreach (TsgcDashboardSource_MQTT oSource in FCards)
                    oSource.Active = aValue && (oSource.Card != null);
                foreach (TsgcChartDataSource_MQTT oSource in FSeries)
                    oSource.Active = aValue && (oSource.Series != null);
            }
```
