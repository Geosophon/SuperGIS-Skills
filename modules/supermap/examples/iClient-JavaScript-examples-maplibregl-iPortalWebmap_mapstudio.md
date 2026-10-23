# iClient-JavaScript/examples/maplibregl/iPortalWebmap_mapstudio.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/maplibregl/iPortalWebmap_mapstudio.html`

## 页面

```html
<!--********************************************************************
* Copyright© 2000 - 2021 SuperMap Software Co.Ltd. All rights reserved.
*********************************************************************-->
<!--********************************************************************
* 该示例需要引入
* maplibre-gl-enhance (https://iclient.supermap.io/web/libs/maplibre-gl-js-enhance/5.9.0-1/maplibre-gl-enhance.js)
*********************************************************************-->
<!DOCTYPE html>
<html style="  width: 100%;height: 100%;">

<head>
  <meta charset="UTF-8">
  <title data-i18n="resources.title_iportalWebMap_mapstudio"></title>
  <script type="text/javascript" include="bootstrap" src="../js/include-web.js"></script>
  <script type="text/javascript" include='maplibre-gl-enhance' src="../../dist/maplibregl/include-maplibregl.js"></script>
</head>

<body style=" margin: 0;overflow: hidden;background: #fff;width: 100%;height: 100%">
  <div id="map" style="width: 100%;height:100%"></div>
  <script type="text/javascript">
    new maplibregl.supermap.WebMap(1245594435, {
      target: 'map',
      server: 'https://www.supermapol.com/'
    });
  </script>
</body>
```
