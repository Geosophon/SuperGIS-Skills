# map-events

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/js-samples/samples/map-events/index.ts`

## 脚本

```ts
/**
 * @license
 * Copyright 2019 Google LLC. All Rights Reserved.
 * SPDX-License-Identifier: Apache-2.0
 */

// [START maps_map_event]
const events = [
  "bounds_changed",
  "center_changed",
  "click",
  "contextmenu",
  "dblclick",
  "drag",
  "dragend",
  "dragstart",
  "heading_changed",
  "idle",
  "maptypeid_changed",
  "mousemove",
  "mouseout",
  "mouseover",
  "projection_changed",
  "resize",
  "rightclick", // use contextmenu
  "tilesloaded",
  "tilt_changed",
  "zoom_changed",
];

function setupListener(map: google.maps.Map, name: string) {
  const eventRow = document.getElementById(name) as HTMLElement;
  google.maps.event.addListener(map, name, () => {
    eventRow.className = "event active";
    const timeout = setTimeout(() => {
      eventRow.className = "event inactive";
    }, 1000);
  });
}

async function initMap() {
  // Request needed libraries.
  const { Map } = await google.maps.importLibrary("maps") as google.maps.MapsLibrary;

  populateTable();
  const mapDiv = document.getElementById("map") as HTMLElement;
  const map = new google.maps.Map(mapDiv, {
    center: new google.maps.LatLng(37.4419, -122.1419),
    zoom: 13,
    mapTypeId: "roadmap",
  });

  for (let i = 0; i < events.length; i++) {
    setupListener(map, events[i]);
  }
}

// Dynamically create the table of events from the defined hashmap
function populateTable() {
  const eventsTable = document.getElementById("sidebar") as HTMLElement;
  let content = "";

  for (let i = 0; i < events.length; i++) {
    content +=
      '<div class="event" id="' + events[i] + '">' + events[i] + "</div>";
  }
  eventsTable.innerHTML = content;
}

initMap();
// [END maps_map_event]
export { };
```
