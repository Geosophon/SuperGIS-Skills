# viewerless

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/viewerless/main.js`

## 页面

```html
<style>
  @import url(../templates/bucket.css);
  h2 {
    font-weight: bold;
    font-size: 1.5em;
  }
</style>
<div id="cesiumContainer" class="fullSize"></div>
<div id="loadingOverlay"><h1>Loading...</h1></div>
<div id="toolbar">
  <h2>Semantic elements</h2>
  <div>Button: <button>New Button</button></div>
  <div class="checkbox">
    Checkbox: <input type="checkbox" name="check" id="check" /><label
      for="check"
      >label</label
    >
  </div>
  <div class="radio">
    Radio: <input type="radio" name="test" id="rad1" /><label for="rad1"
      >label</label
    ><input type="radio" name="test" id="rad2" /><label for="rad2"
      >label2</label
    >
  </div>
  <div>Range: <input type="range" /></div>
  <div>
    Select:
    <select name="fruit" id="fruit">
      <option value="apple">Apple</option>
      <option value="orange">Orange</option>
      <option value="banana">Banana</option>
    </select>
  </div>
  <div>Input: <input type="text" /></div>
  <div>Number: <input type="number" /></div>
  <h2>Generated elements</h2>
</div>
```

## 脚本

```js
//import * as Cesium from "cesium";
import Sandcastle from "Sandcastle";

//const viewer = new Cesium.Viewer("cesiumContainer");

console.log("Sandcastle loaded");
document.body.style.background = `
  no-repeat center/30% url(../images/cesium-logomark.svg),
  linear-gradient(to bottom, lightskyblue, lightgreen)`;

Sandcastle.addToolbarButton("New Button", function () {
  // your code here
});

let toggleValue1 = true;
Sandcastle.addToggleButton("Toggle", toggleValue1, function (checked) {
  toggleValue1 = checked;
});

const options1 = [
  {
    text: "Option 1",
    onselect: function () {
      // your code here, the first option is always run at load
    },
  },
];
Sandcastle.addToolbarMenu(options1);
```
