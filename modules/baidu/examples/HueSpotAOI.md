# HueSpotAOI

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/HueSpotAOI.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="zh-CN">

<head>
    <meta charset="utf-8">
    <title>AOI着色</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no">
    <style>
        body,
        html {
            overflow: hidden;
            height: 100%;
            margin: 0;
            padding: 0;
        }

        #container {
            height: 800px;
        }

        ul li {
            list-style: none;
        }

        .btn-wrap {
            width: auto;
            z-index: 999;
            position: fixed;
            bottom: 3.5rem;
            margin-left: 2rem;
            padding: 1rem 1rem;
            border-radius: .25rem;
            background-color: #fff;
            box-shadow: 0 2px 6px 0 rgba(27, 142, 236, 0.5);
        }

        .btn {
            padding: 6px;
            float: left;
            background-color: #fff;
            color: rgba(27, 142, 236, 1);
            font-size: 14px;
            border: 1px solid rgba(27, 142, 236, 1);
            border-radius: 5px;
            margin: 0 5px;
            text-align: center;
            line-height: 30px;
        }

        .btn:hover {
            background-color: rgba(27, 142, 236, 0.8);
            color: #fff;
        }
    </style>
    <script src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
    <meta http-equiv="X-UA-Compatible" content="IE=Edge">
</head>

<body>
    <div>
        <div id="container"></div>
        <ul class="btn-wrap" style="z-index: 99;">
            <li class="night btn" onclick="addMask1()">增加山东</li>
            <li class="night btn" onclick="addMask2()">增加江苏</li>
            <li class="night btn" onclick="removeMask1()">移除山东</li>
            <li class="night btn" onclick="removeMask()">移除全部</li>
        </ul>
    </div>
</body>

</html>
<script>
    var map = new BMapGL.Map('container', {
        focusOptions: {
            open: true,
            // gray: false, // 是否使用灰度图模式
            involve: 0, // 0 底图面线+图层 1 底图poi 2 覆盖物
            focus: 0, // -1 全部地图使用other着色，此配置不需要技术服务授权。 0 代表不使用着色，[r,g,b] 代表使用着色
            other: [37,51,109,1], // gray: false 则启用这个彩色
            // other: [30, 30, 40] // gray: true 则启用这个灰色
        }
    });

    var point = new BMapGL.Point(116.43270578593066, 39.931188733629675);
    map.centerAndZoom(point, 6);
    map.enableScrollWheelZoom(true);

    var mapmask1 = [];
    function addMask1() {
        if(mapmask1.length){
            return;
        }
        var bdary = new BMapGL.Boundary();
        bdary.get('山东省', function (rs) {
            // 绘制行政区
            for (var i = 0; i < rs.boundaries.length; i++) {
                var path = [];
                var xyArr = rs.boundaries[i].split(';');
                var ptArr = [];
                for (var j = 0; j < xyArr.length; j++) {
                    var tmp = xyArr[j].split(',');
                    var pt = new BMapGL.Point(tmp[0], tmp[1]);
                    ptArr.push(pt);
                }
                var mapmask = new BMapGL.Polygon(ptArr, {

                });
                mapmask1.push(mapmask);
                map.addFocusMask(mapmask);
            }
        });
    }
    var mapmask2 = [];
    function addMask2() {
        if(mapmask1.length){
            return;
        }
        var bdary = new BMapGL.Boundary();
        bdary.get('江苏省', function (rs) {
            // 绘制行政区
            for (var i = 0; i < rs.boundaries.length; i++) {
                var path = [];
                var xyArr = rs.boundaries[i].split(';');
                var ptArr = [];
                for (var j = 0; j < xyArr.length; j++) {
                    var tmp = xyArr[j].split(',');
                    var pt = new BMapGL.Point(tmp[0], tmp[1]);
                    ptArr.push(pt);
                }
                var mapmask = new BMapGL.Polygon(ptArr, {

                });
                mapmask2.push(mapmask)
                map.addFocusMask(mapmask);
            }
        });
    }
    function removeMask1() {
        mapmask1.forEach(function (item) {
            map.removeFocusMask(item);
        });
        mapmask1.length=0;
    }
    function removeMask() {
        map.clearFocusMasks();
        mapmask1.length=0;
        mapmask2.length=0;
    }
    addMask1();
    addMask2();
</script>
```
