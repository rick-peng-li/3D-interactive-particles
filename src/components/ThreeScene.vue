<template>
  <div class="scene-container">
    <div ref="canvasContainer" class="canvas-container"></div>
    <div class="camera-feed">
      <video ref="videoElement" autoplay playsinline></video>
      <div class="status-overlay">
        <p>识别状态: {{ gestureText }}</p>
      </div>
    </div>
    
    <div class="instruction-panel">
      <h3>手势操作说明</h3>
      <ul>
        <li><span class="icon">🖐️</span> <strong>张开手掌</strong>: 粒子扩散 (云状)</li>
        <li><span class="icon">✊</span> <strong>握拳</strong>: 粒子收缩 (球状)</li>
        <li><span class="icon">☝️</span> <strong>食指</strong>: 显示字母 "h"</li>
        <li><span class="icon">✌️</span> <strong>两指</strong>: 显示字母 "x"</li>
        <li><span class="icon">🤟</span> <strong>三指</strong>: 显示字母 "y"</li>
      </ul>
      <div class="current-status">
        <p>当前状态: <span class="status-highlight">{{ currentStatusText }}</span></p>
      </div>
    </div>

    <div v-if="errorMessage" class="error-overlay">
      <p>{{ errorMessage }}</p>
    </div>
    <div v-if="loading && !errorMessage" class="loading-overlay">
      <div class="spinner"></div>
      <p>正在加载模型...</p>
    </div>
  </div>
</template>

<script setup>
import { onMounted, onBeforeUnmount, ref } from 'vue';
import * as THREE from 'three';
import { FontLoader } from 'three/examples/jsm/loaders/FontLoader.js';
import { TextGeometry } from 'three/examples/jsm/geometries/TextGeometry.js';
import { FilesetResolver, HandLandmarker } from '@mediapipe/tasks-vision';

const canvasContainer = ref(null);
const videoElement = ref(null);
const loading = ref(true);
const gestureText = ref('无');
const currentStatusText = ref('粒子扩散 (云状)');
const errorMessage = ref('');

// Three.js variables
let scene, camera, renderer, particles;
let animationId;
const particleCount = 12000;
const particleGeometry = new THREE.BufferGeometry();
const particlePositions = new Float32Array(particleCount * 3);
const targetPositions = new Float32Array(particleCount * 3);
// Store shapes data
const shapes = {
  h: [],
  x: [],
  y: [],
  cloud: [],
  sphere: []
};
let currentShape = 'cloud';
let expansionFactor = 1.0;

// MediaPipe variables
let handLandmarker = null;
let lastVideoTime = -1;

const initThree = () => {
  // Scene setup
  scene = new THREE.Scene();
  scene.background = new THREE.Color(0x050505);

  // Camera
  camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
  camera.position.z = 100;

  // Renderer
  renderer = new THREE.WebGLRenderer({ antialias: true });
  renderer.setSize(window.innerWidth, window.innerHeight);
  renderer.setPixelRatio(window.devicePixelRatio);
  canvasContainer.value.appendChild(renderer.domElement);

  // Lights
  const ambientLight = new THREE.AmbientLight(0xffffff, 0.5);
  scene.add(ambientLight);
  const pointLight = new THREE.PointLight(0xffffff, 1);
  pointLight.position.set(10, 10, 10);
  scene.add(pointLight);

  // Initial Particles
  for (let i = 0; i < particleCount * 3; i++) {
    particlePositions[i] = (Math.random() - 0.5) * 200;
    targetPositions[i] = particlePositions[i];
  }
  particleGeometry.setAttribute('position', new THREE.BufferAttribute(particlePositions, 3));
  
  const material = new THREE.PointsMaterial({
    color: 0x00ffff,
    size: 0.4,
    transparent: true,
    opacity: 0.9,
    blending: THREE.AdditiveBlending
  });

  particles = new THREE.Points(particleGeometry, material);
  scene.add(particles);

  // Load Font and Generate Shapes
  const loader = new FontLoader();
  loader.load('/fonts/helvetiker_regular.typeface.json', (font) => {
    shapes.h = generateShapePoints(font, 'h');
    shapes.x = generateShapePoints(font, 'x');
    shapes.y = generateShapePoints(font, 'y');
    
    // Generate Cloud Shape
    const cloudPoints = [];
    for (let i = 0; i < particleCount; i++) {
        // Random sphere distribution
        const r = 100 * Math.cbrt(Math.random());
        const theta = Math.random() * 2 * Math.PI;
        const phi = Math.acos(2 * Math.random() - 1);
        
        const x = r * Math.sin(phi) * Math.cos(theta);
        const y = r * Math.sin(phi) * Math.sin(theta);
        const z = r * Math.cos(phi);
        cloudPoints.push(x, y, z);
    }
    shapes.cloud = cloudPoints;
    const spherePoints = [];
    for (let i = 0; i < particleCount; i++) {
        const r = 15 * Math.cbrt(Math.random());
        const theta = Math.random() * 2 * Math.PI;
        const phi = Math.acos(2 * Math.random() - 1);
        const x = r * Math.sin(phi) * Math.cos(theta);
        const y = r * Math.sin(phi) * Math.sin(theta);
        const z = r * Math.cos(phi);
        spherePoints.push(x, y, z);
    }
    shapes.sphere = spherePoints;

    loading.value = false;
    // Start loop
    animate();
  });

  window.addEventListener('resize', onWindowResize);
};

