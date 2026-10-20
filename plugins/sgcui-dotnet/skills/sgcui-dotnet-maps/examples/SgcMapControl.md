# SgcMapControl - Example

From the shipped demo `Suite\Fleet\FltIcons.cs`, trimmed to the parts that touch
`SgcMapControl`. Open the demo for the whole program.

```csharp
using System.Drawing;
using System.Drawing.Imaging;
using System.IO;
using System.Windows.Forms;
using esegece.sgcMaps;
using esegece.sgcMaps.WinForms;
using esegece.sgcUICore;
using sgcUIDemo;

        public static SgcMapControl CreateMap(Control aParent)
        {
            SgcMapControl oMap = new SgcMapControl();
            oMap.Dock = DockStyle.Fill;
            oMap.Options.ShowZoomControls = true;
            oMap.Options.ShowScaleBar = true;
            oMap.Options.ShowAttribution = true;
            oMap.Layers.Clear();
            // OpenStreetMap: attribution from the provider info, cache folder so a
            // rerun is offline
            Layer oLayer = oMap.Layers.Add();
            oLayer.Name = "OpenStreetMap";
            oLayer.Provider = TileProvider.OpenStreetMap;
            oLayer.IsBaseLayer = true;
            oLayer.CacheFolder = TileCacheFolder();
            oLayer.Visible = true;
            // Iberia
            oMap.CenterLatitude = 40.2;
            oMap.CenterLongitude = -3.9;
            oMap.Zoom = 6;
            aParent.Controls.Add(oMap);
            return oMap;
        }

        public static void ApplyMapTheme(SgcMapControl aMap, TsgcUITheme aTheme)
        {
            UIDemoColors vColors = UIDemo.ColorsOf(aTheme);
            if (aMap.Layers.Count > 0)
                aMap.Layers[0].Opacity = aTheme == TsgcUITheme.utDark ? 0.55 : 1;
            aMap.Options.BackgroundColor = vColors.Surface;
            aMap.BackColor = UIDemo.Color(vColors.Surface);
        }
```
