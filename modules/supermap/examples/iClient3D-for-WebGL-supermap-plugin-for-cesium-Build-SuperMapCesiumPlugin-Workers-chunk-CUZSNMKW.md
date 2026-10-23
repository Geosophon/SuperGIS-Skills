# iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/chunk-CUZSNMKW.js

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/chunk-CUZSNMKW.js`

## 脚本

```js
import{a as f}from"./chunk-F5H6VJ2U.js";import{a}from"./chunk-UBHQMGET.js";import{a as u}from"./chunk-2BIOPZGW.js";import{U as p}from"./chunk-SYHB4TMN.js";function h(e,l,i,r){if(f.defined("array",e),f.defined("value",l),u(i)&&f.typeOf.number("start",i),u(r)&&f.typeOf.number("end",r),typeof e.fill=="function")return e.fill(l,i,r);for(var t=e.length>>>0,m=a(i,0),n=m<0?Math.max(t+m,0):Math.min(m,t),o=a(r,t),d=o<0?Math.max(t+o,0):Math.min(o,t);n<d;)e[n]=l,n++;return e}var b=h;var g=p;export{b as a,g as b};
```
