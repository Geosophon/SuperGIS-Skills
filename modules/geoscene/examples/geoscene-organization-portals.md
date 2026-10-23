# GeoScene 门户

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/geoscene-organization-portals/`

## 片段 1

```javascript
var portal = new Portal(); // 默认门户 www.geoscene.cn
    portal.authMode = "anonymous"; // 设置匿名访问 (不需要登录)
    portal.load().then(() => {
    // 其他操作
});
```


## 片段 2

```javascript
// Register the IdentityManager with an instance of a registered OAuthInfo object
    var info = new OAuthInfo({
        // Swap this ID out with a registered application's client ID
        appId: "<insert appID here>",
        popup: false // Optionally, you can choose to have the sign-in window display in a separate popup window
    });

    geosceneId.registerOAuthInfos([info]);

    var portal = new Portal(); // Optionally, specify the url instead of the default www.geoscene.cn
    portal.authMode = "immediate"; // Setting authMode to immediate signs the user in once loaded

    // Load portal
    portal.load().then(() => {
        // Do something once loaded
    });
```


## 片段 3

```javascript
// 设置门户地址为entperise地址
    geosceneConfig.portalUrl = "https://myHostName.geoscene.cn/geoscene";
    // 创建portal实例
    var portal = new Portal();
```


## 片段 4

```javascript
var maplayer = new MapImageLayer();
    maplayer.url = "url";
```


## 片段 5

```javascript
// Only includes the first sublayer from the map service
    var maplayer = new MapImageLayer({
        url: ,
        sublayers: [{
            id: 0 // This accesses the first layer in the service
        }]
    });
```


## 片段 6

```javascript
var featurelayer = new FeatureLayer({
        url: "/0"
    });
```

