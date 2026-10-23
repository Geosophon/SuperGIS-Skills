# iClient-JavaScript/examples/openlayers/iportalWebMap.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/openlayers/iportalWebMap.html`

## 页面

```html
<!--********************************************************************
* Copyright© 2000 - 2026 SuperMap Software Co.Ltd. All rights reserved.
*********************************************************************-->
<!--********************************************************************
* 该示例需要引入
* geostats (https://github.com/simogeo/geostats)
*********************************************************************-->
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title data-i18n="resources.title_iportalWebMap"></title>
    <script type="text/javascript" src="../js/include-web.js"></script>
    <script type="text/javascript" include='geostats' src="../../dist/ol/include-ol.js"></script>
</head>
<body style=" margin: 0;overflow: hidden;background: #fff;width: 100%;height:100%; position: absolute;top: 0;">
<div id="map" style="width: 100%;height:100%"></div>
<script type="text/javascript">
    new ol.supermap.WebMap(491609698, {
        target:'map',
		server:'https://iportal.supermap.io/iportal'});
</script>
</body>
</html>
```
