<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>The Road Not Taken - WebVR</title>
  <script src="https://aframe.io/releases/1.4.2/aframe.min.js"></script>
  <style>
    body { margin: 0; font-family: Arial, sans-serif; }
  </style>
</head>
<body>
  <a-scene id="scene" background="color: #f3d79b" fog="type: linear; color: #d3b58b; near: 20; far: 95">
    <a-assets></a-assets>

    <!-- Starting forest -->
    <a-entity id="start-area">
      <a-plane color="#7f8f5d" rotation="-90 0 0" width="140" height="140"></a-plane>
      <a-plane color="#9d845e" rotation="-90 0 0" width="6" height="34" position="0 0.01 -18"></a-plane>

      <a-text value="The Road Not Taken" color="#2d2013" align="center" width="26" position="0 3.5 -8"></a-text>
      <a-text value="Robert Frost" color="#2d2013" align="center" width="16" position="0 2.7 -8"></a-text>
      <a-text value="Use WASD to walk. Use the mouse to look around." color="#3d2a16" align="center" width="20" position="0 1.9 -7.5"></a-text>

      <a-entity id="trees-start"></a-entity>
      <a-entity id="leaves-start"></a-entity>
    </a-entity>

    <!-- Fork area -->
    <a-entity id="fork-area">
      <a-plane color="#9d845e" rotation="-90 0 0" width="6" height="8" position="0 0.015 -34"></a-plane>
      <a-text value="Two roads diverged in a yellow wood," color="#2f2416" align="center" width="18" position="0 2.8 -34"></a-text>
    </a-entity>

    <!-- Left path -->
    <a-entity id="left-path-group">
      <a-plane id="leftRoad" color="#9e8663" rotation="-90 0 18" width="3.8" height="40" position="-10 0.02 -52"></a-plane>
      <a-entity id="left-glow" light="type: point; intensity: 0.18; distance: 28; color: #f0d7a6" position="-7 2 -44"></a-entity>
      <a-entity id="left-trees"></a-entity>
      <a-entity id="left-grass"></a-entity>
    </a-entity>

    <!-- Right path -->
    <a-entity id="right-path-group">
      <a-plane id="rightRoad" color="#9d8562" rotation="-90 0 -12" width="3.8" height="40" position="10 0.02 -52"></a-plane>
      <a-entity id="right-glow" light="type: point; intensity: 0.18; distance: 28; color: #efd39a" position="7 2 -44"></a-entity>
      <a-entity id="right-trees"></a-entity>
      <a-entity id="right-grass"></a-entity>
    </a-entity>

    <a-text id="decisionText" visible="false" value="I doubted if I should ever come back." color="#f2e8cf" align="center" width="16" position="0 2.5 -58"></a-text>
    <a-text id="journeyText" visible="false" value="I shall be telling this with a sigh..." color="#f6e9d2" align="center" width="16" position="0 2.7 -74"></a-text>

    <!-- Ending scene -->
    <a-entity id="ending-group" position="0 0 -96">
      <a-text value="And that has made all the difference." color="#f3ead8" align="center" width="19" position="0 3 0"></a-text>
      <a-text value="The difference is created by memory, choice, and reflection." color="#e2d2b5" align="center" width="17" position="0 2.15 0"></a-text>
    </a-entity>

    <a-light type="ambient" id="ambientLight" color="#f4c97c" intensity="0.7"></a-light>
    <a-light type="directional" id="sunLight" color="#ffd493" intensity="0.85" position="-0.8 1 -0.4"></a-light>

    <a-entity id="rig" position="0 1.6 4" movement-controls="speed: 0.13">
      <a-camera id="camera" wasd-controls="acceleration: 20" look-controls></a-camera>
    </a-entity>
  </a-scene>

  <script>
    const scene = document.querySelector('#scene');
    const rig = document.querySelector('#rig');
    const camera = document.querySelector('#camera');
    const leftRoad = document.querySelector('#leftRoad');
    const rightRoad = document.querySelector('#rightRoad');
    const leftGlow = document.querySelector('#left-glow');
    const rightGlow = document.querySelector('#right-glow');
    const ambientLight = document.querySelector('#ambientLight');
    const sunLight = document.querySelector('#sunLight');
    const decisionText = document.querySelector('#decisionText');
    const journeyText = document.querySelector('#journeyText');
    const leftGroup = document.querySelector('#left-path-group');
    const rightGroup = document.querySelector('#right-path-group');

    function createTree(parent, x, z, scale = 1) {
      const tree = document.createElement('a-entity');
      tree.setAttribute('position', `${x} 0 ${z}`);

      const trunk = document.createElement('a-cylinder');
      trunk.setAttribute('radius', 0.18 * scale);
      trunk.setAttribute('height', 2.2 * scale);
      trunk.setAttribute('position', `0 ${1.1 * scale} 0`);
      trunk.setAttribute('color', '#5e3f22');

      const leavesTop = document.createElement('a-cone');
      leavesTop.setAttribute('radius-bottom', 1.15 * scale);
      leavesTop.setAttribute('height', 2.3 * scale);
      leavesTop.setAttribute('position', `0 ${3.0 * scale} 0`);
      leavesTop.setAttribute('color', '#d78f32');

      const leavesMid = document.createElement('a-sphere');
      leavesMid.setAttribute('radius', 0.85 * scale);
      leavesMid.setAttribute('position', `${0.3 * scale} ${2.5 * scale} ${0.2 * scale}`);
      leavesMid.setAttribute('color', '#e3a848');

      tree.appendChild(trunk);
      tree.appendChild(leavesTop);
      tree.appendChild(leavesMid);
      parent.appendChild(tree);
    }

    function createLeaf(parent, x, z) {
      const leaf = document.createElement('a-circle');
      leaf.setAttribute('radius', 0.08 + Math.random() * 0.12);
      leaf.setAttribute('rotation', `-90 ${Math.random() * 360} 0`);
      leaf.setAttribute('position', `${x} 0.02 ${z}`);
      const colors = ['#d3842a', '#e5ab45', '#bd6f23', '#c7903d'];
      leaf.setAttribute('color', colors[Math.floor(Math.random() * colors.length)]);
      parent.appendChild(leaf);
    }

    function createGrass(parent, x, z) {
      const blade = document.createElement('a-box');
      blade.setAttribute('width', 0.04);
      blade.setAttribute('depth', 0.04);
      blade.setAttribute('height', 0.24 + Math.random() * 0.2);
      blade.setAttribute('position', `${x} ${0.12} ${z}`);
      blade.setAttribute('color', '#7d9754');
      parent.appendChild(blade);
    }

    function populate() {
      const startTrees = document.querySelector('#trees-start');
      const startLeaves = document.querySelector('#leaves-start');
      const leftTrees = document.querySelector('#left-trees');
      const rightTrees = document.querySelector('#right-trees');
      const leftGrass = document.querySelector('#left-grass');
      const rightGrass = document.querySelector('#right-grass');

      for (let i = 0; i < 50; i++) {
        const side = i % 2 === 0 ? -1 : 1;
        createTree(startTrees, side * (4.5 + Math.random() * 12), -6 - Math.random() * 36, 0.8 + Math.random() * 0.35);
      }

      for (let i = 0; i < 220; i++) {
        createLeaf(startLeaves, -18 + Math.random() * 36, -4 - Math.random() * 95);
      }

      for (let i = 0; i < 26; i++) {
        createTree(leftTrees, -7 - Math.random() * 14, -39 - Math.random() * 52, 0.82 + Math.random() * 0.28);
        createTree(rightTrees, 7 + Math.random() * 14, -39 - Math.random() * 52, 0.82 + Math.random() * 0.28);
      }

      for (let i = 0; i < 80; i++) createGrass(leftGrass, -7 + Math.random() * 6, -42 - Math.random() * 42);
      for (let i = 0; i < 50; i++) createGrass(rightGrass, 5 + Math.random() * 5, -42 - Math.random() * 42);
    }

    let choiceLocked = false;
    let chosenSide = null;

    // Passive interaction logic
    function updatePassiveInfluence() {
      if (choiceLocked) return;
      const rigPos = rig.object3D.position;
      const camDir = new THREE.Vector3();
      camera.object3D.getWorldDirection(camDir);

      const leftTarget = new THREE.Vector3(-8, 1.6, -50);
      const rightTarget = new THREE.Vector3(8, 1.6, -50);
      const toLeft = leftTarget.sub(rigPos).normalize();
      const toRight = rightTarget.sub(rigPos).normalize();

      const lookLeft = Math.max(0, camDir.dot(toLeft));
      const lookRight = Math.max(0, camDir.dot(toRight));

      const distLeft = rigPos.distanceTo(new THREE.Vector3(-10, 1.6, -52));
      const distRight = rigPos.distanceTo(new THREE.Vector3(10, 1.6, -52));
      const nearLeft = Math.max(0, 1 - distLeft / 30);
      const nearRight = Math.max(0, 1 - distRight / 30);

      const leftInfluence = 0.5 * lookLeft + 0.5 * nearLeft;
      const rightInfluence = 0.5 * lookRight + 0.5 * nearRight;

      const leftBrightness = 0.74 + leftInfluence * 0.18 - rightInfluence * 0.08;
      const rightBrightness = 0.74 + rightInfluence * 0.18 - leftInfluence * 0.08;

      leftRoad.setAttribute('material', `color: rgb(${Math.floor(160 * leftBrightness)}, ${Math.floor(134 * leftBrightness)}, ${Math.floor(99 * leftBrightness)})`);
      rightRoad.setAttribute('material', `color: rgb(${Math.floor(160 * rightBrightness)}, ${Math.floor(134 * rightBrightness)}, ${Math.floor(99 * rightBrightness)})`);
      leftGlow.setAttribute('light', `type: point; intensity: ${0.14 + leftInfluence * 0.12}; distance: 28; color: #f0d7a6`);
      rightGlow.setAttribute('light', `type: point; intensity: ${0.14 + rightInfluence * 0.12}; distance: 28; color: #efd39a`);
    }

    // Choice detection
    function detectChoiceLock() {
      if (choiceLocked) return;
      const p = rig.object3D.position;
      const leftCommit = p.z < -55 && p.x < -4;
      const rightCommit = p.z < -55 && p.x > 4;
      if (!leftCommit && !rightCommit) return;

      choiceLocked = true;
      chosenSide = leftCommit ? 'left' : 'right';
      decisionText.setAttribute('visible', true);

      // Unchosen path fade
      const unchosen = chosenSide === 'left' ? rightGroup : leftGroup;
      unchosen.setAttribute('animation__fade', 'property: object3D.visible; from: true; to: true; dur: 1');
      unchosen.setAttribute('animation__dim', 'property: components.material.material.opacity; to: 0.24; dur: 2400');
      unchosen.setAttribute('material', 'opacity: 0.24; transparent: true');

      scene.setAttribute('fog', 'type: linear; color: #8a7b72; near: 12; far: 58');
      ambientLight.setAttribute('light', 'type: ambient; color: #d9b88d; intensity: 0.5');
      sunLight.setAttribute('light', 'type: directional; color: #ddb687; intensity: 0.65');
    }

    function updateJourneyMood() {
      if (!choiceLocked) return;
      const p = rig.object3D.position;
      const journeyFactor = Math.min(1, Math.max(0, (-p.z - 60) / 35));

      if (p.z < -68) journeyText.setAttribute('visible', true);

      const ambIntensity = 0.5 - journeyFactor * 0.16;
      const sunIntensity = 0.65 - journeyFactor * 0.2;

      ambientLight.setAttribute('light', `type: ambient; color: #caa17a; intensity: ${ambIntensity.toFixed(2)}`);
      sunLight.setAttribute('light', `type: directional; color: #ca8f68; intensity: ${sunIntensity.toFixed(2)}`);

      scene.setAttribute('fog', `type: linear; color: #7b6b64; near: 10; far: ${58 - journeyFactor * 15}`);
    }

    function tick() {
      updatePassiveInfluence();
      detectChoiceLock();
      updateJourneyMood();
      requestAnimationFrame(tick);
    }

    populate();
    tick();
  </script>
</body>
</html>
