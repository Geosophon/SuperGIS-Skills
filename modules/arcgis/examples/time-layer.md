# Time-based layer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/time-layer/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Time-based layer | Sample | ArcGIS Maps SDK for JavaScript</title>


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <style>
      html,
      body {
        height: 100%;
        margin: 0;
      }


      #clock {
        width: 220px;
        height: 220px;
      }
    </style>
  </head>


  <body>
    <arcgis-map center="-118, 34" zoom="10">
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <arcgis-expand slot="bottom-left">
        <arcgis-legend></arcgis-legend>
      </arcgis-expand>
      <div id="clock" slot="bottom-right"></div>
    </arcgis-map>


    <script type="module">
      import Clock from "%prefix%/assets/sample-code/time-layer/clock.js";


      const [Map, MapImageLayer, config] = await $arcgis.import([
        "@arcgis/core/Map.js",
        "@arcgis/core/layers/MapImageLayer.js",
        "@arcgis/core/config.js",
      ]);


      const viewElement = document.querySelector("arcgis-map");


      // An authorization string used to access the traffic service
      config.apiKey = "YOUR_ACCESS_TOKEN";




      const trafficLayer = new MapImageLayer({
        url: "https://traffic.arcgis.com/arcgis/rest/services/World/Traffic/MapServer",
        dpi: 48,
        imageFormat: "png32",
        refreshInterval: 3, // refresh the layer every 3 minutes
        useViewTime: false,
      });




      const map = new Map({
        basemap: "streets-navigation-vector",
        layers: [trafficLayer],
      });


      viewElement.map = map;
      await viewElement.viewOnReady();




      const clock = new Clock({
        el: "clock", // container div
        skin: "%prefix%/assets/sample-code/time-layer/clock.svg",
        time: Date.now(), // number of milliseconds elapsed since January 1, 1970, 00:00:00 UTC
      });






      function setDate(time) {
        // show the latest traffic data if the user
        // clicks on `live` button on the clock
        if (clock.mode === "live") {
          trafficLayer.timeExtent = null;
        } else {
          // otherwise shows the traffic data where
          // the clock handles move to
          trafficLayer.timeExtent = {
            start: time,
            end: time,
          };
        }
      }




      clock.on("time-change", setDate);
      setDate(Date.now());
    </script>
  </body>
</html>
```

