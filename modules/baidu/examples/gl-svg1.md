# gl-svg1

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/gl-svg1.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Symbol加载图标</title>
  <style>
    body,
    html,
    #container {
        overflow: hidden;
        width: 100%;
        height: 100%;
        margin: 0;
        font-family: "微软雅黑";
    }

    ul li {
        list-style: none;
    }

    .drawing-panel {
        z-index: 999;
        position: fixed;
        bottom: 3.5rem;
        margin-left: 3rem;
        padding: 1rem 1rem;
        border-radius: .25rem;
        background-color: #fff;
        box-shadow: 0 2px 6px 0 rgba(27, 142, 236, 0.5);
    }

    .btn {
        width: 150px;
        height: 30px;
        float: left;
        background-color: #fff;
        color: rgba(27, 142, 236, 1);
        font-size: 14px;
        border: 1px solid rgba(27, 142, 236, 1);
        border-radius: 5px;
        margin: 0 5px;
        text-align: center;
        line-height: 30px;
    }

    .btn:hover {
        background-color: rgba(27, 142, 236, 0.8);
        color: #fff;
    }
</style>
<script>
  window.BMAP_AUTHENTIC_KEY = 'YOUR_TOKEN';
</script>
<script src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
</head>
<body>
<div id="container"></div>
<ul class="drawing-panel" style="z-index: 99;">

    <li class="btn" onclick="show()">显示覆盖物</li> 
    <li class="btn" onclick="hide()">隐藏覆盖物</li>


