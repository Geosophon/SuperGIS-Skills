# iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/chunk-ELMDNODZ.js

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/chunk-ELMDNODZ.js`

## 脚本

```js
import{a as h}from"./chunk-IDGOIUUA.js";import{b as E}from"./chunk-WXE762GI.js";import{b as s}from"./chunk-75MOGHXL.js";import{a as d}from"./chunk-UBHQMGET.js";import{a as u}from"./chunk-WF3LGQNR.js";import{a}from"./chunk-2BIOPZGW.js";function p(e){this._ellipsoid=d(e,h.WGS84),this._semimajorAxis=this._ellipsoid.maximumRadius,this._oneOverSemimajorAxis=1/this._semimajorAxis}Object.defineProperties(p.prototype,{ellipsoid:{get:function(){return this._ellipsoid}}});p.prototype.project=function(e,i){var o=this._semimajorAxis,t=e.longitude*o,n=e.latitude*o,m=e.height;return a(i)?(i.x=t,i.y=n,i.z=m,i):new s(t,n,m)};p.prototype.unproject=function(e,i){if(!a(e))throw new u("cartesian is required");var o=this._oneOverSemimajorAxis,t=e.x*o,n=e.y*o,m=e.z;return a(i)?(i.longitude=t,i.latitude=n,i.height=m,i):new E(t,n,m)};var j=p;var r={MORPHING:0,COLUMBUS_VIEW:1,SCENE2D:2,SCENE3D:3},f=[];f[r.MORPHING]="MORPHING";f[r.COLUMBUS_VIEW]="COLUMBUS_VIEW";f[r.SCENE2D]="SCENE2D";f[r.SCENE3D]="SCENE3D";r.toJSON=function(e){return f[e]};r.fromJSON=function(e){return r[e]};r.getMorphTime=function(e){return e===r.SCENE3D?1:e===r.MORPHING?void 0:0};var _=Object.freeze(r);export{j as a,_ as b};
```
