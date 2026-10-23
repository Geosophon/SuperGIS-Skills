# webgl-pano6

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/webgl-pano6.htm`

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
  <title>显示/隐藏导航控件</title>
</head>
<body>
  <div id="panorama"></div>
  <div id="result">
    <button id="hideNavigationControl">隐藏导航控件</button>
    <button id="showNavigationControl">显示导航控件</button>
  </div>
</body>
</html>
<script type="text/javascript">
  var panorama = new BMapGL.Panorama('panorama'); //默认为显示导航控件 
  panorama.setPosition(new BMapGL.Point(116.316169, 40.005567));

  document.getElementById("hideNavigationControl").onclick = function(){ 
    panorama.setOptions({
      navigationControl: false //隐藏导航控件
    });
  };
  document.getElementById("showNavigationControl").onclick = function(){ 
    panorama.setOptions({
      navigationControl: true //显示导航控件
    });
  };
</script>
```
