# APIExample-addmapcustomercontrol

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://lbs.tianditu.gov.cn/api/js4.0/APIExample/addmapcustomercontrol.html`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="content-type" content="text/html; charset=utf-8"/>
    <meta name="keywords" content="天地图"/>
    <title>天地图－地图API－范例－添加自定义地图控件</title>
    <script type="text/javascript" src="http://api.tianditu.gov.cn/api?v=4.0&tk=您的密钥"></script>
    <style type="text/css">body,html{width:100%;height:100%;margin:0;font-family:"Microsoft YaHei"}#mapDiv{width:100%;height:400px}input,b,p{margin-left:5px;font-size:14px}</style>
    <script>
        var map;
        var zoom = 12;
        var newControl;
        function onLoad() {
            //初始化地图对象
            map = new T.Map("mapDiv");
            //设置显示地图的中心点和级别
            map.centerAndZoom(new T.LngLat(116.40969, 39.89945), zoom);
            //允许鼠标滚轮缩放地图
            map.enableScrollWheelZoom();
            newControl = new T.Control({position: T_ANCHOR_TOP_LEFT});
            newControl.onAdd = function (map) {
                var container = document.createElement("div");
                var zicsstext = "font-size:12px;border:solid 2px blue;background:#fff;padding:2px;line-height:15px;cursor:pointer;";
                var zocsstext = "font-size:12px;border:solid 2px blue;background:#fff;padding:2px;line-height:15px;cursor:pointer;";
                this.zoomInButton = createButton("放大", "放大", 'a', container, zicsstext);
                this.zoomOutButton = createButton("缩小", "缩小", 'b', container, zocsstext);
                this.zoomInButton.onclick = zoomIn;
                this.zoomOutButton.onclick = zoomOut;
                return container;
            };

            newControl.onRemove = function (map) {
                //移除控件时要释放
                delete  this.zoomInButton;
                delete  this.zoomOutButton;
            }

            map.addControl(newControl);
        }

        function zoomIn() {
            map.zoomIn();
        }

        function zoomOut() {
            map.zoomOut();
        }

        function createButton(html, title, className, container, csstext) {
            var link = document.createElement("a");
            if (container) {
                container.appendChild(link);
            }
            link.innerHTML = html;
            link.title = title;
            link.style.cssText = csstext;
            return link;
        }
    </script>
</head>
<body onLoad="onLoad()">
<div id="mapDiv"></div>
<p>本示例演示如何向地图上添加自定义地图控件。</p>

</body>
</html>
```

