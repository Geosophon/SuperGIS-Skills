# baidu-map-point-intensity.1.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/mapv/examples/baidu-map-point-intensity.1.html`

## 页面

```html
<!DOCTYPE html>
<html>

<head>
    <meta charset="UTF-8">
    <title></title>

    <style type="text/css">
        html,
        body {
            width: 100%;
            height: 100%;
            margin: 0;
            padding: 0;
            overflow: hidden;
        }
        
        #map {
            width: 100%;
            height: 100%;
        }
    </style>
</head>

<body>

    <div id="map"></div>
    <canvas id="canvas"></canvas>

    <script type="text/javascript" src="//api.map.baidu.com/api?v=2.0&ak=YOUR_TOKEN"></script>
    <script type="text/javascript" src="../build/mapv.js"></script>

    <script type="text/javascript">
        // 百度地图API功能
        var map = new BMap.Map("map", {
            enableMapClick: false
        }); // 创建Map实例
        map.centerAndZoom(new BMap.Point(105.403119, 38.028658), 5); // 初始化地图,设置中心点坐标和地图级别
        map.enableScrollWheelZoom(true); // 开启鼠标滚轮缩放

        map.setMapStyle({
            style: 'bluish'
        });

        var randomCount = 300;

        var data = [];

        var citys = ["北京", "天津", "上海", "重庆", "石家庄", "太原", "呼和浩特", "哈尔滨", "长春", "沈阳", "济南", "南京", "合肥", "杭州", "南昌", "福州", "郑州", "武汉", "长沙", "广州", "南宁", "西安", "银川", "兰州", "西宁", "乌鲁木齐", "成都", "贵阳", "昆明", "拉萨", "海口"];

        // 构造数据
        while (randomCount--) {
            var cityCenter = mapv.utilCityCenter.getCenterByCityName(citys[parseInt(Math.random() * citys.length)]);
            data.push({
                geometry: {
                    type: 'Point',
                    coordinates: [cityCenter.lng - 2 + Math.random() * 4, cityCenter.lat - 2 + Math.random() * 4]
                },
                count: 30 * Math.random()
            });
        }

        var dataSet = new mapv.DataSet(data);

        var options = {
            gradient: {
                0: 'blue',
                0.5: 'yellow',
                1: 'red'
            },
            max: 30,
            draw: 'intensity'
        }

        var mapvLayer = new mapv.baiduMapLayer(map, dataSet, options);

        mapvLayer.setOptions({
            "shadowColor": "#ff3232",
            "shadowBlur": 30,
            "globalCompositeOperation": "lighter",
            "max": 83,
            "min": 0,
            "dataType": "Point",
            "draw": "intensity"
        })

        setTimeout(() => {
            mapvLayer.setOptions({
                "shadowColor": "#ff3232",
                "shadowBlur": 30,
                "globalCompositeOperation": "lighter",
                "max": '83',
                "min": '11',
                "dataType": "Point",
                "draw": "intensity"
            })
        }, 5000)
    </script>

</body>

</html>
```
