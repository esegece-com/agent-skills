# TsgcHTTPAWS_SQS_Client - Example

From the shipped demo `20.HTTP_Protocol\04.AWS\01.Amazon_SQS\AmazonSQS\FRMAmazonSQS.cs`, trimmed to the parts that touch
`TsgcHTTPAWS_SQS_Client`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using System.IO;
using esegece.sgcWebSockets;

        TsgcHTTPAWS_SQS_Client SQS;
        public FRMAmazonSQS()
        {
            InitializeComponent();

            SQS = new TsgcHTTPAWS_SQS_Client();
            SQS.LogFile.Enabled = false;

            SQS.OnSQSError += SQSSQSError;
        }
```
