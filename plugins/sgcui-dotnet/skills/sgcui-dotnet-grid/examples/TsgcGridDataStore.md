# TsgcGridDataStore - Example

From the shipped demo `Grid\TreeAndDetail\Program.cs`, trimmed to the parts that touch
`TsgcGridDataStore`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.Drawing;
using System.Globalization;
using System.IO;
using System.Threading.Tasks;
using System.Windows.Forms;
using esegece.sgcGrid;
using esegece.sgcUICore;

        private readonly TsgcGridDataStore OrdersStore;
        public TFRMTreeAndDetail(string aTestFile)
        {
            FTestFile = aTestFile;
            Text = "sgcGrid - TreeAndDetail: an org chart tree and customers with an orders band";
            ClientSize = new Size(1200, 640);
            StartPosition = FormStartPosition.CenterScreen;

            pnlTop = new Panel { Dock = DockStyle.Top, Height = 38 };
            btnExpandTree = new Button { Text = "Expand tree", Left = 8, Top = 7, Width = 95 };
            btnCollapseTree = new Button { Text = "Collapse tree", Left = 107, Top = 7, Width = 95 };
            btnAddOrder = new Button { Text = "Add order", Left = 214, Top = 7, Width = 85 };
            btnCloseBands = new Button { Text = "Close bands", Left = 303, Top = 7, Width = 90 };
            chkDark = new CheckBox { Text = "Dark", Left = 404, Top = 10, Width = 55 };
            lblStatus = new Label { Left = 466, Top = 12, Width = 720, AutoSize = false };
            pnlTop.Controls.AddRange(new Control[] { btnExpandTree, btnCollapseTree, btnAddOrder, btnCloseBands,
                chkDark, lblStatus });

            // the org chart: id and manager are hidden, they only shape the tree
            GridTree = new TsgcWinFormsGrid { Dock = DockStyle.Fill };
            GridTree.Columns.Add("id", "Id", TsgcGridDataType.gdtInteger).Visible = false;
            GridTree.Columns.Add("manager", "Manager", TsgcGridDataType.gdtInteger).Visible = false;
            GridTree.Columns.Add("name", "Name").Width = 200;
            GridTree.Columns.Add("title", "Title").Width = 180;
            GridTree.Columns.Add("department", "Department").Width = 100;
            GridTree.Columns.Add("location", "Location").Width = 90;

            // the customers grid, filled from tblCustomers by srcCustomers
            GridCustomers = new TsgcWinFormsGrid { Dock = DockStyle.Fill };
            GridCustomers.Columns.Add("customerid", "Id", TsgcGridDataType.gdtInteger).Width = 50;
            GridCustomers.Columns.Add("company", "Company").Width = 170;
            GridCustomers.Columns.Add("city", "City").Width = 100;
            GridCustomers.Columns.Add("country", "Country").Width = 90;

            tblCustomers = DoCreateCustomers();
            tblOrders = DoCreateOrders();
            srcCustomers = new TsgcGridSource_DataSet { AutoColumns = false, KeyField = "customerid",
                LiveUpdates = true, Grid = GridCustomers, DataSet = tblCustomers };
            // Active reads the whole table once, then LiveUpdates follows its changes
            srcCustomers.Active = true;
#if !SGC_COMMUNITY
            // the orders store: a non-visual holder of the detail rows, filled from
            // tblOrders by srcOrders; customerid links each order to its customer
            OrdersStore = new TsgcGridDataStore();
            OrdersStore.Data.Columns.Add("orderid", "Order", TsgcGridDataType.gdtInteger).Width = 60;
            OrdersStore.Data.Columns.Add("customerid", "Customer", TsgcGridDataType.gdtInteger).Visible = false;
            TsgcGridColumn oColumn = OrdersStore.Data.Columns.Add("orderdate", "Date", TsgcGridDataType.gdtDateTime);
            oColumn.DisplayFormat = "yyyy-mm-dd";
            OrdersStore.Data.Columns.Add("product", "Product").Width = 120;
            OrdersStore.Data.Columns.Add("qty", "Qty", TsgcGridDataType.gdtInteger).Width = 50;
            oColumn = OrdersStore.Data.Columns.Add("amount", "Amount", TsgcGridDataType.gdtCurrency);
            oColumn.DisplayFormat = "#,##0.00";

            srcOrders = new TsgcGridSource_DataSet { AutoColumns = false, KeyField = "orderid",
                LiveUpdates = true, Grid = OrdersStore, DataSet = tblOrders };
            srcOrders.Active = true;
#endif

            SplitContainer oSplit = new SplitContainer { Dock = DockStyle.Fill, SplitterDistance = 560 };
            oSplit.Panel1.Controls.Add(GridTree);
            oSplit.Panel2.Controls.Add(GridCustomers);
            Controls.Add(oSplit);
            Controls.Add(pnlTop);

#if !SGC_COMMUNITY
            // the detail bands paint through the Skia rasterizer of esegece.sgcGrid.Rendering
            sgcGrid_Render_Rendering.RegisterDetailRasterizer();
            GridTree.Tree.KeyField = "id";
            GridTree.Tree.ParentField = "manager";
            GridTree.Tree.TreeField = "name";
            GridTree.Tree.Expanded = true;
            GridCustomers.Detail.Source = OrdersStore;
            GridCustomers.Detail.MasterKeyField = "customerid";
            GridCustomers.Detail.DetailKeyField = "customerid";
            GridCustomers.Detail.Lines = 7;
            GridCustomers.Detail.Active = true;
            GridTree.OnTreeExpandChange += GridTreeTreeExpandChange;
            GridCustomers.OnDetailExpandChange += GridCustomersDetailExpandChange;
            GridCustomers.OnDetailCellClick += GridCustomersDetailCellClick;
            btnExpandTree.Click += (s, e) => GridTree.ExpandAll();
            btnCollapseTree.Click += (s, e) => GridTree.CollapseAll();
            btnCloseBands.Click += (s, e) => DoCloseBands();
            lblStatus.Text = "Click a tree button or an expander, or use Right, Left, +, - and * on the selected row";
#else
            btnExpandTree.Enabled = false;
            btnCollapseTree.Enabled = false;
            btnCloseBands.Enabled = false;
            lblStatus.Text = "Community edition: tree rows and master-detail bands need the Registered edition, " +
                "both grids are flat";
#endif
            btnAddOrder.Click += (s, e) => DoAddOrder(GridCustomers.SelectedRow >= 0 ?
                Convert.ToInt32(GridCustomers.Data.KeyOf(GridCustomers.SelectedRow), CultureInfo.InvariantCulture) : 1);
            chkDark.CheckedChanged += (s, e) =>
            {
                TsgcUITheme vTheme = chkDark.Checked ? TsgcUITheme.utDark : TsgcUITheme.utLight;
                GridTree.Theme = vTheme;
                GridCustomers.Theme = vTheme;
                sgcUICore_Theme_WinForms.sgcUIApplyThemeWinForms(pnlTop, vTheme, true);
            };
            FormClosed += (s, e) =>
            {
                srcCustomers.Dispose();
#if !SGC_COMMUNITY
                srcOrders.Dispose();
                OrdersStore.Dispose();
#endif
            };

            DoLoadOrgChart();
            if (FTestFile != null)
            {
                StartPosition = FormStartPosition.Manual;
                Location = new Point(-32000, -32000);
                ShowInTaskbar = false;
                Shown += (s, e) => BeginInvoke(new Action(DoRunTest));
            }
        }
```
