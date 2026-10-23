# 设置 TypeScript 环境

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/typescript-setup/`

## 片段 1

```javascript
root-folder/
    index.html
    package.json
    tsconfig.json
src/
    main.ts
```


## 片段 2

```html
<!DOCTYPE html>
    <html>
        <head>
            <meta charset="UTF-8" />
            <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
            <title>GeoScene JS API 4.32 TypeScript Demo</title>
            <style>
                html,
                body,
                #viewDiv {
                padding: 0;
                margin: 0;
                height: 100%;
                width: 100%;
                }
            </style>
            <link rel="stylesheet" href="https://js.geoscene.cn/4.32/@geoscene/core/assets/geoscene/themes/light/main.css">
        </head>
        <body>
            <div id="viewDiv"></div>
            <script type="module" src="/src/main.ts"></script>
        </body>
    </html>
```


## 片段 3

```javascript
<link rel="stylesheet" href="https://js.geoscene.cn/4.32/@geoscene/core/assets/geoscene/themes/light/main.css">
```


## 片段 4

```javascript
#viewDiv {
        padding: 0;
        margin: 0;
        height: 100%;
        width: 100%;
    }
```


## 片段 5

```javascript
import GeoSceneMap from "@geoscene/core/Map.js";
    import MapView from "@geoscene/core/views/MapView.js";

    const map = new GeoSceneMap({
        basemap: "tianditu-vector"
    });

    const view = new MapView({
        map: map,
        container: "viewDiv",
        center: [-118.244, 34.052],
        zoom: 12
    });

    view.when(() => {
        console.log("Map is loaded");
    })
```


## 片段 6

```javascript
{
        "compilerOptions": {
            "esModuleInterop": true,
            "lib": ["ES2020", "DOM"],
            "module": "ES2020",
            "moduleResolution": "Node",
            "resolveJsonModule": true,
            "sourceMap": true,
            "strict": true,
            "target": "ES2020"
        },
        "include": ["./src"]
    }
```


## 片段 7

```javascript
{
        "compilerOptions": {
            "esModuleInterop": true,
            "experimentalDecorators": true,
            "importHelpers": true,
            "jsx": "react",
            "jsxFactory": "tsx",
            "lib": ["ES2020", "DOM"],
            "module": "ES2020",
            "moduleResolution": "Node",
            "noImplicitAny": true,
            "preserveConstEnums": true,
            "resolveJsonModule": true,
            "sourceMap": true,
            "strict": true,
            "suppressImplicitAnyIndexErrors": true,
            "target": "ES2020"
        },
        "include": ["./src"]
    }
```

