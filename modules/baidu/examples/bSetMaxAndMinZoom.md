# bSetMaxAndMinZoom

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/bSetMaxAndMinZoom.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="utf-8">
    <title>设置地图最大最小级别</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no">
    <meta http-equiv="X-UA-Compatible" content="IE=Edge">
    <style>
    body,
    html,
    #container {
        overflow: hidden;
        width: 100%;
        height: 100%;
        margin: 0;
        font-family: "微软雅黑";
    }
    .info {
        z-index: 999;
        width: auto;
        min-width: 22rem;
        padding: .75rem 1.25rem;
        margin-left: 1.25rem;
        position: fixed;
        top: 1rem;
        background-color: #fff;
        border-radius: .25rem;
        line-height: 24px;
        font-size: 14px;
        color: #666;
        box-shadow: 0 2px 6px 0 rgba(27, 142, 236, 0.5);
    }
    </style>
    <script src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
</head>
<body>
    <div class = "info">
        设置地图允许的最小/最大级别的两种方式：</br>
        (1) 创建地图实例时，通过opts方式设置地图允许的最大最小级别</br>
        (2) 通过地图的方法设置地图允许的最大最小级别
    </div>
    <div id="container"></div>
</body>
</html>
<script>
// 1. 创建地图实例时，通过opts方式设置地图允许的最大最小级别
var map = new BMapGL.Map('container', {
    minZoom: 5,
    maxZoom: 20
});
map.centerAndZoom(new BMapGL.Point(116.514, 39.915), 14);
map.enableScrollWheelZoom(true);
// 2. 通过方法方式设置地图允许的最大最小级别
// map.setMinZoom(4);
// map.setMaxZoom(20);
</script>
```
