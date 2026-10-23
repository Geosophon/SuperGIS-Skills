# iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/createEllipsoidOutlineGeometry.js

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/createEllipsoidOutlineGeometry.js`

## 脚本

```js
import{a as o}from"./chunk-2BIOPZGW.js";import{sa as i}from"./chunk-SYHB4TMN.js";import"./chunk-SFC4FDPW.js";var t=i;function u(r,e){return o(r.buffer,e)&&(r=t.unpack(r,e)),t.createGeometry(r)}var a=u;export{a as default};
```
