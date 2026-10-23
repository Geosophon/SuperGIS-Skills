# iClient-JavaScript/examples/maplibregl/websymbol_gallery.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/maplibregl/websymbol_gallery.html`

## 页面

```html
<!--********************************************************************
* Copyright© 2000 - 2026 SuperMap Software Co.Ltd. All rights reserved.
*********************************************************************-->
<!doctype html>
<html>

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="initial-scale=1,user-scalable=no,width=device-width">
    <title data-i18n="resources.title_websymbol_gallery"></title>
    <link href="../maplibregl/websymbol-gallery/css/websymbol-gallery.css" rel="stylesheet">
</head>

<body>
    <div id="root"></div>
    <script type="text/javascript" src="../js/include-web.js"></script>
    <script src="../maplibregl/websymbol-gallery/js/websymbol-gallery.js"></script>
</body>

</html>
```
