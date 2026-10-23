# 同时加载2张或多张地图

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbs.qq.com/javascript_gl/sample/sample-map-two.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>同时加载2张或多张地图</title>
</head>
<script charset="utf-8" src="https://map.qq.com/api/gljs?v=1.exp&key=YOUR_TOKEN"></script>
<style type="text/css">
    html,
    body {
        height: 100%;
        margin: 0px;
        padding: 0px;
    }

    #containerOne {
        width: 100%;
        height: 45%;
       
    }
    #containerTwo {
        width: 100%;
        height: 45%;
    }
    p{
        margin: 0;
        margin-bottom: 20px;
        text-align: center;
    }
</style>

<body onload="initMap()">
    <div id="containerOne"></div>
    <p>地图一</p>
    <div id="containerTwo"></div>
    <p>地图二</p>
    <script>
        function initMap() {
            //初始化地图一
            var mapOne = new TMap.Map("containerOne", {
                pitch:45,
                center: new TMap.LatLng(39.984104, 116.307503)
            });
            //初始化地图二
            var mapTwo = new TMap.Map("containerTwo", {
                center: new TMap.LatLng(39.984104, 116.307503)
            });
        }

    </script>
</body>

</html>
```

