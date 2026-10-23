# ImageGroundLayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbs.qq.com/javascript_gl/sample/sample-imageGroundLayer.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <title>ImageGroundLayer</title>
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
    var center = new TMap.LatLng(39.98185552901966, 116.31103277206421);
    //初始化地图
    var map = new TMap.Map("container", {
      zoom: 16, //设置地图缩放级别
      center: center //设置地图中心点坐标
    });

    var imageSW = new TMap.LatLng(39.97897813636327, 116.3060975074768);
    var imageNE = new TMap.LatLng(39.98506162381882, 116.316397190094);
    var imageLatLngBounds = new TMap.LatLngBounds(imageSW, imageNE);
    var imageGroundLayer = new TMap.ImageGroundLayer({
      bounds: imageLatLngBounds,
      src: './img/bg.jpg',
      map: map
    });
  </script>
</body>

</html>
```

