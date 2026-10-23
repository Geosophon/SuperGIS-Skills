# iClient-JavaScript/examples/leaflet/01_tiledMapLayer_rasterfunction.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/leaflet/01_tiledMapLayer_rasterfunction.html`

## 页面

```html
<!--********************************************************************
* Copyright© 2000 - 2026 SuperMap Software Co.Ltd. All rights reserved.
*********************************************************************-->
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <title data-i18n="resources.title_tiledMapLayer_rasterfunction"></title>
    <script type="text/javascript" src="../js/include-web.js"></script>
  </head>
  <body style=" margin: 0;overflow: hidden;background: #fff;width: 100%;height:100%;position: absolute;top: 0;">
    <div id="map" style="margin:0 auto;width: 100%;height: 100%"></div>
    <script type="text/javascript" src="../../dist/leaflet/include-leaflet.js"></script>
    <script type="text/javascript">
      var map,
        url = 'https://iserver.supermap.io/iserver/services/map-ndvi/rest/maps/hainanImage';
      map = L.map('map', {
        center: L.CRS.EPSG3857.unproject(L.point(12189483.19 , 2155290.02)),
        maxZoom: 12,
        zoom: 12
      });
      new L.supermap
        .TiledMapLayer(url, {
          cacheEnabled: false,
          format:'jpg',
          rasterfunction: new L.supermap.NDVIParameter({ redIndex: 0, nirIndex: 2 })
        })
        .addTo(map);
    </script>
  </body>
</html>
```
