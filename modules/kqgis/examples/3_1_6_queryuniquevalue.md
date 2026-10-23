# 3_1_6_queryuniquevalue

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_1_6_queryuniquevalue.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css"/>
    <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
    <script src="../js/formatJson.js"></script>
    <style>
        .query_field_info {
          padding: 6px 8px;
          font: 14px/16px Arial, Helvetica, sans-serif;
          color: white;
          opacity: 0.8;
          background-color: #0C0C0C;
          box-shadow: 2px 2px 2px #888888;
          border-radius: 5px;
          width: 300px;
          height: 380px;
        }
        #maptools {
          display: flex;
          flex-direction: column;
        }
        #maptools div:nth-of-type(1) {
          height: 240px;
          width: 300px;
          display: flex;
          flex-direction: column;
          justify-content: space-around;
          align-items: center;
        }
        #maptools div:nth-of-type(1) > span:nth-of-type(1) {
          width: 100%;
          padding: 10px;
        }
        #maptools div:nth-of-type(1) > span:nth-of-type(2) {
          width: 100%;
        }
        #result {
          width: 100%;
          height: 200px;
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
        #query {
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

<script type="text/javascript">
  function onload() {
    // 设置resolutions
    var resolutions = [];

    for (let i = 0; i < 19; i++) {
      resolutions.push(0.703125 * 2 / (Math.pow(2, i)));
    }

    // 初始化地图
    var map = L.map('map', {
      center: [39.7633601089751, 116.431666003349],
      zoom: 8,
      zoomControl: false,
      crs: new L.Proj.CRS("EPSG:4326",
        {
          origin: [-180.000000, 90.000000],
          resolutions: resolutions,
          bounds: L.bounds([-180.000000, -90.000000], [180.000000, 90.000000])
        })
    });

    layergroup = L.layerGroup();
    layergroup.addTo(map);
    L.kqmap.mapping.tiandituTileLayer({layerType: "vec", isDegree: true}).addTo(layergroup);

    // 添加wms图层
    let url = service_ip + "/KQGis/rest/services/jingjin4326/MapServer/export";
    L.kqmap.mapping.singleKanqLayer(url, {
      layers: [1],
      style: "default",
      format: "image/png",
      transparent: true
    }).addTo(map);

    L.Control.QueryFieldInfo = L.Control.extend({
      onAdd: function (map) {
        var control_html =  L.DomUtil.create('div', 'query_field_info');
        var template = `<div id="maptools">
                            <table width="100%">
                              <tbody>
                                <tr>
                                  <td style="width: 80px;">
                                      <span class="label">service:</span>
                                  </td>
                                  <td>
                                      <input style="width: 204px;" id="serviceName" value="jingjin4326"/>
                                  </td>
                                </tr>
                                <tr>
                                  <td style="width: 80px;">
                                      <span class="label">layerId:</span>
                                  </td>
                                  <td>
                                      <input style="width: 204px;" id="layerId" value="3"/>
                                  </td>
                                </tr>
                                <tr>
                                  <td style="width: 80px;">
                                      <span class="label">fields:</span>
                                  </td>
                                  <td>
                                      <input style="width: 204px;" id="fieldName" value="LATITUDE"/>
                                  </td>
                                </tr>
                              </tbody>
                            </table>
                            <div>
                                <span>查询结果</span>
                                <textarea id="result" class="k-textbox" style="resize: none"></textarea>
                            </div>
                            <button id="query">唯一值查询</button>
                        </div>
                        `;
        setTimeout(function () {
          $(".query_field_info").append(template);
        });

        return control_html;
      },

    });
    L.control.queryFieldInfo = function(opts) {
      return new L.Control.QueryFieldInfo(opts);
    };
    L.control.queryFieldInfo({ position: 'topleft' }).addTo(map);

    setTimeout(function () {
      $("#query").kendoButton().data("kendoButton");
      var notification  = $("#notification").kendoNotification({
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

      $("#query").on("click", async function () {
        // 请求数据
        var url = service_ip + "/KQGis/rest/services/" + $("#serviceName").val() + "/queryserver/uniquevalue";
        var options = {
          fieldName: $("#fieldName").val(),
          layerId: $("#layerId").val(),
        };
        let resp = await KQCommon.NetworkTools.httpPostAsync(url, KQCommon.NetworkTools.getParamString(options));
        $("#result").val(formatJson(JSON.parse(resp)));
      });

      L.DomEvent.disableScrollPropagation($("#maptools")[0]).disableClickPropagation($("#maptools")[0]);
    })
  }
</script>
</body>
</html>
```

