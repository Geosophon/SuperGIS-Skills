# CSVLayer - Project points on the fly

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/layers-csv-projection/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>CSVLayer - Project points on the fly | Sample | ArcGIS Maps SDK for JavaScript</title>


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <style>
      html,
      body {
        height: 100%;
        margin: 0;
        background-color: black;
      }
    </style>
  </head>


  <body>
    <arcgis-map>
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <arcgis-expand slot="top-left" mode="floating">
        <arcgis-legend></arcgis-legend>
      </arcgis-expand>
    </arcgis-map>


    <script type="module">
      const [Map, CSVLayer, Collection] = await $arcgis.import([
        "@arcgis/core/Map.js",
        "@arcgis/core/layers/CSVLayer.js",
        "@arcgis/core/core/Collection.js",
      ]);


      const url = "%prefix%/assets/sample-code/layers-csv-projection/hurricanes.csv";


      const csvLayer = new CSVLayer({
        title: "Hurricanes",
        url: url,
        copyright: "NOAA",
        popupTemplate: {
          title: "{Name}",
          content: [
            {
              type: "text",
              text: "Category {Category} storm with that occurred at {ISO_time}.",
            },
            {
              type: "fields",
              fieldInfos: [
                {
                  fieldName: "wmo_pres",
                  label: "Pressure",
                },
                {
                  fieldName: "wmo_wind",
                  label: "Wind Speed (mph)",
                },
              ],
            },
          ],
          fieldInfos: [
            {
              fieldName: "ISO_time",
              format: {
                dateFormat: "short-date-short-time",
              },
            },
          ],
        },
        renderer: {
          type: "unique-value",
          field: "Category",
          uniqueValueInfos: createUniqueValueInfos(),
        },
      });


      const viewElement = document.querySelector("arcgis-map");
      viewElement.map = new Map({
        basemap: {
          portalItem: {
            id: "3113eacc129942b4abde490a51aeb33f",
          },
        },
        layers: [csvLayer],
      });


      await viewElement.viewOnReady();


      // set the default highlight options. This will be used by the popup
      viewElement.highlights = new Collection([
        {
          name: "default",
          color: "#ff642e",
          haloOpacity: 1,
          fillOpacity: 0.25,
        },
      ]);


      viewElement.popup = {
        dockEnabled: true,
        dockOptions: {
          breakpoint: false,
        },
      };


      function createUniqueValueInfos() {
        const fireflyImages = ["cat1.avif", "cat2.avif", "cat3.avif", "cat4.avif", "cat5.avif"];
        const baseUrl = "%prefix%/assets/sample-code/layers-csv-projection/";


        return fireflyImages.map((url, i) => {
          return {
            value: i + 1, // Category number
            symbol: {
              type: "picture-marker",
              url: baseUrl + url,
            },
          };
        });
      }
    </script>
  </body>
</html>
```

