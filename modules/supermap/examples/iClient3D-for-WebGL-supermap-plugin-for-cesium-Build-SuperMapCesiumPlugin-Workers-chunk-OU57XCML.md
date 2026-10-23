# iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/chunk-OU57XCML.js

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/chunk-OU57XCML.js`

## 脚本

```js
var E={NONE:0,GEODESIC:1,RHUMB_LINE:2},N=[];N[E.NONE]="NONE";N[E.GEODESIC]="GEODESIC";N[E.RHUMB_LINE]="RHUMB_LINE";var n={NONE:E.NONE,GEODESIC:E.GEODESIC,RHUMB_LINE:E.RHUMB_LINE};E.toJSON=function(O){return N[O]};E.fromJSON=function(O){return n[O]};var o=E;export{o as a};
```
