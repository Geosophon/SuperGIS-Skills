# newExample-MapDemo-twoMap

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://lbs.tianditu.gov.cn/api/js4.0/newExample/MapDemo/twoMap.html`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="content-type" content="text/html; charset=utf-8"/>
    <meta name="keywords" content="天地图"/>
    <title>天地图－地图API－范例－加载两个地图</title>
    <style type="text/css">
        body, html {width: 100%;height: 100%;overflow: hidden;margin:0;font-family:"微软雅黑";}
        #map1_container,#map2_container {width:100%;height:50%;float:left;overflow: hidden;margin:0;}
    </style>
    <script type="text/javascript" src="http://api.tianditu.gov.cn/api?v=4.0&tk=您的密钥"></script>
    <script>
		//注：同一页面创建多个地图时必须为同一投影
        var map,map2;
        var zoom = 12;
        function onLoad() {
            map = new T.Map('map1_container');
            map.centerAndZoom(new T.LngLat(116.40769, 39.89945), zoom);
            
            var imageURL = 'http://t0.tianditu.gov.cn/img_w/wmts?SERVICE=WMTS&REQUEST=GetTile&VERSION=1.0.0&LAYER=img&STYLE=default&TILEMATRIXSET=w&FORMAT=tiles&TILEMATRIX={z}&TILEROW={y}&TILECOL={x}&tk=您的密钥';
        	//创建自定义图层对象
        	var lay = new T.TileLayer(imageURL, {minZoom: 1, maxZoom: 18});
            map2 = new T.Map('map2_container', {layers: [lay]});
            map2.centerAndZoom(new T.LngLat(116.40769, 39.89945), zoom);
        }
    </script>
</head>
<body onLoad="onLoad()">
<div id="map1_container"></div>
<div id="map2_container"></div>
</body>
</html>
```

