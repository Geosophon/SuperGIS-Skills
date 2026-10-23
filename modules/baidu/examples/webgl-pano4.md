# webgl-pano4

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/webgl-pano4.htm`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
	<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
	<meta name="viewport" content="initial-scale=1.0, user-scalable=no" />
	<style type="text/css">
		body, html {width: 100%;height: 100%;margin:0;font-family:"微软雅黑";}
		#panorama{width:100%;height:500px;}
		p{margin-left:5px; font-size:14px;}
	</style>
 <script type="text/javascript" src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
	<title>全景图旋转示例</title>
</head>
<body>
	<div id="panorama"></div>
	<p>以指定位置为中心通过不断改变heading角度达到旋转效果</p>
</body>
</html>
<script type="text/javascript">
	var panorama = new BMapGL.Panorama('panorama');
	panorama.setId('0100010000130501122416015Z1');
	var count,heading=0;
	intervalId = setInterval(function(){ 
		count++;
		heading += 10;
		if(heading > 360)
		{
			heading -= 360;
		}
			
		panorama.setPov({heading:heading,pitch : 0});//不断调整水平方向
		if(count == 100){
			starttime = (new Date()).valueOf();
			
		}
		if(count == 600)
		{
			endtime =  (new Date()).valueOf();
			var deltatime = endtime - starttime;
			clearInterval(intervalId);
		}
	},500);
</script>
```
