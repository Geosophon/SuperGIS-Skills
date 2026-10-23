# Secure webmap with OAuth 2.0

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/identity-oauth-component/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Secure webmap with OAuth 2.0 | Sample | ArcGIS Maps SDK for JavaScript</title>


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <!-- Configure the IdentityManager before ArcGIS Map Components load -->
    <script type="module">
      const [config, identityManager, OAuthInfo] = await $arcgis.import([
        "@arcgis/core/config.js",
        "@arcgis/core/identity/IdentityManager.js",
        "@arcgis/core/identity/OAuthInfo.js",
      ]);


      // Configure the portal URL and OAuth settings
      // Replace with your actual Portal URL
      //config.portalUrl = "YOUR_PORTAL_URL";


      const oAuthInfo = new OAuthInfo({
        // Replace with your actual App ID
        appId: "APP_ID",
        // Set the portalUrl if using a portal other than ArcGIS Online.
        //portalUrl: config.portalUrl
      });
      identityManager.registerOAuthInfos([oAuthInfo]);


    </script>


    <style>
      html,
      body {
        height: 100%;
        margin: 0;
      }
    </style>
  </head>


  <body>
    <!-- Note: popup-component-enabled enables the Popup component (beta). See https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-map/#popupComponentEnabled for details. -->
    <arcgis-map item-id="SECURE_WEBMAP_ID" popup-component-enabled>
      <arcgis-search slot="top-right"></arcgis-search>
      <arcgis-legend slot="bottom-left"></arcgis-legend>
    </arcgis-map>
  </body>
</html>
```

