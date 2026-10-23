# 不透明度

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/visualization/high-density-data/opacity/`

## 片段 1

```javascript
layer.renderer = new SimpleRenderer({
        symbol: new SimpleFillSymbol({
            color: "rgba(0,76,115,0.04)",
            outline: null
        })
    });
```


## 片段 2

```javascript
layer.renderer = new SimpleRenderer({
        symbol: new SimpleFillSymbol({
            color: "rgba(0,76,115,0.04)",
            outline: null
        })
    });
```


## 片段 3

```javascript
const renderer = new SimpleRenderer({
        symbol: new SimpleFillSymbol({
            color: "rgba(168, 0, 0, 0.17)",
            outline: null
        })
    });
    burnsLayer.renderer = renderer;
    prescribedLayer.renderer = renderer;
```


## 片段 4

```javascript
const tornadoes = new FeatureLayer({
        title: "Tornado warnings",
        url: "https://services.arcgis.com/V6ZHFr6zdgNZuVG0/arcgis/rest/services/Tornado_warnings_2002_to_2011_for_interactive_demo/FeatureServer",
        popupEnabled: false,
        blendMode: "average",
        renderer: new SimpleRenderer({
            symbol: new SimpleFillSymbol({
                color: "rgba(255, 128, 26,0.03)",
                outline: null
            })
        })
    });
```

