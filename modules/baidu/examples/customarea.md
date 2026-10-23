# customarea

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/customarea.htm`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no" />
    <style type="text/css">
    body, html {
        width: 100%;
        height: 100%;
        margin: 0;
    }
    #allmap {
        height: 100%;
        width: 100%;
    }
    ul li {
        list-style: none;
    }
    .btn-wrap {
        z-index: 999;
        position: fixed;
        bottom: 3.5rem;
        margin-left: 3rem;
        padding: 1rem 1rem;
        border-radius: .25rem;
        background-color: #fff;
        box-shadow: 0 2px 6px 0 rgba(27, 142, 236, 0.5);
    }
    .btn {
        width: 75px;
        height: 30px;
        float: left;
        background-color: #fff;
        color: rgba(27, 142, 236, 1);
        font-size: 14px;
        border:1px solid rgba(27, 142, 236, 1);
        border-radius: 5px;
        margin: 0 5px;
        text-align: center;
        line-height: 30px;
    }
    .btn:hover {
        background-color: rgba(27, 142, 236, 0.8);
        color: #fff;
    }
    .mapcontain {
        width: 100%;
        height: 100%;
    }
</style>
    <script type="text/javascript" src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
    <title>楼块图层颜色修改</title>
</head>
<body>
    <div class="mapcontain"><div id="allmap"></div></div>
</body>
</html>
    <script type="text/javascript">
    var map = new BMapGL.Map('allmap');
    //室内图
    var point = new BMapGL.Point(116.32994934795045,39.9710837024957);
    // 楼块
    point = BMapGL.Projection.convertMC2LL(new BMapGL.Point(13038593,4365595));
    // 景区
    var point2 = new BMapGL.Point(116.422522,39.88921);
    map.centerAndZoom(point2, 18);
    map.enableScrollWheelZoom(true);
    var scaleCtrl = new BMapGL.ScaleControl();  // 添加比例尺控件
    map.addControl(scaleCtrl);
    var zoomCtrl = new BMapGL.ZoomControl({anchor: BMAP_ANCHOR_BOTTOM_RIGHT, offset:new BMapGL.Size(50, 50)});  // 添加缩放控件
    map.addControl(zoomCtrl);
    var polygon = new BMapGL.Polygon(
        [
            new BMapGL.Point(116.41176076414855,39.886812379442524),
            new BMapGL.Point(116.40700731771459,39.8869240261386),
            new BMapGL.Point(116.40729716200933,39.89422532211935),
            new BMapGL.Point(116.42239804976607,39.89460487876161),
            new BMapGL.Point(116.4259051657326,39.892841038763954),
            new BMapGL.Point(116.42741235606533,39.889804447535845),
            new BMapGL.Point(116.42462985083569,39.880805517030566),
            new BMapGL.Point(116.41196365515488,39.8805598719623),
        ]
    )
    map.setMapStyleV2({styleJson: [
        {
            "featureType": "TRAFFICLIGHT",
            "elementType": "labels.icon",
            "stylers": {
                "visibility": "off"
            }
        },
        {
            "featureType": "poilabel",
            "elementType": "labels.text.fill",
            "stylers": {
                "color": "#000000ff"
            }
        },
        {
            "featureType": "building",
            "elementType": "geometry.topfill",
            "stylers": {
                "color": "#f8e71cff"
            }
        }, {
            "featureType": "building",
            "elementType": "geometry.sidefill",
            "stylers": {
                "color": "#f8e71cff"
            }
        }
    ]})
    map.setCustomArea({   // 配置个性化区域，需要开启个性化地图功能
        area: polygon.getPath(),
        style: {
            styleJson: [
                {
                    "featureType": "poilabel",
                    "elementType": "labels.text.fill",
                    "stylers": {
                        "color": "#4a90e2ff"
                    }
                },
                {
                    "featureType": "building",
                    "elementType": "geometry.topfill",
                    "stylers": {
                        "color": "#7ed321ff"
                    }
                }, {
                    "featureType": "building",
                    "elementType": "geometry.sidefill",
                    "stylers": {
                        "color": "#417505ff"
                    }
                }
            ]
        }
})
</script>
```
