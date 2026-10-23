# Transposed multidimensional ImageryTileLayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/layers-hosted-imagerytilelayer/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Transposed multidimensional ImageryTileLayer | Sample | ArcGIS Maps SDK for JavaScript</title>


    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.5.1"></script>
    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <style>
      html,
      body {
        height: 100%;
        margin: 0;
      }
      #infoDiv {
        width: 320px;
        line-height: var(--calcite-font-line-height-fixed-base);
      }
    </style>
  </head>
  <body>
    <arcgis-map basemap="dark-gray-vector" center="-85, 40" zoom="3">
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <arcgis-expand slot="top-left" expand-icon="legend" expand-tooltip="Legend">
        <arcgis-legend></arcgis-legend>
      </arcgis-expand>
      <arcgis-expand expanded slot="bottom-left" expand-icon="clock">
        <arcgis-time-slider id="timeSlider" mode="instant"></arcgis-time-slider>
      </arcgis-expand>


      <calcite-panel
        id="infoDiv"
        slot="top-right"
        heading="Wind Rose Chart"
        description="Daily average wind direction and speed between 1/1/2011 - 12/31/2011"
      >
        <calcite-block expanded id="instructionsDiv" heading="Instructions">
          Data displays daily average wind direction and speed as recorded on Jan 1, 2011.<br /><br />
          Use the time slider to animate through time.<br /><br />
          Click on the wind directions data on the map to see the general wind direction (blew-from) and speed (m/s) for
          each day of 2011. <br />Learn more about
          <a
            href="https://www.epa.gov/sites/default/files/2019-01/documents/how_to_read_a_wind_rose.pdf"
            target="_blank"
            rel="noopener"
            >wind rose chart.</a
          >
        </calcite-block>
        <canvas id="windRose-chart" height="300" width="300" hidden></canvas>
      </calcite-panel>
    </arcgis-map>


    <script type="module">
      const ImageryTileLayer = await $arcgis.import("@arcgis/core/layers/ImageryTileLayer.js");


      let windRoseChart;


      // create a new instance of an imagery tile layer and apply
      // VectorFieldRenderer to show the speed and direction of wind
      const layer = new ImageryTileLayer({
        url: "https://tiledimageservices.arcgis.com/V6ZHFr6zdgNZuVG0/arcgis/rest/services/NLDAS2011_daily_wind_magdir/ImageServer",
        title: "2011 wind - 10 meters above surface",
        renderer: {
          type: "vector-field",
          style: "beaufort-m", // Beaufort point symbol (meters)
          flowRepresentation: "flow-to",
          symbolTileSize: 30,
          visualVariables: [
            {
              type: "size",
              field: "Magnitude", // values read from the first band
              maxDataValue: 32,
              maxSize: "60px",
              minDataValue: 0.04,
              minSize: "20px",
            },
            {
              type: "rotation",
              field: "Direction", // values read from the second band
              rotationType: "geographic", // "arithmetic" is the default
            },
          ],
        },
      });


      const viewElement = document.querySelector("arcgis-map");
      const timeSlider = document.querySelector("arcgis-time-slider");
      const instructionsElement = document.getElementById("instructionsDiv");
      const chartCanvas = document.getElementById("windRose-chart");


      await viewElement.viewOnReady();
      viewElement.map.add(layer);


      await viewElement.whenLayerView(layer);


      // get all the time dimension values from the service and create an array of dates
      const windEpochDates = layer.serviceRasterInfo.multidimensionalInfo.variables[0].dimensions[0].values;
      const windDates = windEpochDates.map((date) => new Date(date));


      // time slider component initialization
      // users can visualize daily wind information for all the time dimension available
      timeSlider.fullTimeExtent = {
        start: windDates[0], // Jan 1, 2011,
        end: windDates[windDates.length - 1], // Dec 31, 2011
      };
      // set the stops to match the dates coming from time dimension
      timeSlider.stops = {
        dates: windDates,
      };




      // Get wind direction and speed info for all the time dimension values available from this
      // transposed multidimensional service - identify will return 365 values for the each day of 2011
      viewElement.addEventListener("arcgisViewClick", async (event) => {
        const mapPoint = event.detail.mapPoint;
        await getWindSamples(mapPoint);
      });


      async function getWindSamples(currentLocation) {
        if (!currentLocation || !layer.serviceRasterInfo.hasMultidimensionalTranspose) {
          return;
        }


        // set the transposedVariableName for the identify method. Identify method will return
        // values for all the slices since multidimensionalDefinition is not defined
        const results = await layer.identify(currentLocation, {
          transposedVariableName: "wind_magdir",
        });
        if (!results.dataSeries) {
          return;
        }


        // first number is the magdirValue array is the wind magnitude
        // second number is the magdirValue array is the direction the wind blew from.
        const pixelValues = results.dataSeries.map(({ magdirValue }) => [magdirValue[0], magdirValue[1]]);
        const data = getFrequencies(pixelValues);


        chartCanvas.hidden = false;
        drawChart(data);
        instructionsElement.hidden = true;
      }




      // The layer is displaying the wind data in beaufort meters.
      // Create wind rose chart based on the layer legend
      // https://en.wikipedia.org/wiki/Beaufort_scale
      // https://www.weather.gov/mfl/beaufort
      const daysInYear = 365;
      const forces = [0.2, 1.8, 3.3, 5.4, 8.5, 11, 14.1, 17.2, 20.8, 24.4, 28.6, 32.7];
      const forcesLabels = forces.map((force, index) => `${index === 0 ? 0 : forces[index - 1]}-${force}`);
      const backgroundColor = [
        "rgb(69,117,181)", //0.2
        "rgb(101,137,184)", //1.8
        "rgb(132,158,186)", //3.3
        "rgb(162,180,189)", //5.4
        "rgb(192,204,190)", //8.5
        "rgb(222,227,191)", //11
        "rgb(255,255,191)", //14.1
        "rgb(255,220,161)", //17.2
        "rgb(245,152,105)", //20.8
        "rgb(237,117,81)", //24.4
        "rgb(237,117,81)", //28.6
        "rgb(232,21,21)", //32.7
      ];
      const directionLabels = [
        "N",
        "NNE",
        "NE",
        "ENE",
        "E",
        "ESE",
        "SE",
        "SSE",
        "S",
        "SSW",
        "SW",
        "WSW",
        "W",
        "WNW",
        "NW",
        "NNW",
      ];


      const formatPercent = (value) => `${Math.round((value * 100) / daysInYear)}%`;


      // this function calculates the percentage of different wind speeds (12 beaufort scales) flew
      // from 16 different directions.
      function getFrequencies(data) {
        const segments = 16;
        const segmentAngle = 360 / segments;
        const windSpeedFrequency = Array.from({ length: segments }, () => new Float32Array(forces.length));


        // get the beaufort scale meters per second
        const getBeaufortScale = (windSpeed) => {
          const scale = forces.findIndex((force) => force >= windSpeed);
          return scale === -1 ? forces.length : scale;
        };


        // loop through wind data and set the beaufort wind scale
        for (const [windSpeed, direction] of data) {
          // check the given direction and identify which sector it belongs to the chart
          const directionSegment = Math.min(Math.round((direction + segmentAngle / 2) / segmentAngle), segments - 1);
          const windScale = getBeaufortScale(windSpeed);
          if (windScale > 0 &#x26;&#x26; windScale < forces.length) {
            windSpeedFrequency[directionSegment][windScale]++;
          }
        }


        // prep the wind rose chart data for the polarArea chart
        return Array.from({ length: forces.length }, (_, index) =>
          windSpeedFrequency.map((frequency) => frequency[index]),
        );
      }


      function drawChart(data) {
        const dataset = data.map((item, i) => ({
          data: item,
          backgroundColor: backgroundColor[i],
          label: forcesLabels[i],
        }));


        if (!windRoseChart) {
          const ctx = chartCanvas.getContext("2d");
          windRoseChart = new Chart(ctx, {
            type: "polarArea",
            data: {
              labels: directionLabels,
              datasets: dataset,
            },
            options: {
              layout: {
                padding: 5,
              },
              plugins: {
                legend: {
                  display: false,
                },
                tooltip: {
                  callbacks: {
                    label: (tooltipItem) => {
                      let label = tooltipItem.dataset.label || "";
                      if (label) {
                        label += ": ";
                      }
                      label += formatPercent(tooltipItem.raw);
                      return label;
                    },
                  },
                },
              },
              scales: {
                r: {
                  angleLines: {
                    display: true,
                  },
                  beginAtZero: true,
                  pointLabels: {
                    display: true,
                  },
                  ticks: {
                    callback: formatPercent,
                  },
                },
              },
            },
          });
        } else {
          windRoseChart.data.datasets = dataset;
          windRoseChart.update();
        }
      }
    </script>
  </body>
</html>
```

