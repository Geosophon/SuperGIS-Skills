# vector/pointstyle/across-collision

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/vector/pointstyle/across-collision/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [114.392331, 30.6652025],
  zoom: 9,
  lights: {
    directional: {
      direction: [1, 0, -1],
      color: [1, 1, 1]
    },
    ambient: {
      resource: {
        url: {
          front: "{res}/hdr/gradient/front.png",
          back: "{res}/hdr/gradient/back.png",
          left: "{res}/hdr/gradient/left.png",
          right: "{res}/hdr/gradient/right.png",
          top: "{res}/hdr/gradient/top.png",
          bottom: "{res}/hdr/gradient/bottom.png"
        },
        prefilterCubeSize: 32
      },
      exposure: 1,
      hsv: [0, 0.34, 0],
      orientation: 0
    }
  }
});

const areaLayer = new maptalks.GeoJSONVectorTileLayer("area", {
  data: "{res}/geojson/area.geojson",
  style: [
    {
      filter: true,
      renderPlugin: {
        dataConfig: {
          type: "fill"
        },
        type: "fill"
      },
      symbol: {
        polygonFill: "#234"
      }
    },
    {
      filter: true,
      renderPlugin: {
        dataConfig: {
          type: "line"
        },
        type: "line"
      },
      symbol: {
        lineColor: "#fff"
      }
    }
  ]
});

map.on("click", () => {
  console.log(map.getView());
});

/**start**/
const geoLayer = new maptalks.GeoJSONVectorTileLayer("geo", {
  data: "{res}/geojson/area.geojson",
  collisionScope: "map",
  debugCollision: true
});

const pointLayer = new maptalks.PointLayer("point", {
  collision: true,
  collisionScope: "map",
  debugCollision: true
});

pointLayer.addGeometry(
  new maptalks.Marker(map.getCenter(), {
    symbol: {
      textName: "武汉市",
      textFill: "#fff",
      textSize: 30,
      textWeight: "bold",
    }
  })
);

const style = {
  style: [
    {
      filter: true,
      renderPlugin: {
        dataConfig: {
          type: "point"
        },
        sceneConfig: {
          collision: true,
          fading: false,
          depthFunc: "always"
        },
        type: "text"
      },
      symbol: {
        textName: "{name}",
        textFaceName: "Microsoft YaHei,sans-serif",
        textFill: "#fff",
        textHaloFill: [1, 1, 1, 1],
        textHaloOpacity: 1,
        textHaloRadius: 0,
        textSize: 16
      }
    }
  ]
};

geoLayer.setStyle(style);

const groupLayer = new maptalks.GroupGLLayer("group", [areaLayer, pointLayer, geoLayer], {
  sceneConfig: {
    environment: {
      enable: true,
      mode: 1,
      level: 0,
      brightness: 0
    }
  }
});
groupLayer.addTo(map);
/**end**/
```
