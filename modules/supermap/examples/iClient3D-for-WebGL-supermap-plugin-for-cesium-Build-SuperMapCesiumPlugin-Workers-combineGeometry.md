# iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/combineGeometry.js

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/combineGeometry.js`

## 脚本

```js
import{a as e}from"./chunk-XDUJQW5X.js";import{a as r}from"./chunk-AFEF5WKZ.js";import"./chunk-UCVNMERS.js";import"./chunk-757OGNJN.js";import"./chunk-GTHLJ3GO.js";import"./chunk-ILXEZ4IY.js";import"./chunk-RTZLNC2G.js";import"./chunk-D4SNAFE7.js";import"./chunk-RPF4ZRI2.js";import"./chunk-NNDDS7XZ.js";import"./chunk-X6DLP7UA.js";import"./chunk-24DJ425M.js";import"./chunk-DXTUOZB4.js";import"./chunk-ELMDNODZ.js";import"./chunk-Q3QOYCWC.js";import"./chunk-OFMC7JCE.js";import"./chunk-U45SE2ZQ.js";import"./chunk-JJDEGZTV.js";import"./chunk-CDVEXDY7.js";import"./chunk-DSPCNTPE.js";import"./chunk-O376P7MM.js";import"./chunk-MTQY5SSD.js";import"./chunk-SS76B6XZ.js";import"./chunk-PJPIPAX7.js";import"./chunk-BFHTAPFZ.js";import"./chunk-PWQVZQFH.js";import"./chunk-IDGOIUUA.js";import"./chunk-G7FNLZXL.js";import"./chunk-WXE762GI.js";import"./chunk-75MOGHXL.js";import"./chunk-F5H6VJ2U.js";import"./chunk-UBHQMGET.js";import"./chunk-WF3LGQNR.js";import"./chunk-2BIOPZGW.js";import"./chunk-SYHB4TMN.js";import"./chunk-SFC4FDPW.js";function a(o,t){var m=e.unpackCombineGeometryParameters(o),i=e.combineGeometry(m);return e.packCombineGeometryResults(i,t)}var c=r(a);export{c as default};
```
