# webgl0_4

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/webgl0_4.htm`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
	<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
	<meta name="viewport" content="initial-scale=1.0, user-scalable=no" />
	<style type="text/css">
	body, html,#allmap {width: 100%;height: 100%;overflow: hidden;margin:0;font-family:"微软雅黑";}
	</style>
	<script type="text/javascript" src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
	<title>卫星地图加载路网</title>
</head>
<body>
	<div id="allmap"></div>
</body>
</html>
<script type="text/javascript">
	var map = new BMapGL.Map("allmap",{
    showVectorStreetLayer:true, // 设置是否加载POI
    showVectorLine:true   //设置是否加载路网数据，注意:路网数据的加载依赖必需加载POI。
  });    // 创建Map实例
	map.centerAndZoom(new BMapGL.Point(118.5, 27.5), 10);
	map.enableScrollWheelZoom(true); 
	map.setMapType(BMAP_SATELLITE_MAP);      // 设置地图类型为普通卫星地图模式
</script>
```
