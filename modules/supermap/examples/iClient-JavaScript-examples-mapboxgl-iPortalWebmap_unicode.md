# iClient-JavaScript/examples/mapboxgl/iPortalWebmap_unicode.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/mapboxgl/iPortalWebmap_unicode.html`

## 页面

```html
<!--********************************************************************
* Copyright© 2000 - 2026 SuperMap Software Co.Ltd. All rights reserved.
*********************************************************************-->
<!--********************************************************************
* 该示例需要引入 
* xml-js (https://github.com/nashwaan/xml-js)
* jsonSQL (https://github.com/rockdragon/jsonSQL)
* canvg (https://github.com/canvg/canvg)
* geostats (https://github.com/simogeo/geostats)
* mapbox-gl-enhance (https://iclient.supermap.io/web/libs/mapbox-gl-js-enhance/1.12.1-13/mapbox-gl-enhance.js)
*********************************************************************-->
<!DOCTYPE html>
<html style="  width: 100%;height: 100%;">
<head>
    <meta charset="UTF-8">
    <title data-i18n="resources.title_iportalWebMap_unicode"></title>
    <script type="text/javascript" src="../js/include-web.js"></script>
    <script type="text/javascript" include='jsonsql,canvg,geostats,mapbox-gl-enhance' src="../../dist/mapboxgl/include-mapboxgl.js"></script>
</head>
<body style=" margin: 0;overflow: hidden;background: #fff;width: 100%;height: 100%">
<div id="map" style="width: 100%;height:100%"></div>
<script type="text/javascript">
    new mapboxgl.supermap.WebMap(556070538,{
		target:'map',
		server:'https://iportal.supermap.io/iportal'
    });
</script>
</body>
```
