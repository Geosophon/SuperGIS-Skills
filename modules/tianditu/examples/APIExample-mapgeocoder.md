# APIExample-mapgeocoder

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://lbs.tianditu.gov.cn/api/js4.0/APIExample/mapgeocoder.html`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="content-type" content="text/html; charset=utf-8"/>
    <meta name="keywords" content="天地图"/>
    <title>天地图－地图API－范例－逆地理编码</title>
    <style type="text/css">body,html{width:100%;height:100%;margin:0;font-family:"Microsoft YaHei"}#mapDiv{width:100%;height:400px}input,b,p{margin-left:5px;font-size:14px}</style>
    <script type="text/javascript" src="http://api.tianditu.gov.cn/api?v=4.0&tk=您的密钥"></script>
    <script>
        var map;
        var zoom = 12;
        var geocode;
        function onLoad()
        {
            //初始化地图对象
            map=new T.Map("mapDiv");
            //设置显示地图的中心点和级别
            map.centerAndZoom(new T.LngLat(116.40969,39.89945),zoom);

            //创建对象
            geocode = new T.Geocoder();

            map.addEventListener("click", function(e){
                geocode.getLocation(e.lnglat,searchResult);
            });
        }

        function searchResult(result)
        {
            if(result.getStatus() == 0)
            {
                document.getElementById("addressMsg").innerHTML = "<font style='font-weight:700'>详细地址：</font>"+result.getAddress();

                var addressComponent = result.getAddressComponent();
                var html = "<font style='font-weight:700'>详细信息如下：</font><br/>";
                html += "<font style='font-size:12px'>此点最近地点信息："+addressComponent.address+"</font><br/>";
                html += "<font style='font-size:12px'>此点距离最近地点信息距离："+addressComponent.address_distance+"米</font><br/>";
                html += "<font style='font-size:12px'>此点在最近地点信息方向："+addressComponent.address_position+"</font><br/>";
                html += "<font style='font-size:12px'>此点所在国家或城市或区县："+addressComponent.city+"</font><br/>";
                html += "<font style='font-size:12px'>距离此点最近poi点："+addressComponent.poi+"</font><br/>";
                html += "<font style='font-size:12px'>距离此点最近poi点的距离："+addressComponent.poi_distance+"米</font><br/>";
                html += "<font style='font-size:12px'>此点在最近poi点的方向："+addressComponent.poi_position+"</font><br/>";
                html += "<font style='font-size:12px'>距离此点最近的路："+addressComponent.road+"</font><br/>";
                html += "<font style='font-size:12px'>此点距离此路的距离："+addressComponent.road_distance+"米</font><br/>";
                document.getElementById("detailedAddress").innerHTML = html;
            }
            else
            {
                document.getElementById("addressMsg").innerHTML = "<font style='font-weight:700'>服务器返回状态：</font>"+result.getStatus();
                document.getElementById("detailedAddress").innerHTML = "<font style='font-weight:700'>服务器返回响应信息：</font>"+result.getMsg();
            }
        }

    </script>
</head>
<body onLoad="onLoad()">
<div id="mapDiv" ></div>
<div >
    <p>本示例演示如何使用逆地理编码接口获得详细信息，用鼠标点击地图获得详细信息。</p>
    <div id="addressMsg" style="font-size:14px"></div>
    <br/>
    <div id="detailedAddress" style="font-size:14px"></div>
</div>
</body>
</html>
```

