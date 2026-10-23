# 卫星图+掩模

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/thirdlayer/terrain-mask`

## 页面

```html
<!DOCTYPE HTML>
<html>
<head>
    <meta name="viewport" content="width=device-width initial-scale=1.0 maximum-scale=1.0 user-scalable=0">
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
    <title>掩模</title>
    <style>

    html,body,#container{
        margin:0;
        height:100%;
        background-color:rgb(216, 238,250) !important
    }
    
</style>
      <!-- 重要，请到 https://console.amap.com 申请 JS API 的 key和密钥 -->
      <script> 
        window._AMapSecurityConfig = {
          securityJsCode: 'YOUR_SECURITY_CODE',
        }
      </script>
      
</head>

<body>
    <div id="container"></div>

    <script language="javascript" src="//webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN&plugin=AMap.DistrictSearch"></script> 
    <script>

        var opts = {
            subdistrict: 0,   //返回下一级行政区
            extensions: 'all',  //返回行政区边界坐标组等具体信息
        };
        //实例化DistrictSearch
        var district = new AMap.DistrictSearch(opts);
        district.search('中国', function(status, result) {
            var bounds = result.districtList[0].boundaries;
            var mask = []
            for(var i =0;i<bounds.length;i+=1){
                mask.push([bounds[i]])
            }
            var disCountry = new AMap.DistrictLayer.World({
                zIndex: 1,
                rejectMapMask: true
            })
            var map = new AMap.Map('container', {
                mask:mask,
                center:[116.472804,39.995725],
                
                viewMode:'3D',
                labelzIndex:130,
                zoom: 3,
                cursor:'pointer',
                layers:[
                    new AMap.TileLayer.RoadNet({
                        zIndex:7
                    }),
                    disCountry,
                    new AMap.TileLayer.Satellite()
                ]
            });
        })
    
</script>
</body>
</html>
```

