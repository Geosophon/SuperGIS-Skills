# basic/tilelayer-projection/tile-image-custom

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/tilelayer-projection/tile-image-custom/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const baseLayer = new maptalks.TileLayer("base", {
  urlTemplate: "{urlTemplate}",
  subdomains: ["a", "b", "c", "d"],
  attribution: "{attribution}",
});

// generate tile url
baseLayer.getTileUrl = function (x, y, z) {
  // replace with your own
  // e.g. return a url pointing to your sqlite database
  return maptalks.TileLayer.prototype.getTileUrl.call(this, x, y, z);
};

baseLayer.on("renderercreate", (e) => {
  // load tile image
  // img(Image): an Image object
  // url(String): the url of the tile
  e.renderer.loadTileImage = (img, url) => {
    // mocking getting image's base64
    // replace it by your own, e.g. load from sqlite database
    const remoteImage = new Image();
    remoteImage.crossOrigin = "anonymous";
    remoteImage.onload = function () {
      const base64 = getBase64Image(remoteImage);
      img.src = base64;
    };
    remoteImage.src = url;
  };
});

let canvas;

function getCanvas() {
  if (canvas) {
    return canvas;
  }
  canvas = document.createElement("canvas");
  return canvas;
}

function getBase64Image(img) {
  const canvas = getCanvas();
  canvas.width = img.width;
  canvas.height = img.height;

  const ctx = canvas.getContext("2d");
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  ctx.drawImage(img, 0, 0);

  ctx.save();
  ctx.filter = "sepia(100%) invert(90%)";
  ctx.drawImage(img, 0, 0);
  ctx.restore();
  ctx.fillStyle = "white";
  ctx.font = "20px serif";
  ctx.textAlign = "center";
  ctx.fillText("hello maptalks", canvas.width / 2, canvas.height / 2);

  ctx.strokeStyle = "white";
  ctx.lineWidth = 0.1;
  ctx.rect(0, 0, canvas.width, canvas.height);
  ctx.stroke();

  const dataURL = canvas.toDataURL("image/jpg", 0.7);
  return dataURL;
}

const map = new maptalks.Map("map", {
  center: [-0.113049, 51.498568],
  zoom: 11,
  baseLayer: baseLayer,
});
```
