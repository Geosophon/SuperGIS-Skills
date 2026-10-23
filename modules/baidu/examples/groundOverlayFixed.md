# groundOverlayFixed

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/groundOverlayFixed.htm`

## 页面

```html
<!DOCTYPE html>
<html>

<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no" />
    <style type="text/css">
        body,
        html {
            width: 100%;
            height: 100%;
            margin: 0;
        }

        #allmap {
            height: 100%;
            width: 100%;
        }

        ul li {
            list-style: none;
        }

        .btn-wrap {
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
            width: 75px;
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
    <script type="text/javascript"
        src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>

    <title>GroundOverlay</title>
</head>

<body>
    <div id="allmap"></div>
    <ul class="btn-wrap" style="z-index: 99;">
        <li class="light btn" onclick="add()">添加覆盖物</li>
        <li class="night btn" onclick="remove()">清除覆盖物</li>
    </ul>
</body>

</html>
<script type="text/javascript">
    var map = new BMapGL.Map('allmap');
    var point = new BMapGL.Point(116.41400, 39.91500);
    map.centerAndZoom(point, 10);
    map.enableScrollWheelZoom(true);
    var center_x = map.width/2;
    var center_y = map.height/2;
    // 像素坐标系：左下角为0,0点,右为y轴正，上为x轴正。bounds点顺序为左下角开始的逆时针
    var bounds = [new BMapGL.Point(center_x/2 - 50, center_y - 50),new BMapGL.Point(center_x/2 + 50, center_y - 50),new BMapGL.Point(center_x/2 + 50, center_y + 50),new BMapGL.Point(center_x/2 - 50, center_y + 50)]
    var groundOverlay = new BMapGL.GroundOverlay(bounds, {
        enableParse:false, // 不允许抽稀
        sysType: 'fixed',
        top: true,
        type: 'image',
        url: 'https://mapopen-pub-jsapigl.bj.bcebos.com/demo/img/img1.png',
        opacity: 1.
    });

    var size = 100;
    var canvas = document.createElement('canvas');
    canvas.width = size * 2;
    canvas.height = size * 2;
    var angle = Math.PI / 3;
    var speed = Math.PI / 100;
    var scanBegin = 0;
    var scanEnd = angle;
    // 画布的宽高
    var cWidth = canvas.width;
    var cHeight = canvas.height;
    // 中心点
    var centerX = canvas.width / 2;
    var centerY = canvas.height / 2;
    // 半径
    var radius = centerX * 0.9;
    var blob = 50;
    var increase = 0;
  
  // 绘制雷达扫描
  function getTextureCanvas() {
          var ctx = canvas.getContext('2d');
          ctx.clearRect(0, 0, cWidth, cHeight);

          sAngle = scanBegin;
          eAngle = scanEnd;

          if (sAngle < eAngle) {
              increase = (eAngle - sAngle) / blob;
          }
          else if (sAngle > eAngle) {
              increase = (Math.PI * 2 - sAngle + eAngle) / blob;
          }
          else {
              return;
          }

          var angle1 = sAngle;
          var angle2 = sAngle + increase;
          for (var i = 0; i < blob; i++) {
              ctx.beginPath();
              ctx.moveTo(centerX, centerY);
              ctx.arc(centerX, centerY, radius, angle1, angle2);
              ctx.fillStyle = "rgba(255,101,116," + i / blob + ")";
              ctx.fill();
              angle1 = angle2;
              angle2 = angle1 + increase;
              if (angle2 >= Math.PI * 2) {
                  ctx.beginPath();
                  ctx.moveTo(centerX, centerY);
                  ctx.arc(centerX, centerY, radius, angle1, Math.PI * 2);
                  ctx.fillStyle = "rgba(255,101,100," + i / blob + ")";
                  angle1 = 0;
                  angle2 = angle1 + increase;
              }
          }

          scanBegin += speed;
          scanEnd = scanBegin + angle;
          // 超过阈值变为初始值
          if (scanBegin >= Math.PI * 2) {
              scanBegin = 0;
              scanEnd = scanBegin + angle;
          }
      }


    // 像素坐标系：左下角为0,0点,右为y轴正，上为x轴正。bounds点顺序为左下角开始的逆时针
    var _bounds = [new BMapGL.Point(center_x , center_y - 75),new BMapGL.Point(center_x + 150, center_y - 75),new BMapGL.Point(center_x + 150, center_y + 75),new BMapGL.Point(center_x, center_y + 75)]

    var groundOverlay2 = new BMapGL.GroundOverlay(_bounds, {
        enableParse:false, // 不允许抽稀
        sysType: 'fixed',
        type: 'canvas',
        url: canvas,
        isReDraw: true,
        top: true,
        drawHook: getTextureCanvas
    });

    map.addOverlay(groundOverlay2);

    var fillLayer;
    // 添加图层
    function add() {
        map.addOverlay(groundOverlay);
        map.addOverlay(groundOverlay2);

    }
    // 移除图层
    function remove() {
        map.removeOverlay(groundOverlay);
        map.removeOverlay(groundOverlay2);
    }
    add();
</script>
```
