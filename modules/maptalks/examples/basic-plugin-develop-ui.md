# basic/plugin-develop/ui

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/plugin-develop/ui/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const options = {
  content: "",
  // override parent's animationOnHide option
  animationOnHide: false,
};

class MyUI extends maptalks.ui.UIComponent {
  constructor(coordinate, options) {
    super(options);
    this._coordinate = coordinate;
  }

  buildOn(map) {
    const dom = document.createElement("div");
    dom.className = "my-ui";
    dom.innerText = this.options["content"];
    return dom;
  }

  getOffset() {
    const size = this.getSize();
    // move anchor to center of UI
    return new maptalks.Point(-size.width / 2, -size.height / 2);
  }

  getEvents() {
    return {
      zoomend: this._flash,
    };
  }

  onRemove() {
    if (this._flashTimeout) {
      clearTimeout(this._flashTimeout);
    }
  }

  _flash() {
    // flash after zooming.
    this.hide();
    this._flashTimeout = setTimeout(() => {
      this.show(this._coordinate);
    }, 200);
  }
}

MyUI.mergeOptions(options);

const map = new maptalks.Map("map", {
  center: [-0.113049, 51.49856],
  zoom: 14,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

const ui = new MyUI(map.getCenter(), {
  content: "Hello, MyUI",
});
ui.addTo(map).show();
```
