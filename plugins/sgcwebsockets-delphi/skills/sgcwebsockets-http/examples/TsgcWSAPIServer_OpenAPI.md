# TsgcWSAPIServer_OpenAPI - Example

Extracted from `FOpenAPI_Server_CodeFirst.pas` in the **23.OpenAPI/01.OpenAPI_Server_CodeFirst** demo: the interface `uses` clause, the `TsgcWSAPIServer_OpenAPI` instance declarations and the routines that use them.

API reference: [TsgcWSAPIServer_OpenAPI](../reference/api/TsgcWSAPIServer_OpenAPI.md)
Source demo: `23.OpenAPI/01.OpenAPI_Server_CodeFirst` (file `FOpenAPI_Server_CodeFirst.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, ShellAPI,
  // sgc
  sgcBase_Classes, sgcTCP_Classes, sgcHTTP_Server,
  sgcHTTP_OpenAPI_Server, sgcWebSocket_Server_API_OpenAPI,
  sgcHTTP_OpenAPI_Server_CodeFirst, sgcSocket_Classes;

    FOpenAPI: TsgcWSAPIServer_OpenAPI;

procedure TFRMOpenAPIServerCodeFirst.FormCreate(Sender: TObject);
begin
  // The HTTP server is created at runtime, there is no design-time component.
  // The form is passed as owner, so the server is destroyed with the form
  FServer := TsgcHTTPServer.Create(Self);

  // The service owns the data and the business logic
  FService := TTaskManagerService.Create;
  FService.OnLog := OnServiceLog;

  { The dispatcher invokes the annotated methods of the registered controller,
    so no operationId chain is needed. Default ownership is used here, so the
    dispatcher frees the service }
  FDispatcher := TsgcOpenAPICodeFirstDispatcher.Create;
  FDispatcher.RegisterController(FService);

  // Create OpenAPI component
  FOpenAPI := TsgcWSAPIServer_OpenAPI.Create(Self);
  FOpenAPI.OnRequest := OnOpenAPIRequest;
  FOpenAPI.OnBeforeRequest := OnOpenAPIBeforeRequest;
  FOpenAPI.OpenAPIOptions.Endpoint.ServeSpec := True;
  FOpenAPI.OpenAPIOptions.Endpoint.ServeSwaggerUI := True;
  FOpenAPI.OpenAPIOptions.CORS.Enabled := True;
end;

procedure TFRMOpenAPIServerCodeFirst.FormDestroy(Sender: TObject);
begin
  // The dispatcher is not reference counted, so the property is cleared first,
  // that way the component cannot keep a dangling reference to it
  FOpenAPI.Dispatcher := nil;
  // Frees the registered service too, it was registered with default ownership
  FDispatcher.Free;
end;

procedure TFRMOpenAPIServerCodeFirst.btnStartClick(Sender: TObject);
var
  oScanner: TsgcOpenAPICodeFirstScanner;
begin
  // Step 1: Generate OpenAPI spec from the annotated class via RTTI
  oScanner := TsgcOpenAPICodeFirstScanner.Create;
  try
    FGeneratedSpec := oScanner.GenerateSpec(TTaskManagerService);
  finally
    oScanner.Free;
  end;

  DoLog('OpenAPI spec generated from TTaskManagerService attributes');
  DoLog('Spec size: ' + IntToStr(Length(FGeneratedSpec)) + ' bytes');

  // Step 2: Load the generated spec into the OpenAPI server component
  FOpenAPI.LoadFromString(FGeneratedSpec);
  DoLog('Spec loaded into OpenAPI server component');

  // Step 3: Configure and start the HTTP server
  FServer.Port := StrToInt(txtPort.Text);
  FServer.Bindings.Clear;
  with FServer.Bindings.Add do
  begin
    Port := StrToInt(txtPort.Text);
    IP := txtHost.Text;
  end;

  FOpenAPI.Server := FServer;
  FOpenAPI.Dispatcher := FDispatcher;
  FServer.Active := True;

  DoLog('Server started on ' + txtHost.Text + ':' + txtPort.Text);
  DoLog('Swagger UI: http://localhost:' + txtPort.Text + '/docs');
  DoLog('');
  DoLog('Endpoints (auto-generated from attributes):');
  DoLog('  GET    /api/v1/tasks          - List tasks');
  DoLog('  POST   /api/v1/tasks          - Create task');
  DoLog('  GET    /api/v1/tasks/{taskId}  - Get task');
  DoLog('  PUT    /api/v1/tasks/{taskId}  - Update task');
  DoLog('  DELETE /api/v1/tasks/{taskId}  - Delete task');
  DoLog('  GET    /api/v1/tasks/stats     - Statistics');
  DoLog('---');

  btnStart.Enabled := False;
  btnStop.Enabled := True;
  btnOpenDocs.Enabled := True;
end;

```

