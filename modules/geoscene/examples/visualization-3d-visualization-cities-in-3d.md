# 3D 城市

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/visualization/3d-visualization/cities-in-3d/`

## 片段 1

```javascript
const footprintBuildings = new FeatureLayer({
        url: "https://services2.arcgis.com/cFEFS0EWrhfDeVw9/arcgis/rest/services/san_francisco_footprints_selection/FeatureServer",
        renderer: {
            type: "simple",
            symbol: {
                type: "polygon-3d",
                symbolLayers: [{
                    type: "fill",
                    material: { color: [255, 237, 204] },
                    outline: { color: [133, 108, 62, 0.5] }
                }]
            }
        },
        visible: false
    });

    const extrudedBuildings = new FeatureLayer({
        url:"https://services2.arcgis.com/cFEFS0EWrhfDeVw9/arcgis/rest/services/san_francisco_footprints_selection/FeatureServer",
        renderer: {
            type: "simple",
            symbol: {
                type: "polygon-3d",
                symbolLayers: [{
                    type: "extrude",
                    material: { color: [255, 237, 204] },
                    edges: {
                        type: "solid",
                        color: [133, 108, 62, 0.5],
                        size: 1
                    }
                }]
            },
        visualVariables: [{
            type: "size",
            field: "heightcm",
            valueUnit: "centimeters"
        }]
    })
```


## 片段 2

```javascript
const buildings3DObjects = new SceneLayer({
        url:
        "https://services.arcgis.com/V6ZHFr6zdgNZuVG0/arcgis/rest/services/SF_BLDG_WSL1/SceneServer",
        renderer: {
            type: "simple",
            symbol: {
                type: "mesh-3d",
                symbolLayers: [{
                    type: "fill",
                    material: {
                        color: [255, 237, 204],
                        colorMixMode: "replace"
                    },
                    edges: {
                        type: "solid",
                        color: [133, 108, 62, 0.5],
                        size: 1
                    }
                }]
            }
        }
    });
```


## 片段 3

```javascript
const meshLayer = new IntegratedMeshLayer({
        url: "https://tiles.arcgis.com/tiles/cFEFS0EWrhfDeVw9/arcgis/rest/services/Buildings_Frankfurt_2021/SceneServer/layers/0",
        copyright: "nFrames - Aerowest",
        title: "Integrated Mesh Frankfurt"
    });
```


## 片段 4

```javascript
const transportationLayer = new FeatureLayer({
        url:
        "https://services.arcgis.com/V6ZHFr6zdgNZuVG0/arcgis/rest/services/Philadelphia_LoganSquare_cars/FeatureServer",
        outFields: ["ROTATION", "CATEGORY", "SIZE"],
        renderer: {
            type: "unique-value", // autocasts as new UniqueValueRenderer()
            field: "CATEGORY",
            uniqueValueInfos: transportationSymbols.map(function (type) {
                return {
                    value: type.value,
                    symbol: {
                        type: "web-style", // autocasts as new WebStyleSymbol()
                        name: type.name,
                        styleName: "EsriRealisticTransportationStyle"
                    }
                };
            }),
            visualVariables: [{
                type: "rotation",
                // cars need to have a rotation field so that they are aligned to the street
                field: "ROTATION"
            },
            {
                type: "size",
                field: "SIZE",
                axis: "depth"
            }]
        },
        elevationInfo: {
            mode: "on-the-ground"
        }
    });
```

