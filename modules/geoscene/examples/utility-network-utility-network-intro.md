# 公共设施网络简介

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/utility-network/utility-network-intro/`

## 片段 1

```javascript
require([
 "geoscene/WebMap",
 "geoscene/views/MapView",
 "geoscene/config"
], (WebMap, MapView, geosceneConfig) => {
 // set the hostname to the portal instance
 geosceneConfig.portalUrl = "https://myHostName.domain.com/geoscene";

 // initialize the WebMap with the webmap id
 const webMap = new WebMap({
 portalItem: {
 id: "MyWebmapId"
 }
 });

 const view = new MapView({
 map: webMap
 });
});
```


## 片段 2

```javascript
webMap.when(async () => {
 // check if webMap contains utility networks
 if (webMap.utilityNetworks.length > 0) {
 // assign the utility network at index 0
 utilityNetwork = webMap.utilityNetworks.getItemAt(0);

 // trigger the loading of the UtilityNetwork instance
 await utilityNetwork.load();
 }
 });
```

