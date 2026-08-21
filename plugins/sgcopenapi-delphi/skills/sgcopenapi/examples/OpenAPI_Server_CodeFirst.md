# OpenAPI Server CodeFirst

Featured demo. Full source of every unit.

Demo: `30.Server/01.OpenAPI_Server_CodeFirst`

### FOpenAPI_Server_CodeFirst.pas

```pascal
{ ***************************************************************************
  sgcWebSocket component

  written by eSeGeCe
  copyright © 2026
  Email : info@esegece.com
  Web : https://www.esegece.com
  *************************************************************************** }

unit FOpenAPI_Server_CodeFirst;

{$I sgcVer.inc}

interface

uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, ShellAPI,
  // sgc
  sgcBase_Classes, sgcTCP_Classes, sgcHTTP_Server,
  sgcHTTP_OpenAPI_Server, sgcWebSocket_Server_API_OpenAPI,
  sgcHTTP_OpenAPI_Server_CodeFirst, sgcSocket_Classes;

type

  { --- Define the API using attributes --- }

  TsgcTaskLogEvent = procedure(const aText: string) of object;

  [sgcServiceContract('Task Manager API',
    'A simple task management demo using code-first OpenAPI', '1.0.0')]
  [sgcRoute('/api/v1')]
  TTaskManagerService = class
  private
    FTasks: TStringList;
    FNextId: Integer;
    FOnLog: TsgcTaskLogEvent;
    procedure DoLog(const aText: string);
  public
    constructor Create;
    destructor Destroy; override;
    property OnLog: TsgcTaskLogEvent read FOnLog write FOnLog;
  public
    { these return ready JSON, the dispatcher sends it with the success code
      taken from the sgcResponse attribute }

    [sgcHttpGet]
    [sgcRoute('/tasks')]
    [sgcSummary('List all tasks')]
    [sgcDescription
      ('Returns a list of all tasks, optionally filtered by status')]
    [sgcTag('Tasks')]
    [sgcResponse(200, 'A list of tasks')]
    function ListTasks([sgcFromQuery] const status: string): string; virtual;

    [sgcHttpGet]
    [sgcRoute('/tasks/stats')]
    [sgcSummary('Get task statistics')]
    [sgcDescription('Returns counts of tasks by status')]
    [sgcTag('Statistics')]
    [sgcResponse(200, 'Task statistics')]
    function GetStats: string; virtual;
  public
    { these take the injected context because the status code varies, so the
      method writes the response itself and the dispatcher writes nothing }

    [sgcHttpPost]
    [sgcRoute('/tasks')]
    [sgcSummary('Create a new task')]
    [sgcDescription('Creates a new task with the given title and description')]
    [sgcTag('Tasks')]
    [sgcResponse(201, 'Task created successfully')]
    procedure CreateTask([sgcFromBody] const body: string;
      const aContext: TsgcOpenAPIServerContext); virtual;

    [sgcHttpGet]
    [sgcRoute('/tasks/{taskId}')]
    [sgcSummary('Get a task by ID')]
    [sgcDescription('Returns a single task by its unique identifier')]
    [sgcTag('Tasks')]
    [sgcResponse(200, 'The requested task')]
    [sgcResponse(404, 'Task not found')]
    procedure GetTask([sgcFromPath][sgcRequired] const taskId: Integer;
      const aContext: TsgcOpenAPIServerContext); virtual;

    [sgcHttpPut]
    [sgcRoute('/tasks/{taskId}')]
    [sgcSummary('Update a task')]
    [sgcDescription('Updates an existing task')]
    [sgcTag('Tasks')]
    [sgcResponse(200, 'Task updated')]
    [sgcResponse(404, 'Task not found')]
    procedure UpdateTask([sgcFromPath][sgcRequired] const taskId: Integer;
      [sgcFromBody] const body: string;
      const aContext: TsgcOpenAPIServerContext); virtual;

    [sgcHttpDelete]
    [sgcRoute('/tasks/{taskId}')]
    [sgcSummary('Delete a task')]
    [sgcTag('Tasks')]
    [sgcResponse(204, 'Task deleted')]
    [sgcResponse(404, 'Task not found')]
    procedure DeleteTask([sgcFromPath][sgcRequired] const taskId: Integer;
      const aContext: TsgcOpenAPIServerContext); virtual;
  end;

  { --- Main Form --- }

  TFRMOpenAPIServerCodeFirst = class(TForm)
    pnlTop: TPanel;
    lblTitle: TLabel;
    lblHost: TLabel;
    lblPort: TLabel;
    lblInfo: TLabel;
    txtHost: TEdit;
    txtPort: TEdit;
    btnStart: TButton;
    btnStop: TButton;
    btnShowSpec: TButton;
    btnOpenDocs: TButton;
    memoLog: TMemo;
    procedure FormCreate(Sender: TObject);
    procedure FormDestroy(Sender: TObject);
    procedure btnStartClick(Sender: TObject);
    procedure btnStopClick(Sender: TObject);
    procedure btnShowSpecClick(Sender: TObject);
    procedure btnOpenDocsClick(Sender: TObject);
  private
    FServer: TsgcHTTPServer;
    FOpenAPI: TsgcWSAPIServer_OpenAPI;
    FGeneratedSpec: string;
    FService: TTaskManagerService;
    FDispatcher: TsgcOpenAPICodeFirstDispatcher;
    procedure DoLog(const aText: string);
    procedure OnServiceLog(const aText: string);
    procedure OnOpenAPIRequest(Sender: TObject; const aOperationId: string;
      const aContext: TsgcOpenAPIServerContext; var Handled: Boolean);
    procedure OnOpenAPIBeforeRequest(Sender: TObject;
      const aOperationId: string; const aContext: TsgcOpenAPIServerContext;
      var Accept: Boolean);
  end;

var
  FRMOpenAPIServerCodeFirst: TFRMOpenAPIServerCodeFirst;

implementation

{$R *.dfm}
{ TTaskManagerService }

constructor TTaskManagerService.Create;
begin
  inherited Create;
  FTasks := TStringList.Create;
  FNextId := 1;

  // Pre-populate some tasks
  FTasks.Add
    ('1={"id":1,"title":"Buy groceries","description":"Milk, eggs, bread","status":"pending"}');
  FTasks.Add
    ('2={"id":2,"title":"Write report","description":"Q1 sales report","status":"in_progress"}');
  FTasks.Add
    ('3={"id":3,"title":"Fix login bug","description":"Users cannot login with SSO","status":"done"}');
  FNextId := 4;
end;

destructor TTaskManagerService.Destroy;
begin
  FTasks.Free;
  inherited Destroy;
end;

procedure TTaskManagerService.DoLog(const aText: string);
begin
  if Assigned(FOnLog) then
    FOnLog(aText);
end;

function TTaskManagerService.ListTasks(const status: string): string;
var
  i: Integer;
  vStatus, vResult, vTask: string;
  vCount: Integer;
begin
  { the dispatcher bound the status query parameter }
  vStatus := status;
  vResult := '[';
  vCount := 0;

  for i := 0 to FTasks.Count - 1 do
  begin
    vTask := FTasks.ValueFromIndex[i];
    // Filter by status if specified
    if (vStatus <> '') and (Pos('"status":"' + vStatus + '"', vTask) = 0) then
      continue;
    if vCount > 0 then
      vResult := vResult + ',';
    vResult := vResult + vTask;
    Inc(vCount);
  end;

  vResult := vResult + ']';
  Result := vResult;
  DoLog('<< 200 OK - Listed ' + IntToStr(vCount) + ' tasks');
end;

function TTaskManagerService.GetStats: string;
var
  i, vPending, vInProgress, vDone: Integer;
  vTask: string;
begin
  vPending := 0;
  vInProgress := 0;
  vDone := 0;

  for i := 0 to FTasks.Count - 1 do
  begin
    vTask := FTasks.ValueFromIndex[i];
    if Pos('"status":"pending"', vTask) > 0 then
      Inc(vPending)
    else if Pos('"status":"in_progress"', vTask) > 0 then
      Inc(vInProgress)
    else if Pos('"status":"done"', vTask) > 0 then
      Inc(vDone);
  end;

  Result := '{"total":' + IntToStr(FTasks.Count) + ',"pending":' +
    IntToStr(vPending) + ',"in_progress":' + IntToStr(vInProgress) + ',"done":'
    + IntToStr(vDone) + '}';
  DoLog('<< 200 OK - Stats: ' + IntToStr(FTasks.Count) + ' total');
end;

procedure TTaskManagerService.CreateTask(const body: string;
  const aContext: TsgcOpenAPIServerContext);
var
  vBody, vTitle, vDesc: string;
  vId: Integer;
  vTaskJSON: string;
begin
  { the dispatcher bound the request body }
  vBody := body;
  vId := FNextId;
  Inc(FNextId);

  // Extract title
  vTitle := '';
  if Pos('"title"', vBody) > 0 then
  begin
    vTitle := Copy(vBody, Pos('"title"', vBody) + 8, 200);
    if Pos('"', vTitle) > 0 then
    begin
      Delete(vTitle, 1, Pos('"', vTitle));
      vTitle := Copy(vTitle, 1, Pos('"', vTitle) - 1);
    end;
  end;

  // Extract description
  vDesc := '';
  if Pos('"description"', vBody) > 0 then
  begin
    vDesc := Copy(vBody, Pos('"description"', vBody) + 14, 200);
    if Pos('"', vDesc) > 0 then
    begin
      Delete(vDesc, 1, Pos('"', vDesc));
      vDesc := Copy(vDesc, 1, Pos('"', vDesc) - 1);
    end;
  end;

  vTaskJSON := '{"id":' + IntToStr(vId) + ',"title":"' + vTitle +
    '","description":"' + vDesc + '","status":"pending"}';

  FTasks.Add(IntToStr(vId) + '=' + vTaskJSON);

  aContext.Response.Code := 201;
  aContext.Response.ContentType := 'application/json';
  aContext.Response.Content := vTaskJSON;
  DoLog('<< 201 Created - Task #' + IntToStr(vId) + ': ' + vTitle);
end;

procedure TTaskManagerService.GetTask(const taskId: Integer;
  const aContext: TsgcOpenAPIServerContext);
var
  vId, vTaskJSON: string;
begin
  { the dispatcher bound the taskId path parameter as an Integer }
  vId := IntToStr(taskId);
  vTaskJSON := FTasks.Values[vId];

  if vTaskJSON <> '' then
  begin
    aContext.RespondJSON(200, vTaskJSON);
    DoLog('<< 200 OK - Task #' + vId);
  end
  else
  begin
    aContext.RespondError(404, 'Not Found', 'Task with id ' + vId +
      ' not found');
    DoLog('<< 404 Not Found - Task #' + vId);
  end;
end;

procedure TTaskManagerService.UpdateTask(const taskId: Integer;
  const body: string; const aContext: TsgcOpenAPIServerContext);
var
  vId, vBody, vTitle, vDesc, vStatus, vTaskJSON: string;
  i: Integer;
begin
  vId := IntToStr(taskId);

  if FTasks.Values[vId] = '' then
  begin
    aContext.RespondError(404, 'Not Found', 'Task with id ' + vId +
      ' not found');
    DoLog('<< 404 Not Found - Task #' + vId);
    exit;
  end;

  vBody := body;

  // Extract fields
  vTitle := '';
  if Pos('"title"', vBody) > 0 then
  begin
    vTitle := Copy(vBody, Pos('"title"', vBody) + 8, 200);
    if Pos('"', vTitle) > 0 then
    begin
      Delete(vTitle, 1, Pos('"', vTitle));
      vTitle := Copy(vTitle, 1, Pos('"', vTitle) - 1);
    end;
  end;

  vDesc := '';
  if Pos('"description"', vBody) > 0 then
  begin
    vDesc := Copy(vBody, Pos('"description"', vBody) + 14, 200);
    if Pos('"', vDesc) > 0 then
    begin
      Delete(vDesc, 1, Pos('"', vDesc));
      vDesc := Copy(vDesc, 1, Pos('"', vDesc) - 1);
    end;
  end;

  vStatus := 'pending';
  if Pos('"status"', vBody) > 0 then
  begin
    vStatus := Copy(vBody, Pos('"status"', vBody) + 9, 200);
    if Pos('"', vStatus) > 0 then
    begin
      Delete(vStatus, 1, Pos('"', vStatus));
      vStatus := Copy(vStatus, 1, Pos('"', vStatus) - 1);
    end;
  end;

  vTaskJSON := '{"id":' + vId + ',"title":"' + vTitle + '","description":"' +
    vDesc + '","status":"' + vStatus + '"}';

  // Update in list
  for i := 0 to FTasks.Count - 1 do
  begin
    if FTasks.Names[i] = vId then
    begin
      FTasks[i] := vId + '=' + vTaskJSON;
      break;
    end;
  end;

  aContext.RespondJSON(200, vTaskJSON);
  DoLog('<< 200 OK - Updated Task #' + vId);
end;

procedure TTaskManagerService.DeleteTask(const taskId: Integer;
  const aContext: TsgcOpenAPIServerContext);
var
  vId: string;
  i: Integer;
  vFound: Boolean;
begin
  vId := IntToStr(taskId);
  vFound := False;

  for i := FTasks.Count - 1 downto 0 do
  begin
    if FTasks.Names[i] = vId then
    begin
      FTasks.Delete(i);
      vFound := True;
      break;
    end;
  end;

  if vFound then
  begin
    aContext.Response.Code := 204;
    aContext.Response.Content := '';
    DoLog('<< 204 No Content - Deleted Task #' + vId);
  end
  else
  begin
    aContext.RespondError(404, 'Not Found', 'Task with id ' + vId +
      ' not found');
    DoLog('<< 404 Not Found - Task #' + vId);
  end;
end;

{ TFRMOpenAPIServerCodeFirst }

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

procedure TFRMOpenAPIServerCodeFirst.DoLog(const aText: string);
begin
  TThread.Queue(nil, procedure
    begin
      if Assigned(memoLog) then
      begin
        memoLog.Lines.Add(FormatDateTime('hh:nn:ss', Now) + ' ' + aText);
        SendMessage(memoLog.Handle, EM_LINESCROLL, 0, memoLog.Lines.Count);
      end;
    end);
end;

procedure TFRMOpenAPIServerCodeFirst.OnServiceLog(const aText: string);
begin
  DoLog(aText);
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

procedure TFRMOpenAPIServerCodeFirst.btnStopClick(Sender: TObject);
begin
  FServer.Active := False;
  DoLog('Server stopped.');
  btnStart.Enabled := True;
  btnStop.Enabled := False;
  btnOpenDocs.Enabled := False;
end;

procedure TFRMOpenAPIServerCodeFirst.btnOpenDocsClick(Sender: TObject);
var
  vURL: string;
begin
  vURL := 'http://localhost:' + txtPort.Text + '/docs';
  ShellExecute(0, 'open', PChar(vURL), nil, nil, SW_SHOWNORMAL);
end;

procedure TFRMOpenAPIServerCodeFirst.btnShowSpecClick(Sender: TObject);
var
  oScanner: TsgcOpenAPICodeFirstScanner;
begin
  if FGeneratedSpec = '' then
  begin
    oScanner := TsgcOpenAPICodeFirstScanner.Create;
    try
      FGeneratedSpec := oScanner.GenerateSpec(TTaskManagerService);
    finally
      oScanner.Free;
    end;
  end;

  memoLog.Lines.Clear;
  DoLog('=== Generated OpenAPI Spec ===');
  DoLog(FGeneratedSpec);
  DoLog('=== End of Spec ===');
end;

{ Event Handlers }

procedure TFRMOpenAPIServerCodeFirst.OnOpenAPIBeforeRequest(Sender: TObject;
const aOperationId: string; const aContext: TsgcOpenAPIServerContext;
var Accept: Boolean);
begin
  DoLog('>> ' + aContext.Request.Method + ' ' + aContext.Request.Document + ' ['
    + aOperationId + ']');
  Accept := True;
end;

procedure TFRMOpenAPIServerCodeFirst.OnOpenAPIRequest(Sender: TObject;
const aOperationId: string; const aContext: TsgcOpenAPIServerContext;
var Handled: Boolean);
begin
  { The dispatcher runs before this event and handles every operation that the
    registered controller implements, so only the operations without a
    controller method reach this point }
  Handled := False;
  DoLog('<< 501 Not Implemented: ' + aOperationId);
end;

end.
```

