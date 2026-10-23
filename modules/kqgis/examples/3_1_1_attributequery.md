# 3_1_1_attributequery

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_1_1_attributequery.html`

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
        .attribute_query {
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
        #maptools div:nth-of-type(1), #maptools div:nth-of-type(2) {
            height: 70px;
            width: 300px;
            display: flex;
            flex-direction: column;
            justify-content: space-around;
            align-items: center;
        }
        #maptools div:nth-of-type(1) > span:nth-of-type(1), #maptools div:nth-of-type(2) > span:nth-of-type(1) {
            width: 100%;
            padding: 10px;
        }
        #maptools div:nth-of-type(1) > span:nth-of-type(2), #maptools div:nth-of-type(2) > span:nth-of-type(2) {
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
        #maptools div:nth-of-type(3) > span:nth-of-type(1) {
            width: 100%;
            padding: 10px;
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

    // 添加wms图层
    let url = service_ip + "/KQGis/rest/services/jingjin4326/MapServer/export";
    L.kqmap.mapping.singleKanqLayer(url, {
      layers: [1],
      style: "default",
      format: "image/png",
      transparent: true
    }).addTo(map);

    L.Control.AttributeQuery = L.Control.extend({
      onAdd: function (map) {
        var control_html =  L.DomUtil.create('div', 'attribute_query');
        var template = `<div id="maptools">
                            <div>
                                <span>图层</span>
                                <input id="layer" type="text">
                            </div>
                            <div>
                                <span>查询条件</span>
                                <input id="where" type="text">
                            </div>
                            <div>
                                <span>查询结果</span>
                                <textarea id="result" class="k-textbox" style="resize: none"></textarea>
                            </div>
                            <button id="query">属性查询</button>
                        </div>
                        `;
        setTimeout(function () {
          $(".attribute_query").append(template);
        });

        return control_html;
      },

    });
    L.control.attributeQuery = function(opts) {
      return new L.Control.AttributeQuery(opts);
    };
    L.control.attributeQuery({ position: 'topleft' }).addTo(map);

    setTimeout(function () {
      // 初始化kendo容器
      $("#layer").kendoDropDownList({
        dataSource: [
          {text:'Point图层', value: 2},
          {text:'Line图层', value: 3},
          {text:'Polygon图层', value: 4},
        ],
        dataTextField: "text",
        dataValueField: "value",
        index: 2,
        change: layerOnChange
      }).data('kendoDropDownList');
      var where = $("#where").kendoDropDownList({
        dataSource: [
          "AREA < 100",
          "AREA IN (0, 100, 200)",
          "AREA_1 > 200",
          "LANDTYPE = '水浇地'",
          "LANDTYPE LIKE '旱地'",
          "UserID > 20 AND UserID < 50"
        ],
        index: 0,
        change: whereOnChange
      }).data("kendoDropDownList");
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

      L.DomEvent.disableScrollPropagation($("#maptools")[0]).disableClickPropagation($("#maptools")[0]);

      // 接口options
      var options = {};
      options.url = service_ip + "/KQGis/rest/services/jingjin4326";
      options.startIndex = 0;
      options.reqCount = 200;
      options.layerId = $("#layer").val();
      options.where = $("#where").val();
      options.geoSRS = "EPSG:4326";
      options.outSRS = "EPSG:4326";
      options.areaSRS = "EPSG:4326";
      options.tolerance = "";
      options.fields = "";

      function layerOnChange() {
        options.layerId = $("#layer").val();
        if (options.layerId === '2') {
          where.setDataSource([
            "ADMINCODE = '110000'",
            "ADMINNAME = '北京'",
            "ADMINCODE LIKE '110000'",
            "ADMINNAME IN ('北京', '武汉')",
            "UserID = 0"
          ]);
          where.select(0);
        } else if (options.layerId === '3') {
          where.setDataSource([
            "LATITUDE < '39°'",
            "LATITUDESI > '39°' AND LATITUDESI < '41°'",
            "LONGTITUDE > '117°'",
            "LONGTITUDE LIKE '115°'",
            "LONGTITUDE IN ('117°', '118°', '119°')",
            "LONGTITU_1 = ''",
            "UserID = 0"
          ]);
          where.select(0);
        } else if (options.layerId === '4') {
          where.setDataSource([
            "AREA < 100",
            "AREA IN (0, 100, 200)",
            "AREA_1 > 200",
            "LANDTYPE = '水浇地'",
            "LANDTYPE LIKE '旱地'",
            "UserID > 20 AND UserID < 50"
          ]);
          where.select(0);
        }
        options.where = $("#where").val();
      }

      function whereOnChange() {
        options.where = $("#where").val();
      }

      $("#query").on("click", function () {
        var query = new L.kqmap.services.InfoQuery(options);
        query.queryAsync(onsuccess, onfailed);
      });

      var onsuccess = function (response) {
        $("#result").val(formatJson(JSON.parse(response).result));
        notification.show({
          message: "请求成功"
        }, "info");
      };

      var onfailed = function () {
        notification.show({
          message: "请求失败"
        }, "info");
      }
    })
  }
</script>
</body>
</html>
```

