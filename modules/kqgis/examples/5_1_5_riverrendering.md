# 5_1_5_riverrendering

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/5_1_5_riverrendering.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="papaparse,river"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>

    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css"/>
    <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>

    <style>

        #river {
            width: 230px;
            height: 240px;
            color: white;
            opacity: 0.8;
            border-radius: 4px;
            background-color: #0C0C0C;
            box-shadow: 2px 2px 2px #888888;
            padding: 10px;
        }

        #river .properties {
            margin-top: 20px;
        }

        #river .properties .property {
            display: flex;
            margin-top: 4px;
        }

        #river .properties .property label {
            width: 80px;
            height: 32px;
            line-height: 32px;
        }

        #river .properties .property .k-slider {
            height: 32px;
            line-height: 32px;
        }

        #river .properties button {
            font-size: 12px;
            font-family: "Helvetica Neue", Arial, Helvetica, sans-serif;
        }

        .button-primary {
            color: #fff;
            border-color: #3f51b5;
            background-color: #3f51b5;
            box-shadow: 0 2px 6px 0 rgba(0, 0, 0, .2);
            height: 28px;
        }

    </style>

</head>
<body onload="onload()">

<div id="map"></div>
<div id="river">
    <div class="manual">
        <p>操作步骤:</p>
        <p>1. 选中一条河流</p>
        <p>2. 设置最小/最大宽度 (px)</p>
    </div>

    <div class="properties">
        <div>属性设置:</div>

        <div class="property">
            <label>最小宽度</label>
            <input class="min-width">
        </div>

        <div class="property">
            <label>最大宽度</label>
            <input class="max-width">
        </div>

        <button class="button-primary" style="margin-top: 10px;">清除选择</button>
    </div>
</div>

<script type="text/javascript">
  function onload() {
    // 初始化地图
    var map = L.map('map', {
      center: [48.88657146475083, 99.88243413924278],
      zoom: 8,
     // zoomControl: false,
      closePopupOnClick: false
    });

    var minInput = null;
    var maxInput = null;

    // 添加智图 矢量图层 午夜蓝
    L.kqmap.mapping.geoqTileLayer({
      layerType: "ChinaOnlineStreetPurplishBlue",
    }).addTo(map);

    L.Control.River = L.Control.extend({
      onAdd: function (map) {

        minInput = $("#river .min-width").kendoSlider({
          min: 1,
          max: 30,
          showButtons: false,
          tickPlacement: "none",
        }).data("kendoSlider");

        maxInput = $("#river .max-width").kendoSlider({
          min: 1,
          max: 30,
          showButtons: false,
          tickPlacement: "none",
        }).data("kendoSlider");

        L.DomEvent.disableClickPropagation($("#river")[0]);

        return $("#river")[0];
      },
    });

    L.control.river = function (opts) {
      return new L.Control.River(opts);
    }
    L.control.river({position: 'bottomright'}).addTo(map);

    // 加载河流的数据
    var riverGroup = [];
    $.get('../data/rivers.json', function (data) {
      var rivers = L.geoJson(data, {
        onEachFeature: onEachFeature
      });

      for (var i = 0; i < riverGroup.length; i++) {
        var r = riverGroup[i];
        r.on('click', function (e) {
          var _this = this;

          clearRivers();

          this.setStyle({color: 'yellow'});

          minInput.enable(true);
          maxInput.enable(true);
          minInput.value(this.options.minWidth);
          maxInput.value(this.options.maxWidth);

          this.useLength(0);
          minInput.bind('slide', function (e) {
            console.log("min Number(e.value) " + Number(e.value));
            _this.setMinWidth(Number(e.value));
          });

          maxInput.bind('slide', function (e) {
            console.log("max Number(e.value) " + Number(e.value));
            _this.setMaxWidth(Number(e.value));
          });
        })
      }
    });

    function onEachFeature(feature, layer) {
      var latLngs = L.GeoJSON.coordsToLatLngs(feature.geometry.coordinates),
          river = L.river(latLngs, {
            /**
             * ratio
             * is used to draw the longest river in the demo data
             * 10px width at the end
             * use our own ratio depending on your own data
             */
            ratio: 145.7
          }).addTo(map);

      riverGroup.push(river);
    }

    function clearRivers() {
      for (var j = 0; j < riverGroup.length; j++) {
        var r2 = riverGroup[j];
        r2.setStyle({color: 'blue'});
      }

      minInput.enable(false);
      maxInput.enable(false);
      minInput.value(1);
      maxInput.value(1);
    }
  }
</script>
</body>
</html>
```

