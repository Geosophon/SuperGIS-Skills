# lite_2_1

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/lite_2_1.htm`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, minimum-scale=1, user-scalable=no">
<title>Lite Map</title>
<script type="text/javascript" src="//api.map.baidu.com/api?ak=YOUR_TOKEN&type=lite&v=1.0"></script>
<style type="text/css">
html {height: 100%;}
body{height: 100%; margin: 0px; padding: 0px;}
#container{height: 100%}
</style>
</head>
<body>
<div id="container"></div>
</body>
</html>
<script type="text/javascript">
var map = new BMap.Map('container');
// 创建地图实例
var point = new BMap.Point(116.404, 39.915);
// 创建点坐标
map.centerAndZoom(point, 11);
// 初始化地图， 设置中心点坐标和地图级别
// 定义自定义覆盖物的构造函数  
function SquareOverlay (center, length, color) {
        this._center = center;
        this._length = length;
        this._color = color;  
    }
    // 继承API的BMap.Overlay    
    SquareOverlay.prototype = new BMap.Overlay();
    // 实现初始化方法  
    SquareOverlay.prototype.initialize = function (map) {    
        // 保存map对象实例   
        this._map = map;        
        // 创建div元素，作为自定义覆盖物的容器   
        var div = document.createElement("div");    
        div.style.position = "absolute";        
        // 可以根据参数设置元素外观   
        div.style.width = this._length + "px";    
        div.style.height = this._length + "px";    
        div.style.background = this._color;      
        // 将div添加到覆盖物容器中   
        map.getPanes().markerPane.appendChild(div);      
        // 保存div实例   
        this._div = div;      
        // 需要将div元素作为方法的返回值，当调用该覆盖物的show、   
        // hide方法，或者对覆盖物进行移除时，API都将操作此元素。   
        return div;    
    }
    // 实现绘制方法   
    SquareOverlay.prototype.draw = function () {    
        // 根据地理坐标转换为像素坐标，并设置给容器    
        var position = this._map.pointToOverlayPixel(this._center);    
        this._div.style.left = position.x - this._length / 2 + "px";    
        this._div.style.top = position.y - this._length / 2 + "px";    
    }
    // 实现显示方法    
    SquareOverlay.prototype.show = function() {    
        if (this._div) {    
            this._div.style.display = "";    
        }    
    }      
    // 实现隐藏方法  
    SquareOverlay.prototype.hide = function() {    
        if (this._div) {    
            this._div.style.display = "none";    
        }    
    }
    // 添加自定义方法   
    SquareOverlay.prototype.toggle = function() {    
        if (this._div) {    
            if (this._div.style.display == "") {    
                this.hide();    
            }    
            else {    
                this.show();    
            }    
        }    
    }
    // 添加自定义覆盖物   
    var mySquare = new SquareOverlay(map.getCenter(), 100, "red");    
    map.addOverlay(mySquare);

</script>
```
