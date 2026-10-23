# lite_0_1

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/lite_0_1.htm`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, minimum-scale=1, user-scalable=no">
<title>Lite Map</title>
<script type="text/javascript" src="//api.map.baidu.com/api?ak=YOUR_TOKEN&type=lite&v=1.0"></script>
<style type="text/css">
html {height: 100%;}
body{height: 100%; margin: 0px; padding: 0px;}
#container{height: 100%}
</style>
</head>
<body>
<div id="container"></div>
</body>
</html>
<script type="text/javascript">
var map = new BMap.Map('container', {
    mapStyle: {
        styleJson:[{
            "featureType": "all",
            "elementType": "geometry",
            "stylers": {
                "hue": "#007fff",
                "saturation": 89
            }
        }, {
            "featureType": "water",
            "elementType": "all",
            "stylers": {
                "color": "#ffffff"
            }
        }]
    }
});
// 创建地图实例
var point = new BMap.Point(116.404, 39.915);
// 创建点坐标
map.centerAndZoom(point, 11);
// 初始化地图， 设置中心点坐标和地图级别
</script>
```
