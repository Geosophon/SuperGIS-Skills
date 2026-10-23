# webgl-pano5

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/webgl-pano5.htm`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
  <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
  <meta name="viewport" content="initial-scale=1.0, user-scalable=no" />
  <style type="text/css">
    body, html{width: 100%;height: 100%;margin:0;font-family:"微软雅黑";}
    #panorama {width:100%; height: 500px;}
    #result {width:100%;font-size:12px;}
  </style>
     <script type="text/javascript" src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
  <title>添加全景标注点</title>
</head>
<body>
  <div id="panorama"></div>
  <div id="result">
  </div>
</body>
</html>
<script type="text/javascript">
  var panorama = new BMapGL.Panorama('panorama');
  panorama.setPosition(new BMapGL.Point(116.403925,39.913903));//坐标点在天安门

  var labelPosition = new BMapGL.Point(116.403925,39.913903);
  var labelOptions = {
      position: labelPosition,
      altitude: 2
  };//设置标注点的经纬度位置和高度
  var label = new BMapGL.PanoramaLabel('自定义标注-天安门广场', labelOptions);
  panorama.addOverlay(label);//在全景地图里添加该标注
  panorama.setPov(label.getPov()); //修改点的视角，朝向该label

  label.addEventListener('click', function() { //给标注点注册点击事件
    panorama.setPov({  //修改点的视角
      pitch: 10, 
      heading: 14
    });
  });
</script>
```
