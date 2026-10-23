# iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/transferTypedArrayTest.js

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/transferTypedArrayTest.js`

## 脚本

```js
typeof self>"u"&&(self={});self.onmessage=function(a){"use strict";var e=a.data.array,s=self.webkitPostMessage||self.postMessage;try{s({array:e},[e.buffer])}catch{s({})}};
```
