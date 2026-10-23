# APIExample-mapmarkerclick

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://lbs.tianditu.gov.cn/api/js4.0/APIExample/mapmarkerclick.html`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="content-type" content="text/html; charset=utf-8"/>
    <meta name="keywords" content="天地图"/>
    <title>天地图－地图API－范例－标注点击事件</title>
    <script type="text/javascript" src="http://api.tianditu.gov.cn/api?v=4.0&tk=您的密钥"></script>
    <style type="text/css">body,html{width:100%;height:100%;margin:0;font-family:"Microsoft YaHei"}#mapDiv{width:100%;height:400px}input,b,p{margin-left:5px;font-size:14px}</style>
    <script>
        var map, zoom = 12, marker
        function onLoad() {
            //初始化地图对象
            map = new T.Map("mapDiv");
            //设置显示地图的中心点和级别
            map.centerAndZoom(new T.LngLat(116.40969, 39.89945), zoom);
            //创建标注对象
            marker = new T.Marker(new T.LngLat(116.4117, 39.9068));
            //向地图上添加标注
            map.addOverLay(marker);
        }

        function addMarkerClick() {
            //移除标注的点击事件，防止多次注册
            removeMarkerClick();
            //注册标注的点击事件
            marker.addEventListener("click", MarkerClick);
        }

        function removeMarkerClick() {
            //移除标注的点击事件
            marker.removeEventListener("click", MarkerClick);
        }

        function MarkerClick(e) {
            alert(e.lnglat.getLng() + "," + e.lnglat.getLat());

        }
    </script>
</head>
<body onLoad="onLoad()">
<div id="mapDiv"></div>
<p>本示例演示如何给标注注册点击事件。</p>
<div >
    <p>标注点击事件：</p>
    <input type="button" value="注册" onClick="addMarkerClick();"/>
    <input type="button" value="移除" onClick="removeMarkerClick();"/>
</div>
</body>
</html>
```

