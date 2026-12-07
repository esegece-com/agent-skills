# TsgcHTTPGoogleCloud_PubSub_Client - Example

From the shipped demo `21.GRPC\11.Speech_to_Text\Speech_to_Text\FRMGRPCSpeech.cs`, trimmed to the parts that touch
`TsgcHTTPGoogleCloud_PubSub_Client`. Open the demo for the whole program.

```csharp
using System;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private TsgcHTTPGoogleCloud_PubSub_Client FCloudClient;
        private TsgcHTTPGoogleCloud_PubSub_Client GetCloudClient()
        {
            if (FCloudClient == null)
            {
                FCloudClient = new TsgcHTTPGoogleCloud_PubSub_Client();
                FCloudClient.OnAuthToken += OnCloudAuthToken;
                FCloudClient.OnAuthTokenError += OnCloudAuthTokenError;
            }

            return FCloudClient;
        }
```
