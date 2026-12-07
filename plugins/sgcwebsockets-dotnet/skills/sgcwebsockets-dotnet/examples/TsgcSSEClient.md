# TsgcSSEClient - Example

From the shipped demo `20.HTTP_Protocol\17.SSE_Client_Component\SSEClientComponent\FRMSSEClientComponent.cs`, trimmed to the parts that touch
`TsgcSSEClient`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Net;
using System.Net.Sockets;
using System.Text;
using System.Threading;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private TsgcSSEClient FSSE;
        private void FRMSSEClientComponent_Load(object sender, EventArgs e)
        {
            FSSE = new TsgcSSEClient();
            // ... events may arrive on a worker thread; every handler below only writes to
            // the thread safe log queue, which the UI timer flushes on the main thread
            FSSE.OnOpen += OnSSEOpenEvent;
            FSSE.OnEvent += OnSSEEventEvent;
            FSSE.OnError += OnSSEErrorEvent;
            FSSE.OnReconnect += OnSSEReconnectEvent;
            FSSE.OnClose += OnSSECloseEvent;

            if (FSelfTest)
            {
                FSelfTestStage = 0;
                FSelfTestStart = Environment.TickCount;
                FSelfTestLog = Path.Combine(AppContext.BaseDirectory, "selftest_log.txt");
                try { File.Delete(FSelfTestLog); } catch { }
            }
            tmrUI.Enabled = true;
        }

        private void OnSSEReconnectEvent(object Sender, int aAttempt, ref int aDelay, ref bool aCancel)
        {
            // ... may fire on a worker thread, only the thread safe log is used here
            string vId = ((TsgcSSEClient)Sender).LastEventId;
            DoLog("Reconnect attempt=" + aAttempt + " delay=" + aDelay + "ms Last-Event-ID=" + vId);
            lock (FLock)
            {
                FReconnects++;
                FLastIdAtReconnect = vId;
            }
        }

        private void OnSSECloseEvent(object Sender)
        {
            string vId = ((TsgcSSEClient)Sender).LastEventId;
            DoLog("Close, LastEventId=" + vId);
            // ... keep the id, a later Open resumes from it
            if (IsHandleCreated && !IsDisposed)
                BeginInvoke(new Action(() => edtLastEventId.Text = vId));
        }
```
