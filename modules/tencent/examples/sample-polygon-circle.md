# 简单圆形

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbs.qq.com/javascript_gl/sample/sample-polygon-circle.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <title>简单圆形</title>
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

<body>
  <div id="container"></div>
  <script type="text/javascript">
    var center = new TMap.LatLng(39.984104, 116.307503);
    //初始化地图
    var map = new TMap.Map("container", {
      zoom: 12, //设置地图缩放级别
      center: center //设置地图中心点坐标
    });

    var circle = new TMap.MultiCircle({ 
      map,
      styles: { // 设置圆形样式
        'circle': new TMap.CircleStyle({
          'color': 'rgba(41,91,255,0.16)',
          'showBorder': true,
          'borderColor': 'rgba(41,91,255,1)',
          'borderWidth': 2,
        }),
      },
      geometries: [{
        styleId: 'circle',
        center: center,
        radius: 6500,
      }],
    });
  </script>
</body>

</html>
```

