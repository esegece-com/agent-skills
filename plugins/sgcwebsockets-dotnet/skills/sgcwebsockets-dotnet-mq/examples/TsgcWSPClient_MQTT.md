# TsgcWSPClient_MQTT - Example

From the shipped demo `04.WebSocket_Other_Samples\09.MQTT_Console\MQTTConsole\FRMMQTTConsole.cs`, trimmed to the parts that touch
`TsgcWSPClient_MQTT`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        TsgcWSPClient_MQTT MQTT;
        public FRMMQTTConsole()
        {
            InitializeComponent();

            txtHost.Text = "test.mosquitto.org";
            txtPort.Text = "8080";
            txtTopic.Text = "sgcWebSockets/test";
            txtMessage.Text = "Hello MQTT";

            Client = new TsgcWebSocketClient();
            Client.OnConnect += Client_OnConnect;
            Client.OnDisconnect += Client_OnDisconnect;
            Client.OnError += Client_OnError;

            MQTT = new TsgcWSPClient_MQTT();
            MQTT.Client = Client;
            MQTT.OnMQTTConnect += MQTT_OnConnect;
            MQTT.OnMQTTDisconnect += MQTT_OnDisconnect;
            MQTT.OnMQTTPublish += MQTT_OnPublish;
            MQTT.OnMQTTSubscribe += MQTT_OnSubscribe;
            MQTT.OnMQTTUnSubscribe += MQTT_OnUnSubscribe;
            MQTT.OnMQTTPing += MQTT_OnPing;
        }
```
