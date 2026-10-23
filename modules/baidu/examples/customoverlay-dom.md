# customoverlay-dom

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/customoverlay-dom.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no" />
    <title>自定义覆盖物-DOM</title>
    <style>
    body,
    html {
        overflow: hidden;
        height: 100%;
        margin: 0;
        padding: 0;
    }
    #map_container {
        width: 100%;
        height: 100%;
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
        border: 1px solid rgba(27, 142, 236, 1);
        border-radius: 5px;
        margin: 0 5px;
        text-align: center;
        line-height: 30px;
    }
    .btn:hover {
        background-color: rgba(27, 142, 236, 0.8);
        color: #fff;
        cursor: pointer;
    }
    </style>
    <script src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
    <meta http-equiv="X-UA-Compatible" content="IE=Edge">
</head>

<body style="margin:0">
    <div id="map_container"></div>
    <ul class="btn-wrap" style="z-index: 99;">
        <li class="btn" onclick="setPoint()">更新位置</li>
    </ul>
</body>
</html>
<script>
var map = new BMapGL.Map('map_container');
map.centerAndZoom(new BMapGL.Point(116.40394576628374, 39.928561062637336), 15);
map.enableKeyboard();
map.enableScrollWheelZoom();

// 自定义展示内容
function createDOM() {
    var div = document.createElement('div');
    div.style.zIndex = BMapGL.Overlay.getZIndex(this.point.lat);
    div.style.backgroundColor = '#fff';
    div.style.color = '#333';
    div.style.height = '160px';
    div.style.width = '230px';
    div.style.padding = '2px';
    div.style.lineHeight = '50px';
    div.style.whiteSpace = 'nowrap';
    div.style.MozUserSelect = 'none';
    div.style.fontSize = '12px';
    div.style.borderRadius = '10px';
    div.style.display = 'flex';
    div.style.justifyContent = 'center';
    div.style.alignItems = 'center';
    div.style.flexDirection = 'column';

    var title = document.createElement('div');
    title.style.display = 'block';
    title.style.lineHeight = '16px';
    title.style.fontSize = '16px';
    title.style.fontWeight = '700';
    div.appendChild(title);
    title.appendChild(document.createTextNode(this.properties.title));

    var span = document.createElement('span');
    span.style.wordWrap = 'break-word';
    span.style.lineHeight = '16px';
    span.style.wordWrap = 'break-word';
    span.style.whiteSpace = 'normal';
    span.style.padding = '10px';
    span.style.color = '#666';
    div.appendChild(span);
    span.appendChild(document.createTextNode(this.properties.text));

    let img = document.createElement('img');
    img.style.width = '120px';
    img.src = this.properties.imgSrc;
    div.appendChild(img);

    var arrow = document.createElement('div');
    arrow.style.position = 'absolute';
    arrow.style.top = '164px';
    arrow.style.left = '106px';
    arrow.style.width = '0';
    arrow.style.height = '0';
    arrow.style.borderColor = 'white transparent transparent transparent';
    arrow.style.borderStyle = 'solid';
    arrow.style.borderWidth = '10px';
    arrow.style.overflow = 'hidden';
    div.appendChild(arrow);

    div.onmouseover = function () {
        this.style.backgroundColor = 'skyblue';
        this.style.color = '#fff';
        span.style.color = '#fff';
        arrow.style.top = '164px';
        arrow.style.borderColor = 'skyblue transparent transparent transparent';
    };

    div.onmouseout = function () {
        this.style.backgroundColor = '#fff';
        this.style.color = '#333';
        span.style.color = '#333';
        arrow.style.borderColor = 'white transparent transparent transparent';
    };
    return div;
}
// 创建自定义覆盖物
var customOverlay = new BMapGL.CustomOverlay(createDOM, {
    point: new BMapGL.Point(116.40342230333138, 39.92498414216742),
    opacity: 0.5,
    offsetY: -10,
    properties: {
        title: '故宫博物馆',
        text: '成立于1925年，历经六百年兴衰荣辱，是世界上规模最大、保存最完整的紫禁城木结构宫殿建筑群。',
        imgSrc: 'https://bj.bcebos.com/v1/mapopen-pub-jsapigl/assets/images/gugong.png'
    }
});
map.addOverlay(customOverlay);
customOverlay.addEventListener('click', function (e) {
    var data = e.target.properties.title;
    alert(data);
});
function setPoint() {
    customOverlay.setPoint(new BMapGL.Point(116.4039, 39.9285));
}
</script>
```
