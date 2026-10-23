# 编程模式

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/programming-patterns/`

## 片段 1

```javascript
require([
        "geoscene/Color",
        "geoscene/symbols/SimpleLineSymbol",
        "geoscene/symbols/SimpleMarkerSymbol",
        "geoscene/renderers/SimpleRenderer",
        "geoscene/layers/FeatureLayer",
    ], (
    Color, SimpleLineSymbol, SimpleMarkerSymbol, SimpleRenderer, FeatureLayer
    ) => {
        const layer = new FeatureLayer({
            url: "FeatureServerUrl/0",
            renderer: new SimpleRenderer({
                symbol: new SimpleMarkerSymbol({
                    style: "diamond",
                    color: new Color([255, 128, 45]),
                    outline: new SimpleLineSymbol({
                        style: "dash-dot",
                        color: new Color([0, 0, 0])
                    })
                })
            })
        });
    });
```


## 片段 2

```javascript
require([ "geoscene/layers/FeatureLayer" ], (FeatureLayer) => {

        const layer = new FeatureLayer({
            url: "FeatureServerUrl/0",
            renderer: { // autocasts as new SimpleRenderer()
                symbol: { // autocasts as new SimpleMarkerSymbol()
                    type: "simple-marker",
                    style: "diamond",
                    color: [ 255, 128, 45 ], // autocasts as new Color()
                    outline: { // autocasts as new SimpleLineSymbol()
                        style: "dash-dot",
                        color: [ 0, 0, 0 ] // autocasts as new Color()
                    }
                }
            }
        });
    });
```


## 片段 3

```javascript
const diamondSymbol = {
        type: "simple-marker",
        outline: {
            type: "simple-line", // Not needed, as type `simple-line` is implied
            style: "dash-dot",
            color: [ 255, 128, 45 ]
        }
    };
```


## 片段 4

```javascript
const polygonSymbol = {
        type: "simple-fill", // autocasts as new SimpleFillSymbol()
        color: "#F2BC94",
        outline: {
            // autocasts as new SimpleLineSymbol()
            color: "#722620",
            width: 3
        }
    };

    const sketchViewModel = new SketchViewModel({
        view: view,
        layer: graphicsLayer,
        polygonSymbol: polygonSymbol,
    });
```

