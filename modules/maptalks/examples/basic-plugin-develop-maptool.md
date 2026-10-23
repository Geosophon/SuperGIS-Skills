# basic/plugin-develop/maptool

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/plugin-develop/maptool/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.498568],
  zoom: 14,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

function toolbar(text) {
  const toolbar = new maptalks.control.Toolbar({
    position: "top-right",
    items: [
      {
        item: text,
        click: function () {},
      },
    ],
  });
  return toolbar;
}

toolbar(
  '<div class="attr">Click to add Marker, right click to clear</div>'
).addTo(map);

class CustomTool extends maptalks.MapTool {
  onEnable() {
    this._markerLayer = new maptalks.VectorLayer("CustomTool_layer").addTo(
      this.getMap()
    );
  }

  onDisable() {
    if (this._markerLayer) {
      this._markerLayer.remove();
    }
  }

  getEvents() {
    return {
      click: this._onClick,
      contextmenu: this._onRightClick,
    };
  }

  _onClick(param) {
    this._markerLayer.addGeometry(new maptalks.Marker(param.coordinate));
  }

  _onRightClick(param) {
    this._markerLayer.clear();
  }
}

const customTool = new CustomTool().addTo(map);
```
