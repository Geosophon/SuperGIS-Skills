# iClient3D-for-WebGL/supermap-plugin-for-cesium/examples/webgl/config.js

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient3D-for-WebGL/supermap-plugin-for-cesium/examples/webgl/config.js`

## 脚本

```js
/**
  * WebGL sample configuration file: contains sample category, name, thumbnail, file path
  */


var exampleConfig = {
    "example-pulgin": {
        name: "使用范例",
        name_en: "Example",
        content: {
            "Demo": {
                name: "示例",
                name_en: "Demo",
                content: [
                    {
                        name: "ESM",
                        name_en: "ESM",
                        thumbnail: "GeometryNew.jpg",
                        fileName: "ESM"
                    },
                    {
                        name: "IIFE",
                        name_en: "IIFE",
                        thumbnail: "GeometryNew.jpg",
                        fileName: "IIFE"
                    }
                ]
            }
        }
    }
};

window.webglExampleConfig = exampleConfig;
```
