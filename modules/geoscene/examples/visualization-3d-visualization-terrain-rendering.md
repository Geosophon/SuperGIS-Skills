# 地形渲染

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/visualization/3d-visualization/terrain-rendering/`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1, maximum-scale=1, user-scalable=no" />
    <title>GeoScene</title>
    <style>
        html, body, #viewDiv { padding: 0; margin: 0; height: 100%; width: 100%; }
    </style>
    <link rel="stylesheet" href="https://js.geoscene.cn/4.32/geoscene/themes/light/main.css">
    <script src="https://js.geoscene.cn/4.32/"></script>
</head>
<body>
    <div id="viewDiv"></div>
    <script>
require(["geoscene/Map", "geoscene/views/MapView"], function(Map, MapView) {
const map = new Map({
        ground: "world-elevation",
        basemap: "tianditu-image"
    });

    const view = new SceneView({
        container: "viewDiv",
        map: map,
        qualityProfile: "high",
        camera: {
            position: [
              116.80714018,
              39.96144206,
              1574.65501
            ],
            heading: 0.51,
            tilt: 78.99
        }
    });
});
    </script>
</body>
</html>
```


## 片段 1

```javascript
const map = new Map({
        ground: {
            layers: [ new ElevationLayer({
                url: "https://links.geoscene.cn/geoscene/rest/services/elevation3d/WorldElevation3D/Terrain3D/ImageServer"
            })]
        },
        basemap: basemap
    });
```


## 片段 2

```javascript
const trails = new FeatureLayer({
        url: "https://services3.arcgis.com/GVgbJbqm8hXASVYi/arcgis/rest/services/Trails/FeatureServer/0",
        elevationInfo: {
            mode: "relative-to-ground",
            offset: 3
        },
        renderer: {
            type: "simple",
            symbol: {
                type: "line-3d",
                symbolLayers: [{
                    type: "line",
                    material: { color: "#FF5500" },
                    size: "2px"
                }]
            }
        }
    });
```


## 片段 3

```javascript
const map = new Map({
        ground: "world-elevation",
        basemap: "tianditu-image"
    });

    const view = new SceneView({
        container: "viewDiv",
        map: map,
        qualityProfile: "high",
        camera: {
            position: [
              116.80714018,
              39.96144206,
              1574.65501
            ],
            heading: 0.51,
            tilt: 78.99
        }
    });
```


## 片段 4

```javascript
const ExaggeratedElevationLayer = BaseElevationLayer.createSubclass({

        properties: {
            exaggeration: null
        },

        // The load() method is called when the layer is added to the map
        // prior to it being rendered in the view.
        load: function () {
            this._elevation = new ElevationLayer({
                url: "https://links.geoscene.cn/geoscene/rest/services/elevation3d/WorldElevation3D/Terrain3D/ImageServer"
            });

            // wait for the elevation layer to load before resolving load()
            this.addResolvingPromise(this._elevation.load());
        },

        // Fetches the tile(s) visible in the view
        fetchTile: function (level, row, col, options) {
            // calls fetchTile() on the elevationlayer for the tiles
            // visible in the view
            return this._elevation.fetchTile(level, row, col, options).then(
                function (data) {
                    var exaggeration = this.exaggeration;
                    // `data` is an object that contains the
                    // the width and the height of the tile in pixels,
                    // and the values of each pixel
                    for (var i = 0; i < data.values.length; i++) {
                        // Multiply the given pixel value
                        // by the exaggeration value
                        data.values[i] = data.values[i] \* exaggeration;
                    }
                    return data;
                }.bind(this)
            );
        }
    });

    const elevationLayer = new ExaggeratedElevationLayer({ exaggeration: 70 });
    const map = new Map({
        basemap: basemap,
        ground: {
            layers: [elevationLayer]
        }
    });
```

