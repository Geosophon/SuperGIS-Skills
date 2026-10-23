# 为多个marker添加事件

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbs.qq.com/javascript_gl/sample/sample-marker-event.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>为多个marker添加事件</title>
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

    #info {
        position: absolute;
        left: 30px;
        top: 30px;
        background: #FFF;
        width: 350px;
        height: 120px;
        padding: 10px;
        border-radius: 3px;
    }

    p,
    h4 {
        margin: 0;
        padding: 0;
        margin-bottom: 10px;
    }
    h4{
        margin-top: 30px;
    }
    #add {
        position: absolute;
        left:10px;
        top: 10px;
        z-index: 9999;
    }
    #remove{
        position: absolute;
        left: 120px;
        top: 10px;
        z-index: 9999;
    }
</style>

<body>
    <div id="container"></div>
    <div id="info">
        <input type="button" id="add" value="绑定点击事件" onclick="addClick()">
        <input type="button" id="remove" value="解绑点击事件" onclick="removeClick()">
        <h4 id="txt"></h4>
        <p id="markerid">markerID:marker1</p>
        <p id="position">当前marker位置：39.984104,116.407503</p>
    </div>

    <script>
        var txt = document.getElementById("txt");
        var markerID = document.getElementById("markerid");

        var position = document.getElementById("position");

        var center = new TMap.LatLng(39.984104, 116.307503);//设置中心点坐标
        //初始化地图
        var map = new TMap.Map("container", {
            center: center
        });

        //初始化marker
        var marker = new TMap.MultiMarker({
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
                "id": "marker1",
                "styleId": 'marker',
                "position": new TMap.LatLng(39.954104, 116.357503),
                "properties": {
                    "title": "marker1"
                }
            }, {
                "id": "marker2",
                "styleId": 'marker',
                "position": new TMap.LatLng(39.994104, 116.287503),
                "properties": {
                    "title": "marker2"
                }
            }, {
                "id": "marker3",
                "styleId": 'marker',
                "position": new TMap.LatLng(39.984104, 116.307503),
                "properties": {
                    "title": "marker3"
                }
            }

            ]
        });

        //监听回调函数（非匿名函数）
        var eventClick = function (evt) {
            markerID.innerHTML = "markerID:" + evt.geometry.id;
            position.innerHTML = "当前marker位置：" + evt.geometry.position.toString();
        }
        function addClick() {
            txt.innerHTML = "绑定点击事件";
            //监听marker点击事件
            marker.on("click", eventClick)
        }

        function removeClick() {
            txt.innerHTML = "解绑点击事件";
            //移除绑定事件
            marker.off("click", eventClick);
        }



    </script>
</body>

</html>
```

