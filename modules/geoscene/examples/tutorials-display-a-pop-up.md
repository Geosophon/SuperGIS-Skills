# 显示弹出窗口

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/tutorials/display-a-pop-up/`

## 片段 1

```javascript
require([
    "geoscene/config",
    "geoscene/Map",
    "geoscene/views/MapView",

    "geoscene/layers/FeatureLayer"
],

function(geosceneConfig, Map, MapView, FeatureLayer){
}
```


## 片段 2

```javascript
const view = new MapView({
        container: "viewDiv",
        map: map,
        center: [-118.80543,34.02700], //Longitude, latitude
        zoom: 13
    });

    // Define a pop-up for Trailheads
    const popupTrailheads = {
        "title": "Trailhead",
        "content": "<b>Trail:</b> {TRL_NAME}<br><b>City:</b> {CITY_JUR}<br><b>Cross Street:</b> {X_STREET}<br><b>Parking:</b> {PARKING}<br><b>Elevation:</b> {ELEV_FT} ft"
    }
```


## 片段 3

```javascript
// Define a pop-up for Trailheads
    const popupTrailheads = {
        "title": "Trailhead",
        "content": "<b>Trail:</b> {TRL_NAME}<br><b>City:</b> {CITY_JUR}<br><b>Cross Street:</b> {X_STREET}<br><b>Parking:</b> {PARKING}<br><b>Elevation:</b> {ELEV_FT} ft"
    }

    const trailheads = new FeatureLayer({
        url: "https://services3.arcgis.com/GVgbJbqm8hXASVYi/arcgis/rest/services/Trailheads_Styled/FeatureServer/0",
        outFields: ["TRL_NAME","CITY_JUR","X_STREET","PARKING","ELEV_FT"],
        popupTemplate: popupTrailheads
    });

    map.add(trailheads);
```


## 片段 4

```javascript
map.add(trailheads);

    // Define a popup for Trails
    const popupTrails = {
        title: "Trail Information",
        content: [{
            type: "media",
            mediaInfos: [{
                type: "column-chart",
                caption: "",
                value: {
                    fields: [ "ELEV_MIN","ELEV_MAX" ],
                    normalizeField: null,
                    tooltipField: "Min and max elevation values"
                }
            }]
        }]
    }
```


## 片段 5

```javascript
// Define a popup for Trails
    const popupTrails = {
        title: "Trail Information",
        content: [{
            type: "media",
            mediaInfos: [{
            type: "column-chart",
            caption: "",
            value: {
                fields: [ "ELEV_MIN","ELEV_MAX" ],
                normalizeField: null,
                tooltipField: "Min and max elevation values"
                }
            }]
        }]
    }

    const trails = new FeatureLayer({
        url: "https://services3.arcgis.com/GVgbJbqm8hXASVYi/arcgis/rest/services/Trails_Styled/FeatureServer/0",
        outFields: ["TRL_NAME","ELEV_GAIN"],
        popupTemplate: popupTrails
    });

    map.add(trails,0);
```


## 片段 6

```javascript
map.add(trails,0);

    // Define popup for Parks and Open Spaces
    const popupOpenspaces = {
        "title": "{PARK_NAME}",
        "content": [{
            "type": "fields",
            "fieldInfos": [
                {
                    "fieldName": "AGNCY_NAME",
                    "label": "Agency",
                    "isEditable": true,
                    "tooltip": "",
                    "visible": true,
                    "format": null,
                    "stringFieldOption": "text-box"
                },
                {
                    "fieldName": "TYPE",
                    "label": "Type",
                    "isEditable": true,
                    "tooltip": "",
                    "visible": true,
                    "format": null,
                    "stringFieldOption": "text-box"
                },
                {
                    "fieldName": "ACCESS_TYP",
                    "label": "Access",
                    "isEditable": true,
                    "tooltip": "",
                    "visible": true,
                    "format": null,
                    "stringFieldOption": "text-box"
                },
                {
                    "fieldName": "GIS_ACRES",
                    "label": "Acres",
                    "isEditable": true,
                    "tooltip": "",
                    "visible": true,
                    "format": {
                        "places": 2,
                        "digitSeparator": true
                    },

                    "stringFieldOption": "text-box"
                }
            ]
        }]
    }
```


## 片段 7

```javascript
"stringFieldOption": "text-box"
                }
            ]
        }]
    }

    const openspaces = new FeatureLayer({
        url: "https://services3.arcgis.com/GVgbJbqm8hXASVYi/arcgis/rest/services/Parks_and_Open_Space_Styled/FeatureServer/0",
        outFields: ["TYPE","PARK_NAME", "AGNCY_NAME","ACCESS_TYP","GIS_ACRES","TRLS_MI","TOTAL_GOOD","TOTAL_FAIR", "TOTAL_POOR"],
        popupTemplate: popupOpenspaces
    });

    map.add(openspaces,0);
```

