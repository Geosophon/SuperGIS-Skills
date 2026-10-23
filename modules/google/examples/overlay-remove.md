# overlay-remove

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/js-samples/samples/overlay-remove/index.ts`

## 脚本

```ts
/**
 * @license
 * Copyright 2019 Google LLC. All Rights Reserved.
 * SPDX-License-Identifier: Apache-2.0
 */

// [START maps_overlay_remove]
// This example adds a UI control allowing users to remove the
// ground overlay from the map.

let historicalOverlay: google.maps.GroundOverlay;
let map: google.maps.Map;

function initMap(): void {
  map = new google.maps.Map(document.getElementById("map") as HTMLElement, {
    zoom: 13,
    center: { lat: 40.74, lng: -74.18 },
  });

  const imageBounds = {
    north: 40.773941,
    south: 40.712216,
    east: -74.12544,
    west: -74.22655,
  };

  historicalOverlay = new google.maps.GroundOverlay(
    "https://storage.googleapis.com/geo-devrel-public-buckets/newark_nj_1922-661x516.jpeg",
    imageBounds
  );

  // add event listener for click event
  document
    .getElementById("restore-overlay")!
    .addEventListener("click", restoreOverlay);
  document
    .getElementById("remove-overlay")!
    .addEventListener("click", removeOverlay);

  // restore overlay to map
  restoreOverlay();
}

function restoreOverlay() {
  historicalOverlay.setMap(map);
}

// [START maps_overlay_remove_region_removal]
function removeOverlay() {
  historicalOverlay.setMap(null);
}
// [END maps_overlay_remove_region_removal]

declare global {
  interface Window {
    initMap: () => void;
  }
}
window.initMap = initMap;
// [END maps_overlay_remove]
export {};
```
