# 1_6_2_vectortileeditor

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_6_2_vectortileeditor.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script src="../js/demo_setting.js"></script>
</head>
<body onload="onload()">

<script type="text/javascript">

    // 本示例为应用示例，暂不支持源码编辑
    function onload() {
        window.location.href = "http://YOUR_KQGIS_HOST:18701/kqwebmap/services/vectortile/vector_tile_index.html";
    }

</script>
</body>
</html>
```

