# iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/createPolylineVolumeOutlineGeometry.js

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/createPolylineVolumeOutlineGeometry.js`

## 脚本

```js
import{a as d}from"./chunk-IDGOIUUA.js";import"./chunk-G7FNLZXL.js";import"./chunk-WXE762GI.js";import"./chunk-75MOGHXL.js";import"./chunk-F5H6VJ2U.js";import"./chunk-UBHQMGET.js";import"./chunk-WF3LGQNR.js";import{a as t}from"./chunk-2BIOPZGW.js";import{Ia as e}from"./chunk-SYHB4TMN.js";import"./chunk-SFC4FDPW.js";var o=e;function f(r,i){return t(i)&&(r=o.unpack(r,i)),r._ellipsoid=d.clone(r._ellipsoid),o.createGeometry(r)}var n=f;export{n as default};
```
