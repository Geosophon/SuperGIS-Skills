# Disable mouse-wheel and single-touch navigation

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/view-disable-zoom/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />


    <title>Disable mouse-wheel and single-touch navigation | Sample | ArcGIS Maps SDK for JavaScript</title>


    <style>
      html,
      body {
        height: 100%;
        margin: 0;
      }


      .panel {
        height: 200px;
        display: flex;
        padding: 10px;
        background-color: #242424;
        color: #f4f4f4;
      }


      #warning {
        background-color: #242424;
        text-align: center;
        transition: opacity 250ms ease-in-out;
        transition-delay: 125ms;
      }


      #warning .message {
        font-size: 14px;
        padding: 15px;
        background-color: #000;
        color: #f4f4f4;
      }
    </style>


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>
  </head>


  <body>
    <div class="panel">
      <div>
        <h4>Egmont National Park, New Zealand</h4>
        <p>
          The primary feature of the park is Mount Taranaki, a dormant volcano. The park's nearly circular boundary
          protects forested areas on the mountain's slopes.<br />
          <i>Scroll down to see a map and learn more about this place.</i>
        </p>
      </div>
    </div>
    <arcgis-map center="174.062376, -39.355675" zoom="11">
      <arcgis-zoom slot="top-left"></arcgis-zoom>
    </arcgis-map>
    <div id="warning"></div>
    <div class="panel">
      <div>
        <h4>Mount Taranaki</h4>
        <p>
          For many centuries the mountain was called Taranaki by Māori. The Māori word tara means mountain peak, and
          naki is thought to come from ngaki, meaning "shining", a reference to the snow-clad winter nature of the upper
          slopes. It was also named Pukehaupapa and Pukeonaki by iwi who lived in the region in ancient times.
        </p>
      </div>
    </div>


    <script type="module">
      const ArcGISMap = await $arcgis.import("@arcgis/core/Map.js");
      const viewElement = document.querySelector("arcgis-map");


      viewElement.map = new ArcGISMap({
        basemap: "hybrid",
      });


      // Disable mouse-wheel and single-touch map navigation.
      viewElement.navigation = {
        actionMap: {
          mouseWheel: "none",
        },
        browserTouchPanEnabled: false,
      };


      await viewElement.viewOnReady();


      // Listen to events that have been disallowed for navigation.
      viewElement.addEventListener("arcgisViewMouseWheel", () => {
        warnUser("To zoom in please double-click the map or use zoom in/out buttons.");
      });


      // Trap attempted single touch panning.
      const pointers = new Map(); // JavaScript Map
      viewElement.addEventListener("arcgisViewPointerDown", (event) => {
        if (event.detail.pointerType !== "touch") {
          return;
        }
        pointers.set(event.detail.pointerId, { x: event.detail.x, y: event.detail.y });
      });


      ["arcgisViewPointerUp", "arcgisViewPointerLeave"].forEach((eventName) => {
        viewElement.addEventListener(eventName, (event) => {
          if (event.detail.pointerType !== "touch") {
            return;
          }
          pointers.delete(event.detail.pointerId);
        });
      });


      viewElement.addEventListener("arcgisViewPointerMove", (event) => {
        if (event.detail.pointerType !== "touch" || pointers.size !== 1) {
          return;
        }
        const start = pointers.get(event.detail.pointerId);
        if (!start) {
          return;
        }
        // Calculate how far the touch moved from its starting point.
        const distance = Math.hypot(event.detail.x - start.x, event.detail.y - start.y);
        if (distance < 20) {
          return;
        }
        warnUser("Please use two fingers to pan the map.");
      });


      // Display a warning.
      let timeout;
      function warnUser(warning) {
        const warningDiv = document.getElementById("warning");
        warningDiv.replaceChildren();
        const message = document.createElement("div");
        message.className = "message";
        message.textContent = warning;
        warningDiv.append(message);
        warningDiv.style.opacity = 1;
        if (timeout) {
          window.clearTimeout(timeout);
        }
        timeout = window.setTimeout(() => {
          warningDiv.style.opacity = 0;
          warningDiv.textContent = "";
        }, 4000);
      }
    </script>
  </body>
</html>
```

