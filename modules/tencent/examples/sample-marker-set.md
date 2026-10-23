# 添加与移除marker

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbs.qq.com/javascript_gl/sample/sample-marker-set.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>添加与移除marker</title>
</head>
<script charset="utf-8"
    src="https://map.qq.com/api/gljs?v=1.exp&key=YOUR_TOKEN"></script>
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

    #removeMarker{
        position: absolute;
        left: 150px;
        top: 30px;
        z-index: 9999;
    }
    #createMarker{
        position: absolute;
        left: 30px;
        top: 30px;
        z-index: 9999;
    }
</style>

<body>
    <div id="container"></div>
    <input type="button" id="createMarker" onclick="createMarker()" value="createMarker">
    <input type="button" id="removeMarker" onclick="removeMarker()" value="removeMarker">
    <script>
        var marker = null;
        var center = new TMap.LatLng(39.984104, 116.307503);//设置中心点坐标
        //初始化地图
        var map = new TMap.Map("container", {
            center: center
        });

        //创建marker事件
        function createMarker() {
            if (!marker) {
                marker = new TMap.MultiMarker({
                    id: 'marker-layer',
                    map: map,
                    styles: {
                        "marker": new TMap.MarkerStyle({
                            "width": 25,
                            "height": 35,
                            "anchor": { x: 16, y: 32 },
                            "src": 'img/markerDefault.png'
                        })
                    },
                    geometries: [{
                        "id": 'demo',
                        "styleId": 'marker',
                        "position": new TMap.LatLng(39.984104, 116.307503),
                        "properties": {
                            "title": "marker"
                        }
                    }]
                });
            }
        }
        //移除marker事件
        function removeMarker() {
            if (marker) {
                marker.setMap(null);
                marker = null;
            }
        }
    </script>
</body>

</html>
```

