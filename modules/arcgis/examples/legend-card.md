# Legend component card style

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/legend-card/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />


    <title>Legend component card style | Sample | ArcGIS Maps SDK for JavaScript</title>


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <style>
      html,
      body {
        margin: 0;
      }


      arcgis-map {
        display: block;
        height: 100vh;
      }
    </style>
  </head>


  <body>
    <arcgis-map item-id="10f5128431d44f9180d9936834100ac5">
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <arcgis-legend legend-style="card" slot="bottom-left"></arcgis-legend>
    </arcgis-map>
  </body>
</html>
```

