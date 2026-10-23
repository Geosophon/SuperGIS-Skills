# 从 ArcGIS Maps SDK for JavaScript 迁移

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/migrating-from-arcgis-maps-to-geoscene-maps/`

## 片段 1

```javascript
<!-- 加载资源 --> 
    <!-- <link rel="stylesheet" href="https://js.arcgis.com/4.32/esri/themes/light/main.css" > -->
    <!-- <link rel="stylesheet" href="https://js.geoscene.cn/4.32/geoscene/themes/light/main.css"> -->

    <!-- <script src="https://js.arcgis.com/4.32/"></script>  -->
    <!-- <script src="https://js.geoscene.cn/4.32/"></script>  -->

    <!-- 引入模块使用 -->
    <script>
        require(["esri/Map", "esri/views/MapView"], function (Map, MapView) { }); 
        require(["geoscene/Map", "geoscene/views/MapView"], function (Map, MapView) { });
    </script>
```


## 片段 2

```javascript
// 安装
    npm install @esri/core 
    npm install @geoscene/core
    // 使用
    import Map from "@esri/core/Map"; 
    import Map from "@geoscene/core/Map";
```

