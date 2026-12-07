# TsgcHTTPServerStats - Example

From the shipped demo `24.REST\02.REST_Server_OpenAPI\REST_Server_OpenAPI\FRMRESTServerOpenAPI.cs`, trimmed to the parts that touch
`TsgcHTTPServerStats`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.IO;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private TsgcHTTPServerStats FStats;
        public FRMRESTServerOpenAPI()
        {
            InitializeComponent();

            // Both the REST server and its stats companion are created at runtime,
            // there is no design-time component.
            FServer = new TsgcHTTPRESTServer();

            // The stats companion is what turns this into a "full" REST server:
            // once attached and its endpoints enabled, /metrics and /health are
            // served by the component itself, nothing is implemented by hand.
            FStats = new TsgcHTTPServerStats();
            FServer.ServerStats = FStats;

            FNextId = 1;

            // Pre-populate some pets as JSON strings keyed by ID
            AddPet("1", "{\"id\":1,\"name\":\"Rex\",\"tag\":\"dog\"}");
            AddPet("2", "{\"id\":2,\"name\":\"Whiskers\",\"tag\":\"cat\"}");
            AddPet("3", "{\"id\":3,\"name\":\"Goldie\",\"tag\":\"fish\"}");
            FNextId = 4;

            // Create OpenAPI server API component and attach it to the REST server
            FOpenAPI = new TsgcWSAPIServer_OpenAPI();
            FOpenAPI.OnRequest = OnOpenAPIRequest;
            FOpenAPI.OnBeforeRequest = OnOpenAPIBeforeRequest;
            FOpenAPI.OnValidationError = OnOpenAPIValidationError;
        }

        private void btnStart_Click(object sender, EventArgs e)
        {
            // Configure server
            FServer.Port = ParsePort();
            FServer.Bindings.Clear();
            FServer.Bindings.NewBinding(txtHost.Text, ParsePort());

            // CORS: the preflight of every path, including the ones the OpenAPI
            // engine owns, is always answered by the REST server itself. The real
            // response on an OpenAPI path is stamped by the engine. Both policies
            // are switched together, with the same value, which is the only
            // combination where every path answers consistently (see readme.html
            // for the full explanation).
            FServer.CORSOptions.Enabled = chkCORS.Checked;
            FOpenAPI.OpenAPIOptions.CORS.Enabled = chkCORS.Checked;

            // Observability: both endpoints are OFF by default and must be opted
            // into. They are served after the server authentication gate, so with
            // no authentication configured (as in this demo) they are public.
            FStats.Active = true;
            FStats.Endpoints.Metrics.Enabled = true;
            FStats.Endpoints.Health.Enabled = true;

            // Configure OpenAPI options
            FOpenAPI.OpenAPIOptions.Endpoint.ServeSpec = true;
            FOpenAPI.OpenAPIOptions.Endpoint.ServeSwaggerUI = true;
            FOpenAPI.OpenAPIOptions.Validation.ValidateRequest = chkValidation.Checked;
            FOpenAPI.OpenAPIOptions.Validation.ValidateRequired = chkValidation.Checked;
            FOpenAPI.OpenAPIOptions.Validation.ValidateRequestBody = chkValidation.Checked;

            // Load the OpenAPI spec
            FOpenAPI.LoadFromFile(Path.Combine(Application.StartupPath, txtSpecFile.Text));
            DoLog("OpenAPI spec loaded: " + txtSpecFile.Text);

            // Attach the OpenAPI plugin to the REST server. From here on it is
            // offered every HTTP request before OnCommandGet runs.
            FOpenAPI.Server = FServer;

            // Start
            FServer.Active = true;
            DoLog("REST server started on " + txtHost.Text + ":" + txtPort.Text +
                " (TsgcHTTPRESTServer)");
            DoLog("CORSOptions.Enabled = " + (FServer.CORSOptions.Enabled ? "True" : "False"));
            DoLog("LIBRARY GAP: TsgcWSServer_API_OpenAPI.SetServer only wires its request " +
                "seam for a TsgcWSHTTPServer descendant, and TsgcHTTPRESTServer is not one, so " +
                "the OpenAPI endpoints below answer 404 until that type test is widened to " +
                "TsgcHTTPServer_Base. The stats endpoints are unaffected, the REST server " +
                "serves those itself.");
            DoLog("");
            DoLog("OpenAPI endpoints:");
            DoLog("  Swagger UI    : http://localhost:" + txtPort.Text + "/docs");
            DoLog("  OpenAPI Spec  : http://localhost:" + txtPort.Text + "/openapi.json");
            DoLog("  GET    /pets          - List all pets");
            DoLog("  POST   /pets          - Create a pet");
            DoLog("  GET    /pets/{petId}  - Get pet by ID");
            DoLog("  DELETE /pets/{petId}  - Delete a pet");
            DoLog("");
            DoLog("Stats endpoints (TsgcHTTPServerStats):");
            DoLog("  Metrics (Prometheus) : http://localhost:" + txtPort.Text + "/metrics");
            DoLog("  Health (JSON)        : http://localhost:" + txtPort.Text + "/health");
            DoLog("---");

            btnStart.Enabled = false;
            btnStop.Enabled = true;
            btnOpenDocs.Enabled = true;
        }
```
