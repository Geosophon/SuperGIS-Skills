# subway2_1

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/subway2_1.htm`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8" />
<meta name="viewport" content="initial-scale=1.0, minimum-scale=1.0, maximum-scale=1.0, user-scalable=no" />
<title>地铁图InfoWindow</title>
<script type="text/javascript" src="//api.map.baidu.com/api?type=subway&v=1.0&ak=YOUR_TOKEN"></script>
<style type="text/css">
    #container{
        height:100%;
    }

    #bd-subwayTitle{
        text-align: center;
        line-height: 50px;
    }
</style>
</head>
<body>
<div id="container"></div>
<script type="text/javascript">
    /**
     * 从所有城市列表中获取北京信息
     * 结果格式
     * {
     *     keyword: 'beijing',
     *     name: '北京',
     *     citycode: '131'
     * }
     */
     /* globals BMapSub */
    var subwayCityName = '北京';
    var list = BMapSub.SubwayCitiesList;
    var subwaycity = null;
    for (var i = 0; i < list.length; i++) {
        if (list[i].name === subwayCityName) {
            subwaycity = list[i];
            break;
        }
    }
    // 获取北京地铁数据-初始化地铁图
    var subway = new BMapSub.Subway('container', subwaycity.citycode);
    var zoomControl  = new BMapSub.ZoomControl({
        anchor: BMAPSUB_ANCHOR_BOTTOM_RIGHT,
        offset: new BMapSub.Size(10,100)
    });
    subway.addControl(zoomControl);
    var infowindow = new BMapSub.InfoWindow(
        '<div id="bd-subwayInfo">'
        + '<div id="bd-subwayTitle">'
        + '西直门'
        + '</div>'
        + '</div>'
    );
    subway.openInfoWindow(infowindow, '西直门');
    subway.setCenter('西直门');
    subway.setZoom(1);
</script>
</body>
</html>
```
