# iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/chunk-AFEF5WKZ.js

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/chunk-AFEF5WKZ.js`

## 脚本

```js
import{oa as t}from"./chunk-SYHB4TMN.js";var a=t;function c(n){async function f({data:s}){let o=[],r={id:s.id,result:void 0,error:void 0};self.SUPERMAP3D_BASE_URL=s.baseUrl;try{let e=await n(s.parameters,o);r.result=e}catch(e){e instanceof Error?r.error={name:e.name,message:e.message,stack:e.stack}:r.error=e}s.canTransferArrayBuffer||(o.length=0);try{postMessage(r,o)}catch(e){r.result=void 0,r.error=`postMessage failed with error: ${a(e)}
  with responseMessage: ${JSON.stringify(r)}`,postMessage(r)}}function i(s){postMessage({id:s.data?.id,error:`postMessage failed with error: ${JSON.stringify(s)}`})}return self.onmessage=f,self.onmessageerror=i,self}var u=c;export{u as a};
```