const generateShapePoints = (font, text) => {
  const shapes = font.generateShapes(text, 40);
  const geometry = new THREE.ShapeGeometry(shapes);

  geometry.computeBoundingBox();
  const centerOffset = -0.5 * (geometry.boundingBox.max.x - geometry.boundingBox.min.x);
  const centerOffsetY = -0.5 * (geometry.boundingBox.max.y - geometry.boundingBox.min.y);
  
  geometry.translate(centerOffset, centerOffsetY, 0);

  const points = [];
  const posAttribute = geometry.attributes.position;
  const indexAttribute = geometry.index;
  const vertexCount = posAttribute.count;
  const count = indexAttribute ? indexAttribute.count : vertexCount;

  // Helper to get vertex
  const getVertex = (i) => {
      const idx = indexAttribute ? indexAttribute.getX(i) : i;
      return new THREE.Vector3(
          posAttribute.getX(idx),
          posAttribute.getY(idx),
          0 // Force Z to 0
      );
  };

  // Calculate triangle areas
  const triangleAreas = [];
  let totalArea = 0;

  for (let i = 0; i < count; i += 3) {
      const a = getVertex(i);
      const b = getVertex(i + 1);
      const c = getVertex(i + 2);
      
      const area = new THREE.Vector3().crossVectors(
          new THREE.Vector3().subVectors(b, a),
          new THREE.Vector3().subVectors(c, a)
      ).length() * 0.5;
      
      triangleAreas.push({ a, b, c, area });
      totalArea += area;
  }

  // Sample points based on area
  for (const tri of triangleAreas) {
      // Calculate number of particles for this triangle based on its area contribution
      // We use a float accumulator to handle small triangles correctly
      const exactNum = particleCount * (tri.area / totalArea);
      // Basic stochastic rounding
      let numParticles = Math.floor(exactNum);
      if (Math.random() < (exactNum - numParticles)) {
          numParticles++;
      }
      
      for (let j = 0; j < numParticles; j++) {
           if (points.length >= particleCount * 3) break;
           
           // Random point in triangle
           const r1 = Math.random();
           const r2 = Math.random();
           const sqrtR1 = Math.sqrt(r1);
           
           const u = 1 - sqrtR1;
           const v = sqrtR1 * (1 - r2);
           const w = sqrtR1 * r2;
           
           const x = u * tri.a.x + v * tri.b.x + w * tri.c.x;
           const y = u * tri.a.y + v * tri.b.y + w * tri.c.y;
           const z = u * tri.a.z + v * tri.b.z + w * tri.c.z;
           
           points.push(x, y, z);
      }
  }
  
  // Fill remaining if any (due to rounding underflow)
  while (points.length < particleCount * 3) {
      const tri = triangleAreas[Math.floor(Math.random() * triangleAreas.length)];
       // Random point in triangle
       const r1 = Math.random();
       const r2 = Math.random();
       const sqrtR1 = Math.sqrt(r1);
       
       const u = 1 - sqrtR1;
       const v = sqrtR1 * (1 - r2);
       const w = sqrtR1 * r2;
       
       const x = u * tri.a.x + v * tri.b.x + w * tri.c.x;
       const y = u * tri.a.y + v * tri.b.y + w * tri.c.y;
       const z = u * tri.a.z + v * tri.b.z + w * tri.c.z;

      points.push(x, y, z);
  }
  
  // Clean up geometry
  geometry.dispose();

  return points;
};

