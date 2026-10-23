# iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/chunk-Q6JRUXG6.js

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/chunk-Q6JRUXG6.js`

## 脚本

```js
import{a as i}from"./chunk-2BIOPZGW.js";function e(t,r,n,f,u){this._format=t,this._width=r,this._height=n,this._buffer=f,this._datatype=u}Object.defineProperties(e.prototype,{internalFormat:{get:function(){return this._format}},width:{get:function(){return this._width}},height:{get:function(){return this._height}},bufferView:{get:function(){return this._buffer}},pixelDatatype:{get:function(){return this._datatype}}});e.clone=function(t){if(!!i(t))return new e(t._format,t._width,t._height,t._buffer,t._datatype)};e.prototype.clone=function(){return e.clone(this)};var o=e;export{o as a};
```
