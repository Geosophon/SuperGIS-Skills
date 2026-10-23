# 自定义图层-GLCustomLayer 结合 THREE 2

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/selflayer/glcustom-layer2`

## 页面

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>故宫瑞鸟 - 高德地图 + Three.js Demo</title>
    <script src="https://webapi.amap.com/loader.js"></script>
    <script src="https://unpkg.com/three@0.160.0/build/three.min.js"></script>
    <style>

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'PingFang SC', 'Microsoft YaHei', sans-serif;
        }
        #container {
            width: 100vw;
            height: 100vh;
        }
        .control-panel {
            position: absolute;
            top: 20px;
            left: 20px;
            background: linear-gradient(135deg, rgba(139, 0, 0, 0.95) 0%, rgba(178, 34, 34, 0.95) 100%);
            padding: 20px 24px;
            border-radius: 16px;
            box-shadow: 0 8px 32px rgba(139, 0, 0, 0.3);
            z-index: 1000;
            min-width: 300px;
            border: 2px solid rgba(255, 215, 0, 0.5);
        }
        .control-panel h2 {
            font-size: 20px;
            color: #ffd700;
            margin-bottom: 6px;
            display: flex;
            align-items: center;
            gap: 10px;
            text-shadow: 0 2px 4px rgba(0,0,0,0.3);
        }
        .control-panel .subtitle {
            font-size: 13px;
            color: rgba(255, 255, 255, 0.8);
            margin-bottom: 16px;
            padding-bottom: 12px;
            border-bottom: 1px solid rgba(255, 215, 0, 0.3);
        }
        .control-group {
            margin-bottom: 16px;
        }
        .control-group:last-child {
            margin-bottom: 0;
        }
        .control-label {
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 14px;
            color: #fff;
            margin-bottom: 8px;
        }
        .control-value {
            background: rgba(255, 215, 0, 0.2);
            padding: 2px 10px;
            border-radius: 12px;
            font-weight: 600;
            color: #ffd700;
        }
        .control-slider {
            width: 100%;
            height: 6px;
            -webkit-appearance: none;
            appearance: none;
            background: rgba(255, 255, 255, 0.2);
            border-radius: 3px;
            outline: none;
            cursor: pointer;
        }
        .control-slider::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 18px;
            height: 18px;
            background: linear-gradient(135deg, #ffd700 0%, #ffaa00 100%);
            border-radius: 50%;
            cursor: pointer;
            box-shadow: 0 2px 8px rgba(0,0,0,0.3);
            transition: transform 0.2s;
        }
        .control-slider::-webkit-slider-thumb:hover {
            transform: scale(1.1);
        }
        .bird-type-selector {
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
        }
        .bird-type-btn {
            padding: 8px 14px;
            border: 2px solid rgba(255, 215, 0, 0.4);
            background: rgba(255, 255, 255, 0.1);
            color: #fff;
            border-radius: 20px;
            cursor: pointer;
            font-size: 13px;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            gap: 4px;
        }
        .bird-type-btn:hover {
            background: rgba(255, 215, 0, 0.2);
            border-color: rgba(255, 215, 0, 0.6);
        }
        .bird-type-btn.active {
            background: linear-gradient(135deg, #ffd700 0%, #ffaa00 100%);
            color: #8b0000;
            border-color: #ffd700;
            font-weight: 600;
        }
        .stats-bar {
            display: flex;
            gap: 12px;
            margin-top: 16px;
            padding-top: 12px;
            border-top: 1px solid rgba(255, 215, 0, 0.3);
        }
        .stat-item {
            flex: 1;
            text-align: center;
            padding: 8px;
            background: rgba(0, 0, 0, 0.2);
            border-radius: 8px;
        }
        .stat-number {
            font-size: 20px;
            font-weight: 700;
            color: #ffd700;
        }
        .stat-label {
            font-size: 11px;
            color: rgba(255, 255, 255, 0.7);
            margin-top: 2px;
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
    <div class="control-panel">
        <h2>🏯 故宫瑞鸟</h2>
        <p class="subtitle">中国传统吉祥鸟类在紫禁城上空翱翔</p>
        
        <div class="control-group">
            <div class="control-label">
                <span>🐦 鸟类选择</span>
            </div>
            <div class="bird-type-selector">
                <button class="bird-type-btn active" data-type="crane" onclick="selectBirdType('crane')">🦢 丹顶鹤</button>
                <button class="bird-type-btn" data-type="magpie" onclick="selectBirdType('magpie')">🐦 喜鹊</button>
                <button class="bird-type-btn" data-type="phoenix" onclick="selectBirdType('phoenix')">🔥 凤凰</button>
            </div>
        </div>

        <div class="control-group">
            <div class="control-label">
                <span>📊 鸟群数量</span>
                <span class="control-value" id="countValue">8</span>
            </div>
            <input type="range" class="control-slider" id="birdCount" min="1" max="20" value="8" oninput="updateBirdCount(this.value)">
        </div>

        <div class="control-group">
            <div class="control-label">
                <span>⚡ 飞行速度</span>
                <span class="control-value" id="speedValue">1.0x</span>
            </div>
            <input type="range" class="control-slider" id="flySpeed" min="0.2" max="3" step="0.1" value="1" oninput="updateFlySpeed(this.value)">
        </div>

        <div class="stats-bar">
            <div class="stat-item">
                <div class="stat-number" id="statCranes">0</div>
                <div class="stat-label">丹顶鹤</div>
            </div>
            <div class="stat-item">
                <div class="stat-number" id="statMagpies">0</div>
                <div class="stat-label">喜鹊</div>
            </div>
            <div class="stat-item">
                <div class="stat-number" id="statPhoenixes">0</div>
                <div class="stat-label">凤凰</div>
            </div>
        </div>
    </div>

    <script>

        // 全局变量
        let map;
        let camera;
        let renderer;
        let scene;
        let customCoords;
        let birds = [];
        let AMapInstance;

        // 控制参数
        let currentBirdType = 'crane';
        let birdCount = 8;
        let flySpeedMultiplier = 1.0;

        // 故宫中心坐标
        const FORBIDDEN_CITY_CENTER = [116.397026, 39.918058];

        // 初始化地图
        AMapLoader.load({
            key: '您申请的key值',
            version: '2.0',
            plugins: ['AMap.Scale', 'AMap.ToolBar']
        }).then((AMap) => {
            AMapInstance = AMap;
            map = new AMap.Map('container', {
                viewMode: '3D',
                zoom: 16,
                center: FORBIDDEN_CITY_CENTER,
                pitch: 55,
                rotation: -15,
                skyColor: '#e8d4b8'
            });

            map.addControl(new AMap.Scale());
            map.addControl(new AMap.ToolBar({ position: 'RB' }));

            initThreeLayer(AMap);

        }).catch(e => console.error('地图加载失败:', e));

        /**
         * 初始化 Three.js 自定义图层
         */
        function initThreeLayer(AMap) {
            customCoords = map.customCoords;

            const glLayer = new AMap.GLCustomLayer({
                zIndex: 120,
                init: (gl) => {
                    camera = new THREE.PerspectiveCamera(
                        60,
                        window.innerWidth / window.innerHeight,
                        100,
                        1 << 30
                    );

                    renderer = new THREE.WebGLRenderer({ context: gl });
                    renderer.autoClear = false;

                    scene = new THREE.Scene();

                    const ambientLight = new THREE.AmbientLight(0xffffff, 0.7);
                    scene.add(ambientLight);

                    const directionalLight = new THREE.DirectionalLight(0xffffff, 0.9);
                    directionalLight.position.set(500, 500, 1000);
                    scene.add(directionalLight);

                    const warmLight = new THREE.DirectionalLight(0xffddaa, 0.3);
                    warmLight.position.set(-500, -500, 500);
                    scene.add(warmLight);

                    createBirds();
                },
                render: () => {
                    renderer.resetState();
                    customCoords.setCenter(FORBIDDEN_CITY_CENTER);

                    const { near, far, fov, up, lookAt, position } = customCoords.getCameraParams();

                    camera.near = near;
                    camera.far = far;
                    camera.fov = fov;
                    camera.position.set(...position);
                    camera.up.set(...up);
                    camera.lookAt(...lookAt);
                    camera.updateProjectionMatrix();

                    renderer.render(scene, camera);
                    renderer.resetState();
                }
            });

            map.add(glLayer);
            animate();

            window.addEventListener('resize', () => {
                camera.aspect = window.innerWidth / window.innerHeight;
                camera.updateProjectionMatrix();
            });
        }

        /**
         * 创建鸟群
         */
        function createBirds() {
            clearBirds();

            const positions = generateBirdPositions(birdCount);
            const positionData = customCoords.lngLatsToCoords(positions);

            for (let i = 0; i < positionData.length; i++) {
                const bird = createBirdByType(currentBirdType);
                const pos = positionData[i];

                bird.group.position.set(pos[0], pos[1], 200 + Math.random() * 300);
                bird.group.rotation.z = Math.random() * Math.PI * 2;

                bird.flyParams = {
                    speed: (0.3 + Math.random() * 0.4) * flySpeedMultiplier,
                    radius: 400 + Math.random() * 600,
                    angle: Math.random() * Math.PI * 2,
                    centerX: pos[0],
                    centerY: pos[1],
                    baseHeight: 200 + Math.random() * 300,
                    heightOffset: Math.random() * Math.PI * 2,
                    wingSpeed: 6 + Math.random() * 4
                };

                birds.push(bird);
                scene.add(bird.group);
            }

            updateStats();
        }

        /**
         * 清除所有鸟
         */
        function clearBirds() {
            birds.forEach(bird => {
                scene.remove(bird.group);
                bird.group.traverse(child => {
                    if (child.geometry) child.geometry.dispose();
                    if (child.material) {
                        if (Array.isArray(child.material)) {
                            child.material.forEach(m => m.dispose());
                        } else {
                            child.material.dispose();
                        }
                    }
                });
            });
            birds = [];
        }

        /**
         * 生成鸟的初始位置
         */
        function generateBirdPositions(count) {
            const positions = [];
            for (let i = 0; i < count; i++) {
                const offsetLng = (Math.random() - 0.5) * 0.01;
                const offsetLat = (Math.random() - 0.5) * 0.008;
                positions.push([
                    FORBIDDEN_CITY_CENTER[0] + offsetLng,
                    FORBIDDEN_CITY_CENTER[1] + offsetLat
                ]);
            }
            return positions;
        }

        /**
         * 根据类型创建鸟
         */
        function createBirdByType(type) {
            switch (type) {
                case 'crane': return createCrane();
                case 'magpie': return createMagpie();
                case 'phoenix': return createPhoenix();
                default: return createCrane();
            }
        }

        /**
         * 创建丹顶鹤
         */
        function createCrane() {
            const group = new THREE.Group();

            // 身体 - 白色椭球
            const bodyGeometry = new THREE.SphereGeometry(18, 16, 12);
            bodyGeometry.scale(1.8, 1, 0.9);
            const bodyMaterial = new THREE.MeshPhongMaterial({
                color: 0xffffff,
                shininess: 60
            });
            const body = new THREE.Mesh(bodyGeometry, bodyMaterial);
            group.add(body);

            // 长脖子
            const neckGeometry = new THREE.CylinderGeometry(4, 6, 35, 12);
            const neckMaterial = new THREE.MeshPhongMaterial({
                color: 0xffffff,
                shininess: 50
            });
            const neck = new THREE.Mesh(neckGeometry, neckMaterial);
            neck.position.set(25, 0, 20);
            neck.rotation.z = -Math.PI / 4;
            group.add(neck);

            // 头部
            const headGeometry = new THREE.SphereGeometry(7, 12, 10);
            const headMaterial = new THREE.MeshPhongMaterial({
                color: 0xffffff,
                shininess: 50
            });
            const head = new THREE.Mesh(headGeometry, headMaterial);
            head.position.set(42, 0, 38);
            group.add(head);

            // 丹顶 - 红色冠
            const crownGeometry = new THREE.SphereGeometry(5, 10, 8);
            const crownMaterial = new THREE.MeshPhongMaterial({
                color: 0xcc0000,
                shininess: 80,
                emissive: 0x330000
            });
            const crown = new THREE.Mesh(crownGeometry, crownMaterial);
            crown.position.set(42, 0, 46);
            group.add(crown);

            // 长嘴
            const beakGeometry = new THREE.ConeGeometry(2.5, 20, 8);
            const beakMaterial = new THREE.MeshPhongMaterial({
                color: 0x4a4a4a,
                shininess: 40
            });
            const beak = new THREE.Mesh(beakGeometry, beakMaterial);
            beak.rotation.z = -Math.PI / 2;
            beak.position.set(58, 0, 38);
            group.add(beak);

            // 眼睛
            const eyeGeometry = new THREE.SphereGeometry(1.5, 8, 8);
            const eyeMaterial = new THREE.MeshPhongMaterial({ color: 0x000000 });
            const leftEye = new THREE.Mesh(eyeGeometry, eyeMaterial);
            leftEye.position.set(46, 5, 40);
            group.add(leftEye);
            const rightEye = new THREE.Mesh(eyeGeometry, eyeMaterial);
            rightEye.position.set(46, -5, 40);
            group.add(rightEye);

            // 黑色尾羽
            const tailGeometry = new THREE.ConeGeometry(12, 30, 6);
            const tailMaterial = new THREE.MeshPhongMaterial({
                color: 0x1a1a1a,
                shininess: 30
            });
            const tail = new THREE.Mesh(tailGeometry, tailMaterial);
            tail.rotation.z = Math.PI / 2 + 0.2;
            tail.position.set(-35, 0, 5);
            group.add(tail);

            // 左翅膀
            const leftWing = createCraneWing();
            leftWing.position.set(-5, 18, 8);
            leftWing.rotation.x = 0.2;
            group.add(leftWing);

            // 右翅膀
            const rightWing = createCraneWing();
            rightWing.position.set(-5, -18, 8);
            rightWing.rotation.x = -0.2;
            rightWing.scale.y = -1;
            group.add(rightWing);

            // 长腿
            const legMaterial = new THREE.MeshPhongMaterial({ color: 0x333333 });
            const legGeometry = new THREE.CylinderGeometry(1.5, 1.5, 40, 8);
            
            const leftLeg = new THREE.Mesh(legGeometry, legMaterial);
            leftLeg.position.set(-5, 8, -25);
            group.add(leftLeg);
            
            const rightLeg = new THREE.Mesh(legGeometry, legMaterial);
            rightLeg.position.set(-5, -8, -25);
            group.add(rightLeg);

            group.scale.set(0.5, 0.5, 0.5);

            return { group, leftWing, rightWing, wingAngle: 0, type: 'crane' };
        }

        /**
         * 创建丹顶鹤翅膀
         */
        function createCraneWing() {
            const wingGroup = new THREE.Group();

            // 白色翅膀主体
            const wingGeometry = new THREE.BoxGeometry(35, 50, 4);
            const wingMaterial = new THREE.MeshPhongMaterial({
                color: 0xffffff,
                shininess: 40,
                side: THREE.DoubleSide
            });
            const wing = new THREE.Mesh(wingGeometry, wingMaterial);
            wing.position.set(-5, 22, 0);
            wingGroup.add(wing);

            // 黑色翅尖
            const tipGeometry = new THREE.BoxGeometry(20, 25, 3);
            const tipMaterial = new THREE.MeshPhongMaterial({
                color: 0x1a1a1a,
                shininess: 30
            });
            const tip = new THREE.Mesh(tipGeometry, tipMaterial);
            tip.position.set(-10, 50, 0);
            wingGroup.add(tip);

            return wingGroup;
        }

        /**
         * 创建喜鹊
         */
        function createMagpie() {
            const group = new THREE.Group();

            // 身体 - 黑白相间
            const bodyGeometry = new THREE.SphereGeometry(12, 16, 12);
            bodyGeometry.scale(1.4, 1, 0.85);
            const bodyMaterial = new THREE.MeshPhongMaterial({
                color: 0x1a1a1a,
                shininess: 50
            });
            const body = new THREE.Mesh(bodyGeometry, bodyMaterial);
            group.add(body);

            // 白色胸部
            const chestGeometry = new THREE.SphereGeometry(8, 12, 10);
            chestGeometry.scale(1, 0.8, 0.6);
            const chestMaterial = new THREE.MeshPhongMaterial({
                color: 0xffffff,
                shininess: 60
            });
            const chest = new THREE.Mesh(chestGeometry, chestMaterial);
            chest.position.set(5, 0, -3);
            group.add(chest);

            // 头部
            const headGeometry = new THREE.SphereGeometry(7, 12, 10);
            const headMaterial = new THREE.MeshPhongMaterial({
                color: 0x1a1a1a,
                shininess: 60
            });
            const head = new THREE.Mesh(headGeometry, headMaterial);
            head.position.set(16, 0, 6);
            group.add(head);

            // 嘴
            const beakGeometry = new THREE.ConeGeometry(2, 10, 8);
            const beakMaterial = new THREE.MeshPhongMaterial({
                color: 0x2a2a2a,
                shininess: 40
            });
            const beak = new THREE.Mesh(beakGeometry, beakMaterial);
            beak.rotation.z = -Math.PI / 2;
            beak.position.set(26, 0, 6);
            group.add(beak);

            // 眼睛
            const eyeGeometry = new THREE.SphereGeometry(1.5, 8, 8);
            const eyeMaterial = new THREE.MeshPhongMaterial({ color: 0xffffff });
            const pupilGeometry = new THREE.SphereGeometry(0.8, 8, 8);
            const pupilMaterial = new THREE.MeshPhongMaterial({ color: 0x000000 });

            const leftEye = new THREE.Mesh(eyeGeometry, eyeMaterial);
            leftEye.position.set(19, 5, 9);
            group.add(leftEye);
            const leftPupil = new THREE.Mesh(pupilGeometry, pupilMaterial);
            leftPupil.position.set(20, 5.5, 9.5);
            group.add(leftPupil);

            const rightEye = new THREE.Mesh(eyeGeometry, eyeMaterial);
            rightEye.position.set(19, -5, 9);
            group.add(rightEye);
            const rightPupil = new THREE.Mesh(pupilGeometry, pupilMaterial);
            rightPupil.position.set(20, -5.5, 9.5);
            group.add(rightPupil);

            // 长尾巴 - 喜鹊特征
            const tailGeometry = new THREE.BoxGeometry(45, 6, 3);
            const tailMaterial = new THREE.MeshPhongMaterial({
                color: 0x0a0a2a,
                shininess: 70
            });
            const tail = new THREE.Mesh(tailGeometry, tailMaterial);
            tail.position.set(-35, 0, 2);
            group.add(tail);

            // 蓝绿色光泽尾羽
            const sheenGeometry = new THREE.BoxGeometry(40, 4, 2);
            const sheenMaterial = new THREE.MeshPhongMaterial({
                color: 0x004466,
                shininess: 100,
                emissive: 0x001122
            });
            const sheen = new THREE.Mesh(sheenGeometry, sheenMaterial);
            sheen.position.set(-33, 0, 4);
            group.add(sheen);

            // 左翅膀
            const leftWing = createMagpieWing();
            leftWing.position.set(0, 12, 4);
            leftWing.rotation.x = 0.25;
            group.add(leftWing);

            // 右翅膀
            const rightWing = createMagpieWing();
            rightWing.position.set(0, -12, 4);
            rightWing.rotation.x = -0.25;
            rightWing.scale.y = -1;
            group.add(rightWing);

            group.scale.set(0.7, 0.7, 0.7);

            return { group, leftWing, rightWing, wingAngle: 0, type: 'magpie' };
        }

        /**
         * 创建喜鹊翅膀
         */
        function createMagpieWing() {
            const wingGroup = new THREE.Group();

            // 黑色翅膀
            const wingGeometry = new THREE.BoxGeometry(20, 30, 3);
            const wingMaterial = new THREE.MeshPhongMaterial({
                color: 0x1a1a1a,
                shininess: 50,
                side: THREE.DoubleSide
            });
            const wing = new THREE.Mesh(wingGeometry, wingMaterial);
            wing.position.set(-2, 12, 0);
            wingGroup.add(wing);

            // 白色翅斑
            const patchGeometry = new THREE.BoxGeometry(12, 15, 2);
            const patchMaterial = new THREE.MeshPhongMaterial({
                color: 0xffffff,
                shininess: 60
            });
            const patch = new THREE.Mesh(patchGeometry, patchMaterial);
            patch.position.set(2, 18, 1);
            wingGroup.add(patch);

            return wingGroup;
        }

        /**
         * 创建凤凰
         */
        function createPhoenix() {
            const group = new THREE.Group();

            // 身体 - 金红色
            const bodyGeometry = new THREE.SphereGeometry(16, 16, 12);
            bodyGeometry.scale(1.6, 1, 0.9);
            const bodyMaterial = new THREE.MeshPhongMaterial({
                color: 0xff4500,
                shininess: 80,
                emissive: 0x331100
            });
            const body = new THREE.Mesh(bodyGeometry, bodyMaterial);
            group.add(body);

            // 金色胸部
            const chestGeometry = new THREE.SphereGeometry(10, 12, 10);
            chestGeometry.scale(1, 0.8, 0.7);
            const chestMaterial = new THREE.MeshPhongMaterial({
                color: 0xffd700,
                shininess: 100,
                emissive: 0x332200
            });
            const chest = new THREE.Mesh(chestGeometry, chestMaterial);
            chest.position.set(8, 0, -2);
            group.add(chest);

            // 头部
            const headGeometry = new THREE.SphereGeometry(9, 12, 10);
            const headMaterial = new THREE.MeshPhongMaterial({
                color: 0xff6600,
                shininess: 70,
                emissive: 0x221100
            });
            const head = new THREE.Mesh(headGeometry, headMaterial);
            head.position.set(22, 0, 10);
            group.add(head);

            // 凤冠 - 多根羽毛
            const crownMaterial = new THREE.MeshPhongMaterial({
                color: 0xffd700,
                shininess: 100,
                emissive: 0x442200
            });
            for (let i = 0; i < 5; i++) {
                const featherGeometry = new THREE.ConeGeometry(2, 18 - i * 2, 6);
                const feather = new THREE.Mesh(featherGeometry, crownMaterial);
                const angle = (i - 2) * 0.25;
                feather.position.set(22 - i * 2, Math.sin(angle) * 3, 22 + Math.cos(angle) * 3);
                feather.rotation.x = -0.3;
                feather.rotation.z = angle * 0.5;
                group.add(feather);
            }

            // 嘴
            const beakGeometry = new THREE.ConeGeometry(3, 12, 8);
            const beakMaterial = new THREE.MeshPhongMaterial({
                color: 0xffd700,
                shininess: 80
            });
            const beak = new THREE.Mesh(beakGeometry, beakMaterial);
            beak.rotation.z = -Math.PI / 2;
            beak.position.set(34, 0, 10);
            group.add(beak);

            // 眼睛 - 红宝石色
            const eyeGeometry = new THREE.SphereGeometry(2.5, 10, 10);
            const eyeMaterial = new THREE.MeshPhongMaterial({
                color: 0xff0000,
                shininess: 100,
                emissive: 0x440000
            });
            const leftEye = new THREE.Mesh(eyeGeometry, eyeMaterial);
            leftEye.position.set(26, 6, 13);
            group.add(leftEye);
            const rightEye = new THREE.Mesh(eyeGeometry, eyeMaterial);
            rightEye.position.set(26, -6, 13);
            group.add(rightEye);

            // 华丽尾羽
            const tailColors = [0xff4500, 0xff6600, 0xffd700, 0xff8c00, 0xff0000];
            for (let i = 0; i < 7; i++) {
                const length = 60 + Math.random() * 30;
                const tailGeometry = new THREE.BoxGeometry(length, 4, 2);
                const tailMaterial = new THREE.MeshPhongMaterial({
                    color: tailColors[i % tailColors.length],
                    shininess: 80,
                    emissive: 0x221100
                });
                const tail = new THREE.Mesh(tailGeometry, tailMaterial);
                const spread = (i - 3) * 0.15;
                tail.position.set(-40 - length / 2, Math.sin(spread) * 15, 5 + i * 2);
                tail.rotation.y = spread * 0.3;
                tail.rotation.z = spread;
                group.add(tail);

                // 尾羽末端装饰
                const eyeSpotGeometry = new THREE.SphereGeometry(4, 10, 10);
                const eyeSpotMaterial = new THREE.MeshPhongMaterial({
                    color: 0x00ff88,
                    shininess: 100,
                    emissive: 0x003322
                });
                const eyeSpot = new THREE.Mesh(eyeSpotGeometry, eyeSpotMaterial);
                eyeSpot.position.set(-40 - length, Math.sin(spread) * 15, 5 + i * 2);
                group.add(eyeSpot);
            }

            // 左翅膀
            const leftWing = createPhoenixWing();
            leftWing.position.set(-2, 16, 8);
            leftWing.rotation.x = 0.2;
            group.add(leftWing);

            // 右翅膀
            const rightWing = createPhoenixWing();
            rightWing.position.set(-2, -16, 8);
            rightWing.rotation.x = -0.2;
            rightWing.scale.y = -1;
            group.add(rightWing);

            group.scale.set(0.5, 0.5, 0.5);

            return { group, leftWing, rightWing, wingAngle: 0, type: 'phoenix' };
        }

        /**
         * 创建凤凰翅膀
         */
        function createPhoenixWing() {
            const wingGroup = new THREE.Group();

            // 主翅膀 - 渐变色
            const wingGeometry = new THREE.BoxGeometry(35, 45, 4);
            const wingMaterial = new THREE.MeshPhongMaterial({
                color: 0xff6600,
                shininess: 70,
                emissive: 0x221100,
                side: THREE.DoubleSide
            });
            const wing = new THREE.Mesh(wingGeometry, wingMaterial);
            wing.position.set(-5, 20, 0);
            wingGroup.add(wing);

            // 金色翅尖
            const tipGeometry = new THREE.ConeGeometry(15, 25, 6);
            const tipMaterial = new THREE.MeshPhongMaterial({
                color: 0xffd700,
                shininess: 100,
                emissive: 0x332200
            });
            const tip = new THREE.Mesh(tipGeometry, tipMaterial);
            tip.rotation.x = Math.PI / 2;
            tip.position.set(-8, 48, 0);
            wingGroup.add(tip);

            // 火焰羽毛装饰
            const flameMaterial = new THREE.MeshPhongMaterial({
                color: 0xff0000,
                shininess: 80,
                emissive: 0x330000
            });
            for (let i = 0; i < 4; i++) {
                const flameGeometry = new THREE.ConeGeometry(3, 12, 6);
                const flame = new THREE.Mesh(flameGeometry, flameMaterial);
                flame.position.set(-10 + i * 5, 35, 3);
                flame.rotation.x = Math.PI / 2;
                wingGroup.add(flame);
            }

            return wingGroup;
        }

        /**
         * 动画循环
         */
        function animate() {
            const time = Date.now() * 0.001;

            birds.forEach((bird, index) => {
                const params = bird.flyParams;

                // 圆周飞行运动
                params.angle += params.speed * 0.01 * flySpeedMultiplier;
                const newX = params.centerX + Math.cos(params.angle) * params.radius;
                const newY = params.centerY + Math.sin(params.angle) * params.radius;

                // 高度波动
                const heightWave = Math.sin(time * 0.5 * flySpeedMultiplier + params.heightOffset) * 80;
                const newZ = params.baseHeight + heightWave;

                bird.group.position.set(newX, newY, newZ);

                // 朝向飞行方向
                bird.group.rotation.z = params.angle + Math.PI / 2;

                // 翅膀扇动动画
                const wingFrequency = params.wingSpeed * flySpeedMultiplier;
                bird.wingAngle = Math.sin(time * wingFrequency) * 0.5;
                bird.leftWing.rotation.x = 0.2 + bird.wingAngle;
                bird.rightWing.rotation.x = -0.2 - bird.wingAngle;

                // 身体摆动
                bird.group.rotation.x = Math.sin(time * 2 * flySpeedMultiplier + index) * 0.08;

                // 凤凰特效：轻微发光脉动
                if (bird.type === 'phoenix') {
                    const pulse = Math.sin(time * 3) * 0.1 + 0.9;
                    bird.group.scale.set(0.5 * pulse, 0.5 * pulse, 0.5 * pulse);
                }
            });

            map.render();
            requestAnimationFrame(animate);
        }

        /**
         * 更新统计信息
         */
        function updateStats() {
            let cranes = 0, magpies = 0, phoenixes = 0;
            birds.forEach(bird => {
                if (bird.type === 'crane') cranes++;
                else if (bird.type === 'magpie') magpies++;
                else if (bird.type === 'phoenix') phoenixes++;
            });
            document.getElementById('statCranes').textContent = cranes;
            document.getElementById('statMagpies').textContent = magpies;
            document.getElementById('statPhoenixes').textContent = phoenixes;
        }

        /**
         * 选择鸟类类型
         */
        function selectBirdType(type) {
            currentBirdType = type;
            
            document.querySelectorAll('.bird-type-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            document.querySelector(`[data-type="${type}"]`).classList.add('active');

            if (scene) {
                createBirds();
            }
        }

        /**
         * 更新鸟群数量
         */
        function updateBirdCount(value) {
            birdCount = parseInt(value);
            document.getElementById('countValue').textContent = value;

            if (scene) {
                createBirds();
            }
        }

        /**
         * 更新飞行速度
         */
        function updateFlySpeed(value) {
            flySpeedMultiplier = parseFloat(value);
            document.getElementById('speedValue').textContent = value + 'x';
        }
    
</script>
</body>
</html>
```

