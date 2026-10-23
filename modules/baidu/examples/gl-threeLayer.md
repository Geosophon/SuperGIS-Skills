# gl-threeLayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/gl-threeLayer.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="zh-CN">

<head>
    <meta charset="utf-8">
    <title>ThreeLayer图层</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no">
    <style>
        body,
        html {
            overflow: hidden;
            width: 100%;
            height: 100%;
            margin: 0;
            padding: 0;
        }
        #container {
            height: 600px;
        }

        ul li {
            list-style: none;
        }
        
        .btn-wrap {
            position: absolute;
            width: 250px;
            height: 40px;
            z-index: 999;
            bottom: 1.5rem;
            margin-left: 1rem;
            padding: 1rem 1rem;
            border-radius: .25rem;
            background-color: #fff;
            box-shadow: 0 2px 6px 0 rgba(27, 142, 236, 0.5);
        }
        .btn {
            width: 100px;
            height: 30px;
            float: left;
            background-color: #fff;
            color: rgba(27, 142, 236, 1);
            font-size: 14px;
            border:1px solid rgba(27, 142, 236, 1);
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
    <script src="//unpkg.com/three@0.126.0/build/three.min.js"></script>
    <script src="//unpkg.com/three@0.126.0/examples/js/loaders/GLTFLoader.js"></script>
    <script src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
    <meta http-equiv="X-UA-Compatible" content="IE=Edge">
</head>

<body>
    <div>
        <div id="container"></div>
        <ul class="btn-wrap" style="z-index: 99;">
          <li class = "night btn" onclick = "addThree()">addThree</li>
          <li class = "night btn" onclick = "removeThree()">removeThree</li>
      </ul>
    </div>
</body>

</html>
<script>
    var map = new BMapGL.Map('container');
    var point = new BMapGL.Point(116.36270578593066, 39.931188733629675);
    map.centerAndZoom(point, 15);
    map.enableScrollWheelZoom(true);
    map.setTilt(30);
    var three = null;
    function addThree() {
        if(three){
            return;
        }
        three = new BMapGL.ThreeLayer({
            enablePicked: true,
            antialias: true,
            onInit: function (renderer, scene, camera) {
                var texture = new THREE.TextureLoader().load('//mapopen-pub-jsapigl.bj.bcebos.com/demoimg/threeLayer.jpeg');
                texture.minFilter = THREE.LinearFilter;
                var material = new THREE.MeshPhongMaterial({
                    // color: 0xff0000,
                    transparent: true, // 允许材质可透明
                    depthTest: true,
                    map: texture,
                    opacity: 1
                });
                var geometry = new THREE.BoxGeometry(500, 500, 500);
                var mesh = new THREE.Mesh(geometry, material);

                // 设置立方体的位置
                var result = three.customCoords([[116.36270578593066, 39.931188733629675]]);
                mesh.position.set(result[0][0], result[0][1], 250 * 1);
                mesh.scale.set(1, 1, 1);
                this.add(mesh);

                const material2 = new THREE.MeshLambertMaterial({ color: 0x03a9f4 });
                // 设置锥体的位置
                const coneGeometry = new THREE.ConeGeometry(100, 200, 50);
                const cone = new THREE.Mesh(coneGeometry, material2);
                cone.position.set(result[0][0], result[0][1], 100);
                cone.rotation.x = Math.PI * 1 / 2;
                if (!this.step) {
                    this.step = 1;
                }
                this.grow = true;
                cone.scale.set(this.step, this.step, this.step);
                this.cone = cone;
                this.add(cone);
                const loader = new THREE.GLTFLoader();
                var result2 = three.customCoords([[116.36200604013413, 39.94527332861826]]);
                loader.load(
                    '//docs.mapbox.com/mapbox-gl-js/assets/34M_17/34M_17.gltf',
                    (gltf) => {
                        gltf.scene.position.set(result2[0][0], result2[0][1], 3);
                        gltf.scene.rotation.x = Math.PI * 1 / 2;
                        gltf.scene.scale.set(30,30,30);
                        scene.add(gltf.scene);
                    }
                );

                this.triggerRepaint();
            },
            preRender: function () {
                if (this.step > 1 && !this.grow) {
                    this.step -= .1;
                }
                if (this.step < 10 && this.grow) {
                    this.step += .1;
                }
                if (this.step < 1) {
                    this.grow = true;
                }
                if (this.step > 10) {
                    this.grow = false;
                }
                this.cone.scale.set(this.step, this.step, this.step);

            },
            onRender: function (renderer, scene, camera) {
                renderer.render(scene, camera);

            }

        });
        var raycaster = new THREE.Raycaster();
        var mouse = new THREE.Vector2();
        three.addEventListener('click', function (e) {
            var fs = this.scene.children;

            // 范围-1 1,原点在中心
            mouse.x = (e.pixel.x / map.width) * 2 - 1;
            mouse.y = -(e.pixel.y / map.height) * 2 + 1;
            console.log(mouse);
            raycaster.setFromCamera(mouse, this.camera);
            
            var intersects = raycaster.intersectObjects(fs);
            intersects.length && console.log(intersects);
             
            }

        );
        map.addNormalLayer(three);
    }
    addThree();
    function removeThree() {
        three && map.removeNormalLayer(three);
        three = null;

    }
</script>
```
