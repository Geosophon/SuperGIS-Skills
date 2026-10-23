# 4_1_1_uniqueval

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/4_1_1_uniqueval.html`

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
    .unique {
      padding: 6px 8px;
      font: 14px/16px Arial, Helvetica, sans-serif;
      color: white;
      opacity: 0.8;
      background-color: #0C0C0C;
      box-shadow: 2px 2px 2px #888888;
      border-radius: 5px;
      width: 300px;
      height: 335px;
    }

    #maptools {
      display: flex;
      flex-direction: column;
    }

    #maptools div:nth-of-type(1),
    #maptools div:nth-of-type(2) {
      height: 70px;
      width: 300px;
      display: flex;
      flex-direction: column;
      justify-content: space-around;
      align-items: center;
    }

    #maptools div:nth-of-type(1)>span:nth-of-type(1),
    #maptools div:nth-of-type(2)>span:nth-of-type(1) {
      width: 100%;
      padding: 10px;
    }

    #maptools div:nth-of-type(1)>span:nth-of-type(2),
    #maptools div:nth-of-type(2)>span:nth-of-type(2) {
      width: 100%;
    }

    #maptools div:nth-of-type(3) {
      height: 150px;
      width: 300px;
      display: flex;
      flex-direction: column;
      justify-content: space-around;
      align-items: center;
    }

    #maptools div:nth-of-type(3)>span:nth-of-type(1) {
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

    #result {
      width: 100%;
      height: 150px;
    }

    #result::-webkit-scrollbar {
      width: 5px;
    }

    #result::-webkit-scrollbar-track {
      display: none;
    }

    #result::-webkit-scrollbar-thumb {
      background-color: grey;
      border-radius: 2px;
    }

    #count {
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
        zoom: 4,
        zoomControl: false,
        crs: L.CRS.TianDiTu_WGS84CRS
      });
      layergroup = L.layerGroup();
      layergroup.addTo(map);
      // 添加天地图中文矢量注记
      L.kqmap.mapping.tiandituTileLayer({ layerType: "vec", isDegree: true }).addTo(layergroup);
      L.kqmap.mapping.tiandituTileLayer({ layerType: "cva", isDegree: true }).addTo(layergroup);

      var wmsUrl = kqcloud.kqcloud_ip + "/kqcloudserver/wms";
      var wmsLayer = L.kqmap.mapping.wmsLayer(wmsUrl, {
        layers: kqcloud.roads,
        version: "1.1.0"
      }).addTo(map);

      L.Control.UniqueQuery = L.Control.extend({
        onAdd: function (map) {
          var control_html = L.DomUtil.create('div', 'unique');
          var template = `<div id="maptools">
                            <div>
                                <span>图层</span>                               
                                <input type="text" value="全国路网" readonly>
                            </div>
                            <div>
                                <span>字段</span>                               
                                <input type="text" value="道路类别" readonly>
                            </div>                             
                            <div>
                                <span>唯一值结果</span>
                                <textarea id="result" class="k-textbox"></textarea>
                            </div>
                            <button id="count">统计</button>
                        </div>
                        `;

          control_html.innerHTML = template;
          return control_html;
        },
      });
      L.control.uniqueQuery = function (opts) {
        return new L.Control.UniqueQuery(opts);
      };
      L.control.uniqueQuery({ position: 'topleft' }).addTo(map);



      $("#count").kendoButton({
        click: function () {
          $("#loading").css("display", "block");
          var params = {
            field: "`fclass`",
            layerId: kqcloud.roads.split(':')[1],
          };

          kqcloud.getUnique(params).done(function (data) {
            $("#result").val(formatJson(data));
            $("#loading").css("display", "none");
            notification.show({
              message: "获取唯一值！"
            }, "info");
          }).fail(function (err) {
            $("#loading").css("display", "none");
            console.log(error);
          });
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

    }
  </script>
</body>

</html>
```

