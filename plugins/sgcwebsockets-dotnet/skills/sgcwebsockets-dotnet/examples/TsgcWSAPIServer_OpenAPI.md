# TsgcWSAPIServer_OpenAPI - Example

From the shipped demo `23.OpenAPI\02.OpenAPI_Server_SpecFirst\OpenAPI_Server_SpecFirst\FRMOpenAPIServerSpecFirst.cs`, trimmed to the parts that touch
`TsgcWSAPIServer_OpenAPI`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.IO;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private TsgcWSAPIServer_OpenAPI FOpenAPI;
        public FRMOpenAPIServerSpecFirst()
        {
            InitializeComponent();

            // The HTTP server is created at runtime, there is no design-time
            // component.
            FServer = new TsgcWebSocketHTTPServer();

            FNextId = 1;

            // Pre-populate some pets as JSON strings keyed by ID
            AddPet("1", "{\"id\":1,\"name\":\"Rex\",\"tag\":\"dog\"}");
            AddPet("2", "{\"id\":2,\"name\":\"Whiskers\",\"tag\":\"cat\"}");
            AddPet("3", "{\"id\":3,\"name\":\"Goldie\",\"tag\":\"fish\"}");
            FNextId = 4;

            // Create OpenAPI server API component
            FOpenAPI = new TsgcWSAPIServer_OpenAPI();
            FOpenAPI.OnRequest = OnOpenAPIRequest;
            FOpenAPI.OnBeforeRequest = OnOpenAPIBeforeRequest;
            FOpenAPI.OnValidationError = OnOpenAPIValidationError;
        }
```
