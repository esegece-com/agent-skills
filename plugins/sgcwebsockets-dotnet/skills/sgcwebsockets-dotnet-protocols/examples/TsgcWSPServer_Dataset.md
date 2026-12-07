# TsgcWSPServer_Dataset - Example

From the shipped demo `04.WebSocket_Other_Samples\02.SQLLite\sgcSQLLiteServer\FRMSQLLiteServer.cs`, trimmed to the parts that touch
`TsgcWSPServer_Dataset`. Open the demo for the whole program.

```csharp
using System;
using System.Data;
using System.IO;
using System.Windows.Forms;
using Microsoft.Data.Sqlite;
using esegece.sgcWebSockets;

        private TsgcWSPServer_Dataset WSPServer_dataset;
        public FRMSQLLiteServer()
        {
            InitializeComponent();

            txtDatabase.Text = Path.Combine(Application.StartupPath, "files", "Employees.s3db");

            Employee = new DataTable("Employee");
            employeeBindingSource.DataSource = Employee;

            WSServer = new TsgcWebSocketServer();
            WSServer.Port = 5874;

            WSPServer_dataset = new TsgcWSPServer_Dataset();
            WSPServer_dataset.Server = WSServer;
            WSPServer_dataset.DataSet = Employee;
            WSPServer_dataset.AutoEscapeText = false;
            WSPServer_dataset.EncodeBase64 = false;
            WSPServer_dataset.AutoSynchronize = false;
            WSPServer_dataset.NotifyUpdates = true;
            WSPServer_dataset.ApplyUpdates = true;
            WSPServer_dataset.UpdateMode = TwsDatasetUpdateMode.upRefreshAll;

            FormClosed += FRMSQLLiteServer_FormClosed;
        }
```
