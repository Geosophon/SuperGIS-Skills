# 4_4_1_vectorviewlayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/4_4_1_vectorviewlayer.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
  <script type="text/javascript" include="leaflet.easybutton,fontawesome"
    src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
  <script src="../js/kqcloud.api.js"></script>
  <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
  <link rel="stylesheet" href="../css/demo.css" />
  <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css" />
  <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css" />
  <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
  <script src="../js/formatJson.js"></script>
  <link rel="stylesheet" href="../css/loading.css">
  <style>
    .attr {
      padding: 6px 8px;
      font: 14px/16px Arial, Helvetica, sans-serif;
      color: white;
      opacity: 0.8;
      background-color: #0C0C0C;
      box-shadow: 2px 2px 2px #888888;
      border-radius: 5px;
      width: 300px;
      height: 185px;
    }

    #maptools {
      display: flex;
      flex-direction: column;
    }

    #maptools div {
      height: 70px;
      width: 300px;
      display: flex;
      flex-direction: column;
      justify-content: space-around;
      align-items: center;
    }

    #maptools div>span {
      width: 100%;
      padding: 10px;
    }

    #maptools input {
      padding-left: 2px;
      color: white;
      background-color: #0C0C0C;
      border-radius: 4px;
      border: 1px solid white;
      width: 300px;
      height: 30px;
      line-height: 30px;
    }

    #act {
      margin: 10px 0;
    }

    .k-notification-info {
      background-color: rgba(0, 0, 0, 0.5);
      border: none;
      padding: 8px 12px;
    }
  </style>
</head>

<body onload="onload()">

  <div id="map"></div>
  <div id="notification"></div>
  <div id="loading" style="display: none">
    <div class="loading-container">
      <p class="loadingText">Loading</p>
    </div>
  </div>

  <script type="text/javascript">
    function onload() {
      // 初始化地图
      var map = L.map('map', {
        center: [35, 105],
        zoom: 5,
        zoomControl: false,
        crs: L.CRS.TianDiTu_WGS84CRS
      });
      var layergroup = L.layerGroup();
      layergroup.addTo(map);
      // 添加天地图中文矢量注记
      L.kqmap.mapping.tiandituTileLayer({ layerType: "vec", isDegree: true }).addTo(layergroup);
      L.kqmap.mapping.tiandituTileLayer({ layerType: "cva", isDegree: true }).addTo(layergroup);

      var wmsUrl = kqcloud.kqcloud_ip + "/kqcloudserver/wms";
      // 添加wms图层  全国县级行政区
      var chinaRoadsLayer = L.kqmap.mapping.wmsLayer(wmsUrl, {
        layers: kqcloud.roads,
        styles: "L-线-公路线",
        version: "1.1.0",
      }).addTo(map);


      L.Control.AttributeQuery = L.Control.extend({
        onAdd: function (map) {
          var control_html = L.DomUtil.create('div', 'attr');
          var template = `<div id="maptools">
                            <div>
                                <span>矢量图层</span>                               
                                <input type="text" value="全国路网" readonly>
                            </div>
                            <div>
                                <span>视图过滤条件</span>                               
                                <input type="text" value="道路类型='主干道'" readonly>
                            </div>  
                            <button id="act">查看视图图层</button>
                        </div>
                        `;

          setTimeout(function () {
            $(".attr").append(template);
          });

          return control_html;
        },

      });
      L.control.attributeQuery = function (opts) {
        return new L.Control.AttributeQuery(opts);
      };
      L.control.attributeQuery({ position: 'topleft' }).addTo(map);

      setTimeout(function () {
        // 初始化kendo容器
        $("#act").kendoButton({
          click: function () {
            chinaRoadsLayer.remove();
            //加载矢量视图图层
            var resultLayer = kqcloud.publishVectorViewLayer();
            L.kqmap.mapping.wmsLayer(wmsUrl, {
              layers: resultLayer,
              styles: "L-线-公路线",
              version: "1.1.0",
            }).addTo(map);

          }
        }).data("kendoButton");

        var notification = $("#notification").kendoNotification({
          position: {
            pinned: true,
            bottom: 12,
            right: 12
          },
          autoHideAfter: 2000,
          stacking: "up",
          templates: [{
            type: "info",
            template: `<div>#= message #</div>`
          }]
        }).data("kendoNotification");
        L.DomEvent.disableScrollPropagation($("#maptools")[0]).disableClickPropagation($("#maptools")[0]);
      });

    }
  </script>
</body>

</html>
```

