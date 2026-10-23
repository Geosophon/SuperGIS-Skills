# iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/indexedDBWorker.js

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient3D-for-WebGL/supermap-plugin-for-cesium/Build/SuperMapCesiumPlugin/Workers/indexedDBWorker.js`

## 脚本

```js
import{a as v}from"./chunk-N7HW5BJ2.js";import{a as b}from"./chunk-AFEF5WKZ.js";import"./chunk-CDVEXDY7.js";import"./chunk-WF3LGQNR.js";import"./chunk-2BIOPZGW.js";import"./chunk-SYHB4TMN.js";import"./chunk-SFC4FDPW.js";var u={},a=50;function s(n,t){var e=n.blob,l=n.key;if(typeof e<"u"&&typeof l<"u"){var f=n.tablename,i=n.dbname,r=i+f;typeof u[r]>"u"&&(u[r]={cache:[],creatingDB:!1,scheduler:null,creatingTable:!1});var c=a;typeof n.reserveCount<"u"&&(c=n.reserveCount),u[r].cache.length<c&&u[r].cache.push({key:l,value:e})}else for(var d=n.nameArray,o=0;o<d.length;o++){var f=d[o].tablename,i=d[o].dbname,r=i+f;typeof u[r]<"u"&&Object.keys(u[r].cache).length!==0&&g(i,f,u[r])}}function g(n,t,e){e.scheduler===null?e.creatingDB||(e.creatingDB=!0,new v({name:n}).then(function(l){e.creatingDB=!1,e.scheduler=l,l.checkObjectStoreExit(t)?(l.putElementInDB(t,null,null,e.cache),e.cache=[]):e.creatingTable||(e.creatingTable=!0,l.createObjectStore(t).then(function(){e.creatingTable=!1,l.putElementInDB(t,null,null,e.cache),e.cache=[]}).catch(function(f){}))})):e.scheduler.checkObjectStoreExit(t)?(e.scheduler.putElementInDB(t,null,null,e.cache),e.cache=[]):e.creatingTable||(e.creatingTable=!0,e.scheduler.createObjectStore(t).then(function(){e.creatingTable=!1,e.scheduler.putElementInDB(t,null,null,e.cache),e.cache=[]}))}var k=b(s);export{k as default};
```
