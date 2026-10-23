# SetMapElementSkyColors

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/SetMapElementSkyColors.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <script type="text/javascript" src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
    <title>自定义天空颜色</title>
    <style>
        html,body,#container {
            width: 100%;
            height: 100%;
            overflow: hidden;
            margin: 0;
            padding: 0
        }
    </style>
</head>
<body>
    <div id="container"></div>
    <script>
        var map = new BMapGL.Map('container', {
            restrictCenter: false
        }); 
        map.centerAndZoom(new BMapGL.Point(116.404, 39.915), 12);
        map.enableScrollWheelZoom();
        map.setHeading(64.5);
        map.setTilt(73);
        map.setDisplayOptions({
            skyColors: ['rgba(186, 0, 255, 0)','rgba(186, 0, 255, 0.2)']
        })
    </script>
</body>
</html>
```
