# iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/chunk-A2RXWYHR.js

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/chunk-A2RXWYHR.js`

## 脚本

```js
import{a as k}from"./chunk-75MOGHXL.js";import{a as g}from"./chunk-F5H6VJ2U.js";import{a as d}from"./chunk-UBHQMGET.js";import{a as o}from"./chunk-2BIOPZGW.js";var C=k.EPSILON10;function D(r,m,h,e){if(g.defined("equalsEpsilon",m),!!o(r)){e=d(e,C),h=d(h,!1);var c=r.length;if(c<2)return r;var t,n,i;for(t=1;t<c&&(n=r[t-1],i=r[t],!m(n,i,e));++t);if(t===c)return h&&m(r[0],r[r.length-1],e)?r.slice(1):r;for(var f=r.slice(0,t);t<c;++t)i=r[t],m(n,i,e)||(f.push(i),n=i);return h&&f.length>1&&m(f[0],f[f.length-1],e)&&f.shift(),f}}var I=D;export{I as a};
```
