# 1_6_1_kanqmapinfo

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_6_1_kanqmapinfo.html`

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
  <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
  <link rel="stylesheet" href="../css/demo.css"/>

  <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css"/>
  <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css"/>
  <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
  <style>
    #maptools {
      margin: 8px 7px;
      position: absolute;
      left: 0px;
      top: 0px;
      font-size: 12px;
      z-index: 99999;
    }

    #maptools #pane {
      width: 215px;
      height: 580px;
      color: white;
      opacity: 0.8;
      border-radius: 4px;
      background-color: #0C0C0C;
      box-shadow: 2px 2px 2px #888888;
      padding: 10px;
    }

    #maptools textarea {
      /*color: white;*/
      /*background-color: #0C0C0C;*/
    }

    #maptools .label {
      font-weight: bold;
    }

    #maptools .content {
      padding-left: 2px;
      color: white;
      background-color: #0C0C0C;
      border-radius: 4px;
      border: 1px solid white;
      /*text-align: center;*/
    }

    #maptools textarea {
      text-align: left;
    }

    #maptools .label {
      padding-right: 2px;
    }

    #maptools input {
      width: 144px
    }

    textarea::-webkit-scrollbar {
      width: 5px;
      height: 5px;
      border-radius: 2px;
      background-color: #fff;
    }

    textarea::-webkit-scrollbar-thumb {
      border-radius: 2px;
      background-color: #aaa;
    }

    textarea::-webkit-scrollbar-track {
      box-shadow: inset 0 0 5px rgba(0, 0, 0, 0.3);
    }

    textarea::-webkit-scrollbar-corner {
      display: none;
    }
  </style>
</head>
<body onload="onload()">
<div id="map"></div>
<div id="maptools">
  <div id="pane">
    <table>
      <tbody>
      <tr>
        <td>
          <div>在线地图</div>
        </td>
        <td>
          <input id="selector"/>
        </td>
      </tr>
      <tr>
        <td colspan="2">
          <hr>
        </td>
      </tr>
      <tr>
        <td>
          <span class="label">name:</span>
        </td>
        <td>
          <input class="content" type="text" data-bind="value: name">
        </td>
      </tr>
      <tr>
        <td>
          <span class="label">center:</span>
        </td>
        <td>
          <input class="content" type="text" data-bind="value: center">
        </td>
      </tr>
      <tr>
        <td>
          <span class="label">dpi:</span>
        </td>
        <td>
          <input class="content" type="text" data-bind="value: dpi">
        </td>
      </tr>
      <tr>
        <td>
          <span class="label">unit:</span>
        </td>
        <td>
          <input class="content" type="text" data-bind="value: unit">
        </td>
      </tr>
      <tr>
        <td colspan="2">
          <span class="label">max scale:</span>
          <input class="content" type="text" data-bind="value: maxscale" style="width: 197px">
        </td>
      </tr>
      <tr>
        <td colspan="2">
          <span class="label">min scale:</span>
          <input class="content" type="text" data-bind="value: minscale" style="width: 197px">
        </td>
      </tr>
      <tr>
        <td colspan="2">
          <span>proj4:</span>
          <textarea style="resize: none;height: 100px" class="content" rows="10" cols="26" data-bind="value: proj4"></textarea>
        </td>
      </tr>
      <tr>
        <td colspan="2">
          <span>wkt:</span>
          <textarea style="resize: none;height: 200px" class="content" rows="10" cols="26" data-bind="value: wkt"></textarea>
        </td>
      </tr>
      </tbody>
    </table>
    <div id="mapinfo">
    </div>
  </div>
</div>
<script>
  var map, layergroup, jingjinLayer, chinaLayer;
  var jingjinInfo, chinaInfo, infoModel;

  function changeLayers(value) {
    layergroup.clearLayers();

    var info = jingjinInfo;
    if (value === 'jingjin') {
      jingjinLayer.addTo(layergroup);
    } else if (value === 'china') {
      chinaLayer.addTo(layergroup);
      info = chinaInfo;
    }

    infoModel.set("name", info.getMapName());
    infoModel.set("proj4", info.getProj4());
    infoModel.set("wkt", info.getWkt());
    var center = info.getCenter();
    infoModel.set("center", Number(center.lng).toFixed(3) + ', ' + Number(center.lat).toFixed(3));
    infoModel.set("unit", info.getUnits());
    var tileInfo = info.getTileInfo();
    var lods = tileInfo.lods;
    infoModel.set("maxscale", lods[0].scale);
    infoModel.set("minscale", lods[lods.length - 1].scale);
    infoModel.set("dpi", tileInfo.dpi);

    var bounds = info.getBounds();
    map.flyToBounds(bounds);
  }

  function onChange() {
    var value = $("#selector").val();
    changeLayers(value);
  };

  async function demo() {
    // 设置resolutions
    var res = [];
    for (var i = 0; i < 18; i++) {
      res.push(156543.03392828687 / (Math.pow(2, i)));
    }

    // 初始化地图
    map = L.map('map', {
      zoomControl: false,
      center: [30.543, 114.397],
      zoom: 11,
      crs: new L.Proj.CRS("EPSG:3857",
              {
                origin: [-20037508.3427892, 20037508.3427892],
                resolutions: res,
                bounds: L.bounds([-20037508.3427892, -20037508.3427892], [20037508.3427892, 20037508.3427892])
              })
    });

    layergroup = L.layerGroup();
    layergroup.addTo(map);

    L.kqmap.mapping.tiandituTileLayer({layerType: "vec"}).addTo(map);

    var jingjinUrl = service_ip + "/KQGis/rest/services/jingjin3857/MapServer";
    var chinaUrl = service_ip + "/KQGis/rest/services/china3857/MapServer";

    // 添加single KanqLayer图层
    jingjinLayer = L.kqmap.mapping.singleKanqLayer(jingjinUrl + '/export',
            {
              layers: [1, 2, 3, 4, 5],
              style: "default",
              format: "image/png",
              transparent: true,
            }
    );

    chinaLayer = L.kqmap.mapping.singleKanqLayer(chinaUrl + '/export',
            {
              layers: [1],
              style: "default",
              format: "image/png",
              transparent: true,
            }
    );

    var data = [
      {text: "京津冀地区", value: "jingjin"},
      {text: "中国行政区", value: "china"},
    ];

    $("#selector").kendoDropDownList({
      dataTextField: "text",
      dataValueField: "value",
      dataSource: data,
      index: 0,
      change: onChange
    });

    jingjinInfo = L.kqmap.serviceInfoKANQ(jingjinUrl);
    await jingjinInfo.init();

    chinaInfo = L.kqmap.serviceInfoKANQ(chinaUrl);
    await chinaInfo.init();

    infoModel = kendo.observable({
      name: 'name',
      center: '0 0',
      proj4: 'proj4',
      maxscale: 'maxscale',
      minscale: 'minscale',
      dpi: 'dpi',
      unit: 'unit',
      wkt: 'wkt'
    });
    kendo.bind($("#pane"), infoModel);

    changeLayers('jingjin');
  }

  function onload() {
    demo();
  }
</script>
</body>
</html>
```

