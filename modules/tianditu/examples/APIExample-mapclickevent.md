# APIExample-mapclickevent

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://lbs.tianditu.gov.cn/api/js4.0/APIExample/mapclickevent.html`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
<meta http-equiv="content-type" content="text/html; charset=utf-8"/>
<meta name="keywords" content="天地图"/>
<title>天地图－地图API－范例－地图点击事件</title>
	<script type="text/javascript" src="http://api.tianditu.gov.cn/api?v=4.0&tk=您的密钥"></script>
	<style type="text/css">body,html{width:100%;height:100%;margin:0;font-family:"Microsoft YaHei"}#mapDiv{width:100%;height:400px}input,b,p{margin-left:5px;font-size:14px}</style>
	<script>
	var map;
	var zoom = 12;
	function onLoad()
	{
		map = new  T.Map('mapDiv');
		map.centerAndZoom(new T.LngLat(116.40769, 39.89945), zoom);
	}
	
	function addMapClick()
	{
		removeMapClick();
		map.addEventListener("click",MapClick);
	}

	function removeMapClick()
	{
		map.removeEventListener("click",MapClick);
	}
	
	function MapClick(e)
	{
		alert(e.lnglat.getLng()+","+e.lnglat.getLat());
	}
	
</script>
</head>
<body onLoad="onLoad()">
	<div id="mapDiv" ></div>
	<p>本示例演示如何给地图注册点击事件。</p>
	<div>
		地图点击事件：
		<input type="button" value="注册" onClick="addMapClick();"/>
		<input type="button" value="移除" onClick="removeMapClick();"/>
	</div>
</body>
</html>
```

