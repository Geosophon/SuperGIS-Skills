# 查找地点

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/tutorials/find-places/`

## 片段 1

```javascript
require([
    "geoscene/config",
    "geoscene/Map",
    "geoscene/views/MapView",
    "geoscene/rest/locator",
    "geoscene/Graphic",
    "geoscene/core/reactiveUtils"
], (geosceneConfig, Map, MapView, locator, Graphic, reactiveUtils) => {
```


## 片段 2

```javascript
const view = new MapView({
        container: "viewDiv",
        map: map,
        center: [18.9553, 69.6492], //Longitude, latitude
        zoom: 13
    });

    const places = ["Choose a place type...", "Parks and Outdoors", "Coffee shop", "Gas station", "Food", "Hotel"];
```


## 片段 3

```javascript
const places = ["Choose a place type...", "Parks and Outdoors", "Coffee shop", "Gas station", "Food", "Hotel"];

    const select = document.createElement("select");
    select.setAttribute("class", "geoscene-widget geoscene-select");
    select.setAttribute("style", "width: 175px; font-family: 'Avenir Next W00'; font-size: 1em");
```


## 片段 4

```javascript
const select = document.createElement("select");
    select.setAttribute("class", "geoscene-widget geoscene-select");
    select.setAttribute("style", "width: 175px; font-family: 'Avenir Next W00'; font-size: 1em");

    places.forEach((p) => {
        const option = document.createElement("option");
        option.value = p;
        option.innerHTML = p;
        select.appendChild(option);
    });
```


## 片段 5

```javascript
places.forEach((p) => {
        const option = document.createElement("option");
        option.value = p;
        option.innerHTML = p;
        select.appendChild(option);
    });

    view.ui.add(select, "top-right");
```


## 片段 6

```javascript
view.ui.add(select, "top-right");

    const locatorUrl = "https://www.geosceneonline.cn/server/rest/services/Utilities/GeocodingTools/GPServer";
```


## 片段 7

```javascript
const locatorUrl = "https://www.geosceneonline.cn/server/rest/services/Utilities/GeocodingTools/GPServer";

    // Find places and add them to the map
    function findPlaces(category, pt) {
        locator.addressToLocations(locatorUrl, {
            location: pt,
            categories: [category],
            maxLocations: 25,
            outFields: ["Place_addr", "PlaceName"]
        })
    }
```


## 片段 8

```javascript
// Find places and add them to the map
    function findPlaces(category, pt) {
        locator.addressToLocations(locatorUrl, {
            location: pt,
            categories: [category],
            maxLocations: 25,
            outFields: ["Place_addr", "PlaceName"]
        })

        .then((results) => {
            view.closePopup();
            view.graphics.removeAll();
        });
    }
```


## 片段 9

```javascript
.then((results) => {
            view.closePopup();
            view.graphics.removeAll();

            results.forEach((result) => {
                view.graphics.add(
                new Graphic({
                    attributes: result.attributes, // Data attributes returned
                    geometry: result.location, // Point returned
                    symbol: {
                        type: "simple-marker",
                        color: "#000000",
                        size: "12px",
                        outline: {
                            color: "#ffffff",
                            width: "2px"
                        }
                    },

                    popupTemplate: {
                        title: "{PlaceName}", // Data attribute names
                        content: "{Place_addr}"
                    }
                })
            );
        });
    });
```


## 片段 10

```javascript
popupTemplate: {
                        title: "{PlaceName}", // Data attribute names
                        content: "{Place_addr}"
                    }
                })
            );
        });

    });

}

// Search for places in center of map
reactiveUtils.when(
    () => view.stationary,
    () => {
        findPlaces(select.value, view.center);
    }
);
```


## 片段 11

```javascript
// Search for places in center of map
reactiveUtils.when(
    () => view.stationary,
    () => {
        findPlaces(select.value, view.center);
    }
);

// Listen for category changes and find places
select.addEventListener("change", (event) => {
    findPlaces(event.target.value, view.center);
});
```

