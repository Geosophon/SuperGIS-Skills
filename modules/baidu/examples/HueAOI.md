# HueAOI

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/HueAOI.htm`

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
            <li class="night btn" onclick="updateColor()">更新彩色</li>
            <li class="night btn" onclick="updateGray()">更新灰度</li>
            <li class="night btn" onclick="clearColor()">移除设色</li>

        </ul>
    </div>
</body>

</html>
<script>
    /***
     * 局部设置需要获得技术服务授权使用
     * 增加影响区域
     * map.addFocusMask(region:BMapGL.Polygon);
     * 移除影响区域
     * map.removeFocusMask(region:BMapGL.Polygon);
     * 清除影响区域
     * map.clearFocusMasks();
     * */
    var map = new BMapGL.Map('container');

    var point = new BMapGL.Point(116.43270578593066, 39.931188733629675);
    map.centerAndZoom(point, 6);
    map.enableScrollWheelZoom(true);

    function updateColor() {
        map.updateFocusOptions({
            open: true,
            gray: false, // 是否使用灰度图模式
            involve: 0, // 0 底图面线+图层 1 底图poi 2 覆盖物
            focus: -1, // -1 全部地图使用other着色，此配置不需要技术服务授权；0 局部，此配置不需要技术服务授权
            other: [65,117,250]
        });
    }

    function updateGray() {
        map.updateFocusOptions({
            open: true,
            gray: true, // 是否使用灰度图模式
            involve: 0, // 0 底图面线+图层 1 底图poi 2 覆盖物
            focus: -1, // -1 全部地图使用other着色，此配置不需要技术服务授权；0 局部，此配置不需要技术服务授权
            other: [30, 30, 40]
        });
    }

    function clearColor() {
        map.updateFocusOptions({
            open: false
        });
    }

    updateColor();
</script>
```
