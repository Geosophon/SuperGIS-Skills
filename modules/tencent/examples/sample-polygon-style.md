# 多边形-边线样式

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbs.qq.com/javascript_gl/sample/sample-polygon-style.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <title>多边形-边线样式</title>
</head>
<script charset="utf-8" src="https://map.qq.com/api/gljs?v=1.exp&key=YOUR_TOKEN"></script>
<style type="text/css">
  html,
  body {
    height: 100%;
    margin: 0px;
    padding: 0px;
  }
  #container {
    width: 100%;
    height: 100%;
  }
</style>

<body onload="initMap()">
  <div id="container"></div>
  <script>
    function initMap() {
      var center = new TMap.LatLng(39.98193773845799, 116.31178379058838);
      //初始化地图
      var map = new TMap.Map("container", {
        zoom: 16, // 设置地图缩放级别
        center: center // 设置地图中心点坐标
      });

      var circle = new TMap.MultiCircle({ 
        map,
        styles: { // 设置圆形样式
          'circle': new TMap.CircleStyle({
            'color': 'rgba(41,91,255,0.16)', // 面填充
            'showBorder': true, // 是否显示边线
            'borderColor': 'rgba(41,91,255,1)', // 边线颜色
            'borderWidth': 2, // 边线宽度
          }),
        },
        geometries: [{
          styleId: 'circle',
          center: center,
          radius: 340,
        }],
      });

      var polygonPath = [
        new TMap.LatLng(39.98476568290943, 116.30566835403442),
        new TMap.LatLng(39.97894525117546, 116.30614042282104),
        new TMap.LatLng(39.978813710266024, 116.31120443344116),
        new TMap.LatLng(39.97886303813672, 116.3168478012085),
        new TMap.LatLng(39.985242475965705, 116.31631135940552),
      ];
      var polygon = new TMap.MultiPolygon({
        map, // 显示多边形图层的底图
        styles: { // 多边形的相关样式
          'polygon': new TMap.PolygonStyle({
            'color': 'rgba(41,91,255,0.16)', // 面填充色
            'showBorder': true, // 是否显示拔起面的边线
            'borderColor': 'rgba(41,91,255,1)', // 边线颜色
            'borderWidth': 3, // 边线宽度
            'borderDashArray': [5, 5] // 虚线数组
          }),
        },
        geometries: [{
          id: 'polygon', // 多边形图形数据的标志信息
          styleId: 'polygon', // 样式id
          paths: polygonPath, // 多边形的位置信息
        }],
      });
    }
  
  </script>
</body>

</html>
```

