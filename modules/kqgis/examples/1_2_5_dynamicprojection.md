# 1_2_5_dynamicprojection

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_2_5_dynamicprojection.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
  <script type="text/javascript" include="leaflet.draw,leaflet.easybutton,fontawesome,turf"
    src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
  <script src="../js/kqcloud.api.js"></script>
  <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
  <link rel="stylesheet" href="../css/demo.css" />
  <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css" />
  <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css" />
  <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
  <link rel="stylesheet" href="../libs/layui/css/layui.css" />
  <script type="text/javascript" src="../libs/layui/layui.all.js"></script>
  <style>
    #maptools {
      margin: 8px 7px;
      position: absolute;
      left: 0px;
      top: 0px;
      font-size: 12px;
      z-index: 99999;
      background: #4a4444;
      color: #fff;
      padding: 10px;
    }

    #maptools span:nth-of-type(1),
    #maptools span:nth-of-type(2) {
      margin-right: 20px;
    }
  </style>
</head>

<body onload="onload()">
  <div id="map"></div>
  <div id="maptools">
    <input type="checkbox" onclick="checkKqcloud(this)" checked="checked" id="cloud" /><span>大数据服务</span>
    <input type="checkbox" onclick="checkKqgis(this)" id="kqgis" /><span>第三方kqgis服务</span>
    <input type="checkbox" onclick="kqcloudServer(this)" id="server" /><span>大数据4326服务</span>
  </div>

  <script type="text/javascript">
    var map, tmap, dltb4526, dltb4490, tdltb4326;
    function onload() {
      // 初始化地图
      initMap();

      // 大数据服务地址
      // 添加wms图层  地类图斑
      var wmsUrl = kqcloud.kqcloud_ip + "/kqcloudserver/wms";
      dltb4490 = L.kqmap.mapping.wmsLayer(wmsUrl, {
        layers: kqcloud.ex_dltb,
        styles: "M-面-地类符号-无填充-s",
        version: "1.1.0",
        opacity: 0.6
      }).addTo(map);

      // 第三方服务，kqgis发布
      // 添加wms图层 地类图斑
      // let url = kqcloud.kqgis_ip + kqcloud.kqgis_dltb.url + "/WMS";
      // dltb4526 = L.kqmap.mapping.wmsLayer(url, {
      //   layers: kqcloud.kqgis_dltb.layerIds,
      //   style: "default",
      //   format: "image/png",
      //   opacity: 0.5
      // }).addTo(map);

      // 第三方服务，kqgis发布
      // 添加wmts图层 地类图斑
      let wmtsurl = kqcloud.kqgis_ip + kqcloud.kqgis_dltb.url + "/WMTS";
      dltb4526 = L.kqmap.mapping.wmtsLayer(wmtsurl, {
        layer: kqcloud.kqgis_dltb.layerIds,
        style: "default",
        tilematrixSet: "default028mm",
        format: "image/png"
      });//.addTo(map);
    }

    // 初始化地图
    function initMap() {
      const resolutions = [
        156543.03392799987  // 0
        , 78271.51696399994
        , 39135.75848199997
        , 19567.879240999984
        , 9783.939620499992
        , 4891.96981025013
        , 2445.984905125065
        , 1222.9924525623999
        , 611.4962262811999
        , 305.74811314059997
        , 152.87405657029998
        , 76.43702828514999
        , 38.218514142574996
        , 19.109257071287498
        , 9.554628535643749
        , 4.777314267954167
        , 2.3886571339770835
        , 1.19432856685625
        , 0.5971642835604166
        , 0.29858214164791663
        , 0.14929107095625002
        , 0.07464553534583335
        , 0.037322767672916674  // 22
      ];

      var proj4 = '+proj=tmerc +lat_0=0 +lon_0=114 +k=1 +x_0=38500000 +y_0=0 +ellps=GRS80 +units=m +no_defs';
      Proj4js.defs("EPSG:4526", proj4);
      map = L.map('map', {
        center: [30.1332272545, 111.820763328],
        zoom: 17,
        zoomControl: false,
        crs: L.Proj.CRS("EPSG:4526", {
          origin: [-20037508.342787, 20037508.342787],
          resolutions: resolutions
        })
      });
    }

    // 加载大数据服务
    function checkKqcloud(checkbox) {
      $("#server").prop("checked", false);
      if (checkbox.checked === true) {
        if (!map) {
          tmap.off();
          tmap.remove();
          tmap = null;
          initMap();
        }
        dltb4490.addTo(map);
      } else {
        dltb4490.remove();
      }
    }

    // 加载第三方服务
    function checkKqgis(checkbox) {
      $("#server").prop("checked", false);
      if (checkbox.checked === true) {
        if (!map) {
          tmap.off();
          tmap.remove();
          tmap = null;
          initMap();
        }
        dltb4526.addTo(map);
      } else {
        dltb4526.remove();
      }
    }

    // 加载大数据4326
    function kqcloudServer(checkbox) {
      $("#cloud").prop("checked", false);
      $("#kqgis").prop("checked", false);
      if (checkbox.checked === true) {
        if (!tmap) {
          map.off();
          map.remove();
          map = null;
          tmap = L.map('map', {
            center: [30.1332272545, 111.820763328],
            zoom: 17,
            zoomControl: false,
            crs: L.CRS.TianDiTu_WGS84CRS
          });
        }
        var twmsUrl = kqcloud.kqcloud_ip + "/kqcloudserver/wms";
        tdltb4326 = L.kqmap.mapping.wmsLayer(twmsUrl, {
          layers: kqcloud.ex_dltb,
          styles: "M-面-地类符号-无填充-s",
          version: "1.1.0",
          opacity: 0.6
        }).addTo(tmap);
      } else {
        tdltb4326.remove();
      }
    }
  </script>
</body>

</html>
```

