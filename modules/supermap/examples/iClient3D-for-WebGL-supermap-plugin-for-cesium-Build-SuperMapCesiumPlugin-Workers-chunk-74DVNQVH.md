# iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/chunk-74DVNQVH.js

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/chunk-74DVNQVH.js`

## 脚本

```js
import{a as t}from"./chunk-UBHQMGET.js";import{a as O}from"./chunk-WF3LGQNR.js";import{a as f}from"./chunk-2BIOPZGW.js";function i(e){e=t(e,t.EMPTY_OBJECT),this.position=t(e.position,!1),this.normal=t(e.normal,!1),this.st=t(e.st,!1),this.bitangent=t(e.bitangent,!1),this.tangent=t(e.tangent,!1),this.color=t(e.color,!1),this.height=t(e.height,!1)}i.POSITION_ONLY=Object.freeze(new i({position:!0}));i.POSITION_AND_NORMAL=Object.freeze(new i({position:!0,normal:!0}));i.POSITION_NORMAL_AND_ST=Object.freeze(new i({position:!0,normal:!0,st:!0}));i.POSITION_AND_ST=Object.freeze(new i({position:!0,st:!0}));i.POSITION_AND_COLOR=Object.freeze(new i({position:!0,color:!0}));i.ALL=Object.freeze(new i({position:!0,normal:!0,st:!0,tangent:!0,bitangent:!0}));i.DEFAULT=i.POSITION_NORMAL_AND_ST;i.packedLength=7;i.pack=function(e,o,n){if(!f(e))throw new O("value is required");if(!f(o))throw new O("array is required");return n=t(n,0),o[n++]=e.position?1:0,o[n++]=e.normal?1:0,o[n++]=e.st?1:0,o[n++]=e.tangent?1:0,o[n++]=e.bitangent?1:0,o[n]=e.color?1:0,o[n]=e.height?1:0,o};i.unpack=function(e,o,n){if(!f(e))throw new O("array is required");return o=t(o,0),f(n)||(n=new i),n.position=e[o++]===1,n.normal=e[o++]===1,n.st=e[o++]===1,n.tangent=e[o++]===1,n.bitangent=e[o++]===1,n.color=e[o]===1,n.height=e[o]===1,n};i.clone=function(e,o){if(!!f(e))return f(o)||(o=new i),o.position=e.position,o.normal=e.normal,o.st=e.st,o.tangent=e.tangent,o.bitangent=e.bitangent,o.color=e.color,o.height=e.height,o};var w=i;export{w as a};
```