</ul>
</body>
</html>
<script>
  var map = new BMapGL.Map('container');
  var point = new BMapGL.Point(116.404, 39.925);
  map.centerAndZoom(point, 13);
  map.enableScrollWheelZoom(true);

   //设置maker机型为飞机形
   var marker1;
  marker1 = new BMapGL.Marker(new BMapGL.Point(116.344, 39.928), 
  { icon: new BMapGL.SVGSymbol("m0,-10c-0.20885,0 -0.39491,0.08583 -0.55177,0.24149c-0.15674,0.15536 -0.28646,0.37838 -0.39429,0.65665c-0.21586,0.55655 -0.34853,1.33844 -0.42114,2.27477c-0.07231,0.93446 -0.08474,2.02273 -0.05447,3.18765c-2.58175,1.05925 -7.81787,3.24648 -8.23854,3.73474c-0.56001,0.65029 -0.37908,1.3954 -0.15331,1.89002l8.608,-1.75235c0.18202,2.28374 0.4407,4.5455 0.66615,6.31771c-0.8418,0.24646 -2.41323,0.73303 -2.73754,1.03474c-0.4469,0.41562 -0.4469,1.75793 -0.4469,1.75793l3.52318,-0.28665c0.08286,0.57874 0.13486,0.9163 0.13486,0.9163l0.00511,0.03042l0.02778,0l0.06486,0l0.02778,0l0.00511,-0.03042c0,0 0.05185,-0.33756 0.13486,-0.9163l3.52424,0.28665c0,0 0,-1.34231 -0.44688,-1.75793c-0.32446,-0.30172 -1.89697,-0.7895 -2.73847,-1.0358c0.22484,-1.76681 0.4832,-4.02001 0.66507,-6.29634l8.50712,1.73203c0.22561,-0.49462 0.40765,-1.23973 -0.15237,-1.89002c-0.41538,-0.48221 -5.52504,-2.62071 -8.1386,-3.69423c0.03119,-1.17999 0.01971,-2.28285 -0.05353,-3.22816l0,-0.00233c-0.07263,-0.93523 -0.20545,-1.71635 -0.42114,-2.27244c-0.10784,-0.27827 -0.23634,-0.50114 -0.3932,-0.65665c-0.15689,-0.15567 -0.34293,-0.24149 -0.55195,-0.24149l0,0l0,0l0,0l0.00001,0l0,0l-0.00003,0.00001z", 
  { fillColor: '#E4F4F4', fillOpacity: 0.8, scale: 3, rotation: 0, strokeOpacity: 1 
     }) 
  });
  //  箭头方向向下的闭合箭头
  var marker2 = new BMapGL.Marker(new BMapGL.Point(116.394, 39.914), { 
    icon: new BMapGL.SVGSymbol(BMapGL.SymbolShapeType.BMap_Symbol_SHAPE_BACKWARD_CLOSED_ARROW, 
    { fillColor: 'green', fillOpacity: 0.8, scale: 5, rotation: 0, strokeOpacity: 0 
     })
  });
  // 预设的笑脸形状
  var marker3 = new BMapGL.Marker(new BMapGL.Point(116.394, 39.955), { 
    icon: new BMapGL.SVGSymbol(BMapGL.SymbolShapeType.BMap_Symbol_SHAPE_SMILE, 
    { fillColor: 'red', fillOpacity: 0.6, scale: 4, anchor: new BMapGL.Size(0, 5) 
      }) 
  });
  // 五角星
  var marker4 = new BMapGL.Marker(new BMapGL.Point(116.370, 39.895), 
  { icon: new BMapGL.SVGSymbol(BMapGL.SymbolShapeType.BMap_Symbol_SHAPE_STAR, 
    { fillColor: 'pink', fillOpacity: 0.6, scale: 4, anchor: new BMapGL.Size(0, 5) 
      }) 
  });
  // 菱形
  var marker5 = new BMapGL.Marker(new BMapGL.Point(116.424, 39.895), 
  { icon: new BMapGL.SVGSymbol(BMapGL.SymbolShapeType.BMap_Symbol_SHAPE_RHOMBUS, {
     fillColor: '#0AC8C5', fillOpacity: 0.6, scale: 4,strokeOpacity: 0.5, anchor: new BMapGL.Size(0, 5) 
    }) 
   });
   // 照相机形状
   var marker6 = new BMapGL.Marker(new BMapGL.Point(116.460, 39.925), 
  { icon: new BMapGL.SVGSymbol(BMapGL.SymbolShapeType.BMap_Symbol_SHAPE_CAMERA, {
     fillColor: 'pink', fillOpacity: 0.6, scale: 3,strokeOpacity: .6, anchor: new BMapGL.Size(0, 5) 
    }) 
   });
   // 钟表形状
   var marker7 = new BMapGL.Marker(new BMapGL.Point(116.460, 39.965), 
  { icon: new BMapGL.SVGSymbol(BMapGL.SymbolShapeType.BMap_Symbol_SHAPE_CLOCK, {
     fillColor: 'blue', fillOpacity: 0.6, scale: 2, anchor: new BMapGL.Size(0, 5) 
    }) 
   });
  // 箭头方向向上的非闭合箭头
  var marker8 = new BMapGL.Marker(new BMapGL.Point(116.432, 39.945), 
  { icon: new BMapGL.SVGSymbol(BMapGL.SymbolShapeType.BMap_Symbol_SHAPE_FORWARD_OPEN_ARROW, {
     fillColor: 'blue', fillOpacity: 0.6, scale: 6,strokeOpacity: 1, anchor: new BMapGL.Size(0, 5) 
    }) 
   });
  
  map.addOverlay(marker1);
  map.addOverlay(marker2);
  map.addOverlay(marker3);
  map.addOverlay(marker4);
  map.addOverlay(marker5);
  map.addOverlay(marker6);
  map.addOverlay(marker7);
  map.addOverlay(marker8);

  function show(){
    marker1.show();
    marker2.show();
    marker3.show();
    marker4.show();
    marker5.show();
    marker6.show();
    marker7.show();
    marker8.show();
  }
  function hide(){
    marker1.hide();
    marker2.hide();
    marker3.hide();
    marker4.hide();
    marker5.hide();
    marker6.hide();
    marker7.hide();
    marker8.hide();
  
}
</script>
```
