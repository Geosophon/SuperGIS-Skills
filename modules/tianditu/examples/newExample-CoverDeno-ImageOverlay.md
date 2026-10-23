# newExample-CoverDeno-ImageOverlay

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://lbs.tianditu.gov.cn/api/js4.0/newExample/CoverDeno/ImageOverlay.html`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="content-type" content="text/html; charset=utf-8"/>
    <meta name="keywords" content="天地图"/>
    <title>天地图－地图API－范例－图片覆盖物类</title>
    <style type="text/css">
        body, html {
            width: 100%;
            height: 100%;
            margin: 0;
            font-family: "微软雅黑";
        }

        #mapDiv {
            height: 400px;
            width: 100%;
        }

        input, p {
            margin-top: 10px;
            margin-left: 5px;
            font-size: 14px;
        }
    </style>
    <script src=" http://api.tianditu.gov.cn/api?v=4.0&tk=您的密钥" type="text/javascript"></script>
    <script type="text/javascript" src="http://lbs.tianditu.gov.cn/api/js4.0/opensource/openlibrary/ImageOverlay.js"></script>
    <script>
        var map;
        var zoom = 15;
        var img;
        function onLoad() {
            map = new T.Map('mapDiv');
            map.centerAndZoom(new T.LngLat(116.390750, 39.916980), zoom);
            var bd = new T.LngLatBounds(
                new T.LngLat(116.385360, 39.911380),
                new T.LngLat(116.395940, 39.921400));
            img = new T.ImageOverlay("http://lbs.tianditu.gov.cn/images/openlibrary/gugong.jpg", bd, {
                opacity: 1,
                alt: "故宫博物院"
            });
            map.addOverLay(img);
        }

    </script>
</head>
<body onLoad="onLoad()">
<div id="mapDiv"></div>
<p>本例演示添加一个图片的覆盖物</p>
</body>
</html>
```

