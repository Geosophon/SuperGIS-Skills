# iClient3D-for-WebGL/supermap-plugin-for-cesium/examples/webgl/js/load-supermap3d_forPlugin.js

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient3D-for-WebGL/supermap-plugin-for-cesium/examples/webgl/js/load-supermap3d_forPlugin.js`

## 脚本

```js
window.SUPERMAP3D_BASE_URL = "../../../../Build/SuperMapCesiumPluginUnminified/";

import("../../../Build/Cesium-1.133/CesiumUnminified/index.js").then((cesiumModule)=>{
    window.Cesium = cesiumModule;
    return import("../../../../Build/SuperMapCesiumPluginUnminified/index.js");
}).then((superMapModule) => {
    window.SuperMapCesiumPlugin = superMapModule;
    if (!window.startupCalled && typeof window.onload === 'function') {
        window.onload( window.Cesium, SuperMapCesiumPlugin);
    }
});
```
