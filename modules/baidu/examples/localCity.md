# localCity

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/localCity.htm`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title>城市定位</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no">
    <meta http-equiv="X-UA-Compatible" content="IE=Edge">
    <style>
    body,
    html,
    #container {
        overflow: hidden;
        width: 100%;
        height: 100%;
        margin: 0;
        font-family: "微软雅黑";
    }
    </style>
    <script src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
</head>
<body>
	<div id="container"></div>
</body>
</html>
<script type="text/javascript">

  // 百度地图API功能
  var map = new BMapGL.Map("container",{
  displayOptions: {
  // poi: false,
  building: false,
				
  }});
  var point = new BMapGL.Point(116.404, 39.915);
  map.centerAndZoom(point, 15);
  map.enableScrollWheelZoom();

  var localcity = new BMapGL.LocalCity();
  localcity.get(e => {
      console.log(e);
  })
</script>
```