const initMediaPipe = async () => {
  const vision = await FilesetResolver.forVisionTasks(
    "/wasm"
  );
  handLandmarker = await HandLandmarker.createFromOptions(vision, {
    baseOptions: {
      modelAssetPath: `https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task`,
      delegate: "GPU"
    },
    runningMode: "VIDEO",
    numHands: 2
  });
  
  startCamera();
};

const startCamera = () => {
  if (navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
    navigator.mediaDevices.getUserMedia({ video: true }).then((stream) => {
      videoElement.value.srcObject = stream;
      videoElement.value.addEventListener("loadeddata", predictWebcam);
    }).catch((err) => {
      console.error("Camera error:", err);
      if (err.name === 'NotAllowedError' || err.name === 'PermissionDeniedError') {
        errorMessage.value = "摄像头访问被拒绝。请在浏览器设置中允许访问摄像头并刷新。";
      } else {
        errorMessage.value = `摄像头错误: ${err.message || err.name}。请检查您的摄像头连接。`;
      }
      loading.value = false;
    });
  } else {
    errorMessage.value = "当前浏览器或环境不支持 getUserMedia。";
    loading.value = false;
  }
};

const predictWebcam = async () => {
  if (!handLandmarker || !videoElement.value) return;
  
  let startTimeMs = performance.now();
  if (lastVideoTime !== videoElement.value.currentTime) {
    lastVideoTime = videoElement.value.currentTime;
    const results = handLandmarker.detectForVideo(videoElement.value, startTimeMs);
    
    if (results.landmarks && results.landmarks.length > 0) {
      processGestures(results.landmarks); // Pass all detected hands
    } else {
      currentShape = 'cloud';
      gestureText.value = '无';
      currentStatusText.value = '粒子扩散 (云状)';
    }
  }
  
  requestAnimationFrame(predictWebcam);
};

const processGestures = (landmarksList) => {
  // If no landmarks, return
  if (!landmarksList || landmarksList.length === 0) return;

  // We will prioritize finding a gesture (1, 2, 3) in ANY hand.
  // If no gesture is found, we will check for open/close states.
  
  let detectedGesture = null;
  let isClosed = false;
  let isOpen = false;

  const fingerTips = [8, 12, 16, 20];
  const fingerPips = [6, 10, 14, 18];
  const allTips = [4, 8, 12, 16, 20];

  // Helper to get distance
  const getDist = (p1, p2) => Math.sqrt(Math.pow(p1.x - p2.x, 2) + Math.pow(p1.y - p2.y, 2));

  for (const landmarks of landmarksList) {
    const wrist = landmarks[0];
    
    // 1. Count extended fingers
    let count = 0;
    for (let i = 0; i < 4; i++) {
      if (getDist(landmarks[fingerTips[i]], wrist) > getDist(landmarks[fingerPips[i]], wrist) * 1.1) {
        count++;
      }
    }

    // Check for specific gestures
    if (count === 1) detectedGesture = { shape: 'h', text: '食指 (1)', status: '显示字母 "h"' };
    else if (count === 2) detectedGesture = { shape: 'x', text: '两指 (2)', status: '显示字母 "x"' };
    else if (count === 3) detectedGesture = { shape: 'y', text: '三指 (3)', status: '显示字母 "y"' };
    
    // If we found a gesture, we can break early (or prioritize the first one found)
    if (detectedGesture) break;

    // 2. Check Open/Close (only if no gesture found yet)
    let totalDist = 0;
    for (let idx of allTips) {
      totalDist += getDist(landmarks[idx], wrist);
    }
    const avgDist = totalDist / 5;
    const closedThreshold = 0.22;
    const openThreshold = 0.28;

    if (avgDist < closedThreshold) isClosed = true;
    if (avgDist > openThreshold) isOpen = true;
  }

  // Apply logic based on findings
  if (detectedGesture) {
    currentShape = detectedGesture.shape;
    gestureText.value = detectedGesture.text;
    currentStatusText.value = detectedGesture.status;
  } else {
    // No specific gesture found. Check open/close.
    // Logic: 
    // - If ANY hand is closed -> Sphere (Contract)
    // - Else if ANY hand is open -> Cloud (Expand/Default)
    // - Else -> Keep current or default to Cloud
    
    if (isClosed) {
      currentShape = 'sphere';
      gestureText.value = '握拳';
      currentStatusText.value = '粒子收缩 (球状)';
    } else if (isOpen) {
      currentShape = 'cloud';
      gestureText.value = '张开';
      currentStatusText.value = '粒子扩散 (云状)';
    } else {
        // Transitional state, maybe keep previous or default
        // For responsiveness, let's default to cloud if not closed
        // currentShape = 'cloud'; 
        // gestureText.value = '无';
    }
  }
};

