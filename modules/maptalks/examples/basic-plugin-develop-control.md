# basic/plugin-develop/control

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/plugin-develop/control/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const options = {
  position: "top-right",
  content: "My Control",
};

class MyControl extends maptalks.control.Control {
  buildOn(map) {
    const dom = maptalks.DomUtil.createEl("div", "my-control");
    dom.innerText = this.options["content"];
    return dom;
  }
}

MyControl.mergeOptions(options);

const map = new maptalks.Map("map", {
  center: [-0.113049, 51.498568],
  zoom: 14,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

const control = new MyControl({
  content: "Hello, MyControl!",
});
map.addControl(control);
```
