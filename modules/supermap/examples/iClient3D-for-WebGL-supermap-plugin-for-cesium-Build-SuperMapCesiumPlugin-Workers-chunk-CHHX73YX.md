# iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/chunk-CHHX73YX.js

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/chunk-CHHX73YX.js`

## 脚本

```js
import{a as s}from"./chunk-CDVEXDY7.js";var i=!1,b=null,e;function u(){}function l(a){a._deferred||(a._deferred=s()),import("./OSGBToS3M-HE2Z5DLP.js").then(function(r){e=r.default,e.onRuntimeInitialized=function(){i=!0,a._deferred.resolve()},b=e.cwrap("OSGBToS3MB","number",["number","number","number","number"])})}function m(f,r,n){var t=e._malloc(r*20),o=e._malloc(Uint8Array.BYTES_PER_ELEMENT*r);e.HEAPU8.set(f,o/Uint8Array.BYTES_PER_ELEMENT);var c=b(o,r,t,n),d=new Uint8Array(e.HEAPU8.buffer,t,c);f=null;var f=new Uint8Array(d).buffer;return e._free(t),e._free(o),f}u.covert=async function(a,r){i||l(this);var n;switch(a.suffix){case"dae":case"DAE":n=4;break;case"x":case"X":n=2;break;case"osgb":n=0;break;default:n=0;break}return u._deferred.promise.then(()=>m(new Uint8Array(r),r.byteLength,n))};var v=u;export{v as a};
```
