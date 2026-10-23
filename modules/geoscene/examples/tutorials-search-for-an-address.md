# 搜索地址

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/tutorials/search-for-an-address/`

## 片段 1

```javascript
require([
    "geoscene/config",
    "geoscene/Map",
    "geoscene/views/MapView",

    "geoscene/widgets/Search"

], function(geosceneConfig, Map, MapView, Search) {
```


## 片段 2

```javascript
const view = new MapView({
        container: "viewDiv",
        map: map,
        center: [-122.3321,47.6062],
        zoom: 12
    });

    const search = new Search({ //Add Search widget
        view: view
    });
```


## 片段 3

```javascript
const search = new Search({ //Add Search widget
        view: view
    });

    view.ui.add(search, "top-right"); //Add to the map
```

