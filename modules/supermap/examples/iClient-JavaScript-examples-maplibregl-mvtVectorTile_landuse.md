# iClient-JavaScript/examples/maplibregl/mvtVectorTile_landuse.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/maplibregl/mvtVectorTile_landuse.html`

## 页面

```html
<!--********************************************************************
* Copyright© 2000 - 2026 SuperMap Software Co.Ltd. All rights reserved.
*********************************************************************-->
<html>

<head>
  <meta charset='utf-8' />
  <title data-i18n="resources.title_mvtVectorLayer_maplibreStyle_landuse"></title>
  <meta name='viewport' content='initial-scale=1,maximum-scale=1,user-scalable=no' />
  <script type="text/javascript" src="../js/include-web.js"></script>
  <script type="text/javascript"
    src="../../dist/maplibregl/include-maplibregl.js"></script>
  <style>
    body {
      margin: 0;
      padding: 0;
    }

    #map {
      position: absolute;
      top: 0;
      bottom: 0;
      width: 100%;
    }
  </style>
</head>

<body>
  <div id='map'></div>
  <script type="text/javascript">

    // 方式一：1.调用 maplibregl.supermap.initMap，根据 SuperMap iServer 地图服务的地图信息，创建地图和底图
    maplibregl.supermap.initMap('https://iserver.supermap.io/iserver/services/map-mvt-landuse2/rest/maps/landuse', {
      type: 'vector-tile',
      mapOptions: {
        zoom: 13
      }
    }).then(function (result) {
      var map = result.map;
      map.addControl(new maplibregl.NavigationControl(), 'top-left');
    });

    // 方法二： 直接用 maplibregl.Map 初始化
    // var map = new maplibregl.Map({
    //   container: 'map', // container id
    //   style: 'https://iserver.supermap.io/iserver/services/map-mvt-landuse2/rest/maps/landuse/tileFeature/vectorstyles.json?type=MapBox_GL&styleonly=true',
    //   center: [108.913171372641, 23.8262192695701], // starting position
    //   zoom: 13
    //   attributionControl: false
    // });
    // map.addControl(new maplibregl.NavigationControl(), 'top-left');
  </script>

</body>

</html>
```
