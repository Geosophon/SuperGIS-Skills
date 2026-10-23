# 地图加载完成

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbs.qq.com/javascript_gl/sample/sample-map-tilesloaded.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>地图加载完成</title>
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

    #tip {
        position: absolute;
        left: 20px;
        top: 20px;
        background: #FFF;
        color: #666;
        width: 200px;
        height: 30px;
        line-height: 30px;
        border-radius: 3px;
        padding-left: 5px;
    }
</style>

<body onload="initMap()">
    <div id="container"></div>
    <div id="tip">地图正在加载中......</div>
    <script>
        function initMap() {
            //初始化地图
            var map = new TMap.Map("container", {
                center: new TMap.LatLng(39.984104, 116.307503)
            });
            //监听地图瓦片加载完成事件
            map.on("tilesloaded", function () {
                document.getElementById("tip").innerHTML = "地图瓦片已加载完成"
            })
        }
    </script>
</body>

</html>
```

