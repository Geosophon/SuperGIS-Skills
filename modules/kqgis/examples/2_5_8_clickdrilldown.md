# 2_5_8_clickdrilldown

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_5_8_clickdrilldown.html`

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
  <link rel="stylesheet" href="../css/demo.css" />
  <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css" />
  <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css" />
  <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
  <style>
    .k-notification-info {
      background-color: rgba(0, 0, 0, 0.5);
      border: none;
      padding: 8px 12px;
    }

    .info {
      padding: 6px 8px;
      font: 14px/16px Arial, Helvetica, sans-serif;
      color: white;
      opacity: 0.8;
      background-color: #0C0C0C;
      box-shadow: 2px 2px 2px #888888;
      border-radius: 5px;
    }

    #maptools {
      margin: 10px;
      position: absolute;
      left: 235px;
      top: 0px;
      font-size: 14px;
      z-index: 99999;
    }

    #maptools .k-button {
      display: none;
      width: 80px;
      font: 14px/16px Arial, Helvetica, sans-serif;
      padding: 6px 8px;
      color: white;
      opacity: 0.8;
      background-color: #0C0C0C;
      box-shadow: 2px 2px 2px #888888;
      border-radius: 5px;
    }
  </style>
</head>

<body onload="onload()">

  <div id="map"></div>
  <div id="notification"></div>
  <div id="maptools">
    <button id="back">返回上级</button>
  </div>

  <script type="text/javascript">
    function onload() {
      // 初始化地图
      var map = L.map("map", {
        center: [35.543, 104.397],
        zoom: 4,
        zoomControl: false
      });

      L.kqmap.mapping.gaodeTileLayer({ layerGroup: "vec" }).addTo(map);

      // info控件
      var info = L.control().setPosition('topleft');
      info.onAdd = function (map) {
        this._div = L.DomUtil.create('div', 'info');
        this.update();
        return this._div;
      };
      info.update = function (props) {
        this._div.innerHTML = '<div>点击高亮行政区可以进行钻取</div>' + (props ? '<h2>' + props.name + '</h2>' : '');
      };
      info.addTo(map);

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
        }
        ]

      }).data("kendoNotification");

      var backButton = $("#back").kendoButton({
      }).data('kendoButton');

      function style(feature) {
        if (feature.properties.adcode.toString() === '520000') {
          return {
            weight: 2,
            opacity: 0,
            color: '#99EBEB',
            dashArray: '',
            fillOpacity: 0.6
          };
        } else {
          return {
            weight: 2,
            opacity: 1,
            color: 'blue',
            dashArray: '10',
            fillOpacity: 0
          };
        }
      }

      function highlightFeature(e) {
        var layer = e.target;

        if (layer.feature.properties.adcode.toString().startsWith('52')) {
          layer.setStyle({
            weight: 3,
            opacity: 1,
            color: '#99EBEB',
            dashArray: '',
            fillOpacity: 0.8
          });
        }

        if (!L.Browser.ie && !L.Browser.opera && !L.Browser.edge) {
          layer.bringToFront();
        }
        info.update(layer.feature.properties);
      }

      function resetHighlight(e) {
        currentLayer.resetStyle();
        info.update();
      }

      function getGeojson(name) {
        let url = `../data/drilldown/${name}.json`;
        let data = null;
        $.ajax({
          url: url,
          type: 'GET',
          async: false,
          success: function (geojson) {
            data = geojson;
          }
        });
        return data;
      }

      function drillDownFeature(e) {
        notification.show({
          message: `你点击了：${e.target.feature.properties.name}`
        }, "info");

        let geojsonData = null;

        if (e.target.feature.properties.level === "district") {
          geojsonData = e.target.feature;
        } else {
          geojsonData = getGeojson(e.target.feature.properties.name);
        }


        currentLayer.resetStyle();
        currentLayer.remove();

        currentLayer = L.geoJson(geojsonData, {
          style: style,
          onEachFeature: onEachFeature
        }).addTo(map);

        map.fitBounds(currentLayer.getBounds());

        $("#back").show();


        if (e.target.feature.properties.level === "district") {
          xian = currentLayer;
        } else if (e.target.feature.properties.level === "city") {
          shi = currentLayer;
        } else {
          sheng = currentLayer;
        }

      }

      function onEachFeature(feature, layer) {
        layer.on({
          mouseover: highlightFeature,
          mouseout: resetHighlight
        });
        if (feature.properties.adcode.toString().startsWith('52')) {
          layer.on({
            click: drillDownFeature
          });
        }
      }

      var currentLayer;
      var china, sheng, shi, xian;

      china = currentLayer = L.geoJson(getGeojson('全国'), {
        style: style,
        onEachFeature: onEachFeature
      }).addTo(map);


      $("#back").on("click", function () {
        currentLayer.remove();
        if (xian) {
          currentLayer = shi;
          xian = null;
        } else if (shi) {
          currentLayer = sheng;
          shi = null;
        } else if (sheng) {
          currentLayer = china;
          sheng = null;
          $("#back").hide();
        }
        currentLayer.addTo(map);
        map.fitBounds(currentLayer.getBounds());
      })


    }
  </script>
</body>

</html>
```

