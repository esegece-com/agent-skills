# TsgcWSPClient_Dataset - Example

From the shipped demo `02.WebSocket_Protocols\05.DataSet_Quotes_Protocol\ClientQuotes\FRMClientQuotes.cs`, trimmed to the parts that touch
`TsgcWSPClient_Dataset`. Open the demo for the whole program.

```csharp
using System;
using System.Data;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private TsgcWSPClient_Dataset WSPClient_dataset;
        public FRMClientQuotes()
        {
            InitializeComponent();

            // uDMQuotes.dfm: the cdsQuotes FieldDefs plus IndexDefs (ID), and
            // cdsQuotesAfterOpen adding pfInKey to the ID field.
            cdsQuotes = new DataTable("Quotes");
            cdsQuotes.Columns.Add("ID", typeof(int));
            cdsQuotes.Columns.Add("NAME", typeof(string)).MaxLength = 30;
            cdsQuotes.Columns.Add("EXCHANGE", typeof(string)).MaxLength = 30;
            cdsQuotes.Columns.Add("OPEN", typeof(double));
            cdsQuotes.Columns.Add("HIGH", typeof(double));
            cdsQuotes.Columns.Add("LOW", typeof(double));
            cdsQuotes.Columns.Add("LAST", typeof(double));
            cdsQuotes.Columns.Add("CHANGE", typeof(double));
            cdsQuotes.PrimaryKey = new[] { cdsQuotes.Columns["ID"] };

            // fClient.dfm: WSClient (Host = localhost, Port = 5413,
            // NotifyEvents = neAsynchronous, Options.Parameters = '/').
            WSClient = new TsgcWebSocketClient();
            WSClient.Host = "localhost";
            WSClient.Port = 5413;
            WSClient.NotifyEvents = TwsNotifyEvent.neAsynchronous;
            WSClient.Options.Parameters = "/";

            // fClient.dfm: WSPClient_dataset.
            WSPClient_dataset = new TsgcWSPClient_Dataset();
            WSPClient_dataset.Client = WSClient;
            WSPClient_dataset.AutoEscapeText = false;
            WSPClient_dataset.EncodeBase64 = false;
            WSPClient_dataset.AutoSubscribe = true;
            WSPClient_dataset.NotifyUpdates = true;
            WSPClient_dataset.ApplyUpdates = true;
            WSPClient_dataset.UpdateMode = TwsDatasetUpdateMode.upWhereAll;

            WSPClient_dataset.OnConnect += WSPClient_datasetConnect;
            WSPClient_dataset.OnDisconnect += WSPClient_datasetDisconnect;
            WSPClient_dataset.OnError += WSPClient_datasetError;
            WSPClient_dataset.OnSubscription += WSPClient_datasetSubscription;
            WSPClient_dataset.OnUnSubscription += WSPClient_datasetUnSubscription;

            btnStart.Click += btnStartClick;
            btnStop.Click += btnStopClick;

            // TfrmClientQuotes.FormCreate plus GetDMQuotes, which assigns the
            // dataset to the protocol and to the grid data source.
            WSPClient_dataset.DataSet = cdsQuotes;
            dgvQuotes.DataSource = cdsQuotes;
        }
```