const animate = () => {
  animationId = requestAnimationFrame(animate);
  
  const positions = particles.geometry.attributes.position.array;
  const target = shapes[currentShape];
  
  if (!target || target.length === 0) return;
  
  const speed = 0.05;
  
  for (let i = 0; i < particleCount; i++) {
    const ix = i * 3;
    const iy = i * 3 + 1;
    const iz = i * 3 + 2;
    
    // Target with expansion
    // If expansion is 0, converge to center (0,0,0) or scatter?
    // "Contraction" usually means getting smaller/closer.
    // Let's say expansion 1 is normal size. 0 is collapsed to center.
    // Or maybe 0 is "diffused" (random)?
    // Prompt: "close control contraction(shrink) / open control diffusion(spread)"
    // Usually closed hand = shrink (contract). Open hand = spread (diffuse).
    // So closed -> scale down. Open -> scale up.
    
    const tx = target[ix] * expansionFactor;
    const ty = target[iy] * expansionFactor;
    const tz = target[iz] * expansionFactor;
    
    // Interpolate
    positions[ix] += (tx - positions[ix]) * speed;
    positions[iy] += (ty - positions[iy]) * speed;
    positions[iz] += (tz - positions[iz]) * speed;
  }
  
  particles.geometry.attributes.position.needsUpdate = true;
  particles.rotation.y += 0.004; // Double speed rotation
  
  renderer.render(scene, camera);
};

const onWindowResize = () => {
  if (camera && renderer) {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
  }
};

onMounted(() => {
  initThree();
  initMediaPipe();
});

onBeforeUnmount(() => {
  cancelAnimationFrame(animationId);
  window.removeEventListener('resize', onWindowResize);
  // Clean up Three.js
  if (renderer) renderer.dispose();
});
</script>

<style scoped>
.scene-container {
  width: 100vw;
  height: 100vh;
  position: relative;
  overflow: hidden;
  background-color: #000;
}

.canvas-container {
  width: 100%;
  height: 100%;
}

.camera-feed {
  position: absolute;
  top: 20px;
  right: 20px;
  width: 200px;
  height: 150px;
  background: #222;
  border: 2px solid #00ffff;
  border-radius: 8px;
  overflow: hidden;
  z-index: 10;
}

.camera-feed video {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transform: scaleX(-1); /* Mirror */
}

.status-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  background: rgba(0, 0, 0, 0.6);
  color: #00ffff;
  font-family: monospace;
  font-size: 12px;
  padding: 5px;
  box-sizing: border-box;
}

.status-overlay p {
  margin: 0;
}

.instruction-panel {
  position: absolute;
  top: 20px;
  left: 20px;
  background: rgba(0, 0, 0, 0.7);
  border: 1px solid #00ffff;
  border-radius: 8px;
  padding: 15px;
  color: #fff;
  z-index: 10;
  font-family: sans-serif;
  max-width: 250px;
}

.instruction-panel h3 {
  margin: 0 0 10px 0;
  font-size: 16px;
  color: #00ffff;
  text-align: center;
  border-bottom: 1px solid rgba(0, 255, 255, 0.3);
  padding-bottom: 5px;
}

.instruction-panel ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.instruction-panel li {
  margin-bottom: 8px;
  font-size: 14px;
  display: flex;
  align-items: center;
}

.instruction-panel .icon {
  margin-right: 8px;
  font-size: 16px;
  width: 24px;
  text-align: center;
}

.current-status {
  margin-top: 15px;
  padding-top: 10px;
  border-top: 1px solid rgba(255, 255, 255, 0.2);
  font-size: 14px;
}

.status-highlight {
  color: #00ffff;
  font-weight: bold;
}

.loading-overlay, .error-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  color: #fff;
  z-index: 20;
}

.error-overlay {
    background: rgba(50, 0, 0, 0.9);
    color: #ffcccc;
    text-align: center;
    padding: 20px;
}

.spinner {
  width: 40px;
  height: 40px;
  border: 4px solid #f3f3f3;
  border-top: 4px solid #00ffff;
  border-radius: 50%;
  animation: spin 1s linear infinite;
  margin-bottom: 20px;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}
</style>
